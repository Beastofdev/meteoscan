# 0026 · Las migraciones

**Estado:** vigente
**Fecha:** 2026-11-30 · **Decide:** Carlos

## El problema

`db/schema.sql` carga el esquema tirando cada tabla y volviéndola a crear. Con
datos del simulador es lo que se quiere: siempre se parte de cero. Pero el
esquema va a crecer con usuarios, alertas guardadas y referencias, y desde el
momento en que la base guarde una cuenta de usuario, recargar el esquema para
añadir una columna borraría esa cuenta. Estaba apuntado en
[`pendiente.md`](../pendiente.md): hacen falta migraciones antes de guardar datos
que no sean del simulador.

Una migración cambia la base **desde el estado en que está** al siguiente, sin
vaciarla. Las migraciones se numeran, se aplican en orden, y una tabla dentro de
la propia base apunta cuáles se han aplicado ya: una base vacía y una base con
datos llegan al mismo esquema, y la segunda no pierde nada.

## Lo que se decidió

- **`node-pg-migrate`**, la 9, con las migraciones **escritas en SQL**, en
  `db/migrations/` y numeradas por orden: `0001_esquema-inicial.sql`,
  `0002_…`. Apunta las aplicadas en la tabla `pgmigrations`.
- **Solo hacia delante.** Las migraciones no llevan la sección `Down`: una que
  ya se aplicó no se deshace ni se edita, y un cambio va en una migración nueva.
  Si alguien pide `down`, la herramienta se niega.
- **La 0001 es el esquema de hoy**: el contenido de `schema.sql` sin los
  `DROP TABLE`, porque una migración crea lo que falta y no tira lo que haya. Se
  comprobó que da el mismo esquema, comparando el volcado de `pg_dump` de una
  base cargada con cada uno; y que esa comparación falla si a la 0001 le falta
  una regla.
- **Una base creada con `schema.sql` no ejecuta la 0001**: fallaría, porque las
  tablas ya existen. Se marca como aplicada con `node-pg-migrate up --fake`, que
  la apunta sin ejecutarla.
- **Todas las pendientes van en una sola transacción**, que es lo que hace la
  herramienta por defecto: si falla la tercera, se deshacen también la primera y
  la segunda, y la base no queda a medias.

`schema.sql` sigue siendo, por ahora, lo que carga la base de desarrollo y lo que
leen las comprobaciones. Que pasen a usar las migraciones es el paso siguiente.

## Lo que se descartó, y por qué

- **Seguir con `schema.sql`.** Recrear las tablas no actualiza la base: la vacía.
- **Un script propio**, que lea la carpeta y la tabla de control. Son pocas
  líneas, pero las delicadas son justo las que no se ven: que dos arranques a la
  vez no apliquen lo mismo dos veces, o que una migración a medias no quede
  apuntada como hecha. `node-pg-migrate` lo resuelve con un bloqueo en la propia
  base y con la transacción.
- **Flyway o Liquibase.** Hacen lo mismo y están muy probadas, pero piden Java
  en un proyecto que es todo Node, para una sola tarea.
- **Las migraciones de un ORM, como Prisma o Knex.** Generan el SQL a partir de un
  modelo en código, y aquí el SQL se escribe a mano porque las reglas viven en la
  base ([0002](0002-la-base-de-datos-impone.md)): un generador intermedio sería
  otra cosa que revisar.
- **Las migraciones en JavaScript que también admite `node-pg-migrate`.** Escriben
  el SQL con funciones (`pgm.createTable(…)`). El resto del esquema y sus pruebas
  están en SQL, y así se leen igual.
- **Migraciones con `Down`.** Deshacer una migración que creó una tabla con datos
  es borrar esos datos, y un `Down` casi nunca se prueba hasta el día que hace
  falta. Corregir con una migración nueva deja además el historial completo.

## Lo que cuesta

- **Una dependencia más**, con las suyas (`glob`, `jiti` y `yargs`). `npm audit`
  avisa de dos fallos moderados en `glob` y `minimatch`, que solo listan la
  carpeta de migraciones del propio proyecto. El arreglo que propone es bajar a
  la 7, mucho más antigua.
- **La herramienta comprueba el orden de las migraciones, no su contenido.** Si
  alguien edita una migración ya aplicada, no lo detecta, y la base de cada
  equipo queda distinta sin aviso. Hace falta una comprobación propia que guarde
  la huella de cada migración aplicada.
- **Mientras `schema.sql` siga cargando la base, el esquema está escrito dos
  veces**: en él y en la 0001. Lo cierra el paso siguiente.
- **Lo que no puede ir dentro de una transacción** —por ejemplo
  `CREATE INDEX CONCURRENTLY`— necesita ejecutarse con `--no-single-transaction`.

## Dónde vive en el código

- `backend/package.json` — la dependencia `node-pg-migrate`.
- `db/migrations/0001_esquema-inicial.sql` — la primera migración.

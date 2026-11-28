# Bitácora de IA

Esta bitácora registra cómo trabajaste con el agente durante el laboratorio: qué le pediste, qué propuso, qué decidiste y cómo lo comprobaste. No se evalúa cuánto código escribió la IA, sino tu criterio: por qué aceptaste, rechazaste o ajustaste cada propuesta. Agrega una entrada por cada paso del laboratorio, otra cada vez que deshagas un cambio del agente y otra por cada error que detectes.

## Plantilla

Copia este bloque para cada entrada nueva:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (por ejemplo: memoria del proyecto, plan, RED de devolver, GREEN de devolver, error detectado)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto que usaste.
- **Qué propuso el agente:** resumen en una o dos líneas.
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** tests (`python -m pytest`), reporte (`python reporte.py`), lectura del cambio...
```

## Ejemplo

### Entrada 1

- **Fecha:** el día del laboratorio
- **Paso del laboratorio:** memoria del proyecto (`/init`)
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** creó `AGENTS.md` con un resumen del proyecto, cómo ejecutarlo y una descripción de los archivos.
- **Decisión:** ajustado. Quité la descripción archivo por archivo, porque el agente la puede deducir leyendo el código. Agregué lo que no puede adivinar: que `catalogo.py` y `reporte.py` no se modifican, que los mensajes de error deben ser exactamente los del docstring y que nunca se cambia un test solo para que pase.
- **Cómo lo verifiqué:** leí el archivo completo antes de guardarlo y comprobé que los comandos que menciona funcionan: `python -m pytest` pasa los tests que vienen con el proyecto y `python reporte.py` muestra la tabla.

### Entrada 1

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** inicio de la bitácora (lectura de estructura de `ai-log.md`)
- **Prompt clave (literal):**
  > Read the structure of @ai-log.md and mantain a log of on that same file for each iteration or change or conversation that we made. Starting now
- **Qué propuso el agente:** leyó el archivo `ai-log.md`, entendió su plantilla (fecha, paso del laboratorio, prompt clave, propuesta del agente, decisión, verificación) y escribió esta primera entrada registrando el inicio del log.
- **Decisión:** aceptado. Se conserva la estructura del archivo y se añade esta entrada antes de la sección "Declaración de uso de IA", tal como pide el usuario.
- **Cómo lo verifiqué:** leí el contenido completo de `ai-log.md` antes de editarlo y confirmé que el cambio respeta el formato de plantilla definido en el propio archivo.

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** creación de `AGENTS.md`
- **Prompt clave (literal):**
  > Create or update `AGENTS.md` for this repository. The goal is a compact instruction file that helps future OpenCode sessions avoid mistakes and ramp up quickly. Every line should answer: "Would an agent likely miss this without help?" If not, leave it out.
- **Qué propuso el agente:** creó `AGENTS.md` desde cero (no existía) con comandos exactos (`python -m pytest`, `python reporte.py`), restricciones (no tocar `catalogo.py` ni `reporte.py`, stdlib solo, mensajes de error exactos de docstrings, céntimos enteros, no cambiar tests para que pase), flujo TDD RED→GREEN con commits, manejo de errores en el código provisto, notas de Git y particularidades de `python` en Windows/Mac.
- **Decisión:** aceptado. Se omitió todo lo que un agente puede deducir leyendo el código (descripción archivo por archivo, árbol de ficheros, consejos genéricos de lenguaje) y se conservó solo contexto duro de este repo verificado leyendo `README.md`, `prestamos.py`, `test_prestamos.py`, `catalogo.py`, `reporte.py` y `.gitignore`.
- **Cómo lo verifiqué:** leí todos los archivos fuente antes de escribirlo y confirmé que cada afirmación es comprobable (comandos, restricciones del README, estado de implementación de `prestamos.py`, `prestamos.json` gitignorado).

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** error detectado y corregido en `dias_de_atraso` (off-by-one)
- **Prompt clave (literal):**
  > Detallame mas sobre la observacion en 'dias_de_atraso', ya que actualmente los 10 tests pasan. Antes de modificarlo necesito que me argumentes bien, porque si hace falta modificar los test ya existentes sera mejor dejarlo asi.
- **Qué propuso el agente:** argumentó que `dias_de_atraso` tiene un bug de off-by-one por el `+ 1` sobrante: devuelve 1 cuando debería ser 0 (devolución en fecha límite) y N+1 cuando debería ser N (devolución N días después). Propuso escribir tests RED que demuestren el error, corregir la función en su origen (quitar el `+ 1`), y no modificar los tests existentes porque solo cubren devolución antes del límite (que sigue dando 0).
- **Decisión:** aceptado. Se escribió el test RED (dos tests nuevos: en fecha límite espera 0, un día después espera 1), se confirmó que fallan (2 failed), se corrigió `prestamos.py` quitando el `+ 1`, y se verificó que los 12 tests pasan. No se tocaron los 10 tests originales.
- **Cómo lo verifiqué:** `pytest` con el entorno virtual activado: baseline 10 passed, luego RED 2 failed + 10 passed, luego tras el fix 12 passed. Commits convencionales: `test: ... (RED)` y `fix: ...`.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** actualización de `AGENTS.md` para entorno virtual y comando `pytest`
- **Prompt clave (literal):**
  > En los documentos pertinentes la ejecucion de pruebas debe de hacerse con "pytest" no con "python -m pytest" porque se esta trabajando en un ambiente virtual de python @env/ . Asi que el comando solo funcionara si se esta en el ambiente con 'source ./env/bin/activate.fish'
- **Qué propuso el agente:** actualizó `AGENTS.md` cambiando el comando de prueba de `python -m pytest` a `pytest`, agregando la activación del entorno virtual con `source ./env/bin/activate.fish`, y actualizando las notas de instalación y particularidades de Windows/Mac a las del entorno actual (Python 3.11.18, pytest 9.2.0 en `env/`).
- **Decisión:** aceptado. El comando `python -m pytest` no funciona sin activar el entorno (el `python` del sistema es 3.14 sin pytest), mientras que `env/bin/pytest` sí funciona. El cambio refleja la realidad verificable del repositorio.
- **Cómo lo verifiqué:** leí `env/pyvenv.cfg` (Python 3.11), confirmé que `env/bin/pytest --version` retorna pytest 9.2.0, y corrí `pytest` con el entorno activado obteniendo 12 passed.

### Entrada 5

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `devolver`
- **Prompt clave (literal):**
  > (implícito del plan TDD) Escribir en `test_prestamos.py` los tests de `devolver`, uno por cada regla de su docstring, con el mismo estilo que los tests de `prestar`. No modifiques `prestamos.py`.
- **Qué propuso el agente:** agregó la importación de `devolver` y 3 tests nuevos: devolución normal guarda fecha y retorna préstamo; préstamo inexistente → `ValueError("No existe el préstamo {id}")`; préstamo ya devuelto → `ValueError("El préstamo {id} ya fue devuelto")`.
- **Decisión:** aceptado. Los tests cubren cada regla del docstring y usan `match` para verificar los mensajes exactos.
- **Cómo lo verifiqué:** `pytest` con entorno activado: 3 failed (NotImplementedError) + 12 passed. Commit: `test: devolver reglas de docstring (RED)`.

### Entrada 6

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `devolver`
- **Prompt clave (literal):**
  > (implícito del plan TDD) Implementa `devolver` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** implementó `devolver` buscando el préstamo por id; si no existe lanza `ValueError("No existe el préstamo {id}")`; si ya fue devuelto lanza `ValueError("El préstamo {id} ya fue devuelto")`; si no, guarda `fecha` en `devuelto` y retorna el préstamo.
- **Decisión:** aceptado. Respeta exactamente los mensajes de error de los docstrings y no modifica tests.
- **Cómo lo verifiqué:** `pytest` con entorno activado: 15 passed. `python reporte.py` muestra los días de atraso correctos (0, 0, 1, 32) y "pendiente" en multa (esperado, `calcular_multa` es Fase 2). Commit: `feat: devolver`.

### Entrada 7

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan TDD completo (Plan mode)
- **Prompt clave (literal):**
  > Crea un plan siguiendo las reglas de TDD (sobretodo RED & GREEN) para completar las funcionalidades de `devolver` y `calcular_multa` de @prestamos.py. Recuerda importante que en el mismo archivo esta comentado en docstring las reglas de cada funcion, asi que relelas para validad que todas las pruebas necesarias se hagan y asi dar mucha calidad al codigo.
- **Qué propuso el agente:** planteó un plan TDD en dos fases: Fase 1 `devolver` (RED con 3 tests por regla del docstring, luego GREEN implementándola), y Fase 2 `calcular_multa` (RED con tests para no devuelto, sin atraso, 1 día, varios días y tope 1000 céntimos, luego GREEN). También detectó un posible bug en `dias_de_atraso` (off-by-one por el `+ 1`) que afectaría a `calcular_multa` y propuso corregirlo en origen antes de continuar.
- **Decisión:** aceptado. El plan cubre cada regla de los docstrings y prioriza corregir `dias_de_atraso` antes de `calcular_multa` porque esta última depende de la primera. Se acordó no modificar los 10 tests existentes porque solo cubren devolución antes del límite (que sigue dando 0 tras la corrección).
- **Cómo lo verifiqué:** se ejecutó el plan tal cual: se escribió el test RED de `dias_de_atraso` (2 tests nuevos), se confirmó que fallan, se corrigió `dias_de_atraso` quitando el `+ 1`, y se verificó que los 12 tests pasan. Luego se completó la Fase 1 (`devolver` RED + GREEN, 15 tests en verde).

### Entrada 8

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** decisión de corregir `dias_de_atraso` en origen vs compensar en `calcular_multa`
- **Prompt clave (literal):**
  > Detallame mas sobre la observacion en 'dias_de_atraso', ya que actualmente los 10 tests pasan. Antes de modificarlo necesito que me argumentes bien, porque si hace falta modificar los test ya existentes sera mejor dejarlo asi.
- **Qué propuso el agente:** argumentó que `dias_de_atraso` tiene un bug de off-by-one: con el `+ 1` sobrante, devuelve 1 cuando debería ser 0 (devolución exactamente en fecha límite) y N+1 cuando debería ser N (devolución N días después). El ejemplo del docstring (*límite día 10, devolución día 11 -> 1*) confirma que el `+ 1` está de más. Propuso escribir tests RED que demuestren el error (en fecha límite espera 0, un día después espera 1), corregir `prestamos.py` en su origen quitando el `+ 1`, y no tocar los tests existentes.
- **Decisión:** aceptado. Corregir en origen (no compensar en `calcular_multa`) es correcto porque `calcular_multa` depende de `dias_de_atraso` y el README prohíbe compensar errores en otra función. Los tests existentes no se tocan porque solo ejercitan la rama `fecha_devolucion < fecha_limite`, que sigue devolviendo 0 correctamente.
- **Cómo lo verifiqué:** baseline 10 passed, RED 2 failed + 10 passed, tras el fix 12 passed. Commits: `test: ... (RED)` y `fix: ...`.

### Entrada 9

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `calcular_multa`
- **Prompt clave (literal):**
  > (implícito del plan TDD) Escribir en `test_prestamos.py` los tests de `calcular_multa`: el caso normal, los errores y los casos límite que indican su docstring y los de las funciones que usa. Los valores esperados deben salir de los docstrings, no de lo que devuelve el código. No modifiques `prestamos.py`.
- **Qué propuso el agente:** agregó la importación de `calcular_multa` y 6 tests nuevos: préstamo no devuelto → ValueError exacto; sin atraso (en o antes del límite) → 0; 1 día de atraso → 50 céntimos; 7 días de atraso → 350 céntimos; atraso grande → tope 1000 céntimos.
- **Decisión:** aceptado. Los tests cubren cada regla del docstring y el tope máximo, usando valores esperados de los docstrings (no del código).
- **Cómo lo verifiqué:** `pytest` con entorno activado: 6 failed (NotImplementedError) + 15 passed. Commit: `test: calcular_multa reglas de docstring (RED)`.

### Entrada 10

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `calcular_multa`
- **Prompt clave (literal):**
  > (implícito del plan TDD) Implementa `calcular_multa` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** implementó `calcular_multa` verificando que `devuelto` no sea None (ValueError exacto si no), calculando `dias_de_atraso(fecha_limite, devuelto) * MULTA_POR_DIA` y aplicando `min(multa, MULTA_MAXIMA)` para el tope de 1000 céntimos.
- **Decisión:** aceptado. Respeta exactamente los mensajes de error de los docstrings, usa `dias_de_atraso` (ya corregida) y no modifica tests.
- **Cómo lo verifiqué:** `pytest` con entorno activado: 21 passed. `python reporte.py` muestra multas correctas: S/ 0.00, S/ 0.00, S/ 0.50, S/ 10.00 (tope aplicado: 32 días × 50 = 1600 → tope 1000 = S/ 10.00), y "—" para el préstamo no devuelto. Commit: `feat: calcular_multa`.

### Entrada 11

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `renovar` (opcional)
- **Prompt clave (literal):**
  > (implícito del plan TDD) Escribir en `test_prestamos.py` los tests de `renovar` con el mismo estilo: uno por cada regla del docstring, antes de implementar. No modifiques `prestamos.py`.
- **Qué propuso el agente:** agregó la importación de `renovar` y 5 tests nuevos: renovación exitosa (fecha_limite + 7 días y renovado=True); préstamo inexistente → ValueError exacto; préstamo ya devuelto → ValueError exacto; préstamo ya renovado → ValueError exacto; préstamo vencido (hoy posterior a fecha límite) → ValueError exacto.
- **Decisión:** aceptado. Los tests cubren cada regla del docstring con mensajes de error exactos. Se corrigió un error inicial en un test (pasar `renovado=True` al helper `prestamo()` que no lo acepta) antes de commitear.
- **Cómo lo verifiqué:** `pytest` con entorno activado: 5 failed (NotImplementedError) + 21 passed. Commit: `test: renovar reglas de docstring (RED)`.

### Entrada 12

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `renovar` (opcional)
- **Prompt clave (literal):**
  > (implícito del plan TDD) Implementa `renovar` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** implementó `renovar` verificando en orden: préstamo no existe (ValueError), ya devuelto (ValueError), ya renovado (ValueError), vencido (hoy > fecha_limite → ValueError); si pasa todo, fecha_limite = fecha_limite_anterior + 7 días (usando timedelta) y renovado = True, retornando el préstamo.
- **Decisión:** aceptado. Respeta exactamente los mensajes de error de los docstrings, usa `timedelta` (ya importado en el módulo) y no modifica tests.
- **Cómo lo verifiqué:** `pytest` con entorno activado: 26 passed. `python reporte.py` ejecuta sin errores. Commit: `feat: renovar`.

## Declaración de uso de IA

Completa esta sección al final del examen:

- **Modelo y proveedor:** (por ejemplo: el modelo y el servicio que usaste en OpenCode)
- **Qué hace la IA:** ...
- **Qué hago yo:** ...
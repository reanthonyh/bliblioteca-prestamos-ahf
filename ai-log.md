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

## Declaración de uso de IA

Completa esta sección al final del examen:

- **Modelo y proveedor:** (por ejemplo: el modelo y el servicio que usaste en OpenCode)
- **Qué hizo la IA:** ...
- **Qué hago yo:** ...

# AGENTS.md

Contexto breve para sesiones de OpenCode en este repo. Cada línea responde: "¿un agente se la saltaría sin ayuda?". Si no, no está aquí.

## Qué es este repo

Módulo de préstamos de biblioteca en Python puro (un solo paquete, sin `pyproject.toml`/`setup.py`).

- `prestamos.py` — funciones del dominio. `prestar` y `dias_de_atraso` ya están implementadas. **Implementar:** `devolver`, `calcular_multa` y `renovar` (opcional). Reglas en cada docstring.
- `test_prestamos.py` — tests existentes (`prestar`, `dias_de_atraso`) más los que escribas tú para las funciones nuevas. Modelo a imitar: un test por regla del docstring.
- `catalogo.py` / `reporte.py` / `prestamos.json` — no se tocan. `reporte.py` escribe `prestamos.json` al ejecutarse y está gitignorado.
- `ai-log.md` — bitácora de IA obligatoria: una entrada por paso, deshacer y error.

## Comandos exactos

```
source ./env/bin/activate.fish   # activa el entorno virtual (Python 3.11, pytest 9.2.0)
pytest                           # todos los tests (pytest, no python -m pytest)
python reporte.py                # tabla de ejemplo; vuelve a ejecutar tras cada función implementada
```

- El entorno virtual está en `env/` (`env/bin/python` es Python 3.11.18, `env/bin/pytest` es pytest 9.2.0). Actívalo con `source ./env/bin/activate.fish` (fish) antes de correr tests.
- `python reporte.py` se ejecuta con el `python` del entorno activado.
- Nadie test paquete ni archivo suelto: `pytest` corre todo `test_prestamos.py` desde la raíz del repo.

## Restricciones incumplibles

- No modifiques `catalogo.py` ni `reporte.py`.
- Solo biblioteca estándar de Python; `pytest` solo para tests.
- Los mensajes de error deben ser **exactamente** los de los docstrings.
- El dinero se maneja en céntimos enteros (ej. `50` = S/ 0.50).
- Nunca cambies un test solo para que pase.
- No subas/comitees `prestamos.json` (está en `.gitignore`).

## Flujo de trabajo (TDD, una función a la vez)

1. Escribe el test nuevo en `test_prestamos.py` (RED). Debe fallar con `NotImplementedError`.
2. `git add test_prestamos.py && git commit -m "test: <función> (RED)"`
3. Implementa la función en `prestamos.py` (GREEN). No toques tests.
4. `python -m pytest` y `python reporte.py` en verde.
5. `git add prestamos.py && git commit -m "feat: <función>"`

Orden obligatorio: RED (commit) → GREEN (commit). Los valores esperados salen del **docstring**, no de lo que devuelve el código.

## Si hay un error en el código provisto

No cambies el test ni compenses en otra función. Corrige en su origen:
1. `git stash` si hay cambios sin commit en `prestamos.py`.
2. Test que demuestre el error (RED, commit).
3. Corrige la función, verifica todo, commit (`fix: ...`).
4. `git stash pop` y sigue.

Anota el error en `ai-log.md`.

## Git

- Repo ya inicializado (`git init` hecho). `/undo` y `/redo` solo funcionan dentro de repo de Git con al menos un commit.
- Identidad requerida para commitear: `git config --global user.name ...` y `user.email ...`.
- Mínimo 6 commits, cada RED antes de su GREEN (revisa con `git log --oneline`).

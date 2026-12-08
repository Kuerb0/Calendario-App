# CLAUDE.md — Calendario

Widget de calendario de Outlook para Windows (Python). Versión actual en `app/VERSION.txt` (2.5.1).

## Reglas
- Idioma: español en docs, commits y respuestas; identificadores en inglés.
- Código en `app/` (`calendario.py`, `sincronizar.py`, `configurar.py`, `correo_columna.py`, `menus.py`, `extras.py`); ayuda en `app/ayuda/`.
- Instaladores y actualizadores se generan con `herramientas/generar_instaladores.py` y salen en `instaladores/` (uno por versión, con `.sha256`).
- Pruebas: `herramientas/tests_calendario.py`, `herramientas/test_sincronizar.py`, `herramientas/test_instalador.ps1`.
- Antes de publicar, seguir `docs/release-checklist.md`.

## Ojo
- La versión visible en la UI (etiqueta en la ventana, título y tooltip de bandeja) se lee de la constante `VERSION` de `app/calendario.py` (la que ya usa la app; el instalador la copia a `app/VERSION.txt`); no la dupliques.
- No borrar instaladores antiguos sin hablarlo: sirven para actualizar desde versiones previas.
- Los datos del usuario viven en `datos/`; no commitearlos.
- Instalar siempre en una carpeta distinta de la de desarrollo para probar.

## Docs
- `ROADMAP.md` — estado y pendientes.
- `docs/flujograma.md` — flujo de la app y del release.
- `docs/release-checklist.md` — lista de comprobación de cada versión.

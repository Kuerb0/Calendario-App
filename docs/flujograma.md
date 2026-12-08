# Flujograma — Calendario

## Uso de la app

```mermaid
flowchart LR
    A[Abrir widget] --> B[configurar.py: cuenta y opciones]
    B --> C[sincronizar.py: leer Outlook]
    C --> D[calendario.py: pintar eventos]
    D --> E[correo_columna.py: correos junto al día]
    D --> F[menus.py / extras.py: acciones]
    C -->|cada intervalo| C
```

## Release

```mermaid
flowchart LR
    A[Cambios en app/] --> B[Subir app/VERSION.txt]
    B --> C[Tests: tests_calendario + test_sincronizar]
    C --> D[generar_instaladores.py]
    D --> E[instaladores/ Instalador + Actualizar + .sha256]
    E --> F[test_instalador.ps1 en otra carpeta]
    F --> G[Seguir docs/release-checklist.md]
    G --> H[Publicar]
```

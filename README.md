# Curso de seguridad informática

Curso interactivo en español sobre seguridad informática para quienes programan en la era de la IA.
10 módulos con teoría breve, laboratorios simulados, cuestionarios y ejercicios de encontrar fallas en código.

Es una página estática de un solo archivo (`index.html`), sin dependencias ni paso de build.
El progreso se guarda en el `localStorage` del navegador.

## Probar en local

```bash
python3 -m http.server 8000
```

Abrí http://localhost:8000.

## Docker

La imagen usa nginx sin privilegios de root, escucha en el puerto **8080** y agrega cabeceras de seguridad
(CSP, `X-Content-Type-Options`, `Referrer-Policy`, entre otras). Tiene un endpoint `/healthz`.

```bash
docker build -t curso-seguridad .
docker run --rm -p 8080:8080 curso-seguridad
```

## Deploy en Coolify

1. **New Resource → Public/Private Repository (GitHub)** y elegí este repositorio, rama `main`.
2. **Build Pack:** Dockerfile.
3. **Ports Exposes:** `8080`.
4. Asigná el dominio y desplegá. Coolify puede usar `/healthz` como ruta de health check.

## Deploy en Vercel

Importá el repositorio en Vercel. Como es un sitio estático, dejá "Framework Preset" en **Other**; no hace falta
configurar build command ni output directory.

Todo lo que se practica en el curso es simulado. Aplicá estas técnicas solo en sistemas propios o con autorización.

# Florería Sorpre

Sitio web estático (HTML/CSS/JS) para celular y escritorio.

## Enlace del proyecto (nombre)
Cuando lo publiques en internet, usa un dominio o subdominio con el nombre **floreriasorpre**, por ejemplo:
- `https://floreriasorpre.com` (si lo compras)
- `https://floreriasorpre.netlify.app` (Netlify)
- `https://floreriasorpre.github.io` (GitHub Pages)

El archivo `index.html` incluye un pequeño script que **fuerza HTTPS** si el sitio se abre por `http://` en un dominio que no sea local (localhost). En hosting normal (Netlify/Vercel/GitHub Pages) el HTTPS lo da el proveedor; este refuerzo ayuda a redirigir si alguien entra por HTTP.

## Ver en local (PC)
1. Abre la carpeta `jardin-floral` en VS Code.
2. Instala la extensión **Live Server**.
3. Clic derecho en `index.html` → **Open with Live Server**.

## Ver en celular (misma Wi‑Fi)
1. En VS Code usa **Live Server**.
2. Averigua la IP de tu PC (ej. `192.168.x.x`).
3. En el móvil abre: `http://TU-IP:5500/jardin-floral/index.html` (la ruta depende de dónde sirvas la carpeta).

Nota: `http://` en red local es normal para pruebas. En producción usa siempre **https://**.

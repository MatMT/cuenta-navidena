# Cuenta navideña

Página para dividir los gastos del 24 al 31 de diciembre: cuánto le toca a cada quien, quién ya pagó y qué falta llevar. Es un solo archivo HTML, sin instalación.

## Publicarla con GitHub Pages

1. Sube esta carpeta a un repositorio.
2. En el repositorio, entra a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, luego la rama `main` y la carpeta `/ (root)`.

La página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Registrar pagos

1. Abre la página con `?editar` al final de la dirección.
2. Registra los pagos o cambia lo que haga falta. Los cambios quedan como borrador en ese navegador.
3. Toca **Descargar datos.json**.
4. Reemplaza el `datos.json` del repositorio con el que descargaste. El nombre debe ser exactamente `datos.json`.
5. Espera un par de minutos y recarga la página.

Sin `?editar`, la página es de solo lectura. Eso no es una contraseña: cualquiera puede abrir el modo edición, pero sus cambios se quedan en su navegador. Solo quien puede subir archivos al repositorio cambia lo que ve el grupo.

## Privacidad

`index.html` y `datos.json` contienen nombres y montos. No subas las facturas originales, porque traen documento de identidad y correo; `.gitignore` ya las excluye si usas git desde la terminal.

## Probarla en tu computadora

```bash
python3 -m http.server 4829
```

Luego abre `http://localhost:4829/?editar`. Si abres el archivo con doble clic, no puede leer `datos.json`.

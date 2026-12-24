# Cuenta navideña

Página para dividir los gastos del 24 al 31 de diciembre: cuánto le toca a cada quien, quién ya pagó y qué falta llevar. Es un solo archivo HTML, sin instalación.

## Publicarla con GitHub Pages

1. Sube esta carpeta a un repositorio.
2. En el repositorio, entra a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, luego la rama `main` y la carpeta `/ (root)`.

La página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Registrar pagos

1. Abre la página con `?editar` al final de la dirección, o toca **Abrir modo edición** en la sección Cierre.
2. Registra los pagos o cambia lo que haga falta: nombres de personas y productos, quién comparte cada cosa y la lista de lo que falta llevar. Los cambios quedan como borrador en ese navegador.
3. Toca **Descargar datos.json**.
4. Toca **Abrir GitHub para subirlo**, elige el archivo y confirma con **Commit changes**. Funciona igual desde el teléfono. El nombre debe ser exactamente `datos.json`.
5. Espera un par de minutos y recarga la página.

Sin `?editar`, la página es de solo lectura. Eso no es una contraseña: cualquiera puede abrir el modo edición, pero sus cambios se quedan en su navegador. Solo quien puede subir archivos al repositorio cambia lo que ve el grupo.

## Compartir como imagen

En **Personas**, abre a alguien y toca **Compartir como imagen**, o usa **Imagen de todos**. El plan del 24 y 31 tiene su propia imagen en **Inicio**. Funciona también sin el modo edición.

## Privacidad

`index.html` y `datos.json` contienen nombres y montos, y `index.html` también las cuentas para transferir (`ACC` y `OWNER`). No subas las facturas originales, porque traen documento de identidad y correo; `.gitignore` ya las excluye si usas git desde la terminal.

## Probarla en tu computadora

```bash
python3 -m http.server 4829
```

Luego abre `http://localhost:4829/?editar`. Si abres el archivo con doble clic, no puede leer `datos.json`.

## Noche

La sección Noche tiene el vaso en corte, la agenda y el reparto del vodka. Se cambian en `index.html`: recetas en `REC`, horas en `TIMES`, actividades en `agenda()`, vasitos del impostor en `kindsOf` y cantidades de la lista en `STK`. Lo que cada quien marca en Cuántos se guarda solo en su navegador (`cuentaNavidadBar`), igual que el sorteo del impostor (`cuentaNavidadImpostor`).

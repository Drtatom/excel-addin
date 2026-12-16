# Excel Lab Add-in — hosting estático

Task pane de Excel servido por GitHub Pages, para que el add-in funcione sin depender
de un Codespace encendido.

- `taskpane.html` — el add-in (Office.js + Excel.run)
- `assets/icon-16|32|80.png` — iconos requeridos por el manifest
- `index.html` — página de cortesía

El add-in se carga en Excel on the web subiendo `manifest.xml` desde
**Inicio → Add-ins → Más configuraciones → Cargar mi complemento**.

Manifest aparte: apunta a `https://drtatom.github.io/excel-addin/taskpane.html`.

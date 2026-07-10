# ITIID - UPChiapas

Sitio web de la carrera Ingeniería en Tecnologías de la Información e Innovación Digital (UPChiapas).

## Estructura

```
index.html            Inicio (descripción, perfiles, campo laboral, competencias, noticias)
plan-estudios.html    Plan de estudios completo (10 cuatrimestres)
contacto.html         Formulario de contacto
styles.css            Estilos
script.js             Lógica del formulario de contacto (simulada en el cliente)
```

Contenido (descripción, perfiles, campo laboral, competencias y plan de estudios) tomado de la
página oficial de UPChiapas. Las noticias del inicio son de ejemplo — sustitúyelas por
publicaciones reales cuando las tengas. El logotipo se referencia directamente desde
`upchiapas.edu.mx`; si prefieres tener tu propia copia, descárgalo y cambia el `src` en los
tres HTML por una ruta local (ej. `img/logo.png`).

El formulario de contacto no envía datos a ningún servidor: al enviarlo, `script.js` muestra
un mensaje de confirmación simulado en pantalla.

No requiere build ni dependencias: es HTML/CSS/JS puro.

## Desarrollo local

Abre `index.html` en el navegador, o sirve la carpeta con cualquier servidor estático, por ejemplo:

```
npx serve .
```

## Despliegue en Vercel

1. Sube este repositorio a GitHub.
2. En Vercel, "Add New Project" → importa el repositorio.
3. Framework Preset: **Other** (sitio estático). No se requiere build command ni output directory.
4. Deploy.

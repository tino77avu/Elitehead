# Imágenes para Netlify

Antes de desplegar, copia aquí las imágenes de la landing:

- **Logo.png** – logo de la cabecera  
- **Inicio.png** – imagen de fondo del hero  

Origen (proyecto Spring):

```
src/main/resources/static/images/Logo.png  →  public/images/Logo.png
src/main/resources/static/images/Inicio.png  →  public/images/Inicio.png
```

En PowerShell (desde la raíz del proyecto):

```powershell
Copy-Item src/main/resources/static/images/Logo.png public/images/ -ErrorAction SilentlyContinue
Copy-Item src/main/resources/static/images/Inicio.png public/images/ -ErrorAction SilentlyContinue
```

Si no copias las imágenes, la página funcionará pero el logo y el fondo del hero no se verán.

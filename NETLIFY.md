# Desplegar ELITE HEAD en Netlify

Este proyecto incluye una versión **estática** de la landing lista para Netlify en la carpeta `public/`.

## 1. Imágenes (obligatorio antes de subir)

Copia el logo y la imagen del hero en `public/images/`:

```powershell
Copy-Item src/main/resources/static/images/Logo.png public/images/ -ErrorAction SilentlyContinue
Copy-Item src/main/resources/static/images/Inicio.png public/images/ -ErrorAction SilentlyContinue
```

Si no existen en `static/images/`, añade ahí tus archivos `Logo.png` e `Inicio.png` y vuelve a copiarlos a `public/images/`.

## 2. Subir a Netlify

### Opción A: Arrastrar y soltar

1. Entra en [netlify.com](https://www.netlify.com) e inicia sesión.
2. Arrastra la carpeta **`public`** (no la raíz del proyecto) a la zona de deploy.
3. Netlify publicará el sitio y te dará una URL.

### Opción B: Conectar con Git

1. Sube el repositorio a GitHub/GitLab/Bitbucket.
2. En Netlify: **Add new site** → **Import an existing project**.
3. Conecta el repo y configura:
   - **Build command:** (dejar vacío)
   - **Publish directory:** `public`
4. Despliega.

La configuración en `netlify.toml` ya define `publish = "public"`, así que si conectas por Git no necesitas cambiar nada más.

## 3. Dominio y WhatsApp

- En Netlify puedes asignar un dominio propio en **Domain settings**.
- El botón de WhatsApp en la web apunta a `https://wa.me/1234567890`. Edita `public/index.html` y sustituye `1234567890` por tu número con código de país (sin +).

## Estructura para Netlify

```
public/
├── index.html      ← página principal (HTML estático)
├── css/
│   └── style.css
├── js/
│   └── main.js
└── images/
    ├── Logo.png    ← copiar desde src/main/resources/static/images/
    └── Inicio.png  ← copiar desde src/main/resources/static/images/
```

La app Spring Boot (`src/`, `pom.xml`) sigue siendo la versión con Thymeleaf para desarrollo local; la carpeta `public/` es solo para el despliegue estático en Netlify.

# EAU 2026 · Cáncer de próstata

App web móvil de apoyo a la decisión clínica basada en las **EAU-EANM-ESTRO-ESUR-ISUP-SIOG Guidelines on Prostate Cancer 2026** (Limited Update March 2026).

Incluye:

- **Clasificador de riesgo** según tabla 4.3 (PSA + ISUP + cT + cN)
- **Navegador de tratamiento** con 10 escenarios clínicos (localizado bajo riesgo · intermedio favorable/desfavorable · alto riesgo · localmente avanzado · cN1 M0 · mHSPC · nmCRPC · mCRPC 1ª línea · mCRPC ≥2ª línea)
- **Calculadoras**: densidad PSA, PSA-doubling time (regresión sobre ln-PSA), Gleason → ISUP, verificador de castración

PWA instalable con soporte offline. Un único HTML, sin dependencias de build.

---

## Despliegue en GitHub Pages

### 1. Crear el repositorio

En GitHub, crea un repositorio nuevo (puede ser público o privado si tienes plan Pro). Sugerencia de nombre: `eau-pca-2026` o `prostate-cancer-app`.

### 2. Subir los archivos

**Opción A — desde la web de GitHub** (más rápido):

1. Entra al repositorio recién creado
2. Click en **"uploading an existing file"**
3. Arrastra **todos los archivos** de este ZIP (incluido el `.nojekyll`, que es invisible en algunos sistemas — si no lo ves, asegúrate de mostrar archivos ocultos antes de seleccionarlo)
4. Commit message: `Initial deploy`
5. Click en **Commit changes**

**Opción B — desde terminal** (recomendado si vas a iterar):

```bash
cd ruta/donde/extraido/el/zip
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

### 3. Activar GitHub Pages

1. En el repositorio → **Settings** → **Pages** (menú lateral izquierdo)
2. En **Source**, selecciona **Deploy from a branch**
3. En **Branch**, elige `main` y carpeta `/ (root)`
4. Click en **Save**
5. Espera 1-2 minutos. GitHub te dará una URL del tipo:
   ```
   https://TU_USUARIO.github.io/TU_REPO/
   ```

### 4. Verificar

Abre la URL en el móvil. Debería:

- Cargar igual que en local
- Aparecer un prompt para **"Añadir a pantalla de inicio"** (Safari iOS) o **"Instalar app"** (Chrome Android)
- Una vez instalada, funcionar **sin conexión** (el service worker cachea todo en la primera visita)

---

## Estructura de archivos

```
.
├── index.html                  # App completa (HTML + CSS + JS)
├── manifest.json               # Metadatos PWA
├── sw.js                       # Service worker (offline)
├── .nojekyll                   # Evita procesamiento Jekyll de GitHub
├── favicon.ico                 # Favicon multi-tamaño
├── icon-32.png                 # Icono navegador
├── icon-192.png                # Icono PWA estándar
├── icon-512.png                # Icono PWA grande
├── icon-maskable-512.png       # Icono Android adaptativo
├── apple-touch-icon.png        # Icono home screen iOS
└── README.md                   # Este archivo
```

---

## Instalación en el móvil (PWA)

### iPhone / iPad (Safari)
1. Abrir la URL en Safari
2. Botón compartir (cuadrado con flecha hacia arriba)
3. **Añadir a pantalla de inicio**
4. Aparece como app nativa con el icono de la "P"

### Android (Chrome)
1. Abrir la URL en Chrome
2. Menú (⋮) → **Instalar app** o **Añadir a pantalla de inicio**
3. Confirmar

---

## Actualizar la app

Cada vez que hagas cambios y los subas (commit + push), GitHub Pages tardará 1-2 minutos en publicarlos. Los usuarios que ya tengan la app instalada recibirán la actualización automáticamente cuando la abran (el service worker detecta la nueva versión).

> **Importante**: si modificas el HTML/CSS/JS, sube también la `sw.js` con el `CACHE_VERSION` cambiado (ej: `v1.0.0` → `v1.0.1`) para forzar la invalidación de caché en los dispositivos.

---

## Dominio personalizado (opcional)

Si tienes un dominio (ej: `pca.ncompany.es`):

1. En tu DNS, añade un CNAME apuntando a `TU_USUARIO.github.io`
2. En GitHub → Settings → Pages → **Custom domain** → escribe el dominio
3. Activa **Enforce HTTPS**

---

## Aviso clínico

Herramienta de apoyo a la decisión. **No sustituye al juicio clínico**, la valoración multidisciplinar ni la consulta directa de las guías originales. Las recomendaciones son resúmenes; la indicación final depende de comorbilidad, expectativa de vida, preferencias del paciente y disponibilidad terapéutica local.

## Fuente

**EAU-EANM-ESTRO-ESUR-ISUP-SIOG Guidelines on Prostate Cancer 2026** · Limited Update March 2026
P. Cornford (Chair), D. Tilki (Vice-chair) et al.
© European Association of Urology 2026

## Licencia

Código de la app: uso libre con atribución. Las recomendaciones clínicas son propiedad intelectual de la European Association of Urology.

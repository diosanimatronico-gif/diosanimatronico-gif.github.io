# Sitio Web Oficial de World Friend Studio (GitHub Pages)

Esta carpeta contiene el sitio estático completo de **World Friend** listo para publicarse gratis en **GitHub Pages** (`https://<tuusuario>.github.io/`), incluyendo la Política de Privacidad (`privacy.html`) y `app-ads.txt` para validación de tiendas y Google AdMob.

## Archivos incluidos

- `index.html`: Página oficial de **World Friend Studio** con descarga en Itch.io, correo de soporte y enlace a la Política de Privacidad.
- `privacy.html`: Política de Privacidad completa en español con resumen en inglés (cuenta, chats/Momentos, FCM, Google AdMob, menores y eliminación de cuenta).
- `app-ads.txt`: Plantilla en la raíz lista para pegar tu línea oficial de editor de Google AdMob.
- `styles.css`: Hoja de estilos ligera Obsidiana y Oro, responsiva para móvil y escritorio.
- `assets/logo.png`: Logo oficial de World Friend (512×512 px).

---

## Cómo publicarlo en GitHub Pages en 3 pasos

### 1. Crea el repositorio en GitHub
1. Inicia sesión en [GitHub](https://github.com/new).
2. Crea un repositorio **público** llamado exactamente:
   `<tuusuario>.github.io` (reemplazando `<tuusuario>` por tu nombre de usuario real de GitHub).
3. Déjalo vacío (sin README ni `.gitignore` inicial).

### 2. Sube esta carpeta desde PowerShell / Terminal
Abre una terminal dentro de `C:\Users\doxxe\Desktop\papitas\site_github_pages` y ejecuta:

```powershell
cd C:\Users\doxxe\Desktop\papitas\site_github_pages
git init
git add .
git commit -m "feat: sitio oficial World Friend Studio, privacidad y app-ads.txt"
git branch -M main
git remote add origin https://github.com/<tuusuario>/<tuusuario>.github.io.git
git push -u origin main
```

### 3. Activa y verifica GitHub Pages
1. En GitHub, entra al repositorio → **Settings** → **Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch** → rama `main` y carpeta `/ (root)` → **Save**.
3. Espera 1–2 minutos y comprueba que abran correctamente:
   - Sitio oficial: `https://<tuusuario>.github.io/`
   - Política de Privacidad: `https://<tuusuario>.github.io/privacy.html`
   - Verificación AdMob: `https://<tuusuario>.github.io/app-ads.txt`

---

## Uso en Tiendas y Google AdMob

- **Xiaomi GetApps / Huawei AppGallery / Itch.io:**
  - Sitio web del desarrollador: `https://<tuusuario>.github.io/`
  - Política de privacidad: `https://<tuusuario>.github.io/privacy.html`
- **Google AdMob (`app-ads.txt`):**
  1. Edita `app-ads.txt`, descomenta y pega tu línea real de editor (`google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`).
  2. Haz `git add app-ads.txt`, `git commit -m "chore: activar app-ads.txt"`, `git push`.
  3. Verifica que `https://<tuusuario>.github.io/` coincida con el sitio web del desarrollador en la ficha de tu app en las tiendas.

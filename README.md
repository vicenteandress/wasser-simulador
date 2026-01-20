# Wasser | Simulador Documental (HTML estático)

Este repositorio entrega un **simulador web estático** (solo HTML/CSS/JS) inspirado en un portal de trámites:  
- **Landing** con llamado a la acción  
- **Módulo "Documentos"** con navegación por **carpetas** (tipo explorador)  
- **Búsqueda**, **filtros**, **permisos por rol** (demo)  
- **Validador (demo)** y **Login (demo)**

> Nota legal / de buenas prácticas: este proyecto **no copia código, assets ni textos** del sitio de referencia.  
> La UI está diseñada para ser **similar en estructura** (hero + tarjetas + secciones), pero con **identidad propia de Wasser** (paleta azul oscuro, iconografía original).

## ✅ Cómo ejecutar (local)
1. Descarga el repo
2. Abre `index.html` con tu navegador (doble clic)
3. Alternativa: servir con un servidor estático (recomendado):
   - Python: `python -m http.server 8000`
   - Luego abre `http://localhost:8000`

## 🌐 Publicar en GitHub Pages
1. Sube el repo a GitHub
2. Settings → Pages → Deploy from a branch
3. Branch: `main` / folder: `/ (root)`
4. Te quedará una URL pública

## 🗂️ Estructura
- `index.html` landing
- `documentos.html` explorador documental (carpetas + documentos)
- `validador.html` validador demo
- `login.html` login demo
- `about.html` página informativa
- `data/estructura.json` **(editables)**: carpetas, docs, permisos, tags
- `assets/` css, js, imágenes (SVG)

## 🧩 Editar carpetas y documentos
Edita `data/estructura.json`:
- Agrega carpetas y subcarpetas
- Agrega documentos (nombre, tipo, tags, url/preview)
- Define permisos por roles

## 🔐 Permisos (demo)
En `documentos.html` puedes cambiar el rol en el selector superior (Admin / Operaciones / RRHH / Calidad).
El simulador filtra lo que se muestra según el campo `rolesPermitidos`.

---

**Wasser SpA** – Simulador documental (demo)


## 📚 Clasificación (orden estricto)
A. Infraestructura → B. Recursos Humanos → C. Calidad → D. Medio Ambiente → E. Seguridad → F. Conectividad y Automatización → G. Comunidad.

# 🏠 CasaGastos

Aplicación web progresiva (PWA) para gestión de gastos del hogar.

## Cómo usar

### Opción 1 – Directamente en navegador
Abre `index.html` desde cualquier servidor web (o en VS Code con Live Server).

### Opción 2 – Servidor local rápido
```bash
# Con Python
python -m http.server 8080

# Con Node.js
npx serve .
```
Luego entra a `http://localhost:8080`

### Opción 3 – Desplegar gratis
Sube los 3 archivos a **Netlify Drop** (netlify.com/drop), **Vercel** o **GitHub Pages**.

---

## Funcionalidades incluidas

| Módulo | Funcionalidad |
|--------|--------------|
| **Auth** | Registro e inicio de sesión local, múltiples usuarios |
| **Dashboard** | Resumen mensual, stats, gráfico de barras, alertas, últimos gastos |
| **Mis Gastos** | CRUD completo, filtros por categoría / mes / búsqueda |
| **Análisis** | Gráfico de tendencia por categoría (6 meses), total mensual |
| **Comparativa** | Tabla lado a lado con % de variación entre meses |
| **Alertas** | Límites por categoría con barra de progreso |
| **Exportar** | Excel (.xlsx) y PDF (vía ventana de impresión) |
| **PWA** | Botón "Instalar App", Service Worker, uso offline |
| **Modo oscuro/claro** | Toggle persistente |
| **Responsive** | Mobile, tablet y desktop |

## Categorías

💡 Luz · 💧 Agua · 🌐 Internet · 📺 Cable · 🛒 Supermercado · ⛽ Bencina · 🔥 Gas · 📱 Plan · 📦 Otro

## Notas técnicas

- Los datos se guardan en `localStorage` del navegador.
- Para sincronización real entre dispositivos, conectar con Firebase o Supabase (reemplazando el objeto `DB`).
- Sin dependencias de servidor: todo es HTML + JS + CSS puro.

# Hotel Moderno — Sitio Web Completo

Rediseño completo del sitio web del **Hotel Moderno Necochea**, listo para deploy estático en [Vercel](https://vercel.com).

## Stack

- HTML + CSS + JavaScript vanilla — sin frameworks
- Google Fonts (Cormorant Garamond + DM Sans)
- Imágenes cargadas desde el servidor original del hotel
- Deploy: Vercel (estático, cero configuración)

## Páginas

| Archivo | Sección |
|---|---|
| `index.html` | Home — hero, galería preview, servicios, CTA |
| `servicios.html` | Servicios con fotos y descripción de cada uno |
| `informacion.html` | Horarios, habitaciones, info útil |
| `promociones.html` | Promos y CTA a WhatsApp |
| `ciudad.html` | Ciudad de Necochea — actividades y atractivos |
| `ubicacion.html` | Mapa, dirección y contactos |
| `fotos.html` | Galería completa con lightbox |
| `reservas.html` | Formulario de reserva con WhatsApp y email |

## Estructura del proyecto

```
hotel-moderno/
├── index.html
├── servicios.html
├── informacion.html
├── promociones.html
├── ciudad.html
├── ubicacion.html
├── fotos.html
├── reservas.html
├── vercel.json
└── README.md
```

## Deploy en Vercel

### Opción A — GitHub (recomendado)

1. Subí esta carpeta como repositorio en GitHub
2. Entrá a [vercel.com](https://vercel.com) → **Add New Project**
3. Importá el repo → se detecta automáticamente como sitio estático
4. Click **Deploy** — listo en segundos

### Opción B — Vercel CLI

```bash
npm i -g vercel
cd hotel-moderno
vercel
```

## Funcionalidades destacadas

- **Diseño coherente** — misma paleta, tipografía y componentes en todas las páginas
- **WhatsApp flotante** — visible en todo momento con animación pulse
- **Reservas inteligentes** — formulario que construye el mensaje de WA automáticamente
- **Galería con lightbox** — fotos a pantalla completa en `fotos.html`
- **Fully responsive** — optimizado para mobile, tablet y desktop
- **Sin dependencias de build** — abre directo en el navegador

## Contacto del hotel

- **WhatsApp:** +54 9 2262 580730
- **Teléfono:** 02262 52-2049
- **Email:** info@hotel-moderno.com.ar
- **Instagram:** @hotelmodernonecochea
- **Dirección:** Avda 79 Nº 311, Necochea, Buenos Aires

# Product Requirements Document (PRD)
## dj-good.ui — Kamogelos Chat Assistant & Music Crate Platform

**Version:** 1.0
**Date:** 2026-03-26
**Status:** Draft

---

## 1. Resumen Ejecutivo

**dj-good.ui** es una aplicación web personal que combina un asistente conversacional con IA, un gestor de colección musical y una vitrina de portfolio profesional. El producto está orientado a un DJ/productor musical que necesita centralizar su identidad digital, interactuar con un asistente inteligente y gestionar su catálogo de tracks en un único lugar.

---

## 2. Contexto y Motivación

### Problema
Los DJs y productores musicales carecen de herramientas que integren en un solo lugar:
- Una interfaz de chat con un asistente IA personalizado
- Gestión de su colección/crate de música
- Presentación de su trabajo y CV profesional

### Solución
Una aplicación web tipo "hub personal" con tres módulos principales: Chat con IA, Crate de música y CV/Sets, todo bajo una identidad visual coherente y experiencia de usuario fluida.

---

## 3. Objetivos del Producto

| Objetivo | Métrica de Éxito |
|---|---|
| Centralizar la identidad digital del usuario | 100% de secciones accesibles desde una sola app |
| Ofrecer interacción conversacional con IA | Respuestas del asistente en < 60s |
| Gestionar colección musical | CRUD completo de tracks sincronizado con Supabase |
| Ser accesible desde cualquier dispositivo | Diseño responsive mobile-first |

---

## 4. Usuarios Objetivo

### Usuario Primario: El DJ/Productor
- Perfil: Adulto entre 20-40 años, tech-savvy
- Necesidades: Gestionar su crate digital, mostrar su trabajo, obtener ayuda de IA
- Contexto de uso: Desktop para administración, mobile para consulta rápida

### Usuario Secundario: Visitante / Fan
- Perfil: Persona que descubre al DJ o quiere conocer más de su trabajo
- Necesidades: Ver CV, explorar sets, interactuar con el chatbot
- Contexto de uso: Principalmente mobile

---

## 5. Arquitectura del Producto

### Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Frontend Framework | Next.js 15.2.4 + React 19 + TypeScript |
| UI Components | Shadcn/ui + Radix UI + Tailwind CSS 3 |
| Animaciones | Framer Motion |
| Backend/DB | Supabase (PostgreSQL) |
| IA / Webhooks | Railway (endpoints djbot2, djbot3) |
| Deploy | Vercel |
| Package Manager | pnpm |

### Diagrama de Módulos

```
┌─────────────────────────────────────────┐
│               dj-good.ui                │
│  ┌──────────┐ ┌─────────┐ ┌──────────┐ │
│  │   Chat   │ │  Crate  │ │  CV/Sets │ │
│  └────┬─────┘ └────┬────┘ └────┬─────┘ │
│       │            │           │        │
│  Webhook API   Supabase   Webhook API   │
│  (Railway)     (DB)       (Railway)     │
└─────────────────────────────────────────┘
```

---

## 6. Funcionalidades por Módulo

### 6.1 Módulo Chat (Asistente IA)

**Descripción:** Interfaz de conversación con un asistente IA personalizado (djbot3).

**Funcionalidades:**
- [ ] Envío de mensajes de texto desde navbar o área de chat
- [ ] Indicador de "escribiendo..." durante la espera
- [ ] Renderizado de respuestas en Markdown
- [ ] Historial de conversación en sesión
- [ ] Timeout de 60 segundos con manejo de errores
- [ ] Soporte para respuestas JSON y texto plano
- [ ] Selector de modelo/módulo de IA (5 categorías: General, Desarrollo, Creativo, Carrera, Educación)

**Flujo:**
```
Usuario escribe → Navbar Input / Chat Input
       ↓
POST /webhook/djbot3 (Railway)
       ↓
Parsing respuesta (JSON o texto)
       ↓
Renderizado con react-markdown
```

**Criterios de Aceptación:**
- El mensaje se envía al presionar Enter o botón de envío
- La respuesta se muestra en < 60 segundos
- Si hay error de red, se muestra mensaje de fallback claro
- El historial de conversación persiste durante la sesión

---

### 6.2 Módulo Crate (Gestor de Música)

**Descripción:** Base de datos personal de tracks musicales con operaciones CRUD.

**Funcionalidades:**
- [ ] Agregar tracks con: título, artista, álbum, formato, año, estado, comentarios
- [ ] Editar tracks existentes
- [ ] Eliminar tracks
- [ ] Búsqueda por título o artista
- [ ] Filtrado por estado (owned / wanted)
- [ ] Sincronización con Supabase en tiempo real
- [ ] Caché en localStorage como fallback offline
- [ ] TrackGrabber: módulo para capturar tracks vía webhook (djbot2)

**Formatos soportados:**
`MP3`, `FLAC`, `WAV`, `AIFF`, `Vinyl`, `Otro`

**Estados de track:**
`owned` (tiene el track), `wanted` (lo quiere conseguir)

**Schema de Track (Supabase):**
```
tracks {
  id: uuid (PK)
  slug: string (unique)
  title: string
  artist: string
  album: string
  format: enum
  year: number
  status: enum (owned | wanted)
  comments: text
  created_at: timestamp
}
```

**Criterios de Aceptación:**
- Un track nuevo aparece en la lista inmediatamente tras guardarse
- El slug se genera automáticamente y es único (con lógica de retry)
- La búsqueda filtra en tiempo real sin recargar
- Si Supabase no está disponible, los datos se leen desde localStorage

---

### 6.3 Módulo CV/Sets

**Descripción:** Vitrina profesional que muestra sets, proyectos y experiencia del DJ.

**Funcionalidades:**
- [ ] Visualización de datos de sets en formato timeline
- [ ] Nombre del set como enlace clicable
- [ ] Snippet de información por set
- [ ] Tracklist completo con artistas
- [ ] Géneros asociados
- [ ] Links relacionados (redes, plataformas)
- [ ] Actualización dinámica vía evento `webhook-response`

**Criterios de Aceptación:**
- Los sets se muestran ordenados cronológicamente
- Cada set muestra al menos: nombre, tracklist, géneros
- Los enlaces externos abren en nueva pestaña

---

### 6.4 Navbar y Navegación

**Descripción:** Barra de navegación inferior expandible, inspirada en diseño mobile-first.

**Funcionalidades:**
- [ ] Navegación entre secciones: Chat, Crate, CV/Sets
- [ ] Input de mensaje expandible inline
- [ ] Menú mobile tipo drawer (hamburguer)
- [ ] Indicador visual de sección activa

---

### 6.5 Panel de Admin / Perfil

**Descripción:** Configuración del perfil del usuario/DJ.

**Funcionalidades:**
- [ ] Subir imagen de perfil
- [ ] Editar nombre y título
- [ ] Toggle de modo admin
- [ ] Vista de proyectos activos/completados
- [ ] Timeline de actividad

---

## 7. Requisitos No Funcionales

### Rendimiento
- Tiempo de carga inicial (FCP): < 2 segundos en conexión estándar
- Respuesta del asistente: < 60 segundos
- Animaciones: 60fps usando Framer Motion

### Disponibilidad
- Fallback a localStorage si Supabase no está disponible
- Mensajes de error claros en caso de fallo del webhook

### Seguridad
- Credenciales de Supabase solo vía variables de entorno (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`)
- No se almacena información sensible en localStorage

### Accesibilidad
- Componentes Radix UI con soporte ARIA nativo
- Navegación por teclado en componentes principales

### Responsividad
- Diseño mobile-first
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Hook `use-mobile` para lógica condicional

---

## 8. Diseño Visual

### Identidad Visual
- Tema: **Dark mode** como predeterminado
- Paleta principal: Purpura `hsl(280, 75%, 60%)`
- Background: `hsl(0, 0%, 7%)` (casi negro)
- Chat BG: `hsl(0, 0%, 12%)` (gris oscuro)
- Tipografía: **Montserrat**

### Principios de UX
- Minimalismo: sin elementos decorativos innecesarios
- Animaciones sutiles que dan feedback sin distraer
- Consistencia visual entre módulos

---

## 9. Integraciones Externas

| Servicio | Uso | Endpoint |
|---|---|---|
| Railway (djbot3) | Chat IA principal | `POST /webhook/djbot3` |
| Railway (djbot2) | Track grabber / CV data | `POST /webhook/djbot2` |
| Supabase | Base de datos de tracks | SDK JS |
| Vercel | Deploy y hosting | CI/CD automático |

---

## 10. Variables de Entorno Requeridas

```env
NEXT_PUBLIC_SUPABASE_URL=<supabase-project-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<supabase-anon-key>
```

---

## 11. Roadmap Sugerido

### Fase 1 — MVP (Actual)
- [x] Chat con IA via webhook
- [x] CRUD de tracks en Supabase
- [x] CV/Sets dinámico
- [x] Navbar expandible
- [x] Dark mode

### Fase 2 — Mejoras de UX
- [ ] Autenticación de usuario (Supabase Auth)
- [ ] Persistencia del historial de chat en DB
- [ ] Búsqueda global entre módulos
- [ ] Modo offline completo con Service Worker

### Fase 3 — Features Avanzadas
- [ ] Player de audio integrado
- [ ] Compartir sets/playlists públicamente
- [ ] Análisis de colección (géneros más escuchados, BPM, etc.)
- [ ] Integración con plataformas de streaming (Spotify, Beatport)

---

## 12. Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Railway webhook down | Media | Alto | Fallback messages + timeout handling |
| Supabase no disponible | Baja | Medio | localStorage como caché |
| Límites de API gratuita | Media | Medio | Rate limiting + caching de respuestas |
| Cambios breaking en Next.js 15 | Baja | Alto | Lock de versión en package.json |

---

## 13. Métricas de Éxito

| Métrica | Objetivo |
|---|---|
| Tracks en el crate | > 50 tracks gestionados |
| Sesiones de chat | > 10 conversaciones/semana |
| Tiempo en página | > 3 minutos promedio |
| Errores de webhook | < 5% de requests |

---

*PRD generado el 2026-03-26 — Versión 1.0*

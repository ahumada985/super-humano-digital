# 🤖 Super Humano Digital - Asistente Personal Inteligente

Asistente personal con **memoria a largo plazo (RAG)**, listas inteligentes y procesamiento multimodal.

---

## 📂 Estructura del Proyecto

```
asistente-secretario-ia/
├── app/                    ⭐ Aplicación Next.js 15
│   ├── api/                → APIs REST (chat, listas, webhook)
│   ├── dashboard/          → Dashboard privado de usuarios
│   ├── page.tsx            → Landing page
│   └── layout.tsx          → Layout global
│
├── lib/                    ⭐ Lógica de negocio
│   ├── services/           → Servicios (OpenAI, RAG, Listas)
│   ├── types/              → Tipos TypeScript
│   └── supabase.ts         → Cliente Supabase
│
├── n8n-respaldo/           📦 Sistema anterior (ARCHIVADO)
│
├── package.json            → Dependencias
├── next.config.ts          → Configuración Next.js
├── tsconfig.json           → Configuración TypeScript
├── .env.local              → Variables de entorno (privado)
│
└── *.md                    📖 Documentación
```

---

## 🚀 Inicio Rápido

### 1. Instalar dependencias:
```bash
npm install
```

### 2. Configurar variables de entorno:
```bash
cp .env.example .env.local
# Editar .env.local con tus API keys
```

### 3. Iniciar servidor:
```bash
npm run dev
```

Abre: http://localhost:3000

---

## 📚 Documentación Principal

**👉 EMPIEZA AQUÍ:**
1. **RESUMEN_PROYECTO.md** - Overview ejecutivo completo
2. **DEPLOY_VERCEL.md** - Deploy en producción paso a paso
3. **CHECKLIST.md** - Checklist de configuración

**Documentación adicional:**
- **COMPLETADO.md** - Estado del proyecto
- **GUIA_CONFIGURACION.md** - Configuración detallada
- **COMANDOS_RAPIDOS.md** - Comandos útiles
- **ARQUITECTURA_COMPLETA.md** - Arquitectura técnica

---

## 🏗️ Stack Tecnológico

- **Next.js 15** - Framework React con App Router
- **TypeScript** - Tipado estático
- **Supabase** - PostgreSQL + pgvector para RAG
- **OpenAI** - GPT-4o, Whisper, Embeddings
- **Telegram Bot API** - Interfaz conversacional
- **Tailwind CSS** - Estilos
- **Vercel** - Hosting y deploy

---

## ✨ Características

- ✅ **RAG (Retrieval Augmented Generation)** - Memoria semántica infinita
- ✅ **Listas Inteligentes** - Supermercado, tareas, películas, etc.
- ✅ **Procesamiento Multimodal** - Texto, voz (Whisper), imágenes (GPT-4o Vision)
- ✅ **Dashboard Web** - Panel privado por usuario
- ✅ **Telegram Bot** - Interfaz conversacional
- ✅ **APIs REST** - Chat, listas, webhook

---

## 🗄️ Base de Datos

### Tablas creadas en Supabase:
- `users` - Usuarios (compartida con Mente Autónoma)
- `assistant_lists` - Listas personalizadas
- `assistant_tasks` - Tareas
- `assistant_conversations` - Historial con embeddings (RAG)
- `assistant_reminders` - Recordatorios
- `assistant_calendar_events` - Eventos de calendario

### Funciones RPC:
- `search_conversations()` - Búsqueda semántica con vectores
- `get_user_stats()` - Estadísticas de usuario
- `get_pending_reminders()` - Recordatorios pendientes

---

## 💰 Costos Mensuales

- **Supabase**: $0 (free tier hasta 500MB)
- **Vercel**: $0 (free tier hasta 100GB)
- **OpenAI API**: ~$26/mes

**Total**: ~$26/mes

---

## 🔗 Links Útiles

- **Supabase Dashboard**: https://supabase.com/dashboard/project/lgqkqndlodyaqahbixtw
- **Vercel Dashboard**: https://vercel.com/dashboard
- **OpenAI Platform**: https://platform.openai.com

---

## 📦 Scripts Disponibles

```bash
npm run dev        # Desarrollo (puerto 3000)
npm run build      # Build producción
npm run start      # Servidor producción
npm run lint       # ESLint
npm run typecheck  # TypeScript check
```

---

## 🌐 Deploy

### Vercel (Recomendado)

1. Ir a: https://vercel.com/dashboard
2. Crear nuevo proyecto
3. Repo: `mente-autonoma-web`
4. **Root Directory**: `asistente-secretario-ia` ⭐
5. Agregar variables de entorno (ver DEPLOY_VERCEL.md)
6. Deploy

**URL sugerida**: `asistente.menteautonoma.cl`

Ver guía completa en: **DEPLOY_VERCEL.md**

---

## 📞 Próximos Pasos

1. **Configurar**: Seguir `DEPLOY_VERCEL.md`
2. **Desplegar**: En Vercel
3. **Configurar**: Webhook de Telegram
4. **Probar**: Bot en Telegram y dashboard web

---

## 🐛 Troubleshooting

Ver sección "Troubleshooting" en: `GUIA_CONFIGURACION.md`

---

**Última actualización**: Octubre 16, 2025
**Versión**: 1.0.0
**Estado**: ✅ Listo para producción
**Ubicación**: `/asistente-secretario-ia` (raíz del proyecto)

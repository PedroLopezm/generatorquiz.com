
https://generatorquiz.com


Quiz generator es una aplicación SaaS completa desarrollada con Next.js 15 que permite crear cuestionarios inteligentes usando IA. El proyecto implementa un sistema completo de autenticación, procesamiento de pagos con Stripe, y está deployado en Vercel con arquitectura serverless.

### 🚀 Características Principales

- 🤖 **Generación IA Avanzada**: Integración completa con OpenAI GPT-4 para creación automática de quizzes
- 📄 **Procesamiento de Documentos**: Soporte para PDF, DOCX, TXT con extracción inteligente de contenido
- 💳 **Sistema de Suscripciones Completo**: Integración total con Stripe (checkout, webhooks, billing)
- 🛡️ **Autenticación Segura**: Sistema JWT con middleware de protección y validación
- 📊 **Dashboard Analítico**: Métricas detalladas, historial y gestión de usuarios
- 🎨 **UI/UX Moderna**: Diseño responsive con Tailwind CSS y componentes reutilizables
- ⚡ **Performance Optimizada**: SSR, lazy loading, optimizaciones de base de datos
- 🌐 **Deployment Automático**: CI/CD con Vercel y configuración de producción

---

## 🏗️ Arquitectura del Sistema

### Stack Tecnológico Completo

#### Frontend
```typescript
Next.js 15.4.5          // App Router + Turbopack para desarrollo rápido
React 19.1.0            // Server/Client Components con Suspense
TypeScript 5.x          // Tipado estricto end-to-end
Tailwind CSS 4.x       // Sistema de diseño con clases utilitarias
Framer Motion 12.x      // Animaciones fluidas y micro-interacciones
```

#### Backend & Base de Datos
```typescript
Node.js Runtime         // Serverless functions en Vercel
Prisma 6.14.0          // ORM con auto-tipado y migraciones
SQLite (Dev/Prod)      // Base de datos ligera y eficiente
JWT (jsonwebtoken)     // Autenticación stateless segura
bcryptjs               // Hashing de contraseñas con salt
```

#### Servicios Externos & APIs
```typescript
OpenAI API GPT-4       // Generación inteligente de contenido
Stripe API 18.5.0      // Procesamiento de pagos y suscripciones
Vercel Platform        // Hosting, edge functions y analytics
---

### Características de IA

- **🧠 GPT-4 Turbo**: Modelo más avanzado de OpenAI
- **🎯 Prompts Optimizados**: Generación consistente y de calidad
- **📊 Control de Límites**: Gestión de tokens por plan de suscripción  
- **🔄 Retry Logic**: Manejo inteligente de errores de API
- **💾 Cache Inteligente**: Optimización de costos y velocidad
- **📈 Analytics de Uso**: Monitoreo de consumo por usuario

### Características de Seguridad

- **🔐 Encryption**: AES-256 para datos sensibles
- **🛡️ CSRF Protection**: Tokens anti-CSRF en formularios
- **⚡ Rate Limiting**: Protección contra ataques DDoS
- **🔍 Input Validation**: Sanitización completa de entradas
- **📊 Security Headers**: Configuración completa de headers
- **🚨 Audit Logs**: Registro de actividades críticas

---

## 🔧 Funcionalidades Clave

### 🤖 Generación de Quizzes con IA

- **Generación Automática**: Integración con OpenAI GPT-4 para crear preguntas inteligentes
- **Múltiples Formatos**: Opción múltiple, verdadero/falso, completar espacios
- **Procesamiento de Documentos**: Upload de PDF, DOCX, TXT para generar quizzes del contenido
- **Personalización**: Nivel de dificultad, número de preguntas, temas específicos

### 💳 Sistema de Suscripciones

- **Integración Stripe Completa**: Checkout, webhooks, gestión de suscripciones
- **Planes Flexibles**: Free, Pro, Enterprise con límites diferenciados
- **Billing Automático**: Facturación recurrente y gestión de pagos
- **Portal del Cliente**: Acceso a Stripe Customer Portal para gestión

### 🛡️ Seguridad y Autenticación

- **JWT Authentication**: Sistema seguro de tokens
- **Middleware de Seguridad**: Rate limiting, validación de inputs
- **Protección de Rutas**: Guards para contenido premium
- **Sanitización**: Limpieza completa de datos de entrada

### 📊 Analytics y Monitoreo

- **Dashboard de Uso**: Métricas de quizzes creados y completados
- **Tracking de Suscripciones**: Estado de pagos y uso de límites
- **Historial Completo**: Registro de todas las actividades del usuario

## 📞 Soporte y Contacto

¿Tienes preguntas o necesitas ayuda?

- 📧 **Email**: info@zeloxsolutions.com
- 📱 **Teléfono**: +34 656 251 025
- 🌐 **Website**: [generatorquiz.com](https://generatorquiz.com)

## 📝 Licencia y Contribuciones

### Licencia MIT

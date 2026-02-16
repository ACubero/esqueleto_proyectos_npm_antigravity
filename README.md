# 🛸 Esqueleto de Proyectos npm — Antigravity

> Plantilla base para crear proyectos **Node.js + npm + Vite** con IA integrada (Google Gemini), skills de asistencia, y protocolos de seguridad y calidad.

---

## 📋 ¿Qué es esto?

Este repositorio es un **esqueleto preconfigurado** que incluye:

- 🧠 **Skills de IA** — Procedimientos automatizados para el asistente Antigravity
- 🔐 **Protocolos de seguridad** — Auditoría de secretos, dependencias y código
- 📚 **Modo educativo** — Cada cambio se documenta para facilitar el aprendizaje
- ⚡ **Stack moderno** — Vite + React + ESM + ES6+

---

## 🚀 Inicio Rápido

### Prerrequisitos

- [Node.js](https://nodejs.org/) >= 18.0.0
- npm (incluido con Node.js)

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/esqueleto_proyectos_npm_antigravity.git
cd esqueleto_proyectos_npm_antigravity

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
```

### Configuración de API Key (Gemini)

Esta aplicación usa la API de Google Gemini **desde el navegador** (client-side). La API Key se gestiona a través de `localStorage`:

1. Abre la aplicación en el navegador
2. Ve a **Configuración** / **Settings**
3. Pega tu API Key de Google Gemini
4. La clave se almacena en `localStorage` (nunca en el código)

> ⚠️ **NUNCA** escribas tu API Key en archivos del proyecto.

---

## 📁 Estructura del Proyecto

```
├── .agent/                     # Configuración del agente IA
│   ├── skills/                 # Skills disponibles (ver tabla abajo)
│   ├── workflows/              # Flujos de trabajo automatizados
│   └── memory/                 # Memoria persistente del agente
├── docs/
│   └── learning/               # Decision logs educativos
├── public/                     # Assets estáticos
├── src/
│   ├── components/             # Componentes reutilizables
│   ├── hooks/                  # Custom hooks
│   ├── services/               # Lógica de negocio y APIs
│   ├── utils/                  # Funciones utilitarias
│   └── config/                 # Configuración de la app
├── .gitignore
├── AGENTS.md                   # Manifest de agentes IA
├── LICENSE
├── package.json
├── README.md
└── vite.config.js
```

---

## 🧠 Skills Disponibles

| Skill                        | Descripción                                             | Comando                    |
| ---------------------------- | ------------------------------------------------------- | -------------------------- |
| 🏆 `best-practices`          | Mejores prácticas para Node/npm                         | `/best-practices`          |
| 🕵️ `auditor`                 | Auditoría integral de seguridad                         | `/auditor`                 |
| 🎓 `professor`               | Mentor que enseña JS a programadores de otros lenguajes | `/professor`               |
| 🔐 `security-audit`          | Auditoría de seguridad para stack npm                   | `/security-audit`          |
| 📦 `npm-expert`              | Gestión experta de proyectos npm                        | `/npm-expert`              |
| ⚠️ `error-handling`          | Patrones de manejo de errores                           | `/error-handling`          |
| 🌐 `api-client-patterns`     | Patrones para consumo de APIs                           | `/api-client-patterns`     |
| ♿ `accessibility-audit`     | Verificación de accesibilidad web                       | `/accessibility-audit`     |
| ✅ `code-review-checklist`   | Lista de verificación para code review                  | `/code-review-checklist`   |
| 📝 `documentation-generator` | Generación automática de documentación                  | `/documentation-generator` |
| ⚙️ `env-config`              | Gestión de configuración por entorno                    | `/env-config`              |
| 🔀 `git-workflow`            | Gestión profesional de Git                              | `/git-workflow`            |
| 🚀 `performance-audit`       | Análisis de rendimiento web                             | `/performance-audit`       |
| 🔧 `refactoring-patterns`    | Patrones de refactorización segura                      | `/refactoring-patterns`    |
| 🧪 `testing-patterns`        | Tests con Vitest, mocks y coverage                      | `/testing-patterns`        |
| 📅 `daily-context`           | Genera resumen del día de trabajo                       | `/daily-context`           |
| 🌌 `cosmos-expert`           | Experto en lenguaje Cosmos (Base100)                    | `/cosmos-expert`           |

---

## 🛡️ Protocolos de Seguridad

Este proyecto sigue protocolos estrictos:

1. **Secretos**: Las API Keys se almacenan en `localStorage`, nunca en código
2. **Terminal Blindness**: Los comandos de build siempre redirigen output a logs
3. **Dependencias**: `npm audit` se ejecuta regularmente
4. **Código**: Sin `eval()`, `innerHTML` con datos del usuario, ni secretos hardcodeados

---

## 📚 Modo Educativo

Cada cambio significativo genera un **Decision Log** en `docs/learning/` con:

- 🎯 Contexto y objetivo
- 🧠 Razonamiento y decisiones técnicas
- 📚 Conceptos aprendidos
- 💻 Explicación del código

---

## 🔧 Scripts Disponibles

| Script            | Descripción                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Inicia servidor de desarrollo (Vite) |
| `npm run build`   | Build de producción                  |
| `npm run preview` | Preview del build de producción      |
| `npm run lint`    | Ejecuta ESLint                       |
| `npm run test`    | Ejecuta tests con Vitest             |

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver [LICENSE](./LICENSE) para más detalles.

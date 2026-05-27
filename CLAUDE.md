---
project_name: CursadaLab4
project_type: "academic-coursed-project"
complexity: "low"
technologies: "typescript, angular, javascript, php"
description: "Proyecto de cursada de Laboratorio de Programación III - Estructura base para desarrollo académico"
status: "active"
role_match: "Frontend Developer, Angular Developer"
---

# 📌 CursadaLab4

## 🎯 Descripción

Proyecto académico para la cursada de **Laboratorio de Programación III**.
Contiene enunciados de Trabajos Prácticos (TP) en el directorio `Enunciados TP/`.

**Estado:** Activo - en desarrollo académico

## 🛠️ Tecnologías

- **Lenguajes:** TypeScript, JavaScript, PHP
- **Frameworks:** Angular (versiones 6-8), Ionic (móvil)
- **Base de datos:** SQLite / MySQL (según requerimiento del TP)
- **Testing:** Jasmine, Karma, Protractor

## 📁 Estructura del Proyecto

```
CursadaLab4/
├── CLAUDE.md              ← Este archivo (memoria del proyecto)
├── .claude/               ← Configuración de Claude
│   ├── settings.json      ← Permisos y modelo
│   ├── agents/            ← Subagentes especializados
│   ├── commands/          ← Slash commands custom
│   ├── hooks/             ← PostToolUse.sh, SessionStart.sh
│   ├── rules/             ← Reglas por path
│   └── skills/            ← Skills instaladas
└── Enunciados TP/         ← Documentación de los TP
```

## 📁 Archivos Clave

| Archivo | Propósito |
|---------|-----------|
| `README.md` | Documentación general del proyecto |
| `Enunciados TP/` | Documentos PDF con enunciados de los TP |

## 🚀 Comandos Útiles

```bash
# Instalar dependencias
npm install

# Ejecutar en desarrollo (si hay Angular)
ng serve

# Ejecutar tests
npm test

# Build para producción
ng build

# Linting
ng lint
```

## 🧪 Reglas de Testing

- Tests unitarios para lógica de negocio
- Tests E2E cuando haya frontend SPA
- **NUNCA** commit con tests en rojo
- Mockear servicios externos en tests unitarios

## 💡 Puntos Clave para el Desarrollador

1. **Proyecto académico** - enfocado en aprendizaje
2. **Versión de Angular variable** - verificar en `angular.json`
3. **Estructura simple** - no asumir arquitecturas complejas
4. **Seguir patrones de laboratorio** - mantener consistencia

## 🔒 Seguridad y restricciones

- **NUNCA** hardcodear API keys, tokens ni credenciales
- **NUNCA** commitear archivos `.env` ni secretos
- Validar y sanitizar todos los inputs del usuario

## 📝 Contexto del Proyecto

- Proyecto educativo de **Programación III** (Laboratorio)
- Fines: aprendizaje de frontend, backend PHP, mobile (Ionic)
- Estructura: simple y organizada para aprendizaje

---
*Memoria de proyecto generada por Claude*

# Guía de Desarrollo para Agentes — facturacion-electronica-dte

## 1. Propósito del Proyecto
Sistema de escritorio multiplataforma (offline-first) de facturación electrónica B2B adaptado a la normativa tributaria chilena (SII). Permite emitir DTEs (Facturas Electrónicas tipo 33, Guías de Despacho, etc.), administrar clientes, productos, vendedores, folios y cuentas por cobrar con soporte multi-perfil (Contador, Empresa, Persona Natural Honorarios/Comerciante).

## 2. Stack Tecnológico
- **Runtime & Desktop:** Electron 28, Node.js 20+
- **Frontend:** React 18, React Router 7, Vite 5, Chart.js 4, React Select 5
- **Base de Datos:** SQLite embebida mediante `better-sqlite3`
- **Servicios:** jsPDF + jspdf-autotable (PDFs timbrados), xml2js (DTEs XML), xlsx (importación/exportación)
- **Seguridad & Hash:** bcrypt (10 salt rounds)

## 3. Estructura del Repositorio
```
facturacion-electronica-dte/
├── electron-app/
│   ├── scripts/             # Scripts de utilidad (seed-profiles.js, reset-dev.sh)
│   ├── src/
│   │   ├── main/            # Proceso principal Electron (Node.js)
│   │   │   ├── database/    # Esquema SQLite y connection.js
│   │   │   ├── ipc/         # Handlers IPC (auth, facturas, clientes, etc.)
│   │   │   ├── services/    # Generador DTE, exports Excel/PDF, API client
│   │   │   └── utils/       # Logger, sesión en memoria
│   │   ├── preload/         # Bridge de comunicación segura contextBridge
│   │   └── renderer/        # Frontend React (pages, components, context, styles)
│   ├── XMLs/                # Ejemplos y fixtures XML para pruebas DTE
│   ├── .env.example         # Plantilla de variables para desarrollo
│   ├── .env.production.example # Plantilla de variables para producción
│   ├── vite.config.js       # Configuración del bundler de UI
│   └── package.json         # Dependencias y scripts de la app
├── docs/                    # Documentación técnica, guías y especificaciones
├── .env.example             # Variables de entorno globales del repositorio
├── reset-all-profiles.sh    # Script de limpieza de perfiles locales
└── testing.md               # Credenciales y guía de testing manual
```

## 4. Instalación, Ejecución y Verificación

### Instalación
```bash
cd electron-app
npm install
```

### Ejecución en Desarrollo
```bash
# General
npm run dev

# Perfiles específicos de testing
npm run dev:contador     # Perfil Contador (multi-empresa)
npm run dev:empresa      # Perfil Empresa
npm run dev:personaA     # Perfil Persona Natural (Honorarios)
npm run dev:personaB     # Perfil Persona Natural (Comerciante)

# Poblar datos demo (desarrollo)
npm run seed:all
```

### Build y Verificación
```bash
# Compilación del frontend React (verificación de tipado/sintaxis/bundling)
npm run build:renderer

# Build completo para distribución con electron-builder
npm run build
```
*Nota: Actualmente el proyecto no cuenta con suites automatizadas de Jest ni linter configurados en `package.json`. La verificación se realiza mediante `npm run build:renderer`.*

## 5. Convenciones de Código
- **Módulos:** ES Modules nativos (`"type": "module"` en `package.json`). Usar `import`/`export` con extensiones explícitas (`.js`, `.jsx`).
- **IPC seguro:** Preload con `contextBridge.exposeInMainWorld`, invocaciones mediante `ipcRenderer.invoke` y listeners con `ipcMain.handle`.
- **Base de datos:** Consultas parametrizadas (prepared statements) para prevenir inyecciones SQL.
- **Frontend:** Componentes funcionales con Hooks, estilos organizados por objeto o CSS modular.

## 6. Reglas de Seguridad
- **Secretos:** NUNCA escribir secretos, tokens, credenciales ni claves privadas en el código fuente.
- **Variables de Entorno:** Leer configuración sensible mediante `process.env.VARIABLE_NAME`. Documentar siempre nuevas variables en `.env.example` con el valor placeholder `CHANGE_ME`.
- **Archivos `.env`:** Nunca versionar archivos `.env` reales en Git.
- **Seeds & Testing:** Las contraseñas predefinidas de desarrollo (`contador123`, `comerciante123`, etc.) solo aplican si `NODE_ENV !== 'production'`. En producción, si se ejecuta inicialización de seed, es obligatorio definir variables de entorno (`SEED_CONTADOR_PASSWORD`, etc.).

## 7. Flujo Git
- Todo desarrollo se realiza en ramas `dev/*`.
- Las ramas `dev/*` se integran exclusivamente hacia `develop-AGENTS`.
- NUNCA realizar commits ni merges directos a `main` ni `develop`.
- Commits atómicos con mensajes convencionales en inglés (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`).

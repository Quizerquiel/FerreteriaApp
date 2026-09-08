# Sistema Ferretería — Frontend

Frontend del sistema de gestión para una ferretería: React 19 + Vite +
TypeScript + Tailwind v4, empaquetable como app de escritorio con Tauri 2.
Es una demo de portafolio, sin login.

El backend (API REST en ASP.NET Core + base de datos SQL Server) vive en un
repositorio aparte: **https://github.com/Quizerquiel/SistemaFerreteria**

> **Todo corre en local.** No hay nada desplegado en la nube: para la demo
> basta con tener el backend corriendo en tu máquina (`dotnet run`) y luego
> levantar este frontend, en modo web o como app de escritorio.

## Requisitos

- Node.js 20+ y npm
- El backend de [SistemaFerreteria](https://github.com/Quizerquiel/SistemaFerreteria)
  corriendo en local (con su base de datos ya cargada) — ver el README de ese
  repo para levantarlo
- Para empaquetar como app de escritorio: Rust (`rustup`) — la CLI de Tauri
  ya está como dependencia de desarrollo (`@tauri-apps/cli`)

## Preparar y correr en local

```powershell
npm install
copy .env.example .env
npm run dev
```

Levanta en `http://localhost:5173`. Por defecto consume la API en
`http://localhost:5017/api` (editable en `.env`, variable `VITE_API_URL`).

Antes de abrir la app, asegúrate de que el backend esté corriendo:

```powershell
# en el repo de la API
cd FerreteriaApi
dotnet run
```

## Correr como app de escritorio (Tauri)

Para probarlo como ventana nativa en vez de navegador, con el backend ya
corriendo:

```powershell
npm run tauri dev
```

### Generar el instalador de escritorio

```powershell
npm run tauri build
```

Genera un instalador nativo de Windows (`.msi` y `.exe` NSIS) en
`src-tauri/target/release/bundle/`. La app empaquetada sigue necesitando que
el backend y SQL Server estén corriendo en la misma máquina — no trae datos
embebidos.

> **Nota (Windows):** compilar con Tauri requiere el linker de MSVC y el
> Windows SDK (vienen con "Desktop development with C++" en el instalador de
> Visual Studio, o con Build Tools for Visual Studio). Si `cargo`/`tauri
> build` falla con errores de `link.exe` o `kernel32.lib`, es porque falta
> ese componente.

## Estructura

```
src/
├─ api/           # cliente HTTP y tipos que reflejan los DTOs del backend
├─ components/    # layout (sidebar) y componentes UI reutilizables
├─ lib/           # utilidades (formato, hook de fetch)
└─ pages/         # una pantalla por modulo: Dashboard, POS, Productos,
                     Inventario, Compras, Proveedores, Clientes,
                     Cotizaciones, Ventas, Caja, Reportes
```

## Fuera de alcance

Login/autenticación, empaquetado para Android/iOS, despliegue en la nube.

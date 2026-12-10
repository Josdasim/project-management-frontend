# Project Management – Frontend

Interfaz web de **Project Management**, una aplicación para organizar proyectos, sus miembros y sus tareas en un solo lugar. Consume la API REST de Project Management (FastAPI + PostgreSQL) y está construida con React.

> Proyecto académico. El backend vive en su propio repositorio; este contiene solo el frontend.

## Qué permite hacer

- Crear una cuenta, iniciar sesión y mantener la sesión (con renovación automática del token).
- Consultar y editar el perfil; cambiar correo y contraseña; desactivar la cuenta.
- Crear proyectos privados, buscar entre los propios, editarlos y enviarlos a la papelera (restaurar o eliminar definitivamente).
- Gestionar el equipo de un proyecto: agregar miembros por nombre de usuario, cambiar roles, retirar miembros y transferir la propiedad.
- Crear tareas con prioridad, asignarlas, cambiar su estado y filtrarlas.
- Tema claro y oscuro.

Los roles por proyecto son **Propietario**, **Administrador**, **Miembro** y **Observador**. La interfaz oculta o desactiva lo que el rol no permite, pero quien decide siempre es el backend.

## Tecnologías

| Herramienta | Versión | Para qué se usa |
| --- | --- | --- |
| React | 19 | Interfaz |
| Vite | 8 | Servidor de desarrollo y empaquetado |
| React Router | 7 | Navegación entre pantallas |
| Mantine | 9 | Componentes, formularios, notificaciones y tema |
| TanStack Query | 5 | Datos del servidor: caché, recargas y mutaciones |
| ESLint | 10 | Calidad del código |

El proyecto usa JavaScript (sin TypeScript) y no usa Redux: el estado del servidor lo maneja TanStack Query y el de la sesión, un contexto de React.

## Requisitos

- Node.js en una versión LTS reciente (la que exija Vite 8) y npm.
- La API de Project Management instalada, configurada yen ejecución (por defecto en `http://localhost:8000`).

## Instalación y arranque

```bash
git clone https://github.com/Josdasim/project-management-frontend.git
cd project-management-frontend
npm install
cp .env.example .env
npm run dev
```

Luego abre en el navegador la dirección que muestra la terminal (normalmente `http://localhost:5173`).

Si la API está apagada o no responde, la aplicación muestra una pantalla indicando que no puede conectarse al servidor.

## Variables de entorno

Se definen en el archivo `.env` (copia de `.env.example`). Las variables de Vite deben empezar por `VITE_`.

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| `VITE_API_URL` | URL base de la API, incluyendo el prefijo de versión | `http://localhost:8000/api/v1` |

Si cambias el archivo `.env`, reinicia `npm run dev` para que se aplique.

## Comandos

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo con recarga automática |
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve localmente la versión generada por `build` |
| `npm run lint` | Revisa el código con ESLint |

## Estructura del proyecto

El código está organizado por funcionalidades.

```text
src/
├── main.jsx                 # Punto de entrada: proveedores (tema, consultas, rutas, sesión)
├── app/                     # Esqueleto de la aplicación
│   ├── App.jsx              # Definición de rutas
│   ├── AppLayout.jsx        # Barra superior y contenedor de las pantallas
│   ├── NotFoundPage.jsx     # Página 404
│   ├── queryClient.js       # Configuración de TanStack Query
│   ├── theme.js             # Tema de Mantine (colores, radios, cursor)
│   └── global.css           # Estilos globales
├── features/                # Una carpeta por funcionalidad
│   ├── auth/                # Registro, inicio de sesión, sesión y seguridad de la cuenta
│   ├── users/               # Perfil
│   ├── projects/            # Proyectos, miembros y papelera
│   ├── tasks/               # Tareas
│   └── landing/             # Página de inicio para usuarios nuevos
└── shared/                  # Lo común a todas las funcionalidades
    ├── api/                 # Cliente HTTP, manejo de errores y almacenamiento del token
    ├── components/          # Componentes reutilizables
    ├── config.js            # Lectura de variables de entorno
    └── format.js            # Formato de fechas y textos
```

Dentro de cada funcionalidad se repite el mismo patrón: `api.js` (llamadas a la API), hooks de datos, claves de consulta, `permissions.js` (qué puede hacer cada rol) y los componentes de pantalla.

### Reglas de dependencia

- Una funcionalidad solo importa de otra a través de su `index.js`.
- `shared/` no conoce ninguna funcionalidad.
- Las importaciones usan el alias `@`, que apunta a `src/` (por ejemplo, `import { request } from '@/shared/api/client'`).

## Cómo funciona

- **Cliente de API (`shared/api/client.js`):** único punto de salida hacia el backend. Añade el token a cada petición, convierte los errores en un `ApiError` (con el estado HTTP y el detalle) y, si el token de acceso caduca, lo renueva una sola vez aunque haya varias peticiones simultáneas y repite la petición original.
- **Sesión:** el token de acceso y el de renovación se guardan en `localStorage`. El estado de la sesión puede ser cargando, autenticado, anónimo o servidor inalcanzable. Las rutas protegidas llevan a `/login` a quien no tiene sesión, y las públicas llevan a `/projects` a quien ya la tiene.
- **Datos del servidor:** las listas y detalles se piden con TanStack Query. Al crear, editar o eliminar algo se invalidan las consultas afectadas para que la pantalla se actualice; al cerrar sesión se vacía la caché.
- **Permisos:** `permissions.js` solo guía la interfaz. Si el backend rechaza una acción (403 o 409), el mensaje se muestra al usuario.
- **Errores de validación:** los errores 422 de FastAPI se asignan al campo correspondiente del formulario.

## Alcance y limitaciones

Esta versión cubre el MVP: autenticación y cuenta, proyectos con miembros y roles, tareas y papelera. Quedan para una versión posterior:

- Equipos y registro de actividad (módulos aplazados a la versión 1.1).
- Cambio de estado del proyecto (activo o completado).
- Filtro por rol y opciones de ordenamiento en la lista de proyectos.
- División del código por páginas (`lazy`): el `build` avisa de un paquete mayor a 500 kB.

## Documentación relacionada

El manual de usuario (con capturas de pantalla) y el manual técnico describen el uso y la arquitectura de la aplicación completa.
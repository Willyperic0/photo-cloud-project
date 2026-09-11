# Photo Cloud Project

## Descripción general

Photo Cloud es una aplicación de galería multimedia local orientada a almacenamiento, organización y descarga de fotos y videos. El proyecto combina:

- Frontend en React + Vite + TypeScript para la interfaz gráfica.
- Backend en Node.js + Express + TypeScript siguiendo una arquitectura hexagonal.
- PostgreSQL para metadatos de cada archivo.
- MinIO para guardar los archivos binarios reales (imágenes/videos).
- Extracción de metadatos EXIF/XMP/IPTC para conservar la fecha original de la captura y mejorar la organización por fecha.
- Generación de miniaturas para imágenes al subirlas.

La idea es tener una nube personal de archivos visuales, con la lógica separada entre dominio, casos de uso, puertos e infraestructura.

---

## Estado actual del proyecto

El repositorio está en una etapa de prototipo funcional local, pero no está todavía limpio ni listo para producción.

### Evidencia verificada en este entorno

Durante la revisión del proyecto se comprobó lo siguiente:

- La instalación de dependencias fue exitosa en ambos lados:
  - `photo-cloud-server`: `npm install` OK
  - `photo-cloud-client`: `npm install` OK
- Docker y Compose están configurados correctamente para levantar PostgreSQL y MinIO.
- El frontend no compila aún de forma limpia:
  - `photo-cloud-client`: `npm run build` falla con 4 errores TypeScript
- El backend tampoco compila limpio:
  - `photo-cloud-server`: `npx tsc --noEmit` falla con 10 errores TypeScript

### Conclusión general

El sistema tiene una buena base de arquitectura y una funcionalidad clara, pero requiere una limpieza de tipos y validaciones antes de considerarlo estable. Actualmente se percibe como un proyecto de aprendizaje o prototipo avanzado que necesita ajustes finales de compilación y robustez.

---

## Arquitectura del sistema

### 1) Frontend
Ubicación: `photo-cloud-client`

Tecnologías:
- React 19
- Vite
- TypeScript
- Axios
- Lucide React
- fflate para crear ZIPs

Funcionalidades principales:
- Subida múltiple de archivos
- Vista en cuadrícula por grupos mensuales/años
- Selección múltiple de archivos
- Eliminación masiva
- Descarga individual
- Descarga de selección
- Descarga completa en ZIP
- Vista de miniaturas con previews
- Agrupación por fecha

### 2) Backend
Ubicación: `photo-cloud-server`

Tecnologías:
- Node.js
- Express
- TypeScript
- PostgreSQL (pg)
- MinIO SDK
- `sharp` para generar thumbs
- `exiftool-vendored` para extraer metadatos EXIF

Arquitectura:
- `domain/`: modelos y reglas de negocio
- `application/usecases/`: casos de uso
- `application/ports/`: interfaces de repositorios
- `infrastructure/adapters/input/http/`: controlador HTTP
- `infrastructure/adapters/output/database/`: PostgreSQL repository
- `infrastructure/adapters/output/storage/`: MinIO repository

### 3) Infraestructura
Docker Compose levanta dos servicios:

#### PostgreSQL
- Host: `localhost`
- Puerto: `5432`
- Usuario: `admin_fotos`
- Contraseña: `SuperPasswordSeguro123`
- Base de datos: `photo_cloud_db`

#### MinIO
- API: `http://localhost:9000`
- Consola: `http://localhost:9001`
- Usuario: `admin_storage`
- Contraseña: `StoragePassword123`

---

## Funcionalidades actuales

El sistema implementado en código soporta estas capacidades:

### Carga de archivos
- Sube fotos o videos desde el cliente.
- El backend recibe el archivo con `multer` en memoria.
- El archivo se valida por tipo MIME.
- Se extraen metadatos EXIF/XMP/IPTC y se intenta obtener la fecha original.
- Se calcula el hash SHA-256 para detectar duplicados.

### Persistencia
- Los metadatos van a PostgreSQL.
- El contenido binario se guarda en MinIO.
- Se mantienen los registros de `id`, `nombre_original`, `mimetype`, `tipo`, `tamano_bytes`, `hash`, `metadatos`, `creado_en`.

### Miniaturas
- Si el archivo es imagen, se genera un thumbnail de 200px.
- Se guarda con el prefijo `thumb_` en MinIO.
- El frontend consulta la miniatura por `/api/media/thumb/:id`.

### Listado y organización
- `GET /api/media` devuelve todos los archivos ordenados por fecha desc.
- El frontend agrupa por año/mes para mostrarlos por periodo.

### Descarga
- Descarga individual de cada archivo
- Descarga de selección múltiple
- Descarga de todo el contenido como ZIP

### Eliminación
- Elimina registros de base de datos y archivos físicos de MinIO.
- Si el archivo físico no existe, el caso de uso intenta continuar limpiando el registro.

### Integridad
- Validación por hash para evitar duplicados.
- Detección de inconsistencias entre Postgres y MinIO.
- Clean-up de registros huérfanos.

---

## Estructura del repositorio

```text
photo-cloud-project/
├── docker-compose.yml
├── README.md
├── test.jpg
├── photo-cloud-client/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   ├── public/
│   └── src/
│       ├── App.tsx
│       ├── main.tsx
│       ├── index.css
│       └── assets/
│
└── photo-cloud-server/
    ├── package.json
    ├── tsconfig.json
    ├── src/
    │   ├── index.ts
    │   ├── application/
    │   ├── domain/
    │   ├── infrastructure/
    │   └── @types/
    └── database/
```

> Nota importante: la carpeta `photo-cloud-server/database` está vacía en este momento. El código referencia un archivo SQL de inicialización que no existe en el repositorio.

---

## Requisitos previos

Necesitas instalar lo siguiente en la máquina nueva:

### 1) Node.js y npm
Se recomienda Node.js 20+ (este entorno se probó con Node.js 24.16.0).

Verifica la instalación:

```bash
node -v
npm -v
```

### 2) Docker Desktop / Docker Engine
Se requiere para subir:
- PostgreSQL
- MinIO

En Windows, se recomienda tener Docker Desktop con WSL2 habilitado.

### 3) Git
Opcional, pero necesario para clonar el repositorio.

---

## Instalación paso a paso

### 1) Clonar el proyecto

```bash
git clone <URL_DEL_REPOSITORIO>
cd photo-cloud-project
```

### 2) Levantar los servicios de infraestructura

Desde la raíz del proyecto:

```bash
docker compose up -d
```

Esto levantará:

- PostgreSQL en `localhost:5432`
- MinIO en `localhost:9000` y consola en `localhost:9001`

### 3) Instalar dependencias del backend

```bash
cd photo-cloud-server
npm install
```

### 4) Instalar dependencias del frontend

```bash
cd ../photo-cloud-client
npm install
```

---

## Preparación de la base de datos

El proyecto espera una tabla llamada `medios` en PostgreSQL.

Sin embargo, el script de inicialización no existe en el repositorio actual y el archivo `db-initializer.ts` referencia un SQL que no está presente. Por eso debes crear la tabla manualmente antes de arrancar el backend.

Conéctate a PostgreSQL:

```bash
docker exec -it local_photo_db psql -U admin_fotos -d photo_cloud_db
```

Y ejecuta:

```sql
CREATE TABLE IF NOT EXISTS medios (
  id UUID PRIMARY KEY,
  nombre_original TEXT NOT NULL,
  mimetype TEXT NOT NULL,
  tipo TEXT NOT NULL CHECK (tipo IN ('IMAGEN', 'VIDEO')),
  tamano_bytes BIGINT NOT NULL,
  hash TEXT NOT NULL UNIQUE,
  metadatos JSONB DEFAULT '{}'::jsonb,
  creado_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_medios_creado_en
  ON medios (creado_en DESC);
```

### Crear el bucket en MinIO

Abre la consola de MinIO:

- `http://localhost:9001`

Credenciales:
- Usuario: `admin_storage`
- Contraseña: `StoragePassword123`

Crea un bucket llamado:

```text
fotos-originales
```

Este nombre coincide con el que usa `MinioStorageRepository` dentro del backend.

---

## Cómo arrancar la aplicación

### Backend
Desde `photo-cloud-server`:

```bash
npm run dev
```

El servidor se levanta en:

```text
http://localhost:3000
```

### Frontend
Desde `photo-cloud-client`:

```bash
npm run dev
```

El frontend normalmente queda disponible en:

```text
http://localhost:5173
```

---

## Endpoints principales del backend

### Listar archivos
```http
GET /api/media
```

### Subir archivo
```http
POST /api/media/upload
```

Request: `multipart/form-data` con campo `archivo`.

### Obtener miniatura
```http
GET /api/media/thumb/:id
```

### Descargar archivo
```http
GET /api/media/:id/download
```

### Consultar archivo
```http
GET /api/media/:id
```

### Borrar archivo
```http
DELETE /api/media/:id
```

---

## Flujo típico de uso

1. Inicias Docker Compose.
2. Creas la tabla `medios` en PostgreSQL.
3. Creas el bucket `fotos-originales` en MinIO.
4. Arrancas el backend.
5. Arrancas el frontend.
6. En la UI, pulsas el botón de subir archivos.
7. El sistema:
   - genera hash
   - guarda el binario en MinIO
   - crea thumbnail para imágenes
   - guarda metadatos en Postgres
   - organiza visualmente por fecha
8. Puedes seleccionar, descargar o borrar archivos.

---

## Observaciones técnicas relevantes

### Extracción de metadatos
El backend intenta extraer fecha de captura usando `exiftool-vendored`, con soporte para:
- `DateTimeOriginal`
- `XMP:CreateDate`
- `CreateDate`
- `FileModifyDate`

La metadata se guarda en PostgreSQL como `JSONB` y se usa para ordenar y mostrar archivos por fecha.

### Archivos multimedia
La entidad `Media` soporta dos tipos:

```ts
enum TipoMedia {
  IMAGEN = 'IMAGEN',
  VIDEO = 'VIDEO'
}
```

### Integridad
La app intenta protegerse de duplicados con SHA-256 y validar consistencia entre MinIO y PostgreSQL.

---

## Problemas y deuda técnica actual

Este proyecto todavía presenta varios puntos pendientes:

1. No hay `README.md` funcional en la raíz del repositorio (este archivo se agrega para documentar el estado actual).
2. La carpeta `database` no tiene el script SQL de inicialización.
3. `db-initializer.ts` apunta a un archivo inexistente.
4. No hay un proceso automático de creación del bucket MinIO.
5. El frontend tiene errores TypeScript al compilar.
6. El backend tiene errores TypeScript al compilar.
7. Hay dependencias con vulnerabilidades reportadas por `npm audit`.
8. La aplicación está orientada a entorno local, no a despliegue ni autenticación real.

---

## Comandos de verificación utilizados

Se validaron estos comandos durante la revisión del proyecto:

```bash
cd photo-cloud-server
npm install
npx tsc --noEmit
```

```bash
cd photo-cloud-client
npm install
npm run build
```

```bash
cd photo-cloud-project
docker compose config
```

> Resultado real observado: `npm install` funciona, pero `npm run build` y `npx tsc --noEmit` fallan con advertencias/errores de TypeScript; por lo tanto, la app todavía requiere correcciones antes de considerarse estable.

---

## Recomendación final

Este proyecto tiene la base correcta para ser una galería multimedia personal con arquitectura ordenada y separación de responsabilidades, pero necesita una etapa de limpieza de compilación, inicialización automática de BD y configuración de entorno antes de usarlo como sistema fiable en otra máquina.

Si quieres, el siguiente paso natural es:

1. arreglar errores TypeScript del frontend y backend,
2. crear el script SQL de inicialización,
3. automatizar la creación del bucket MinIO,
4. añadir variables de entorno para no hardcodear credenciales,
5. dejarlo listo para arranque con un único comando.

---

## Resumen ejecutable

```bash
# 1) Levantar infraestructura
cd photo-cloud-project
docker compose up -d

# 2) Crear la base de datos y la tabla
# Entrar al contenedor PostgreSQL
docker exec -it local_photo_db psql -U admin_fotos -d photo_cloud_db

# Ejecutar SQL:
CREATE TABLE IF NOT EXISTS medios (
  id UUID PRIMARY KEY,
  nombre_original TEXT NOT NULL,
  mimetype TEXT NOT NULL,
  tipo TEXT NOT NULL CHECK (tipo IN ('IMAGEN', 'VIDEO')),
  tamano_bytes BIGINT NOT NULL,
  hash TEXT NOT NULL UNIQUE,
  metadatos JSONB DEFAULT '{}'::jsonb,
  creado_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_medios_creado_en ON medios (creado_en DESC);

# 3) Crear bucket MinIO
# Ir a http://localhost:9001
# Login: admin_storage / StoragePassword123
# Crear bucket: fotos-originales

# 4) Instalar dependencias
cd photo-cloud-server
npm install

cd ../photo-cloud-client
npm install

# 5) Iniciar app
cd ../photo-cloud-server
npm run dev

cd ../photo-cloud-client
npm run dev
```

---

## Licencia

No se especifica licencia explícita en el proyecto en este estado. Consulta el repositorio y la configuración del proyecto antes de distribuirlo fuera del entorno local.

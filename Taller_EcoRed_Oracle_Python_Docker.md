# Taller. Integración de una aplicación web con Oracle Autonomous Database, Python y Docker Samuel Esteban Marroquin Florez

**Caso:** EcoRed Circular | **Nivel:** segundo semestre de Ingeniería de Software | **Duración estimada:** 2 horas, con herramientas instaladas.

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/81c05566-e194-4b17-85a2-442086d700bf" />

## Objetivo

Registrar y consultar empresas y materiales desde una aplicación web conectada a Oracle Autonomous Database, probarla desde VS Code y ejecutarla en Docker Desktop.

## Arquitectura

```mermaid
flowchart TD
    U[Navegador] --> F[Frontend HTML CSS JavaScript]
    subgraph Aplicación / contenedor Docker
        F --> B[Backend Python Flask]
    end
    B -->|TLS| O[(Oracle Autonomous Database)]
```

Frontend base: [EcoRed estática](https://github.com/adanbeltran/ecored-estatica). El frontend y backend se ejecutan juntos; la base de datos permanece en OCI. La pantalla de acceso es una simulación: usa datos ficticios.

## Requisitos

- Cuenta OCI con acceso a Autonomous Database.
- Windows, VS Code, Git, Python 3.12, Docker Desktop e Internet.
- Repositorio `ecored-oracle` publicado por el docente.

## Fase 1. Crear la base de datos en Oracle Cloud

### Paso 1.1. Crear la instancia Autonomous Database

1. Ingresa a https://cloud.oracle.com/ y busca **Autonomous Database** (también puede aparecer como Autonomous AI Database).
2. Selecciona **Create Autonomous Database** y el compartimento de trabajo.
3. Configura:

| Parámetro | Valor |
|---|---|
| Display name | EcoRed |
| Database name | ECORED |
| Workload type | Transaction Processing |
| Deployment | Serverless |
| Always Free | Activar si está disponible |
| Administrator | ADMIN |
| Password | Contraseña propia |

Si Always Free no está disponible en la región principal de la cuenta, utiliza una instancia proporcionada por el docente. No contrates recursos de pago sin autorización.

### Paso 1.2. Configurar el acceso a la base de datos

Durante la creación, o posteriormente desde **Network / Edit** o **More actions / Update network access**:

1. Selecciona **Secure access from allowed IPs and VCNs only**.
2. Desactiva **Require mutual TLS (mTLS) authentication**, o habilita TLS sin wallet.
4. Crea la instancia o guarda los cambios. Cuando el estado sea **Available**, verifica que el acceso por TLS esté habilitado y que la lista de acceso esté activa.

> 🎥 **Video de apoyo:** Creación Oracle Autonomous Database.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/aa692b26fb5541aa9f5384c66d478923)


### Paso 1.3. Crear el usuario de la aplicación

En la instancia selecciona **Database Actions > SQL**. Ingresa como ADMIN. Ejecuta las siguientes sentencias con **Run Script** (reemplaza la contraseña de ejemplo por una propia, robusta, sin espacios, comillas, # ni $ para facilitar la configuración del taller):

```sql
CREATE USER ecored IDENTIFIED BY "REEMPLAZAR_CONTRASENA";
GRANT CREATE SESSION, CREATE TABLE TO ecored;
ALTER USER ecored QUOTA 20M ON DATA;
```

ADMIN se utiliza solamente para preparar el usuario y sus permisos. ECORED será propietario de sus tablas y el usuario de conexión de Python.

### Paso 1.4. Habilitar el acceso web de ECORED

Sin cerrar la sesión de ADMIN, abre **Administration > Database Users** en Database Actions. Localiza ECORED, edita el usuario, activa **Web Access** y guarda. Verifica que aparezca **REST Enabled** y copia la URL de acceso que aparece en la tarjeta del usuario.

> 🎥 **Video de apoyo:** Creación Usuario Ecored y activar acceso web.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/c318aa37f94a4083a7c1ba9152fd332a)


### Paso 1.5. Conectarse como ECORED

Cierra la sesión de ADMIN. Abre la URL copiada e ingresa con el usuario ECORED y su contraseña. Selecciona **SQL** y ejecuta:

```sql
SELECT USER FROM DUAL;
```

El resultado debe ser `ECORED`. No continúes si aparece `ADMIN`.

### Paso 1.6. Crear las tablas del modelo relacional

Una empresa puede publicar varios materiales. Cada publicación pertenece a una empresa.

```mermaid
erDiagram
    EMPRESAS ||--o{ MATERIALES : publica
    EMPRESAS {
        NUMBER id_empresa PK
        VARCHAR2 nombre
        VARCHAR2 nit UK
        VARCHAR2 ciudad
        VARCHAR2 sector
    }
    MATERIALES {
        NUMBER id_material PK
        NUMBER id_empresa FK
        VARCHAR2 tipo_material
        NUMBER cantidad
        VARCHAR2 unidad
        VARCHAR2 ubicacion
    }
```

En la hoja SQL de ECORED, ejecuta el siguiente script con **Run Script**. Las tablas se crearán en su propio esquema.

```sql
CREATE TABLE empresas (
    id_empresa NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR2(120 CHAR) NOT NULL,
    nit VARCHAR2(30 CHAR) NOT NULL UNIQUE,
    ciudad VARCHAR2(80 CHAR) NOT NULL,
    sector VARCHAR2(80 CHAR) NOT NULL
);

CREATE TABLE materiales (
    id_material NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_empresa NUMBER NOT NULL,
    tipo_material VARCHAR2(80 CHAR) NOT NULL,
    cantidad NUMBER NOT NULL CHECK (cantidad > 0),
    unidad VARCHAR2(30 CHAR) NOT NULL,
    ubicacion VARCHAR2(120 CHAR) NOT NULL,
    CONSTRAINT fk_material_empresa FOREIGN KEY (id_empresa)
        REFERENCES empresas (id_empresa)
);
```

Las claves primarias identifican los registros. La clave foránea garantiza que cada material pertenezca a una empresa existente. Oracle genera los identificadores automáticamente.

### Paso 1.7. Verificar las tablas

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```

Al principio estarán vacías. Comprueba también que pertenecen al usuario conectado:

```sql
SELECT table_name FROM user_tables
WHERE table_name IN ('EMPRESAS', 'MATERIALES');
```

> 🎥 **Video de apoyo:** Login con usuario ECORED y Creación de tablas.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/4d4c8fd35ecb4fa19491d29dca44240f)

## Fase 2. Clonar el código fuente

<img width="1452" height="820" alt="image" src="https://github.com/user-attachments/assets/0caae583-a924-4997-8ab2-75217b0f163e" />
Bueno, ya con la base de datos lista en la nube, lo primero que hice fue bajar el proyecto a mi computador clonando el repositorio desde GitHub y abriéndolo en VS Code. Como se puede ver aquí a la izquierda, la estructura es súper clara: tenemos la carpeta frontend con toda la parte visual, el archivo app.py que es el corazón del backend en Python, y el requirements.txt con las librerías que necesitamos instalar.

### Paso 2.1. Clonar el repositorio

En PowerShell (terminal de VS Code), una vez publicado por el docente:

<img width="1062" height="503" alt="image" src="https://github.com/user-attachments/assets/6e6fbf87-fb39-4131-9d7f-696a957687aa" />

```powershell
git clone https://github.com/adanbeltran/ecored-oracle.git
cd ecored-oracle
code .
```

### Paso 2.2. Identificar los archivos

```text
ecored-oracle/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── .dockerignore
```

<img width="207" height="178" alt="image" src="https://github.com/user-attachments/assets/3181c03d-33bc-4c87-bfa4-5f74c8bf8303" />

`frontend/` contiene la interfaz; `app.py` contiene el backend; `requirements.txt` contiene las dependencias. No se requiere programar el frontend ni el backend.

## Fase 3. Configurar la conexión a Oracle

<img width="936" height="437" alt="image" src="https://github.com/user-attachments/assets/cdd5c906-6270-415a-8cd5-e98b9f661c1f" />

<img width="1158" height="530" alt="image" src="https://github.com/user-attachments/assets/2cd4eff5-bffc-428f-b018-2af3f1fa9584" />
Para conectar el proyecto con Oracle Cloud sin complicarnos descargando billeteras o archivos extra, usamos conexión TLS directa. Lo que hice fue copiar el archivo de ejemplo para crear mi propio .env y ahí puse el usuario ECORED, mi contraseña y la cadena de conexión. Así mantenemos los datos sensibles protegidos y separados del código.

### Paso 3.1. Obtener la cadena de conexión
En la instancia de OCI, selecciona **Database connection**. En **TLS authentication**, selecciona **TLS** (no Mutual TLS). Copia la cadena completa del servicio `ecored_low` (o el servicio LOW mostrado por OCI), sin el nombre del alias ni el signo igual que lo separa del descriptor. Debe ser el descriptor que empieza por `(description=`. No necesitas descargar un wallet.

<img width="907" height="227" alt="image" src="https://github.com/user-attachments/assets/f5c6546d-ed25-404f-b7be-58fe70b66021" />

### Paso 3.2. Crear el archivo de variables de entorno

```powershell
Copy-Item .env.example .env
```

<img width="1102" height="847" alt="image" src="https://github.com/user-attachments/assets/82184644-153b-4bd6-b306-19ed98fd1e7c" />

Abre `.env` y reemplaza los valores de ejemplo:

```dotenv
DB_USER=ECORED
DB_PASSWORD=REEMPLAZAR
DB_DSN=REEMPLAZAR_CON_CADENA_TLS
```

<img width="1190" height="156" alt="image" src="https://github.com/user-attachments/assets/58d7c194-2e4d-46c4-b8c4-a8c69bd7b4ad" />

Pega el descriptor TLS completo en una sola línea y sin comillas externas. Usa la contraseña del usuario ECORED, no la de ADMIN. No publiques `.env` ni lo muestres en el video.

## Fase 4. Ejecutar y probar desde VS Code

### Paso 4.1. Instalar las dependencias

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
<img width="615" height="556" alt="image" src="https://github.com/user-attachments/assets/e6e06883-c443-439a-94d3-56bcb980d251" />

<img width="1062" height="151" alt="image" src="https://github.com/user-attachments/assets/c22fe451-5c68-4a6f-8796-48fbdde61e23" />
Aquí creé mi entorno virtual en Python, instalé las dependencias y levanté el servidor. Al entrar a /api/estado, vemos que responde ok y reconoce el esquema ECORED, así que la conexión quedó perfecta. Luego entré a la aplicación, registré a la empresa 'Reciclar Bogotá' con un lote de 'Cartón' y fui directo a Oracle SQL para confirmar que los datos sí se guardaron y que el JOIN los cruza bien.

### Paso 4.2. Ejecutar el backend

```powershell
.\.venv\Scripts\python.exe app.py
```

<img width="1157" height="583" alt="image" src="https://github.com/user-attachments/assets/0652365f-d9fc-47e1-8a12-51a5784f8169" />

Abre http://localhost:5000/api/estado. El resultado esperado es:

```json
{"esquema":"ECORED","estado":"ok"}
```
<img width="232" height="72" alt="image" src="https://github.com/user-attachments/assets/a7b562d2-5d85-47bd-b374-0020a02f7976" />

Si falla, verifica la IP autorizada, el estado Available, la cadena TLS y las credenciales.

### Paso 4.3. Registrar una empresa

Abre http://localhost:5000, utiliza el acceso simulado y registra:

| Campo | Valor |
|---|---|
| Nombre | Reciclar Bogotá |
| NIT | 900123456-1 |
| Ciudad | Bogotá |
| Sector | Reciclaje |

<img width="1192" height="627" alt="image" src="https://github.com/user-attachments/assets/2e23ef69-60f6-4a92-a545-c420ecd2416b" />

<img width="1107" height="597" alt="image" src="https://github.com/user-attachments/assets/a8d261f9-1376-46a3-ba90-49dd2f50fa98" />

Pulsa **Guardar empresa**.

### Paso 4.4. Registrar un material

En Materiales registra:

| Campo | Valor |
|---|---|
| Empresa | Reciclar Bogotá |
| Tipo de material | Cartón |
| Cantidad | 80 |
| Unidad | kg |
| Ubicación | Bodega principal |

<img width="1077" height="632" alt="image" src="https://github.com/user-attachments/assets/84e234eb-a95a-4dd1-a7e6-f7d4711b1d52" />

Pulsa **Guardar publicación**.

### Paso 4.5. Verificar la información en Oracle

En Database Actions, ingresa con ECORED y ejecuta:

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```

Comprueba la relación entre ambas tablas:

<img width="1113" height="591" alt="image" src="https://github.com/user-attachments/assets/9472d67f-843f-4773-8180-c3321dfcde2e" />
<img width="988" height="405" alt="image" src="https://github.com/user-attachments/assets/c98d84c9-4ce2-4a89-ae0e-be3b18b14686" />


```sql
SELECT e.nombre, m.tipo_material, m.cantidad, m.unidad
FROM empresas e
JOIN materiales m ON e.id_empresa = m.id_empresa;
```

Detén el backend con `Ctrl+C`.

## Fase 5. Construir y ejecutar el contenedor Docker

Después pasamos todo a Docker. Armé el Dockerfile usando una imagen ligera de Python 3.12, copié los archivos del proyecto y expuse el puerto 5000. Construí la imagen y levanté el contenedor conectando el puerto 8080 de mi PC y pasándole las credenciales con --env-file para que no queden quemadas dentro de la imagen.

### Paso 5.1. Crear el Dockerfile

En la carpeta principal crea un archivo `Dockerfile` sin extensión:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
COPY frontend/ frontend/
EXPOSE 5000
CMD ["python", "app.py"]
```

<img width="788" height="332" alt="image" src="https://github.com/user-attachments/assets/7e66727f-95b7-4c2c-a049-47c4ccee8ddd" />

`FROM` selecciona Python, `WORKDIR` establece la carpeta de trabajo, `COPY` copia archivos, `RUN` instala dependencias, `EXPOSE` documenta el puerto y `CMD` inicia el backend.

### Paso 5.2. Construir la imagen

Abre Docker Desktop y ejecuta en la terminal:

```powershell
docker build -t ecored-oracle:v1 .
docker images
```
<img width="671" height="542" alt="image" src="https://github.com/user-attachments/assets/327fc640-32af-4bac-b3a1-0735083371ba" />

En **Images** comprueba que aparezca `ecored-oracle:v1`.

### Paso 5.3. Ejecutar el contenedor

```powershell
docker run -d --name ecored-container -p 127.0.0.1:8080:5000 --env-file .env ecored-oracle:v1
```

<img width="788" height="445" alt="image" src="https://github.com/user-attachments/assets/3eb04c28-26de-4e4b-a032-3a6fec2e5052" />

`-p` conecta el puerto 8080 local con el 5000 del contenedor. `--env-file` proporciona las variables de conexión sin incorporarlas a la imagen. En Docker Desktop selecciona **Containers** y comprueba el estado del contenedor.

### Paso 5.4. Probar la aplicación

Abre http://localhost:8080. Ingresa con el acceso simulado, comprueba los registros existentes y registra otra empresa y otro material. Verifica los nuevos datos en Oracle con las consultas del paso 4.5.

### Paso 5.5. Comprobar la persistencia de los datos

```powershell
docker stop ecored-container
docker start ecored-container
```
<
    img width="638" height="81" alt="image" src="https://github.com/user-attachments/assets/d80ef697-0b26-4dbd-a18f-292a8e8ff455" />

    En esta primera imagen se ve cuando detengo y vuelvo a arrancar el contenedor desde la terminal usando docker stop y docker start.
    
<
    img width="920" height="217" alt="image" src="https://github.com/user-attachments/assets/9c40bb73-33cc-4e04-884e-cfa8eefcfadd" />
Y aquí, al volver a entrar a la página en el puerto 8080, vemos que los registros siguen ahí intactos. Esto pasa porque el contenedor de Docker solo está ejecutando el código de la página y el servidor, mientras que la base de datos real vive allá afuera en la nube de Oracle. Por eso, aunque reiniciemos o borremos el contenedor, los datos nunca se pierden.

Vuelve a abrir http://localhost:8080 y comprueba que los registros continúan disponibles.

## Reto y entregable

Graba un video de máximo cinco minutos mostrando las tablas, la prueba desde VS Code, el Dockerfile, la imagen y el contenedor en Docker Desktop, y el registro de una nueva empresa y un material con su verificación en Oracle. Explica por qué los registros permanecen al reiniciar el contenedor y cómo se relacionan las tablas. No muestres credenciales.

## Referencias

- [Crear una instancia Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html)
- [Configurar acceso TLS](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/support-tls-mtls-authentication.html)
- [Conectar Python sin wallet](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/connecting-python-tls.html)
- [Crear usuarios de base de datos](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/manage-users-create.html)
- [Habilitar Database Actions para usuarios de base de datos](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)

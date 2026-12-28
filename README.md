# Calidashboard — Electropura Las Perlitas

Aplicación web desarrollada con **Flask** y **MySQL** para el registro, validación y monitoreo de lecturas de control de calidad de agua purificada. El sistema integra gestión de lotes, flujo de aprobación basado en roles, alertas de incumplimiento y un panel analítico interactivo.

## Características principales

* **Gestión de lecturas (CRUD):** Registro y edición de fecha, hora, número de lote (`XXXXX-XX`), pH, TDS (ppm), pruebas cualitativas (sabor, olor, color y verificación de sello) y observaciones.
* **Evaluación automática de conformidad:** Validación de cada registro frente a los parámetros de calidad definidos:
  * **pH:** entre `6.5` y `8.5`
  * **TDS:** `<= 500 ppm`
  * **Pruebas cualitativas:** cumplimiento simultáneo de sabor, olor, color y sello de seguridad.
* **Flujo de aprobación:** Las lecturas se crean en estado `pendiente` y requieren revisión por parte de un supervisor o administrador para pasar a `aprobada` o `rechazada` (con registro obligatorio del motivo de rechazo).
* **Dashboard analítico:** Indicadores clave de desempeño (KPIs), gráfica de tendencia de pH con límites de control y resaltado de valores fuera de rango, gráfico de barras apiladas de cumplimiento por lote (Chart.js), estado de liberación de lotes (`Liberado`, `Retenido`, `Sin analizar`) y tabla de alertas recientes.
* **Control de acceso basado en roles (RBAC):** Autenticación mediante sesiones seguras, almacenamiento de contraseñas con hash (`pbkdf2:sha256`) y permisos diferenciados para los perfiles `admin`, `supervisor` y `tecnico`.
* **Administración de usuarios:** Creación y eliminación de cuentas desde la interfaz web, restringida al rol de administrador.

## Stack tecnológico

* **Backend:** Python 3.12+, Flask 3.x, Flask-SQLAlchemy 3.x, PyMySQL
* **Base de datos:** MySQL
* **Frontend:** HTML5, CSS3, Jinja2, Chart.js 4.4.1

## Estructura del repositorio

```text
calidasboard_las_perlitas/
├── app.py                 # Núcleo de la aplicación Flask, modelos ORM, autenticación y rutas
├── dashboard_data.py      # Consultas y procesamiento de KPIs, alertas y series para gráficas
├── cargar_datos.py        # Script de carga de datos de prueba (lotes y lecturas)
├── usuarios_prueba.sql    # Script SQL para insertar cuentas de prueba
├── requirements.txt       # Dependencias de Python
├── static/
│   ├── estilos.css        # Hoja de estilos principal
│   ├── dashboard.css      # Estilos del panel analítico
│   └── login.css          # Estilos de la vista de autenticación
└── templates/
    ├── base.html          # Plantilla base con navegación y mensajes flash
    ├── login.html         # Inicio de sesión
    ├── dashboard.html     # Panel de KPIs y gráficas
    ├── lecturas.html      # Listado, filtrado, observaciones y aprobación de lecturas
    ├── nueva.html         # Formulario de registro de lecturas
    ├── editar.html        # Formulario de edición de lecturas
    └── usuarios.html      # Administración de cuentas de usuario
```

## Instalación y configuración

### 1. Requisitos previos

* Python 3.10 o superior (probado en Python 3.12).
* Instancia activa de MySQL (local o remota).

### 2. Clonar el repositorio y preparar el entorno virtual

```bash
git clone https://github.com/carlosquijada211/calidasboard_las_perlitas.git
cd calidasboard_las_perlitas

python -m venv venv
```

Activar el entorno virtual según el sistema operativo:

* **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
* **Windows (CMD):** `venv\Scripts\activate`
* **Linux / macOS:** `source venv/bin/activate`

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Crear la base de datos

Ejecutar la siguiente sentencia en MySQL para crear el esquema inicial:

```sql
CREATE DATABASE calidashboard_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Configurar variables de entorno

La aplicación obtiene su configuración desde variables de entorno, utilizando valores por defecto únicamente para desarrollo local:

| Variable | Descripción | Valor por defecto |
| :--- | :--- | :--- |
| `DATABASE_URL` | URI de conexión SQLAlchemy hacia MySQL | `mysql+pymysql://root:...@localhost:3306/calidashboard_db` |
| `SECRET_KEY` | Clave secreta para la firma de cookies de sesión | `cambia-esta-clave-larga-y-aleatoria` |
| `ADMIN_USER` | Nombre de usuario del administrador inicial | `admin` |
| `ADMIN_PASSWORD` | Contraseña del administrador inicial | `Admin12345` |

### 6. Ejecutar la aplicación

```bash
python app.py
```

En el primer arranque, la aplicación creará automáticamente las tablas (`lotes`, `lecturas`, `usuarios`) y la cuenta de administrador inicial. La interfaz estará disponible en `http://127.0.0.1:5000`.

## Carga de datos de prueba (opcional)

Para inicializar el sistema con usuarios y lecturas de demostración:

1. Ejecutar `python app.py` al menos una vez para generar el esquema de tablas.
2. Importar o ejecutar `usuarios_prueba.sql` en la base de datos `calidashboard_db`.
3. Ejecutar el script de población de datos:

```bash
python cargar_datos.py
```

> **Nota:** `cargar_datos.py` elimina y recrea únicamente las tablas `lecturas` y `lotes`, conservando intacta la tabla `usuarios`.

### Credenciales de prueba

| Usuario | Rol | Contraseña |
| :--- | :--- | :--- |
| `admin` | Administrador | `Admin12345` *(o valor de `ADMIN_PASSWORD`)* |
| `mflores` | Supervisor | `Prueba12345` |
| `lortiz` | Supervisor | `Prueba12345` |
| `alopez` | Técnico | `Prueba12345` |
| `cmendez` | Técnico | `Prueba12345` |
| `sramirez` | Técnico | `Prueba12345` |

## Matriz de roles y permisos

| Funcionalidad | Técnico | Supervisor | Administrador |
| :--- | :---: | :---: | :---: |
| Consultar lecturas aprobadas y propias | Sí | Sí | Sí |
| Registrar nuevas lecturas | Sí | Sí | Sí |
| Consultar alertas y dashboard | Sí | Sí | Sí |
| Consultar lecturas pendientes y rechazadas | No | Sí | Sí |
| Aprobar y rechazar lecturas | No | Sí | Sí |
| Editar lecturas | Propias* | Todas | Todas |
| Eliminar lecturas | No | No | Sí |
| Administrar usuarios | No | No | Sí |

*\*De acuerdo con la lógica de `puede_editar()` definida en `app.py`.*

## Consideraciones de seguridad y entorno

Este repositorio corresponde a un sistema de práctica con datos ficticios y parámetros de calidad ilustrativos. Antes de desplegar en un entorno productivo, se recomienda:

* Definir `DATABASE_URL`, `SECRET_KEY` y las credenciales administrativas exclusivamente mediante variables de entorno.
* Desactivar el modo de depuración (`debug=False`) y servir la aplicación mediante un servidor WSGI (como Gunicorn o Waitress).
* Incorporar protección CSRF en todos los formularios `POST`.

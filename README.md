# Proyecto Django - Registro de Usuario con PostgreSQL

Este proyecto implementa un sistema simple de registro de usuarios utilizando Django como framework web y PostgreSQL como base de datos.

## 📋 Descripción

El proyecto permite registrar nombres de usuario a través de un formulario web sencillo. Los datos se almacenan en una base de datos PostgreSQL.

## 🛠️ Tecnologías Utilizadas

- **Python 3.10+**
- **Django 4.2+**
- **PostgreSQL 12+**
- **psycopg2-binary** (adaptador de Python para PostgreSQL)

## 📦 Requisitos Previos

Antes de ejecutar este proyecto, asegúrate de tener instalado:

- Python 3.10 o superior
- PostgreSQL 12 o superior
- pip (gestor de paquetes de Python)

## 🚀 Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```

### 2. Crear y Activar el Entorno Virtual

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**Linux/macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

O instalar manualmente:

```bash
pip install django psycopg2-binary
```

### 4. Configurar PostgreSQL

#### 4.1 Crear la Base de Datos

Conéctate a PostgreSQL como superusuario:

```bash
psql -U postgres
```

Ejecuta los siguientes comandos SQL:

```sql
CREATE DATABASE usuarios_db;
CREATE USER usuario_django WITH PASSWORD 'password123';
ALTER ROLE usuario_django SET client_encoding TO 'utf8';
ALTER ROLE usuario_django SET default_transaction_isolation TO 'read committed';
ALTER ROLE usuario_django SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE usuarios_db TO usuario_django;
\c usuarios_db
GRANT ALL ON SCHEMA public TO usuario_django;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO usuario_django;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO usuario_django;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO usuario_django;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO usuario_django;
\q
```

#### 4.2 Configurar Django

Edita el archivo `usuario_project/settings.py` y verifica que la configuración de la base de datos sea:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'usuarios_db',
        'USER': 'usuario_django',
        'PASSWORD': 'password123',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

**⚠️ Importante:** Cambia `'password123'` por la contraseña que hayas configurado.

### 5. Aplicar Migraciones

Aplica las migraciones:

```bash
python manage.py makemigrations
python manage.py migrate
```

## ▶️ Ejecutar el Proyecto

### 1. Iniciar el Servidor de Desarrollo

```bash
python manage.py runserver
```

### 2. Acceder a la Aplicación

Abre tu navegador y ve a:

```
http://127.0.0.1:8000/
```

Deberías ver el formulario de registro de usuario.

## 📁 Estructura del Proyecto

```
usuario_project/
├── manage.py
├── requirements.txt
├── README.md
├── .gitignore
├── screenshots/
│   ├── formulario.png
│   └── base_datos.png
├── usuario_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── usuarios/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    ├── views.py
    ├── urls.py
    ├── migrations/
    │   ├── __init__.py
    │   └── 0001_initial.py
    └── templates/
        └── usuarios/
            └── formulario.html
```

## 🧪 Verificar que Funciona

### 1. Probar el Formulario

1. Abre `http://127.0.0.1:8000/`
2. Ingresa un nombre de usuario
3. Haz clic en "Guardar"
4. El formulario se recargará (esto indica que el usuario se guardó)

### 2. Verificar en la Base de Datos

Conéctate a PostgreSQL:

```bash
psql -U usuario_django -d usuarios_db
```

Ejecuta:

```sql
SELECT * FROM usuarios_usuario;
```

Deberías ver los usuarios que has registrado.

## 🐛 Solución de Problemas

Problemas frecuentes:

- **Error de conexión a PostgreSQL** → Verifica que el servicio esté corriendo
- **Error de migraciones** → Ejecuta `python manage.py makemigrations` y `python manage.py migrate`
- **Template no encontrado** → Verifica la estructura de carpetas `templates/usuarios/`
- **Permiso denegado al esquema public** → Ejecuta los comandos GRANT del paso 4.1

## 📸 Evidencias

El proyecto incluye capturas de pantalla en la carpeta `screenshots/`:

- `formulario.png` - Formulario funcionando en el navegador
- `base_datos.png` - Consulta SQL mostrando los usuarios guardados

## 👤 Autor

[Tu Nombre]

## 📄 Licencia

Este proyecto es parte de una tarea académica.

## 🙏 Agradecimientos

- Django Documentation
- PostgreSQL Documentation
- Comunidad de desarrolladores Python

---

**Nota:** Este proyecto fue desarrollado como parte de una tarea académica sobre arquitectura de software.

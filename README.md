# Proyecto Django - Registro de Usuario con PostgreSQL

Sistema de registro de usuarios desarrollado con Django y PostgreSQL. Permite registrar nombres de usuario a través de un formulario web y almacenarlos en una base de datos PostgreSQL.

## Tecnologías

- Python 3.10+
- Django 4.2+
- PostgreSQL 12+
- psycopg2-binary

## Requisitos

- Python 3.10 o superior
- PostgreSQL 12 o superior
- pip

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```

### 2. Crear entorno virtual

Windows (PowerShell):
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Windows (CMD):
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

Linux/macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar PostgreSQL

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

Configura la base de datos en `usuario_project/settings.py`:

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

Nota: Cambia `'password123'` por la contraseña que configuraste.

### 5. Aplicar migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

## Ejecutar el proyecto

```bash
python manage.py runserver
```

Abre el navegador en: http://127.0.0.1:8000/

## Estructura del proyecto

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

## Verificación

### Probar el formulario

1. Abre http://127.0.0.1:8000/
2. Ingresa un nombre de usuario
3. Haz clic en "Guardar"
4. El formulario se recargará indicando que el usuario se guardó

### Verificar en la base de datos

```bash
psql -U usuario_django -d usuarios_db
```

```sql
SELECT * FROM usuarios_usuario;
```

## Solución de problemas

- Error de conexión a PostgreSQL: Verifica que el servicio esté corriendo
- Error de migraciones: Ejecuta `python manage.py makemigrations` y `python manage.py migrate`
- Template no encontrado: Verifica la estructura de carpetas `templates/usuarios/`
- Permiso denegado al esquema public: Ejecuta los comandos GRANT del paso 4

## Evidencias

Capturas de pantalla en la carpeta `screenshots/`:
- `formulario.png` - Formulario funcionando
- `base_datos.png` - Consulta SQL mostrando usuarios guardados

## Autor

[Tu Nombre]

## Nota

Este proyecto fue desarrollado como parte de una tarea académica sobre arquitectura de software.

**Nota sobre la documentación:** Este README fue organizado y estructurado con ayuda de IA para facilitar su lectura y comprensión.

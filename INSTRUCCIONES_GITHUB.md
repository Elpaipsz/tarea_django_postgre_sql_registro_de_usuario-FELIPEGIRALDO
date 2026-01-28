# Instrucciones para Subir el Proyecto a GitHub

## Estado Actual

- Proyecto Django funcional
- Git inicializado
- Commit inicial creado
- Archivos organizados y listos

## Pasos para Subir a GitHub

### Paso 1: Crear el Repositorio en GitHub

1. Ve a github.com e inicia sesión
2. Haz clic en el botón "+" en la esquina superior derecha
3. Selecciona "New repository"
4. Completa el formulario:
   - Repository name: `django-registro-usuario` (o el nombre que prefieras)
   - Description: "Proyecto Django para registro de usuarios con PostgreSQL"
   - Visibility: Elige Public o Private según lo requerido
   - NO marques "Add a README file" (ya tenemos uno)
   - NO marques "Add .gitignore" (ya tenemos uno)
   - NO marques "Choose a license"
5. Haz clic en "Create repository"

### Paso 2: Conectar el Repositorio Local con GitHub

Abre PowerShell en la carpeta del proyecto:

```powershell
cd "c:\Users\Lenovo\Desktop\Arquitectura de software\Tarea 1\usuario_project"
```

Reemplaza `TU_USUARIO` y `TU_REPOSITORIO` con tus datos reales:

```powershell
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
```

Ejemplo:
```powershell
git remote add origin https://github.com/juanperez/django-registro-usuario.git
```

### Paso 3: Renombrar la Rama Principal (si es necesario)

Si tu rama se llama `master` en lugar de `main`:

```powershell
git branch -M main
```

### Paso 4: Subir el Código a GitHub

```powershell
git push -u origin main
```

Nota: Si tu rama se llama `master`, usa:
```powershell
git push -u origin master
```

### Paso 5: Autenticación

Si GitHub te pide autenticación:

1. Si usas HTTPS: Necesitarás un Personal Access Token
   - Ve a GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Genera un nuevo token con permisos `repo`
   - Úsalo como contraseña cuando Git te la pida

2. Si usas SSH: Configura tus claves SSH primero

## Verificar que Funcionó

1. Ve a tu repositorio en GitHub
2. Deberías ver todos los archivos del proyecto
3. El README.md debería mostrarse automáticamente en la página principal
4. La carpeta `screenshots/` debería estar visible

## Agregar las Capturas de Pantalla

Si aún no has agregado las capturas de pantalla a la carpeta `screenshots/`:

1. Copia tus imágenes:
   - `formulario.png` - Captura del formulario funcionando
   - `base_datos.png` - Captura de la consulta SQL

2. Colócalas en: `usuario_project/screenshots/`

3. Agrega y sube los cambios:

```powershell
git add screenshots/
git commit -m "Agregar capturas de pantalla"
git push
```

## Comandos Útiles

Ver el estado del repositorio:
```powershell
git status
```

Ver los commits:
```powershell
git log
```

Agregar cambios y subirlos:
```powershell
git add .
git commit -m "Descripción de los cambios"
git push
```

Ver la configuración del remote:
```powershell
git remote -v
```

## Solución de Problemas

### Error: "remote origin already exists"
Si ya existe un remote, elimínalo primero:
```powershell
git remote remove origin
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
```

### Error: "failed to push some refs"
Si hay conflictos, primero haz pull:
```powershell
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Error de autenticación
- Verifica que tu token de acceso tenga permisos `repo`
- O configura SSH keys en GitHub

## Checklist Final

Antes de considerar el proyecto completo, verifica:

- [ ] Repositorio creado en GitHub
- [ ] Código subido correctamente
- [ ] README.md visible en GitHub
- [ ] Carpeta `screenshots/` con las dos imágenes
- [ ] Enlace al repositorio funcionando
- [ ] Proyecto Django funcional (puedes clonarlo y ejecutarlo)

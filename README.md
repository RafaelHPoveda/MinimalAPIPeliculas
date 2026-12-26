# API de películas

API para administrar películas, actores, géneros y comentarios, hecha con **ASP.NET Core 8 Minimal APIs**. Ofrece endpoints REST y GraphQL, autenticación JWT y caché con Redis.

> Proyecto creado durante el curso *Construyendo Minimal APIs con ASP.NET Core 8 y EF Core*, de [Felipe Gavilán](https://www.udemy.com/user/felipegaviln/).

## Funcionalidades

- Crear, consultar, editar y eliminar películas, actores, géneros y comentarios.
- Asignar géneros y actores a una película, y filtrar películas.
- Subir imágenes de películas y actores.
- Registro e inicio de sesión con ASP.NET Core Identity y JWT.
- Permiso de administración para modificar el catálogo.
- Consultas GraphQL con filtros, orden y proyección.
- Caché de respuestas en Redis y registro de errores en la base de datos.

## Tecnologías

C#, ASP.NET Core 8, Entity Framework Core, SQL Server, Redis, ASP.NET Core Identity, JWT, HotChocolate (GraphQL), FluentValidation, AutoMapper y Swagger.

## Ejecutar en local

Necesitas el [SDK de .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0), SQL Server y Docker para iniciar Redis.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/RafaelHPoveda/MinimalAPIPeliculas.git
   cd MinimalAPIPeliculas/MinimalAPIPeliculas
   ```

2. Inicia Redis:

   ```bash
   docker run -d --name redis-peliculas -p 6379:6379 redis:7
   ```

3. Guarda tu clave para firmar los tokens. Debe estar en Base64 y tener al menos 32 bytes. Puedes generarla con `openssl rand -base64 32`:

   ```bash
   dotnet user-secrets set "Authentication:Schemes:Bearer:SigningKeys:0:Value" "TU_CLAVE_EN_BASE64"
   ```

4. Crea la base de datos. Por defecto se usa SQL Server local con autenticación de Windows; para cambiarlo, edita `DefaultConnection` en `appsettings.Development.json`.

   ```bash
   dotnet tool install --global dotnet-ef --version 8.0.0
   dotnet ef database update
   ```

5. Inicia la API y abre `https://localhost:7066/swagger`:

   ```bash
   dotnet run --launch-profile https
   ```

### Primer usuario administrador

Regístrate en `/usuarios/registrar` y agrega el permiso en la base de datos. Luego inicia sesión de nuevo para obtener un token con ese permiso.

```sql
INSERT INTO UsuariosClaims (UserId, ClaimType, ClaimValue)
SELECT Id, 'esadmin', 'true' FROM Usuarios WHERE Email = 'tu-correo@example.com';
```

## Rutas principales

| Ruta | Contenido |
| --- | --- |
| `/peliculas` | Películas, filtros y asignación de géneros y actores |
| `/actores` | Actores |
| `/generos` | Géneros |
| `/pelicula/{peliculaId}/comentarios` | Comentarios de una película |
| `/usuarios` | Registro, inicio de sesión y permisos |
| `/graphql` | Consultas y cambios con GraphQL |

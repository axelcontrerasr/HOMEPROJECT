HOMEPROJECT
🏡 Descripción general
Portal inmobiliario multiusuario que permite a clientes buscar propiedades, a propietarios/agencias publicar anuncios y a administradores gestionar la plataforma.
Incluye funcionalidades de búsqueda, publicación, imágenes, reservas/contactos y panel de administración.

![diagrama](./assets/img01.png)

👥 Perfiles de usuario
1. Cliente / Buscador
Registrarse

Buscar propiedades

Guardar favoritos

Contactar con propietarios

Solicitar visita

2. Propietario / Anunciante
Registrarse

Publicar locales, viviendas o habitaciones

3. Administrador
Revisar anuncios

Aprobar publicaciones

Bloquear usuarios

Gestionar incidencias

Nota: Un mismo usuario puede buscar propiedades y también publicar anuncios.

🗂️ Modelo de datos (DER)
Tablas principales
usuarios

roles

usuario_roles

tipos_propiedad

propiedades

direcciones

anuncios

propiedad_imagenes

caracteristicas

propiedad_caracteristicas

🧩 Estructura relacional 

usuarios
 ├── usuario_roles
 │    └── roles
 │
 └── propiedades
      ├── direcciones
      ├── propiedad_imagenes
      ├── propiedad_caracteristicas
      │    └── caracteristicas
      └── anuncios
           └── tipo de operación: alquiler, venta o renta

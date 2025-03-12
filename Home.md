Welcome to the colonias wiki!

1. Descripción del Proyecto

Este proyecto es una aplicación web que permite gestionar información sobre "Colonias" y sus respectivos comentarios. Los usuarios pueden agregar, modificar y eliminar colonias, así como también agregar comentarios y valoraciones sobre las colonias registradas. La aplicación está construida utilizando Node.js y SQLite como base de datos.

2. Tecnologías

Este proyecto hace uso de las siguientes tecnologías:

Backend:

Node.js: Entorno de ejecución de JavaScript.
Express.js: Framework web para Node.js.
SQLite: Base de datos ligera para almacenar la información.
Axios: Librería para realizar solicitudes HTTP desde el frontend.
Frontend:

HTML/CSS: Estructura y estilo de las páginas.
Bootstrap: Framework CSS para diseño responsivo.
JavaScript: Para la interacción con la base de datos a través de solicitudes HTTP (usando Axios).
3. Características
Gestión de Colonias:
Agregar, modificar y eliminar colonias.
Ver una lista de colonias registradas.
Comentarios de Colonias:
Los usuarios pueden agregar comentarios a una colonia específica.
Los comentarios incluyen una descripción y una valoración (de 1 a 5).
Los usuarios pueden modificar y eliminar sus comentarios.

4. Requisitos

Para ejecutar este proyecto en tu máquina local, necesitarás tener las siguientes herramientas instaladas:

Node.js (v12 o superior)
npm (gestor de paquetes de Node.js)
SQLite3 (base de datos)

5. Instalación y Ejecución
5.1 Clonar el Repositorio
Primero, clona el repositorio en tu máquina local:

bash
Copiar
git clone https://github.com/tu-usuario/colonias.git
cd colonias
5.2 Instalar Dependencias
Una vez dentro del proyecto, instala las dependencias necesarias:

bash
Copiar
npm install
5.3 Configurar la Base de Datos
La base de datos es una instancia de SQLite que se crea automáticamente cuando inicias el servidor. No es necesario configurar nada manualmente, ya que el archivo colonias.db se crea al iniciar la aplicación.

5.4 Ejecutar el Proyecto
Para ejecutar el proyecto, utiliza el siguiente comando:

bash
Copiar
npm start
Esto iniciará el servidor en el puerto 8081.

5.5 Acceder a la Aplicación
Una vez que el servidor esté en funcionamiento, podrás acceder a la aplicación web desde tu navegador utilizando la siguiente URL:

arduino
Copiar
http://localhost:8081
6. Estructura de Archivos
plaintext
Copiar
.
├── backend/
│   ├── app.js            # Archivo principal del servidor
│   ├── colonias.db       # Base de datos SQLite
│   └── comentarios.js    # Lógica para manejar los comentarios
├── frontend/
│   ├── index.html        # Página principal (listado de colonias)
│   ├── registro.html     # Página para agregar una nueva colonia
│   ├── comentarios.html  # Página para agregar/modificar comentarios
│   ├── modificar.html    # Página para modificar una colonia existente
│   └── estilo.css        # Estilos generales para la aplicación
├── package.json          # Archivo de configuración de npm
└── README.md             # Este archivo

7. Uso de la API
La API RESTful del backend permite realizar operaciones CRUD en las colonias y comentarios.

7.1 Endpoints de Colonias
GET /colonias: Obtiene todas las colonias registradas.
GET /colonias/:coloniaID: Obtiene los detalles de una colonia específica.
POST /colonias: Agrega una nueva colonia.
PUT /colonias/:coloniaID: Modifica una colonia existente.
DELETE /colonias/:coloniaID: Elimina una colonia.

7.2 Endpoints de Comentarios
GET /COMENTARIOS/:coloniaID: Obtiene todos los comentarios de una colonia específica.
POST /COMENTARIOS/:coloniaID: Agrega un nuevo comentario a una colonia.
PUT /COMENTARIOS/:comentarioID: Modifica un comentario existente.
DELETE /COMENTARIOS/:comentarioID: Elimina un comentario.
8. Contribuir
Las contribuciones son bienvenidas. Si deseas contribuir al proyecto, sigue estos pasos:

Haz un fork del repositorio.
Crea una rama para tu funcionalidad (git checkout -b nueva-funcionalidad).
Haz tus cambios y realiza un commit (git commit -am 'Añadir nueva funcionalidad').
Empuja los cambios a tu fork (git push origin nueva-funcionalidad).
Crea un Pull Request para discutir los cambios.
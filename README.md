Proyecto Final


Información General:
Alumno: Gustavo Del Vecchio
Back-End / Node JS
Categoría del cursoTT Adultos - 2C 2025


Premisa:
Actualmente nuestro cliente tiene diversos productos en catálogo y precisa disponer de una API Rest desde donde su tienda oficial pueda administrarlos, habilitando la posibilidad de Leer, Crear, Actualizar y Eliminar la información sobre los productos.

Manual de uso de la API

URL Base:	`http://localhost:3000/api`
Formato de Datos:	JSON
Autenticación:	 JWT (JSON Web Tokens) 
Obligatoria para Crear, Actualizar y Eliminar (CUD)

Autenticación (JWT) Obtención de Token
http://localhost:3000/auth/login
username: "admin",
password: "12345"



Lectura de productos: Publica sin Token
Metodo GET
Ruta /products (Todos los productos)
Ruta /products/:id (Un product en particular)
Ej. http://localhost:3000/api/products/ (Todos los Productos)
Ej. http://localhost:3000/api/products/1234 (Productos id 1234)
 
Creación de Producto (Requiere Token)
Metodo POST
Ruta /products/create 
Body:
{
    "name": "Nuevo Producto X",
    "description": "Descripción detallada del producto.",
    "price": 49.99,
    "stock": 100
}
Actualización de Producto (Requiere Token)
	Metodo PUT
Ruta /products/update/:id
Ejemplo: http://localhost:3000/api/products/update/12345
Body con campos a modificar
{
    "price": 55.50,
    "stock": 90
}
Eliminación de Producto (Requiere Token)
         Metodo DELETE
Ruta /products/delete/:id

Ejemplo: http://localhost:3000/api/products/delete/12345

Códigos de Respuesta
Código	Descripción
`200 OK`			Petición exitosa (GET, PUT, DELETE).
`201 Created`			Recurso creado con éxito (POST).
`401 Unauthorized`		Autenticación fallida o token faltante/expirado.
`404 Not Found`		La ruta o el ID del producto solicitado no existen.
`500 Internal Server Error`	Error inesperado del lado del servidor.

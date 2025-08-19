# Sistema de Gestión para Autolavado

Este proyecto es una aplicación Java que permite gestionar las ventas de servicios de un autolavado, facilitando el control sobre usuarios, vehículos y servicios prestados.

## Descripción

El sistema proporciona funcionalidades para:

- Registrar nuevas ventas de servicios.
- Consultar todas las ventas registradas.
- Buscar ventas por términos relacionados con la matrícula del vehículo o los nombres de los usuarios involucrados.
- Actualizar la información de una venta.
- Eliminar registros de ventas.

Todas las operaciones se realizan sobre una base de datos MySQL mediante conexiones seguras usando JDBC.

## Características principales

- **Alta de ventas:** Registro detallado con información de usuarios, vehículos, servicios, fecha, hora, estado y pago.
- **Consulta general:** Visualización completa de todas las ventas almacenadas.
- **Búsqueda avanzada:** Capacidad para encontrar ventas utilizando términos parciales en datos relevantes.
- **Actualización:** Modificación de cualquier detalle de la venta.
- **Eliminación:** Eliminación segura de registros específicos.

## Requisitos

- Java 8 o superior.
- MySQL configurado con la estructura de tablas correspondiente.
- Librería JDBC para conexión a MySQL.

## Uso

1. Configurar la conexión a la base de datos en el archivo de configuración.
2. Ejecutar la aplicación y utilizar las funciones para gestionar las ventas del autolavado.
3. Las operaciones de inserción, búsqueda, actualización y eliminación están implementadas para ser invocadas desde la capa lógica o interfaz gráfica.

## Instalación

- Clonar el repositorio.
- Configurar las credenciales de la base de datos.
- Importar el proyecto en un IDE compatible con Java.
- Ejecutar la aplicación.

## Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar el sistema o agregar funcionalidades, por favor abre un issue o realiza un pull request.

## Contacto

Para preguntas o soporte, abre un issue en el repositorio o contacta al autor.

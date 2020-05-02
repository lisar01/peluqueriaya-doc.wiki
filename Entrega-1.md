# Entrega 1

## Nuevas Funcionalidades
* Autocompletar ubicación
* Filtrar por tipo de servicio
* Filtrar por nombre o tipo de peluquero
* Visualizar los servicios del peluquero

## Casos de Uso
![Casos de uso Entrega 1](https://github.com/lisar01/peluqueriaya-doc/blob/master/Casos-de-usos.jpg)

### Autocompletar ubicación
* El usuario ve un icono de cargando cuando se carga la lista de ubicaciones.
* El usuario recibe una alerta si intenta ingresar latitud, longitud o dirección invalida.
* El usuario ve como máximo 6 ubicaciones para autocompletar y todas tienen calle y número de domicilio.

### Filtrar por tipo de servicio
* El usuario tiene en la página de búsqueda iconos con cada tipo de servicio y si lo clickea, verá sólo los peluqueros cercanos que contengan ese tipo de servicio

### Filtrar por nombre o tipo de peluquero
* El usuario tiene en la página de búsqueda un campo de texto y un botón para ejecutar la búsqueda por el nombre o tipo si existe.
* El usuario recibe una alerta si el campo de texto es mayor a 25 caracteres.
* El usuario podrá utilizar un botón de reinicio, por si quiere desechar los filtros aplicados tanto en tipo de servicio como nombre o tipo de peluquero.

### Visualizar los servicios del peluquero
* El usuario posee un botón "Servicios" para visualizar los servicios que ofrece el peluquero en un modal.
* Si el peluquero no posee servicios, se muestra un mensaje predefinido.

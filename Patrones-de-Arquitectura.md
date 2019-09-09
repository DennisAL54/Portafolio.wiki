## Modelo Vista Controlador (MVC)

* El modelo contiene una representación de los datos que contiene el sistema
* La vista contiene la información que se envía al cliente
* El controlador es el intermediario entre el modelo y la vista

### Modelo

* Él accede a la capa de almacenamiento de datos
* Define las reglas de negocio
* Lleva un registro de vistas y controladores
* Notificará a las vistas los cambios que puedan producir en él agentes externos

### Vista

* Recibe los datos del modelo y se los muestra al usuario
* Tiene un registro de controlador asociado
* Puede dar el servicio de Actualización para que sea invocado por el controlador o el modelo

### Controlador

* Recibe los datos de entrada
* Contiene reglas de gestión de eventos
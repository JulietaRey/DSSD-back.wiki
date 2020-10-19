# Servicios en Cloud - segunda entrega DSSD 2020

Sistema de servicios con un deploy en cloud para lanzar protocolos y conocer su estado.

## Tecnologías

* Node.js
* NestJS
* Heroku
* PostgreSQL
* TypeORM

## Corriendo la aplicación

Luego de clonar el repositorio, correr el siguiente comando en consola para instalar dependencias (más info en el readme):

```
npm install
```

Para levantar un contenedor de la aplicación, o simplemente asegurarse que está una instancia activa, podemos utilizar el siguiente comando:

```
heroku ps:scale web=1
```
Donde el número luego de "web" representa la cantidad de dynos. Con 1 es suficiente en este caso. Notar que se necesita el cliente de heroku para poder utilizar este comando.

Ya con la aplicación corriendo, podemos hacer `heroku open` para abrir de forma automática en nuestro navegador por defecto la web donde se encuentra el deploy de la aplicación.

## Probando servicios

La aplicación cuenta con servicios tanto para iniciar protocolos como para pedir su estado. Pero antes deberemos realizar un signup para poder obtener el token de acceso, necesario para corroborar que estamos autorizados para realizar la operación.

### Sign up

Para invocar este servicio, se debe enviar un **POST** a `https://dssd-2020-ytj.herokuapp.com/auth/signup` especificando en el body datos para los campos siguientes:

```
username
password
firstName
lastName
email
```

Luego del correcto envío de la solicitud, ya se podrá realizar el signin.

### Sign in

Para realizar el sign in, se debe enviar un **POST** a `https://dssd-2020-ytj.herokuapp.com/auth/signin` especificando en el body datos para los campos siguientes:
```
username
password
```

La solicitud fallará si no se hizo el sign up previamente. Al hacerla correctamente, veremos en el body de la respuesta el token de acceso, especificado como `accessToken`. Éste deberá ser utilizado para invocar los próximos servicios.

### Iniciar protocolo

Para iniciar un protocolo es necesario enviar una petición por **POST** a `https://dssd-2020-ytj.herokuapp.com/protocol/:id` donde ":id" corresponde al número que identifica al protocolo a ejecutar. Es necesario haber especificado el token de autorización obtenido previamente para realizar esta operación.

#### Consideraciones de esta entrega

En esta entrega no hemos implementado la parte que verifica información real sobre los protocolos existentes, ni matchea con un proceso en particular, por lo que la respuesta que veremos será un simple texto en el body que nos indicará que el protocolo está comenzando o no, dependiendo cómo hayamos hecho el request.

```
/protocol/:id
```
Devolverá un texto "Starting protocol", representando la ejecución exitosa.

```
Agregamos en el body del request, una key llamada "fail", sin importar el value.
```
Devolverá un statusCode 500 y un message indicando que "Hubo un error lanzando el protocolo".

### Consultando el estado de un protocolo

Para consultar el estado de un protocolo es necesario enviar una petición por **GET** a `https://dssd-2020-ytj.herokuapp.com/protocol/:id/status` donde ":id" corresponde al número que identifica al protocolo que se quiere consultar. Es necesario haber especificado el token de autorización obtenido previamente para realizar esta operación.

#### Consideraciones de esta entrega

En esta entrega no hemos implementado una ejecución real de protocolos, por lo que chequear el estado también será algo fictisio. La respuesta que veremos a nuestra petición será un simple texto en el body que nos indicará el estado del protocolo dependiendo cómo hayamos hecho el request.

```
/protocol/:id/status
```
Devolverá un campo estado con texto "en progreso", representando que el protocolo se encuentra en ejecución.

```
Agregamos un parámetro al request, llamado "finished", y ponemos su valor en "1".
```
Devolverá un estado "finalizado" y también veremos otro campo referido al puntaje del protocolo. En este caso veremos que el puntaje es siempre 10.
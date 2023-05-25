![](https://github.com/marta6099/LTAW-Practicas/blob/main/P3/wiki/fotoportadap3.jpg?raw=true)
# INDICE
* [Especificaciones](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#especificaciones)
* [Back-end](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#back-end)
    *  [Servidor](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#servidor)
    *  [Cliente](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#cliente)
* [Front-end](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#front-end)
* [Mejoras](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#mejoras)
* [Manual de usuario](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#manual-de-usuario)
* [Autor](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#autor)
* [Licencia](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-3#licencia)

## Especificaciones
Lo que debemos realizar en esta practica es una aplicación chat, en la que múltiples usuarios puedan hablar entre sí a través del Navegador. Para ello debemos crear un servidor con node.js, al que se conectaran distintos clientes desde los distintos navegadores, o desde el mismo pero en distintas ventanas.
Cada vez que el usuario se conecta al servidor se debe mandar un mensaje de bienvenida: **Bienvenido al chat**, además anunciaremos al resto de usuarios que alguien se ha conectado o en su defecto se ha desconectado.
Debemos usar la biblioteca de socket.io para el intercambio de datos entre el usuario y el cliente. Un mensaje debe ser visible para el resto de usuarios salvo que haga uso de los comandos especiales:
* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá un saludo
* /date: Nos devolverá la fecha
* Cualquier palabra que comience / sera detectada por comando especial y si no se encuentra en la lista anterior nos mostrara el siguiente mensaje: **Comando no valido**
Estos comandos solo serán visibles por el usuario que lo solicita.

## Back end
### Servidor
Dentro del servidor debemos importar las siguientes dependencias:
* http
* express
* colors
* socket.io

Declaramos el puerto donde escucha dicho servidor, en este caso, el puerto 9000. Además, declaramos las variables de los mensaje de respuesta del servidor y del contador de usuario.
Si se conecta un nuevo usuario lo sumará al contador de usuarios y le enviara un mensaje de bienvenida al nuevo usuario y al resto se le mandará el siguiente mensaje: **Un nuevo usuario se ha conectado**, por defecto si este se desconecta, el mensaje que se mandará será: **Un usuario se ha desconectado**

### Cliente
En esta parte hemos obtenido los elementos de la interfaz, declaramos las variables necesarias, como el nombre del usuario que se ha registrado. _**Debe identificarse para poder mandar mensajes**_ 

## Front-End
Formado por los ficheros: 
* Chat.css
* Chat.html

## Mejoras
Como mejoras se han introducido, un css para mejorar la visualización, el registro de usuarios, sonido cada vez que se manda un mensaje.

## Manual de usuario
Para poder chatear debemos seguir los siguientes pasos:
1. Descargarte mi repositorio la carpeta P3 donde se encuentran todos los archivos necesarios para la implementación del chat.
`NOTA: las carpeta wiki no es necesaria descargarla`
2. Antes debemos instalar los siguientes paquetes para ello debemos abrir la terminal e introducir los siguientes comandos:
   * npm i websocket
   * npm i express
   * npm i socket.io
   * npm i colors
3. En ese mismo terminal, ejecutas el siguiente comando: **node chat.js** con esto iniciaremos el servidr de la aplicación chat.
4. Abre un navegador, e introduce la siguiente dirección ip: _http://localhost:9000_
5. Listo ya podrás chatear con quien quieras que este en la misma red.
## Autor
[Marta Garrido Juez](https://github.com/marta6099)

[Practica3](https://github.com/marta6099/LTAW-Practicas/tree/main/P3)
## Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)
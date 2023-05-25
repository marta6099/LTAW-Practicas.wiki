![](https://github.com/marta6099/LTAW-Practicas/blob/main/P4/wiki/fotoportadap4.jpg?raw=true)
# Indice
* [Especificaciones tecnicas](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-4#especificaciones-tenicas)
* [Navegador](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-2#navegador)
* [Manual de usuario](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-2#manual-de-usuario)
* [Mejoras](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-2#mejoras)
* [Autor](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-2#autor)
* [Licencia](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-2#licencia)
## Especificaciones técnicas
Debemos convertir el servidor chat de la práctica anterior, es decir, la práctica p3 en una aplicación nativa con electron. El objetivo será que personas se puedan descargar la app para sus plataformas y así poder ejecutarla y conectarse desde cualquier dispositivo desde su red privada y chatear entre ellos. 
El servidor tiene en su interfaz gráfica donde nos muestra la siguiente información:
* Versión node
* Versión del chrome
* Versión electron
* Número de usuarios conectados
* Dirección IP


Y en la otra parte de la app nos mostrará los mensajes que se están mandando los usuarios, y un botón de prueba para mandar a todos los usuarios.

## MEJORAS
Las mejoras que hemos implementado, nos mostrará más información del servidor:
* Codigo qr
* Arquitectura
* Máquina
* Directorio
## Manual de usuario
Para poder chatear debemos seguir los siguientes pasos:

1. Descargarte mi repositorio la carpeta P4 donde se encuentran todos los archivos necesarios para la implementación del chat. 

NOTA: las carpeta wiki no es necesaria descargarla

Antes debemos instalar los siguientes paquetes para ello debemos abrir la terminal e introducir los siguientes comandos:
 * npm i websocket
 * npm i express
 * npm i socket.io
 * npm i colors
 * npm i electron
 * npm i ip
 * npm i process

3. En ese mismo terminal, ejecutas el siguiente comando: npm start con esto iniciaremos el servidor de la aplicación chat, para poder chatear deberás abrir un navegador y dirigirte a la dirección ip que nos muestra la app electron o escanear el código qr desde cualquier dispositivo
Abre un navegador, e introduce la siguiente dirección ip: http://localhost:9000/
Listo ya podrás chatear con quien quieras que este en la misma red.
## Autor
[Marta Garrido Juez](https://github.com/marta6099)

[Practica 4](https://github.com/marta6099/LTAW-Practicas/tree/main/P4)
## Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)
![](https://github.com/marta6099/LTAW-Practicas/blob/main/P1/wiki/Practica1.jpg?raw=true)
# INDICE
* [Servidor web](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#servidor-web)
* [Navegador](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#navegador)
* [Manual de usuario](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#manual-de-usuario)
* [Mejoras](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#mejoras)
* [Autor](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#autor)
* [Licencia](https://github.com/marta6099/LTAW-Practicas/wiki/Practica-1#licencia)

# Documentación técnica
## Servidor Web
Nuestro servidor web se ha implementado utilizando nodejs. Este servidor se encuentra en el archivo tienda.js. Para este servidor hemos seguido la siguiente estructura:

* Implementación de los módulos: url, http y fs.
* Declararemos el puerto 9000 para que escuche nuestro servidor.
* Tendremos la pagina principal y una pagina de error, que nos saltara si intentamos acceder a una pagina que no esta disponible. Esto esta con fs.readFile.
* El servidor ha sido creado con una función de retro-llamada.
* Activamos el servidor con server.listen(PUERTO).

## Navegador
El front-end de nuestra tienda, es una tienda de zapatos, llamada zapatique, su html, es el correspondiente a tienda.html, que dispone de su propio css, este se encuentra en style.css.
Dentro de la pagina principal, disponemos de tres productos a elegir, botas, deportivas y tacones. Pinchando sobre cualquiera de estos iconos nos desplazara a otra pagina web.
Dentro de la pagina de deportivas, podremos seleccionar de nuevo entre tres marcas, que desplazándonos sobre ellas se harán modo lupa, esto es debido a que dispone de su propio css que así lo muestra. Si seleccionamos cualquiera de estas marcas nos llevará a mostrar el producto donde visualizaremos tres imágenes, una pequeña descripción del producto, su precio y una tabla con las tallas. Además hemos añadido uno botón para volver a la pagina principal o a la selección de marca y un tercer botón que te lleva a una pagina externa donde podrás comparar precios.
En la pagina de Adidas en ved de tres imágenes, nos encontraremos un gif.
En cuanto a las otras paginas, tanto de tacones como de botas lo único que veremos serán cuatro imágenes de distintos productos.

# Manual de usuario
Para poder hacer uso de mi tienda online, deberas seguir los siguientes pasos:
1. Deberás tener instalado nodejs en tu ordenador. Si no es así sigue los siguientes pasos descritos en la siguiente web. [Instalar nodejs](https://nodejs.org/es/download)
2. Descargarte la carpeta P1, la carpeta wiki no es necesario.
3. Abriendo un terminal, ya sea en linux o windows, deberás introducir la siguiente linea: **_node tienda.js _**
4. En ese mismo terminal nos mostrara la siguiente linea:
> Servidor activado. Escuchando en puerto 9000 
5. Puedes abrir cualquier navegador, aunque el mejor para programadores suele ser firefox. En la pestaña de busqueda introduce lo siguiente: _localhost:9000_
6. Una vez introducido estarás dentro de mi tienda, y solo quedará navegar por ella. Encuentras tres productos:
  * Deportivas
  * Tacones
  * Botas
Te adjunto un video de animación para que puedas ver todo lo que se puede hacer en ella.
![](https://github.com/marta6099/LTAW-Practicas/blob/main/P1/wiki/video.gif?raw=true)

## MEJORAS
Hemos añadido css en todas las paginas del HTML, en la inicial aparte del css disponemos de js, en el menú, En cada css le hemos dado estilo a los botones, a las imágenes y a las tablas que aparecen en el HTML.

## Autor
[Marta Garrido Juez](https://github.com/marta6099)

[Practica1](https://github.com/marta6099/LTAW-Practicas/tree/main/P1)
## Licencia
![](https://upload.wikimedia.org/wikipedia/commons/2/2f/CC_BY-SA_3.0.png)

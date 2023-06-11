# ESTRUCTURAS DE DATOS Y ALGORITMOS II, 2022-2023
### Tercer trimestre

<p style="text-align:center;">Javier Bellón Cordobés, David Cobler Gallego, Dídac Casacuberta Santamaría <br>
266933, 268693, 268698 <br>
11/06/2023
</p>

## INTRODUCCIÓN

<p>Para el proyecto de la asignatura hemos hecho como el resto de grupos una red social. En nuestro caso no hemos hecho nada que diferencie a nuestra red social de las demás, al menos en cuanto a metodología, nos hemos centrado en seguir los objetivos, tanto obligatorios como opcionales para obtener el resultado deseado. </p>

<p>Lo que haría a nuestra red social diferente del resto sería la diferencia en cuanto a la experiencia de uso de nuestra red social, esto se debe a que mediante la API de Windows hemos creado una interfaz gráfica sobre la que interactuar, haciendo que no sea necesaria en absoluto la interfaz de comandos. Por el camino hemos encontrado muchos problemas que comentaremos cuando hablemos individualmente de las diferentes partes del proyecto y nos habría gustado haber hecho más cosas pero hemos tenido que conformarnos con el resultado final que hemos entregado, que funciona perfectamente, antes que intentar agregar más funcionalidades que posiblemente rompan la aplicación.</p>

<p>Es importante aclarar que hemos desarrollado en paralelo dos versiones diferentes del proyecto, una para interfaz gráfica y otra para consola. Empezamos haciendo esto para poder tener un respaldo en caso de encontrarnos que fuera muy difícil hacerlo con interfaz gráfica fuera muy difícil y conforme la curva de dificultad se fue reduciendo acabamos usando la versión de terminal principalmente como prototipo para implementar funcionalidades ahí más fácilmente y luego pasarlas a la interfaz gráfica.</p>

<p>Para compilar correctamente la aplicación es necesario utilizar un PC con sistema operativo Windows e instalar previamente la SDK de Windows, la cual se puede descargar desde el siguiente enlace:</p>

<a href="https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/">https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/</a>

## OBJETIVOS DEL PROYECTO



<p>Antes de empezar con la explicación detallada de los objetivos del proyecto queremos aclarar algo que se va a ver mucho conforme expliquemos los puntos y adjuntemos capturas. En la versión de interfaz gráfica que hemos hecho, que es el proyecto principal, no hemos utilizado caracteres o strings de tipo <i>char</i>, sino de tipo <i>wchar_t</i>, la diferencia principal es que mientras los <i>char</i> están codificados en ASCII, los <i>wchar_t</i> están codificados en UTF-16LE (Little Endian) que es la codificación nativa de windows. Este cambio lo hemos hecho para poder representar caracteres que el conjunto ASCII no puede representar como vocales con tildes por poner un ejemplo, ya que vimos que las librerías de WINAPI eran perfectamente compatibles con esta codificación.</p>

<p>Por lo tanto las funciones que normalmente tratan strings tienen un nombre diferente porque es su equivalente para <i>wchar_t</i>, un ejemplo puede ser <i>strcpy</i> que pasa a ser <i>wcscpy</i>. Asimismo la forma de escribir una string de <i>wchar_t</i> cambia añadiéndole una L delante a los caracteres delimitados por comillas.</p>
![L"Información"](https://lh3.googleusercontent.com/-sSFaJlvob_VsCGhinn8GYZQlLGFYRyzEFp1jtdvnJdId_RkIcbX-9pBn-37XpY3c3lTSY94ivcRgQhGrZTNTBJLrL0zXjjeW5h1NxMJQmYS0XL_ODw-0sw2ZQkzNp3ZVc59Jyj_yXc5)
<img href="https://lh3.googleusercontent.com/-sSFaJlvob_VsCGhinn8GYZQlLGFYRyzEFp1jtdvnJdId_RkIcbX-9pBn-37XpY3c3lTSY94ivcRgQhGrZTNTBJLrL0zXjjeW5h1NxMJQmYS0XL_ODw-0sw2ZQkzNp3ZVc59Jyj_yXc5"/>
![](https://cdn.discordapp.com/attachments/1100403141222072330/1117425978474512494/image.png)


<p></p>
<p></p>
<p></p>


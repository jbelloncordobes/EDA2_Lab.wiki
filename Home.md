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

<p>Por lo tanto las funciones que normalmente tratan strings tienen un nombre diferente porque es su equivalente para <i>wchar_t</i>, un ejemplo puede ser <i>strcpy</i> que pasa a ser <i>wcscpy</i>. Asimismo la forma de escribir una string de <i>wchar_t</i> cambia añadiéndole una L delante a los caracteres delimitados por comillas.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/4587dc2f-fda4-4baa-bb62-726c8dde78cc" alt='L"Información"'/></p>

<p>También queremos destacar que hemos tenido que modificar CMakeLists.txt para poder ejecutar el programa. Con esta línea podemos ejecutar aplicaciones con la API de Windows, con unicode y con output por consola respectivamente.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/994cf20b-98ff-4c2b-b305-c952e42e17ed" alt='set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -mwindows -municode -mconsole"'/>
</p>

<p>Hemos tenido muchos problemas con el cmake-build-debug en git, por eso lo hemos excluido del repositorio. Para poder ejecutar el proyecto correctamente después de hacer un pull por primera vez hay que crear en CLion el proyecto de nuevo en el mismo directorio y seleccionar la opción de crear desde archivos existentes.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/56c61a92-bfd8-41f5-94e2-dafbadc3fd91" alt='Create from Existing Sources'/>
</p>

<p>Por último, todos los cambios derivados de programar una interfaz visual se explicarán cuando hablemos del objetivo de la interfaz en detalle, en el resto de objetivos no haremos mucho énfasis en los cambios más que aclarar algunas cosas que no queden claras.</p>

### Objetivos obligatorios alcanzados

<p>Explicaremos los objetivos siguiendo el orden en el que aparecen los objetivos en la guía de prácticas, primero explicaremos nuestra implementación de una o más listas, colas y stacks.
</p>

<p>En la aplicación hemos usado una lista para guardar todos los usuarios registrados.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/1319428d-f43b-4c09-b59e-6783a12298e5" alt='Estructuras UserList y UserNode'/>
</p>

<p>Cuando se carga la aplicación, esta lista se inicializa vacía.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/d696ced8-a0bc-4a6a-bc57-fc7d5836bc98" alt='Inicializando UserList'/>
</p>

<p>Cuando se crean los usuarios se añaden a la lista. Con la función <i>addUser</i> creamos un <i>UserNode</i> en el que metemos el usuario y lo añadimos a la lista, cubriendo así la parte de inserción de datos en la lista
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/73d66d37-6ebf-43f3-8f0d-e2908bb52cd5" alt='función addUser'/>
</p>

<p>Para recoger un usuario de la lista utilizamos la función <i>getUser</i> que a partir de un texto que incluye la id del usuario busca linealmente en la lista y devuelve al usuario, o NULL si no lo encuentra. Recalcamos que el motivo de la estructura del parámetro de entrada usernameid se explicará más detalladamente cuando expliquemos la interfaz de usuario.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/776d306b-be11-4505-ba56-851c8a66ded2" alt='función getUser'/>
</p>

<p>La lista de usuarios fue lo primero que hicimos y tardamos alrededor de una hora en hacer correctamente todos los algoritmos necesarios para gestionarla. Nuestra implementación es muy mejorable y esto se puede notar sobre todo al ver las siguientes estructuras de las que hablaremos en las que habiendo cogido ya práctica hicimos una implementación más limpia y estructurada. Un ejemplo conciso de cómo se podría mejorar es creando una función para inicializar la lista en lugar de hacer la declaración “a mano” al iniciar la aplicación.</p>

<p>
El código relacionado a la lista está en:
<li>headers/users.h: líneas 48-58</li>
<li>sources/users.c: líneas 18-54</li>
</p>
<br>

<p>Seguimos con la pila, el stack que tenemos implementado está completamente ligado a la gestión de los elementos de la interfaz gráfica por lo que tendremos que dejar el “porque” para luego, por ahora explicamos el “como”.</p>

<p>Nuestro Stack tiene una implementación bastante sencilla. La estructura es sencillamente un array y su tamaño.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/2656d26c-4d90-4330-8b9d-9bf448f4af9b" alt='estructura handleStack'/>
</p>

<p>Tenemos una función que devuelve un Stack declarado e inicializado
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/f1362bdf-8d92-4775-a6cb-1ecc5aeb812a" alt='función initHandleStack'/>
</p>

<p>Para agregar elementos al stack, asignamos memoria para acomodar el nuevo elemento en el array y añadimos el nuevo elemento al final.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/99b99ea8-d95a-4d67-a94c-d41faaab66d2" alt='función addHandle'/>
</p>

<p>Con la función <i>popHandle</i> cogemos el último elemento del stack y lo eliminamos a la vez. No hacemos una reasignación de memoria porque sería redundante y podría hacer que el programa fuera más lento, al agregar un nuevo elemento ya se asignará la memoria al tamaño que le toque y se liberaran o sobreescribiran los elementos que el usuario haya eliminado anteriormente.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/db34dae7-9bd1-48a4-9c06-e562969e64a2" alt='función popHandle'/>
</p>

<p>Tardamos unos veinte minutos en implementar toda la lógica perteneciente al stack, una mejoría que podríamos haber hecho es hacer una reasignación de espacio más dinámica en la que el stack siempre crece en tamaño y nunca hace un realloc hacia abajo, esta forma de hacerlo reduciría mucho la cantidad de asignaciones de memoria de un stack cuyo tamaño mínimo nunca baja y siempre puede subir por la forma en la que lo estamos utilizando.</p>

<p>El código relacionado con el stack está en:
<li>headers/handleStack.h: 9-12</li>
<li>sources/handleStack.c: 8-43 (todo el archivo)</li>
</p>

<p>Por último, nuestra cola consiste en los posts que los usuarios escriben en su timeline. Cada usuario tiene su propia cola de Posts.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/3a255fe8-1925-407f-bf80-223e1cfe5e4a" alt='estructuras Post y PostQueue'/>
</p>

<p>Cuando se cree un usuario su <i>PostQueue</i> se inicializará usando la función <i>initQueue</i>
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/20067a2e-5f96-4bf7-b352-5472dd24e1fa" alt='función initQueue'/>
</p>

<p>Para agregar posts utilizamos la función <i>addToQueue</i>, que los agrega al final de la cola
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/e8144477-f3ed-45e2-8b4b-8171841d46b3" alt='función addToQueue'/>
</p>

<p>Para sacar elementos de la cola utilizamos la función <i>dequeue</i>. Esta función devuelve el post en la posición actual del puntero de la cola y mueve el puntero una posición adelante. Debido a la forma de implementar los posts en la interfaz que hemos utilizado no borramos elementos de la cola, si no que tenemos un puntero que indica cual es el elemento que debe devolver la cola.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/5ec4a1aa-7fee-424e-b6c3-89697e31b493" alt='función dequeue'/>
</p>

<p>Necesitamos que nuestras colas de posts sean reutilizables por lo tanto tenemos una función <i>resetQueue</i> que reinicia el valor del puntero.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/34fc0f15-80e9-4ab3-b739-429b503d1b36" alt='función resetQueue'/>
</p>

<p>Toda la lógica de la implementación de la cola nos tomó unos cuarenta y cinco minutos. En esta implementación no creemos que se pueda mejorar nada ya que para el uso que le hemos dado es perfecta además, los pequeños problemas que tuvimos anteriormente con la lista y el stack que los hacía mejorables están corregidos en la implementación de la cola.</p>

<p>Código relacionado:
<li>headers/users.h: 23-33</li>
<li>sources/PostQueue.c: 7-47 (todo el archivo)</li>
</p>
<br>

<p>El siguiente objetivo consiste en utilizar algoritmos de búsqueda. Ya hemos mencionado como en la lista de usuarios buscamos mediante <i>LinearSearch</i> pero podemos poner otro ejemplo en el que utilizamos el mismo algoritmo. 
</p>

<p>Para manejar los amigos y solicitudes de amistad tenemos una estructura que consiste en un array dinámico de usuarios</p>
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/4cdfd75f-3332-4c02-b7a8-8191852a7644" alt='estructura user_array'/>

<p>Hemos implementado una función llamada <i>search_User</i> para buscar un usuario específico por su id en el array.
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/ebeb43aa-5e28-4f4a-a80c-c2d1e5291dd0" alt='función search_User'/>
</p>

<p>También hemos creado una función para eliminar usuarios del array en la que también buscamos linealmente
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/91db3001-8dea-4b6a-b581-560674eb4b89" alt='función remove_from_array'/>
</p>

<p>Debido a la facilidad de implementación de una búsqueda lineal solo tardamos unos quince minutos. Podríamos haber mejorado la implementación de la búsqueda haciendo un <i>BinarySearch</i> ya que ordenar el array no afecta al funcionamiento de la aplicación y habríamos ganado rendimiento a la hora de buscar usuarios en las listas de amigos o peticiones de amistad. Otro aspecto que podríamos haber mejorado es la utilidad de la función <i>search_User</i>, podría devolver directamente el usuario y así ahorrar la implementación de una segunda búsqueda lineal en <i>remove_from_array</i>.</p>

<p>Implementación:
<li>users.h: 18-21</li>
<li>users_arrays.c: 61-93</li>
</p>
<br>

<p>Pasamos a documentar el siguiente objetivo que son los algoritmos de ordenación, hemos utilizado un <i>MergeSort</i> para ordenar el diccionario para contar palabras que hemos implementado. Ordenar un diccionario es una acción muy destructiva y explicaremos el motivo y como lo hemos gestionado más adelante al hablar más en detalle del diccionario. La estructura que tiene nuestro diccionario es un array dinámico de nodos con clave y valor numérico
<br><img src=https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/42cf7cc8-1c87-4eb9-83b0-0450bed03350"" alt='estructuras DictNode y WDict'/>
</p>

<p>En este caso no vamos a adjuntar captura de todo el <i>MergeSort</i>, nos vamos a centrar un poco en las líneas que adaptan el algoritmo a nuestro código. Al hacer la comparación entre los dos diferentes arrays temporales lo que estamos comparando es el valor Count del nodo y el que sea mayor se aplica antes
<br><img src="https://github.com/jbelloncordobes/EDA2_Lab/assets/65515467/f7a59768-3487-4a5d-a573-67b914ca170e" alt='while del MergeSort del diccionario'/>
</p>

<br><img src="" alt=''/>
<p></p>
<p></p>
<p></p>
<p></p>
<p></p>
<p></p>
<p></p>
<p></p>



<br><img src="" alt=''/>

<br><img src="" alt=''/>
<br><img src="" alt=''/>
<br><img src="" alt=''/>
<br><img src="" alt=''/>
<br><img src="" alt=''/>
<br><img src="" alt=''/>
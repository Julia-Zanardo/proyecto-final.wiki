JULPAJULPARAISO PASTELERIA

## Integrante
- **Nombre:** Garcia Cruz Zanardo

## 1. Introducción
En este proyecto se desarrollará Julpajulparaiso, un videojuego de simulación y gestión de tiempo en 2D
ambientado en una pastelería. El jugador asumirá el rol de un repostero encargado de atender clientes y preparar
tortas según los pedidos realizados. Para completar cada pedido deberá recorrer distintas estaciones de trabajo,
donde llevará a cabo la preparación, el horneado, la decoración y la entrega de las tortas. El objetivo será
completar los pedidos con rapidez y precisión para obtener una mayor puntuación y satisfacer a los clientes. La
partida avanzará a lo largo de diferentes días de trabajo, incorporando nuevos desafíos mediante el desbloqueo de
ingredientes, moldes, sabores y decoraciones.

### 1.1 Objetivo
El objetivo de este trabajo es crear un videojuego de simulación de pastelería en 2D y, al mismo tiempo, aplicar los
conocimientos adquiridos sobre Programación Orientada a Objetos y bases de datos SQL en el desarrollo de un
proyecto. Además, se busca aprender a programar, diseñar y construir videojuegos a través del paradigma de
programación orientada a objetos.
El programa se va a desarrollar en lenguaje C# versión 12.0, utilizando el entorno de desarrollo integrado Visual
Studio 2026 y el framework de desarrollo de videojuegos MonoGame versión 3.8.4.1. Asimismo, para la gestión de
la persistencia de datos y el guardado del progreso se utilizará un motor de base de datos relacional local
integrado mediante SQLite. La comunicación con la base de datos se realizará de manera directa mediante
sentencias SQL nativas utilizando el conector relacional nativo de ADO.NET, lo que permitirá un control preciso
sobre las consultas y la estructura de almacenamiento.

### 1.2 Alcance
#### 1.2.1 Alcance mínimo
- Implementar las cinco estaciones fundamentales del juego:
  - **Estación de Órdenes**
  - **Estación de Mezcla**
  - **Estación de Horneado**
  - **Estación de Decoración**
  - **Estación de Entrega y Calificación**

- Permitir completar un ciclo de juego funcional desde la llegada de un cliente hasta la entrega final de su pedido.
- Implementar al menos **3 clientes distintos** con pedidos predeterminados.
- Incorporar un **sistema de tickets visuales** para mostrar la información de cada pedido.
- Permitir seleccionar al menos un **molde de torta** y controlar el tiempo de cocción mediante una mecánica interactiva.
- Implementar una **estación de decoración** que permita colocar coberturas y agregados básicos sobre la torta.
- Desarrollar un **sistema de evaluación** que compare el pedido solicitado con el producto entregado.
- Incorporar un **sistema de puntuación y satisfacción del cliente**.
- Implementar una **progresión mínima de 3 días de juego** con incremento gradual de la dificultad.
- Implementar un **sistema de guardado de progreso** utilizando una base de datos SQLite, que permita almacenar como mínimo:
  - Día alcanzado
  - Dinero acumulado
  - Ingredientes desbloqueados
  - Puntuación
  - Estadísticas básicas de rendimiento
  - Estado de la partida para poder continuarla en una sesión posterior
- Incluir **gráficos 2D funcionales**, controles mediante mouse y efectos de sonido básicos.
- Desarrollar una **pantalla principal**, una **pantalla de juego** y una **pantalla de resultados**.
- Implementar la lógica interna de **abandono del cliente por tiempo de espera** y el **descuento del 20% en la recaudación del día**.

#### 1.2.2 Alcance deseable
- Implementar un mínimo de **10 días de juego** con dificultad progresiva, cada uno con preferencias, patrones de pedido particulares y distintos niveles de tolerancia o velocidad de pérdida de paciencia.
- Desarrollar una **amplia variedad de tortas**, incluyendo diferentes moldes, rellenos, coberturas y decoraciones.
- Implementar un **sistema de puntuación avanzado** que evalúe:
  - La precisión del pedido
  - La calidad del horneado
  - La decoración realizada
  - El tiempo total de preparación
- Incorporar un **sistema económico** que registre las ganancias obtenidas al finalizar cada jornada.
- Implementar **estadísticas detalladas de rendimiento** para que el jugador pueda visualizar su progreso a lo largo de la partida.
- Incluir **música de fondo**, efectos de sonido y animaciones para aumentar la inmersión del jugador.
- Diseñar una **interfaz gráfica atractiva** utilizando Gum, con transiciones visuales entre estaciones y elementos gráficos personalizados.
- Incorporar **diferentes fondos y ambientaciones** para representar la evolución del negocio de pastelería.
- Desarrollar una **pantalla de resultados ampliada** que muestre estadísticas detalladas del rendimiento del jugador, incluyendo:
  - Ganancias acumuladas
  - Tiempo promedio por pedido
  - Porcentaje de precisión
  - Clientes atendidos
  - Evolución entre jornadas

### 1.3 Temas a investigar
#### 1.3.1 Fundamentos de Lenguaje (C#)
- **Propiedades en C#:**  
  A diferencia de *Java*, el lenguaje **C#** cuenta con propiedades de `get` y `set` que ayudan a reducir la cantidad de código.

- **Diferencias entre C# y Java a nivel de código:**  
  Se analizarán las diferencias en la sintaxis y la escritura de código entre ambos lenguajes, centrándose en cómo implementan el paradigma de **Programación Orientada a Objetos**.  
  Se estudiará cómo cambian las estructuras conocidas de *Java* al pasarlas a **C# 12.0**, con foco en:  
  - Declaración de constructores  
  - Propiedades automáticas  
  - Palabras clave para herencia y polimorfismo (*virtual* y *override*) 

#### 1.3.2 El Motor del Juego (MonoGame)
- Qué es MonoGame: Voy a investigar la definición y las características fundamentales de este framework de
desarrollo de código abierto basado en XNA. El estudio lo voy a limitar a comprender su naturaleza como un
conjunto de librerías de clases en C# diseñadas para gestionar los gráficos 2D, el audio y el control de
periféricos.

- Cómo funciona Game1.cs en un proyecto: Voy a investigar la composición y el propósito de esta clase
fundamental dentro de la arquitectura de MonoGame. Me voy a centrar en identificar los componentes internos
que contiene (como el gestor de gráficos GraphicsDeviceManager y el contenedor de renderizado
SpriteBatch) y en comprender para qué se usa.

- Ciclo de vida de Game1.cs (Initialize, LoadContent, Update, Draw): Voy a estudiar el funcionamiento del
Game Loop (bucle de juego) para comprender el rol específico de cada uno de sus métodos principales:
  - Initialize
  - LoadContent
  - Update
  - Draw

#### 1.3.3 Elementos Visuales y Multimedia
- Qué son los Sprites: Voy a investigar qué son y para que se usan. Asimismo, voy a estudiar cómo se van a
aplicar dentro de mi proyecto, utilizándolos para representar visualmente en la pantalla todos los componentes
de la pastelería, tales como los moldes, los ingredientes, las tortas terminadas, los clientes y los fondos de las
estaciones de trabajo.

- Gum como interfaz gráfica de usuario: Estudiar la integración de la herramienta de diseño externo Gum con
el ecosistema de MonoGame. El objetivo es aprender a diseñar de forma visual los menús, los botones de
navegación entre estaciones, los diálogos y los tickets de pedidos, para luego vincularlos eficientemente
mediante código de C#.

- Música y efectos: Investigar las clases Song y SoundEffect de MonoGame. Se busca comprender la gestión
de canales de audio para reproducir la música de fondo de la pastelería en bucle continuo, y la ejecución
inmediata de efectos de sonido secundarios (alertas del horno, clicks de la interfaz o entrega del pedido) para
dar respuesta auditiva a las acciones del jugador.

- Assets: Analizar la naturaleza de los recursos digitales crudos (imágenes .png, audios .wav, fuentes
tipográficas).

- Diseño de interfaces para juegos de gestión: Voy a investigar cuáles son los principios visuales y de
experiencia de usuario específicos para los juegos de pastelería o cocina, y para qué sirve organizar bien los
elementos en pantalla. Me voy a enfocar en entender cómo distribuir de manera clara los tickets de los pedidos
y los botones para cambiar de estación, logrando una pantalla limpia y sin barras de tiempo, para que el juego
sea cómodo y divertido de jugar.

#### 1.3.4 Persistencia de Datos (Guardado de Partida)
- SQLite: Voy a investigar qué es este motor de base de datos y para qué sirve dentro de mi proyecto. El estudio
lo voy a centrar en comprender como utilizarlo para el sistema de almacenamiento que va a guardar de manera
persistente todo el progreso del juego, como el dinero, los días jugados y los ingredientes desbloqueados.

- ADO.NET: Voy a investigar qué es esta tecnología de conectividad de datos nativa de .NET y para qué sirve en
el desarrollo de software. Me voy a enfocar en entender cómo funciona como el puente de comunicación que
me va a permitir conectar el código de C# con la base de datos SQLite para ejecutar las acciones de guardado
y carga de partidas

#### 1.3.5 Diseño y Lógica del Sistema de Base de Datos
- Guardado y carga de partidas: Voy a investigar cómo se diseña la lógica interna de un sistema de
persistencia y para qué sirve estructurar este flujo en un videojuego. El estudio lo voy a centrar en comprender
el momento exacto en el que el código de C# debe activar la transferencia de datos hacia SQLite y cómo
recuperar ese estado al arrancar una nueva sesión para que el jugador continúe desde el inicio del último día
alcanzado.

- Sentencias que se utilizaran:
  - INSERT (Inserción de datos): Se utilizará para registrar una nueva partida en el sistema o guardar un
    nuevo
  - SELECT (Lectura de datos): Se empleará al iniciar el juego o al pasar de nivel para consultar y cargar el
    progreso guardado del usuario en las estaciones de trabajo.
  - UPDATE (Modificación de datos): Se aplicará cada vez que el jugador termine un día de trabajo en la
    pastelería, permitiendo actualizar sus estadísticas actuales, fondos acumulados y recetas o ingredientes
    desbloqueados.

#### 1.3.6 Gestión del Proyecto y Control de Versiones
- Git/GitHub: Voy a investigar qué es este sistema de
control de versiones y la plataforma de alojamiento en la nube, y para qué sirven dentro del desarrollo de
software. El estudio lo voy a centrar en comprender cómo utilizarlos para guardar el historial de cambios del
código, trabajar de forma ordenada y tener un respaldo seguro de todo el proyecto a medida que avanzo. Para
respaldar el código de manera remota y asegurar la integridad del desarrollo frente a cualquier pérdida local,
utilizaré los repositorios de GitHub mediante confirmaciones (commits) y cargas periódicas de ramas
independientes.

- Organización de tareas en Trello: Voy a investigar qué es esta herramienta visual de gestión de proyectos y
para qué sirve al planificar un desarrollo basándose en el método Kanban. Me voy a enfocar en entender cómo
estructurar un tablero con columnas de tareas pendientes, en proceso y terminadas, y cómo utilizar tarjetas y
etiquetas de colores para organizar mis tiempos de programación y diseño, lo que me va a permitir cumplir con
las entregas del colegio.

## 2. Descripción de la propuesta
### 2.1 Jugabilidad general
Julpajulparaiso es un videojuego de simulación en dos dimensiones (2D) que se centra en la gestión del tiempo y
la rapidez mental del jugador. En este juego, el usuario se pone el delantal y toma el rol de un pastelero que acaba
de abrir su propio negocio. La dinámica principal consiste en manejar el día a día de la pastelería: abrir las puertas
por la mañana, recibir a los clientes que van entrando uno detrás de otro de forma ordenada, y cumplir con sus
pedidos antes de que se enojen. El gran desafío del juego no radica únicamente en elaborar las recetas con
precisión, sino saber organizarse con el tiempo y los recursos para que ningún cliente espere de más, ya que si la
paciencia de la gente llega a cero, se marcharán de la tienda y eso perjudicará directamente la economía y la
reputación del negocio.

A lo largo de cada jornada de trabajo, el jugador tendrá que encargarse de todo el proceso de elaboración de cada
torta, desde que el cliente hace el pedido en el mostrador hasta que el producto terminado se coloca en la bandeja
de entrega. La partida está diseñada para avanzar día por día a través de un calendario interno, y la dificultad irá
subiendo de forma gradual. Esto significa que cada mañana que comience será un reto nuevo: los clientes vendrán
más apurados, las combinaciones de las tortas serán mucho más enredadas y exigentes, y el ritmo de la cocina se
volverá mucho más frenético. Al finalizar la jornada laboral, la pastelería cerrará sus puertas al público, momento
en el cual el juego hará un balance completo para mostrar los resultados del día y guardar el progreso.

### 2.2 Estaciones de trabajo
Para que el proceso de cocina sea ordenado y no se vuelva un caos, diseñé toda la pastelería dividida en cinco
estaciones de trabajo bien diferenciadas y separadas en pantallas independientes. Programaré el sistema para que
el jugador no vea toda la cocina junta, sino que tenga que ir navegando de una pantalla a otra usando los botones
de la interfaz según el paso de la receta que necesite realizar. La primera pantalla que va a encontrar es la
Estación de Órdenes, que funciona como el mostrador de atención al público. Aquí es donde los clientes entran,
esperan en fila a ser atendidos y hacen sus pedidos, y es donde el jugador recibe el ticket con todos los detalles de
lo que tiene que cocinar; todo esto mientras el juego calcula internamente su tiempo de espera.

Una vez que el usuario tiene el ticket en mano, debe cambiarse a la Estación de Mezcla. En este sector ubiqué las
estanterías con los diferentes moldes y los tazones con los sabores de masa base; el objetivo aquí es seleccionar
el recipiente correcto y volcar los ingredientes en el orden exacto. El siguiente paso ocurre en la Estación de
Horneado, una zona equipada con los hornos donde se introduce la mezcla cruda. Aquí la jugabilidad cambia, ya
que diseñé un temporizador visual al cual el usuario debe prestar máxima atención si se saca la masa antes de
tiempo quedará cruda, y si se pasa un solo segundo, la torta se quemará por completo, obligando a empezar de
nuevo mientras el tiempo interno del cliente sigue corriendo.

Luego, el jugador debe pasar a la Estación de Decoración, que es el sector creativo donde se arman las capas, se
untan los rellenos, se vierte la cobertura de colores y se acomodan los toppings decorativos de forma prolija. Por
último, implementé de forma independiente la Estación de Entrega y Calificación. En esta pantalla final es donde el
jugador presenta el plato terminado al cliente antes de que se le agote la paciencia interna; en ese mismo instante,
el software activa el sistema de evaluación automática que compara la torta con el ticket original para calcular el
porcentaje de satisfacción, otorgar los puntos y sumar las ganancias del día.

### 2.3 Pedidos y tickets
Cada vez que un cliente se acerca al mostrador de la pastelería en la estación de órdenes, el juego genera
automáticamente un ticket físico o un cartel visual en el costado de la pantalla. Este elemento es la pieza clave de
toda la jugabilidad, ya que funciona como la guía de instrucciones que el jugador debe mirar en todo momento
mientras se mueve por las distintas estaciones de la cocina. En el ticket se dibuja y se detalla con absolutaprecisión la estructura exacta de la torta que el cliente quiere comprar, especificando cada una de las capas que componen el postre.

Una orden completa incluye variables muy específicas que el jugador no puede alterar si quiere una buena
calificación. El ticket mostrará qué tipo de molde se debe usar, de qué sabor tiene que ser el bizcochuelo, qué
relleno lleva en el medio, de qué color o sabor es la cobertura que la baña y, por último, qué golosinas o
decoraciones superiores hay que ponerle y en qué posición.Además de los ingredientes, cada pedido tiene
asociado un temporizador interno que mide la paciencia del cliente en tiempo real. Como esta medición no se
muestra en pantalla, el jugador no sabe el tiempo exacto que le queda, lo que aumenta la intriga y la adrenalina. Si
tarda mucho en pasar de una estación a otra o se confunde de ingrediente, este contador interno llegará a su
límite, provocando que el cliente se canse y se vaya de la pastelería dejando la orden plantada a mitad de camino.

### 2.4 Progresión de ingredientes
Cuando el jugador inicia su partida por primera vez en esta versión inicial del juego, la pastelería será un negocio
pequeño y contará únicamente con una variedad muy básica y limitada de opciones en sus estanterías. Al
principio, solo se tendrá acceso a un molde clásico de forma redonda, masas de sabores tradicionales como
vainilla o chocolate, rellenos simples como dulce de leche y decoraciones muy básicas. Este inicio con pocas
herramientas está pensado a propósito para que cualquier usuario pueda aprender a usar los controles, entender
cómo viajar entre las estaciones y acostumbrarse al ritmo del juego sin sentirse abrumado por tantas opciones.

Sin embargo, a medida que el jugador completa exitosamente los días de trabajo y acumula ganancias en la caja
registradora, el sistema de progresión del juego empezará a activarse de forma automática para las siguientes
jornadas. Con el dinero ganado, el juego irá desbloqueando nuevos ingredientes y herramientas que aparecerán
disponibles al empezar un nuevo día. De esta manera, el menú de la pastelería se irá agrandando y se sumarán
cosas nuevas como moldes con formas geométricas especiales (por ejemplo, de corazón o cuadrados), sabores
de bizcochuelo más exóticos, rellenos de frutas y una gran variedad de toppings coloridos, lo que hará que las
estaciones de mezcla y decoración se vuelvan mucho más desafiantes y divertidas.

### 2.5 Puntuación y satisfacción
El éxito definitivo de la pastelería y la posibilidad de seguir creciendo dependen al cien por ciento de qué tan bien
se atienda a la gente en cada jornada. En el momento exacto en que el jugador le entrega la torta terminada al
cliente en el mostrador, el sistema del juego activa un mecanismo de evaluación automática. Este programa
analiza el producto final que armó el jugador en las estaciones y lo compara paso por paso con el ticket original del
pedido, calculando al instante un porcentaje de satisfacción basado en tres puntos: la exactitud de los ingredientes
elegidos, la prolijidad al colocar las decoraciones y el punto justo de cocción en el horno.

Si el jugador hizo todo al pie de la letra y entregó la torta rápido antes de que se agote el tiempo interno, la
satisfacción del cliente será máxima. Esto hará que el cliente pague el precio completo del producto, deje una
buena cantidad de monedas extra como propina y otorgue una puntuación altísima para el récord del jugador. Por
el contrario, si el jugador se equivocó de sabor, si la decoración quedó torcida, si el bizcochuelo se quemó o si hizo
esperar tanto al cliente que casi se le agota la paciencia, la insatisfacción se notará enseguida: el cliente pagará
mucho menos dinero, no dejará propina, se quejará y la puntuación del día bajará drásticamente, afectando las
estadísticas históricas del negocio. La peor penalización ocurre si el jugador se demora tanto que el contador
invisible de espera llega a cero: en ese caso, el cliente se va enojado de la pastelería dejando la orden plantada y
el negocio sufrirá una penalización automática del 20% por cliente que se vaya sobre el total de todo el dinero
recaudado durante ese día de trabajo, lo que arruinará por completo las ganancias de la jornada.

### 2.6 Guardado de partida
La administración, el control y el almacenamiento seguro de todo lo que el jugador consiga en la pastelería se
gestionarán a través de un sistema de guardado automático que se conecta con una base de datos local instalada
dentro de la misma computadora. Este sistema se encarga de vigilar y registrar de forma permanente los datos
más importantes del progreso, como el número exacto del último día que se logró completar, la cantidad total de
dinero que hay acumulada en la caja y el listado detallado de todos los ingredientes y moldes nuevos que ya se
hayan desbloqueado.

Para respetar el estilo de los juegos de gestión clásicos, el proceso de guardado se ejecuta bajo una regla muy
estricta: el juego solo guardará los datos de manera automática al finalizar por completo cada jornada laboral, justo
después de que aparezca la pantalla con las calificaciones y las ganancias de ese día. No existirá ningún botón de
guardado manual dentro de los menús ni se guardará nada si el usuario decide cerrar el juego de golpe. Esto
significa que si el jugador está a mitad de un día de trabajo y decide salir del programa por cualquier motivo,
perderá todo lo que haya hecho en esa jornada específica y, cuando vuelva a abrir el juego, tendrá que comenzar
ese mismo día desde cero.

### 2.7 Controles
El esquema de control de Julpajulparaiso lo pensé y lo diseñé para que sea lo más intuitivo, directo y fácil de usar
posible, permitiendo que el usuario juegue a máxima velocidad para evitar que los clientes se cansen y se vayan.
El periférico principal y exclusivo que voy a integrar para interactuar con el videojuego será el mouse de la
computadora, descartando por completo el uso de atajos o comandos en el teclado. Esta decisión la tomé para
asegurar que el jugador se concentre puramente en la pantalla y pueda resolver todo con una sola mano,
manteniendo una experiencia de juego ágil y dinámica.

Para moverse por la pastelería, programaré el sistema para que el usuario cambie de estación seleccionando y
haciendo clics simples sobre los botones de navegación que voy a dejar siempre visibles en la interfaz gráfica. Al
clickear estos botones, la pantalla cambiará instantáneamente para llevar al pastelero a la zona que necesite. En el
caso de los tickets de los pedidos, decidí que no requerirán clics para ser consultados; los voy a mostrar de forma
fija en un costado de la pantalla como una guía visual constante para que el jugador pueda mirar la receta en
tiempo real mientras trabaja, sin perder valiosos segundos interactuando con ellos.

Dentro de las estaciones de cocina (mezcla, horneado y decoración), la jugabilidad la voy a estructurar mediante la
mecánica de hacer clic, mantener presionado y arrastrar elementos en la pantalla (el clásico sistema de "drag and
drop"). Con esta acción voy a simular las tareas reales: el usuario tendrá que hacer clic sobre un tazón de masa
para arrastrarlo y volcarlo dentro del molde, o mantener presionado un topping para acomodarlo arriba de la torta.
Finalmente, para confirmar la entrega del pedido una vez terminado, diseñé el flujo para que el jugador solo deba
arrastrar la torta final desde la mesa de decoración y soltarla directamente sobre el mostrador donde está
esperando el cliente, activando así la evaluación de la jornada.

### 2.8 Gráficos o bocetos
El apartado visual del videojuego adoptará un estilo gráfico en dos dimensiones (2D) que se caracteriza por ser
muy colorido, llamativo y amigable, fuertemente inspirado en los juegos clásicos de cocina de navegador web con
los que muchos crecimos. Toda la interfaz del juego estará organizada de una manera súper limpia y prolija,
acomodando los medidores de paciencia de los clientes, el dinero actual del negocio y los tickets de las órdenes en
los bordes de la pantalla, asegurando que estos elementos visuales siempre estén a la vista pero sin molestar ni
tapar las mesas de trabajo de la cocina.
A continuación, se presentan los bocetos iniciales y los dibujos conceptuales que sirven para mostrar cómo se
estructurará la distribución visual del juego. Estos diagramas en papel ilustran la disposición propuesta para las
pantallas principales, permitiendo entender cómo se verá el mostrador de atención al público donde se reciben los
pedidos y cómo estará organizada la mesa de trabajo en la estación de decoración al momento de agregar los
ingredientes finales:

## 3. Bocetos del videojuego
### 3.1.1 Estación de Órdenes
![Estacion Ordenes](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Estacion%20Ordenes.png?raw=true)
### 3.1.2 Estación de Mezcla
![Estacion Mezcla](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Estacion%20Mezcla.png?raw=true)
### 3.1.3 Estación de Horneado
![Estacion Horneado](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Estacion%20Horneado.png?raw=true)
### 3.1.4 Estación de Decoración
![Estacion Decoracion](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Estacion%20Decoracion.png?raw=true)
### 3.1.5 Estación de Entrega y Calificación / Resultados
![Estacion Entregas](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Estacion%20Entregas.png?raw=true)
### 3.1.6 Ticket Visual
![Tickets](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Tickets.png?raw=true)
### 3.1.7 Clientes
![Clientes](https://github.com/Julia-Zanardo/proyecto-final/blob/main/images/Clientes.png?raw=true)

### 3.2.1 Identidad visual, maquetas e inspiración de las estaciones
El apartado visual del videojuego Julpajulparaiso adoptará un estilo gráfico en dos dimensiones caracterizado por
ser sumamente colorido, llamativo y amigable para el usuario. Tanto la interfaz gráfica general como la distribución
espacial de la cocina por pantallas independientes y las mecánicas del sistema de producción están directamente
inspiradas en la célebre saga clásica de videojuegos de navegador Papa Louie, desarrollada originalmente por la
empresa Flipline Studios.

El primero de estos recursos se ubica en el apartado 3.1.1 para la Estación de Órdenes, el cual representa de
forma precisa el mostrador principal de atención al público donde ingresan los clientes en fila, el menú del
establecimiento, los carteles decorativos del local y el frasco destinado a la recolección de las propinas de la
jornada. Este recurso consiste en una maqueta o imagen conceptual generada mediante herramientas de
Inteligencia Artificial de tipo generativa de imágenes y se utiliza en el proyecto únicamente como una idea visual
base y una guía estética de colores para el desarrollo posterior de los escenarios. No constituirá un recurso final
para el software, pero posee un alto valor explicativo ya que ayuda a entender la distribución espacial limpia del
local, la estética en tonos pastel orientada a la gama de los rosas y los límites físicos exactos donde se ubicarán
posteriormente los elementos fijos de la interfaz de usuario en la pantalla de MonoGame.

A continuación, en el apartado 3.1.2 para la Estación de Mezcla, se introduce un prototipo visual que representa
detalladamente la mesa de trabajo que contiene el tazón central para verter la masa base, el botón interactivo de
navegación de pantalla y los dispensadores de los diferentes sabores e ingredientes. Este gráfico constituye una
referencia visual extraída del videojuego para dispositivos móviles Papa's Freezeria To Go, la cual fue recopilada
con fines estrictamente académicos para conformar una maqueta compuesta a partir del set de assets de sabores
disponible de forma pública en el repositorio en línea de The Spriters Resource. Su uso en el proyecto funciona de
manera exclusiva como una referencia de diseño técnico y lógica de interfaz, lo que significa que los recursos
gráficos finales serán ilustrados a mano de forma independiente y programados desde cero en C#. El valor
explicativo de esta imagen radica en que ilustra el funcionamiento mecánico de la estación, demostrando que el
tazón central recibirá las masas mediante la acción del mouse utilizando el mecanismo de arrastrar y soltar.

De igual manera, se presenta el gráfico en el apartado 3.1.3 para la Estación de Horneado, el cual representa la
fila de hornos de cocción industriales equipados con sus respectivos paneles y pantallas led de control de tiempo.
Este recurso es un boceto conceptual que sirve como una idea visual de referencia cuyo uso en el proyecto tiene el
propósito de inspirar el modelado de la interfaz gráfica de usuario. El recurso final adaptará este panel técnico para
mostrar un indicador gráfico simple sobre la puerta de cada horno dentro del motor de juego. Su valor explicativo
es fundamental para comprender la lógica de procesamiento paralelo, permitiendo visualizar de manera directa
qué horno está libre u ocupado y ayudando a diseñar la lógica de programación detrás del temporizador de cocción
para evitar matemáticamente que la torta quede cruda o se queme.

Para la Estación de Decoración, incluida en el apartado 3.1.4, se incorpora la maqueta de la mesa de coberturas
que representa la estación creativa de trabajo donde el jugador tiene a su disposición los diferentes tachos
interactivos dispuestos de manera ordenada en la pantalla. Este recurso es una referencia visual académica
tomada de la hoja de assets de toppings del juego Papa's Freezeria To Go y consultada externamente en el sitio
web de The Spriters Resource, utilizándose en la presente propuesta como una guía técnica para estructurar la
interfaz de selección en los bordes superiores de la pantalla. Su valor explicativo ayuda a comprender cómo se
dispondrán los contenedores para que el jugador aplique colisiones de pantalla precisas mediante el cursor del
mouse y pueda decorar las preparaciones de forma interactiva.

Por otra parte, el documento incorpora en el apartado 3.1.5 el esquema para la Estación de Entrega y Calificación /
Resultados, el cual establece la distribución conceptual de la pantalla final que representa el balance de caja, el
desglose del porcentaje de satisfacción diaria obtenido y las estadísticas generales de rendimiento de la jornada
laboral antes de proceder al guardado automático de la partida. Este recurso es un boceto estructural en limpio que
funciona como una maqueta de interfaz y su uso en el proyecto es obligatorio para la posterior construcción
algorítmica de la pantalla de cierre de cada día de juego. El valor explicativo de esta sección ayuda a entender
cómo se mostrará gráficamente al jugador los tres ejes evaluados por el software, que abarcan la exactitud de los
ingredientes, la prolijidad de los toppings colocados y el punto exacto de horneado, además de plasmar
visualmente la aplicación de la penalización matemática del veinte por ciento en la recaudación si un cliente
abandonó la partida por falta de paciencia.

Asimismo, en el apartado 3.1.6 para el Ticket Visual, se detalla la anatomía de la orden que representa el cartel
físico con la receta milimétrica encargada por el cliente en el mostrador. Este tipo de recurso es una referencia
académica de interfaz externa obtenida a partir de los assets de interfaz de Papa's Freezeria To Go en la
plataforma de The Spriters Resource, y su uso en el proyecto servirá como guía visual de diseño para programar
de manera adaptativa el ticket utilizando la herramienta de diseño de interfaces Gum vinculada de forma directa a
MonoGame. El valor explicativo de esta gráfica permite visualizar cómo se estructurará el ticket fijo en los laterales
de la pantalla, mostrando de forma gráfica el molde, el sabor del bizcochuelo, las capas de relleno y la posición
exacta de los agregados superiores.

Finalmente, en el apartado 3.1.7 para los Clientes, se añade la guía de estilo y proporciones que representa el
estilo bidimensional y las características anatómicas amigables que deben poseer los sujetos en la fila de espera.
Este recurso es una referencia visual basada en los assets del juego Papa's Pizzeriatogo de Flipline Studios y se
utiliza en el proyecto únicamente como un concepto y guía de diseño artístico académico, dado que los personajes
finales de Julpajulparaiso contarán con sprites propios diseñados de forma independiente. Su valor explicativo
ilustra el tipo de estética amigable en dos dimensiones que se busca alcanzar para mantener una coherencia
visual limpia en la pantalla principal de atención y recepción del público.

## 4. Sistema de Persistencia de Datos
El diseño del sistema de persistencia de datos para el videojuego Julpajulparaiso se estructurará formalmente
mediante el uso del motor de base de datos relacional local SQLite. Para establecer la comunicación entre la lógica
del juego desarrollada en C# y este motor de almacenamiento, se utilizará la tecnología de conectividad de datos
ADO.NET. A través de este puente, se ejecutarán sentencias SQL nativas que aseguren un control preciso, directo
y eficiente sobre las consultas, optimizando la velocidad de respuesta al registrar o recuperar la información del
progreso del usuario.

En lo que respecta a la dinámica de guardado, el sistema operará bajo una política de automatización estricta que
procesará los datos en el disco local únicamente al finalizar cada jornada de trabajo, una vez que se hayan
completado y evaluado todos los pedidos del día. Como consecuencia de este diseño enfocado en la gestión por
días, se prescindirá por completo de opciones de guardado manual por parte del usuario. Tampoco se realizarán
escrituras en la base de datos si el jugador decide abandonar la sesión de juego en medio de un día laboral,
obligándolo a completar la jornada para asegurar su avance.

Al iniciar una nueva sesión desde el menú principal, el programa ejecutará una rutina de verificación para
comprobar la existencia de registros previos en el archivo de base de datos local. En caso de hallar una partida
guardada, el sistema recuperará el estado de las variables y ofrecerá al usuario la posibilidad de continuar su
progreso exactamente desde el inicio del último día alcanzado, evitando así cualquier pérdida de avance entre
sesiones de juego.

Los datos específicos seleccionados para ser almacenados de forma persistente comprenden el número de la
última jornada laboral completada, el saldo total del dinero acumulado por la pastelería y el listado de los
ingredientes que ya han sido desbloqueados por el jugador. Asimismo, se registrará la cantidad total de pedidos
atendidos, las puntuaciones históricas obtenidas, el nivel promedio de satisfacción de los clientes y las estadísticas
básicas de rendimiento comercial.

Para organizar toda esta información de manera lógica y normalizada, el modelo de datos inicial del proyecto se
implementará mediante un conjunto de tablas relacionales jerárquicas e interconectadas. Inicialmente, se prevé
que estas estructuras sean las tablas Partida, IngredientesDesbloqueados, Pedidos, ResultadosDiarios y
Estadisticas. Esta división de entidades permitirá mantener el orden del sistema de guardado y otorgará una
escalabilidad fluida ante futuros cambios o ampliaciones en el diseño del juego.

## 5. Condición de victoria y derrota
La condición para ganar el juego en su versión inicial es lograr pasar los tres días de trabajo completos. Las
jornadas no terminan porque se acabe el tiempo en un reloj, sino que el día se cierra únicamente cuando se
cocinaron, decoraron y entregaron todos los pedidos de los clientes que tocaron esa vez. De esta manera, el juego
te exige ponerte en el rol del pastelero y cumplir con todo el proceso de la cocina.
A medida que avanzan los días en el calendario del juego, las cosas se van poniendo un poco más difíciles. El
jugador se va a encontrar con que las recetas de las tortas se vuelven más complejas y, al mismo tiempo, van a
llegar más clientes juntos a la pastelería, por lo que va a tener que organizarse mejor para atender a varios a la
vez.
A diferencia de los juegos comunes, en este desarrollo no existe una condición de pérdida definitiva ni va a
aparecer un cartel de "Game Over" que te obligue a empezar todo desde cero. Esta decisión se tomó porque el
juego busca que el usuario se divierta intentando mejorar su puntaje en lugar de frustrarse por haber fallado. Por
eso, aunque te equivoques en la cocina, el juego te permite seguir adelante para que puedas conocer todo el
contenido y avanzar a los siguientes días sin trabas.

Sin embargo, que no se pueda perder de forma definitiva no significa que todo dé igual. Al terminar cada día de
trabajo, el sistema analiza detalladamente cómo cocinó el jugador teniendo en cuenta si usó los ingredientes
correctos, si la torta quedó en su punto justo dentro del horno (ni cruda ni quemada) y si las decoraciones se
colocaron de forma prolija. También se medirá internamente el tiempo que esperó cada persona para calcular su
satisfacción, transformando todo este rendimiento en un puntaje final y en dinero para el negocio. La penalización
más grave ocurre si el contador invisible de espera de un cliente llega a cero; en ese caso, el cliente se irá enojado
de la pastelería dejando la orden plantada, lo que activará un castigo automático que le restará un 20% a todo el
dinero total que el jugador haya recaudado durante esa jornada laboral.

## 6. Tácticas de trabajo
Para llevar a cabo el desarrollo de Julpajulparaiso de manera organizada y eficiente, estructuré el trabajo de forma
individual estableciendo una serie de etapas secuenciales que me permitirán avanzar paso a paso y cumplir con
los tiempos de entrega. Aunque el proyecto sea propio, aplicaré metodologías de desarrollo de software para
asegurar que cada componente funcione correctamente antes de pasar al siguiente, dividiendo la construcción del
videojuego en las siguientes fases cronológicas:

### 6.1 Configuración del entorno y base
Crearé el proyecto base estructurado en lenguaje C# vinculando todas las librerías necesarias del framework de
MonoGame. En esta primera instancia, me enfocaré en configurar correctamente la ventana inicial del juego,
definiendo la resolución de pantalla adecuada en píxeles y asegurando que la tasa de refresco sea fluida para que
los componentes gráficos se ejecuten sin problemas desde el primer momento.

### 6.2 Modelado de clases del juego
Diseñaré y programaré la estructura de las clases principales en C# que le darán vida a los objetos del software de
forma puramente lógica. Mi estudio se centrará en crear la clase Torta (con propiedades para los moldes, masas,
rellenos y toppings), la clase Cliente (con variables para su ID y su temporizador interno de paciencia) y la clase
Ticket para almacenar las combinaciones requeridas, abstrayendo todas las reglas del negocio en código puro
antes de dibujar cualquier elemento en pantalla.

### 6.3 Clases de base de datos y persistencia
Desarrollaré las clases encargadas de conectarse con el motor local SQLite utilizando la tecnología de ADO.NET.
Me enfocaré en escribir los métodos de la clase que ejecutará las consultas para guardar los datos (dinero total,
día alcanzado e ingredientes desbloqueados) y las funciones para cargar la partida al iniciar, asegurando que la
gestión de la información esté lista de fondo antes de integrarla con las pantallas del juego.

### 6.4 Interfaz de usuario y navegación principal
Diseñaré el menú de inicio y el armazón visual general de las pantallas de la pastelería. Mi desarrollo se centrará
en escribir la lógica del código para captar las coordenadas del mouse en base a las clases previas, permitiendo
que el usuario pueda saltar de forma instantánea entre las cinco estaciones de trabajo del negocio simplemente
haciendo clics en los botones laterales de navegación que programaré en los bordes de la pantalla.

### 6.5 Mecánicas de la Estación de Órdenes
Programaré la primera estación del recorrido, que será el sector donde se gestiona el flujo de personas en el local.
Me enfocaré en cruzar la clase cliente y la clase ticket con la pantalla visual, controlando la llegada secuencial de
los comensales y logrando que los tickets aparezcan dibujados de forma fija a un costado como guía visual
constante mientras el contador invisible de paciencia corre por detrás.

### 6.6 Ciclo de producción culinaria en estaciones
Implementaré de manera consecutiva el funcionamiento lógico y gráfico de las tres estaciones centrales de cocina.
Primero programaré la Estación de Mezcla vinculando los clics del mouse con la clase de ingredientes; luego
pasaré a la Estación de Horneado, donde me enfocaré en la configuración matemática del temporizador que
medirá el punto de cocción; y finalizaré con la Estación de Decoración, programando las colisiones de pantalla
para colocar las coberturas y los toppings mediante el mecanismo de arrastrar y soltar.

### 6.7 Estación de Entrega, Calificación y Multimedia
Desarrollaré por completo la Estación de Entrega y Calificación junto con la rutina que realiza el balance de cada
día y la carga de recursos digitales. Me voy a enfocar en crear el algoritmo que compara físicamente la torta
armada con el ticket original para calcular el dinero ganado, programaré el calendario para avanzar de día, e
incorporaré los sprites finales en 2D, la música ambiente en bucle y los efectos de sonido para darle calidad
multimedia a la entrega.

### 6.8 Fase de pruebas (Testing)
Llevaré a cabo un período de pruebas intensivas jugando múltiples partidas completas para detectar y corregir
cualquier error o falla en las líneas de código (bugs). Mi objetivo principal en esta fase final, una vez terminadas
todas las clases y pantallas, será calibrar con precisión el reloj invisible que maneja la paciencia de los clientes y
verificar de forma estricta que la base de datos aplique correctamente la penalización del 20% en la recaudación
cada vez que un cliente abandone el establecimiento por esperar demasiado.

Para respaldar el código ante cualquier inconveniente técnico y mantener un historial seguro de las versiones del
software, utilizaré de forma obligatoria la herramienta Git junto con la plataforma en la nube GitHub, realizando
cargas constantes (commits) a medida que complete cada etapa. Asimismo, para gestionar el tiempo y no
colgarme con las entregas del proyecto, organizaré el listado de tareas pendientes, en proceso y terminadas de
manera puramente visual a través de un tablero en la plataforma Trello, utilizando etiquetas de colores para
diferenciar las tareas de programación, el diseño de la base de datos SQL y la recolección de recursos multimedia.

### 6.9 Gestion de Versiones y Respaldo de Código
Configuraré el repositorio local con Git y lo vincularé con la plataforma GitHub. Me enfocaré en realizar
confirmaciones de cambios (commits) al finalizar la programación de cada estación de trabajo y cada lógica de la
base de datos relacional. Para respaldar el código de forma segura en la nube y mantener un historial de versiones
estructurado, utilizaré las herramientas de control remoto, evitando la pérdida de archivos ante fallas del sistema o
errores críticos en la compilación del framework MonoGame.

## 7. Aportes
El desarrollo del videojuego Julpajulparaiso ofrece varias ideas importantes tanto en la forma de jugar como en la
tecnología que se usa para crearlo. En primer lugar, el proyecto se diferencia de los juegos de la saga Papa Louie
y de otros juegos parecidos porque tiene una ambientación propia de pastelería con dibujos y colores pensados
desde cero. En vez de copiar imágenes de internet, el juego propone un estilo visual con tonos pastel que hace
que sea más lindo y llamativo a la vista. Además, el juego funciona a través de un sistema de días. A medida que
el jugador pasa de jornada, se van desbloqueando nuevos ingredientes poco a poco. Esto hace que el juego no se
vuelva aburrido, se vuelva un poco más difícil con cada nivel y ayude al jugador a entrenar su rapidez, su
capacidad de organizarse y su memoria visual para acordarse de los pedidos de los clientes.

En cuanto a las mecánicas de juego, la gran diferencia es que la cocina está dividida en pantallas o estaciones de
trabajo que están conectadas entre sí. El jugador tiene que seguir un orden obligatorio: atender al cliente, mezclar
la masa, hornear en el punto justo y decorar la torta antes de entregarla. A diferencia de otros juegos donde
cocinar es solo apretar un botón, en Julpajulparaiso el sistema evalúa de forma estricta: que se ponga la cantidad
exacta de ingredientes, que la torta no se pase de tiempo en el horno (evitando que quede cruda o se queme) y
que los decorados y coberturas queden bien ubicados y prolijos en la pantalla.

Por último, en la parte de programación, este proyecto sirve para aprender a programar de una manera diferente.
Al usar el lenguaje C# con la herramienta MonoGame, no se depende de programas automáticos ni de los
sistemas tradicionales basados en Java. Esto obliga a crear las reglas del juego, los movimientos de las imágenes
y los choques en la pantalla de una forma más artesanal y controlada. A esto se suma el uso de una herramienta
llamada Gum, que sirve para diseñar y acomodar los botones y los textos en la pantalla de forma rápida y prolija.
Por último, se usa una base de datos llamada SQLite, que sirve para guardar de forma segura el progreso del
jugador al final de cada día, las puntuaciones más altas y las partidas, asegurando que el juego funcione rápido y
no pierda los datos guardados.
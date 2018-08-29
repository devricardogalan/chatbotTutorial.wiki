
## - ¿Qué es un agente de DialogFlow?

El agente, en esencia, es un bot. Pueden pensar el agente como un niño, al que hay que enseñarle como comunicarse. Por lo tanto, es nuestra responsabilidad el crear la personalidad del bot, su entendimiento y cómo son sus respuestas.

## - Creemos nuestro propio Agente

Entren a https://dialogflow.com/

En Sign Up For Free pueden acceder con su cuenta Google. Sino tienen una cuenta Google, deberán de crearse alguna antes de proseguir.

![imagen1](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto1.jpg)

Una vez dentro podemos crear nuestro agente en la siguiente opción.

![imagen2](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto2.jpg)

Nuestro Bot será llamado ChatBot-Curso, pondremos también el idioma el cuál será español y nuestra Zona horaria.  De ésta manera ya tenemos a nuestro Bot creado. Ahora hagamos que nuestro Bot nos salude de vuelta.
Por ahora, nuestro Bot no sabe como responder al input de nuestro usuario. Así que, primero vamos a darle un poco de personalidad y hagamos que nos responda hola y se presente. 

Hacemos click en el Default Welcome Intent.

![imagen3](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto3.jpg)

Próximamente cubriremos los Intents, Training phrases y Responses así que hagan como si no existiesen, por ahora síganme.
Agreguemos Hola o un ¿Todo bien?, colocándolas como respuestas y presionando enter una después de otra.

![imagen4](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto4.jpg)

Ahora tal cual, como hicimos con nuestras Training phrases, pondremos respuestas que serán usadas por el bot de manera random, sin embargo, es buena practica hacerle saber al usuario que se está comunicando con un bot y cuál es el alcance de nuestro bot. Por esto podemos poner algo así. 

![imagen5](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto5.jpg)

Recuerden salvar antes de probar nuestro chatbot para que empiece el entrenamiento del agente y se guarde el avance realizado.


***


## Intents & Responses.

Antes crear un intent, queremos saber cuál será el flujo de nuestra conversación, por ahora sólo le diremos a nuestro Bot que queremos reservar una sala y recibiremos una confirmación del mismo.

![imagen6](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto6.jpg)

Ya se han mencionado los Intents anteriormente, pero ahora conoceremos qué son exactamente. De una manera muy resumida, un Intent es una colección de oraciones que poseen el mismo significado y el bot sabe cómo responderlas. En otras palabras, el Intent es como nosotros desarrollamos las oraciones que esperamos que el bot responda. (Ej: le decimos al bot que haga una reserva y esperamos de vuelta una reservación hecha con una confirmación de que se hizo).
La colección de oraciones, también conocidas como Training Phrases, son cómo le preguntamos al bot de iniciar el Intent (“reservarUnaSala”/”hacerReservaciones”)

![imagen7](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto7.jpg)

Creemos un intent de reservacion.sala.crear y salvemos el progreso.

Podemos nombrar nuestro Intent de cualquier manera que deseemos, sin embargo hay que hacerlo de una manera organizada debido a que si quisiéramos hacer una app con muchos intents deberíamos ver el nombre del intent y saber qué hará.
Ahora agregaremos unas oraciones para que el bot entienda que deseamos con este intent. Como el propósito de este intent es reservar una sala, tenemos que añadir algunas oraciones que sugieran eso.

![imagen8](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto8.jpg)

Mientras más cantidad de ejemplos provees, mayor es la cantidad de maneras que un usuario puede hacer una pregunta. Por estudios realizados, alrededor de 20 oraciones es óptimo para un bot de desarrollo y más de 50 para uno en producción. Aunque por ahora tendremos una cantidad simple.
Ahora tenemos que agregar las respuestas del bot a nuestras oraciones, dentro del mismo intent.

![imagen9](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto9.jpg)

Puedes crear diferentes respuestas para que salga una después de otra como vemos en la imagen siguiente.

![imagen10](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto10.jpg)
Integración con Facebook

Entremos a https://developers.facebook.com/

![imagen11](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto11.jpg)

Le damos click a Agregar una aplicación nueva y seguimos los pasos solicitados. Posteriormente le damos click a agregar el producto de Messenger.

![imagen12](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto12.jpg)

En la página que se abre, vamos a Generación de Token, sin embargo esta debe estar asociada a una página. Así que ingresamos en nuestro Facebook y vamos hacia la opción de administrar páginas.

![imagen13](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto13.jpg)

Vamos luego hacia nuestra página y en la opción de Agregar un botón.

![imagen14](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto14.jpg)
![imagen15](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto15.jpg)

Luego hacemos click en la opción de Messenger.

![imagen16](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto16.jpg)

Ahora tenemos esta opción habilitada.

![imagen17](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto17.jpg)

Volviendo a la página de Facebook for developers. Generamos el token seleccionando nuestra página creada.

![imagen18](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto18.jpg)

Habiendo copiado el token generado, ahora nos devolvemos a la página de dialogflow.
Y colocamos todo lo que necesitamos en la parte de Integrations->Messenger. El callback URL, ya estará allí, en Verify Token colocamos una clave cualquiera y en Page Access Token colocamos el token generado anteriormente.

![imagen19](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto19.jpg)

Ahora vamos devuelta a la página de Facebook developers y vamos hacia la sección de webhooks.
Copiamos y pegamos el Callback URL y el Verify Token de DialogFlow y le colocamos el "check" en las opciones de “messages” y “messaging_postbacks”. En los “Subscriptions Fields”.

![imagen20](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto20.jpg)

Hacemos click en Verificar y Guardar.

![imagen21](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto21.jpg)

Buscamos nuestra página y nos suscribimos.

Ahora ya nuestra integración con Facebook, está hecha. 

![imagen22](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto22.jpg)

![imagen23](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto23.jpg)


***


## Entities

Durante esta estapa nuestro diagrama sufrirá 2 cambios. Uno por la cantidad de personas.

![imagen24](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto24.jpg)

Otra por el tiempo y la fecha.

![imagen25](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto25.jpg)

Un Entity es un keyword extraída de alguna Training Phrase, en la que el valor posteriormente puede ser usada como parámetro. No es necesario crear entidades para cada palabra en una oración, sólo las que van a ser utilizadas para el Fulfillment. DialogFlow tiene varios sistemas pre-existentes, (empiezan con sys) para de esta manera facilitar los conceptos más populares.

Estaremos usando 3 entities del sistema:

- **@sys.number** – para el número de personas.

- **@sys.date** – para la fecha.

- **@sys.time** – para el tiempo de la  reservación.

También es posible usar **@sys.date-time** para manejar el tiempo y la fecha de manera simultánea, pero sería más difícil para DialogFlow de entender algunos pedidos del usuario y  los valores extraídos no serán satisfactorios.

## Entidad de personas:

Como usaremos entities del sistema, no es necesario crear nuevas para nuestro Intent. Entonces simplemente crearemos, entonces solo empezaremos a añadir Training Phrases.
Si observamos el primer diagrama, observaremos qué clase de oración necesitamos agregar. Las nuevas frases deben de incluir fecha de reservación, como:
-	Quiero una reservación para 3
-	Quiero hacer una reservación para 5
-	Quisiera hacer una reservación para 2

Al realizarlas deberíamos observar que los números están en sombra con cierto color, si no está con la variable **@sys.number** lo sombreamos y debería salir la entidad que necesitamos.

![imagen26](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto26.jpg)

Ahora deberíamos cambiar el parámetro a personas. Si queremos hacer esto debemos ir a Actions and Parameters y editarlo allí.

## Uso de Prompts.

En caso de que la persona solo use “Quiero reservar una sala” sin indicar el número de personas podemos hacer el uso de prompts como para darle curso a la conversación hacia dónde deseamos. Por ejemplo si usan “Quiero reservar una sala” hacemos que el bot responda “¿Para cuántas personas?”
Para esto primero necesitamos marcar como “Required”

![imagen27](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto27.jpg)

Esto quiere decir que cada vez que un usuario trate de reservar una sala, DialogFlow chequeará si está algún entity **@sys.number** que representará el número de personas en la reunión. Si no hay entity alguna, el DialogFlow usará la pregunta que deberemos de responder para obtener el valor de ese parámetro.  

Para definir nuestros prompts, añadiremos preguntas relevantes presionando ENTER después de cada una. 
Ahora para usar los parámetros en las respuestas del bot podemos hacer lo siguiente:

![imagen28](https://github.com/devricardogalan/chatbotTutorial/blob/master/images/foto28.jpg)

Agregamos un $personas cuando queramos usar el parámetro que nos provee el usuario.

De la misma manera haremos lo mismo con @sys.date y @sys.time


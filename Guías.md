## ¿Cómo ejecutar el programa?
Una vez descargado o clonado el proyecto se puede ejecutar el programa de dos maneras diferentes.

1. Utilizando IDE
2. Utilizando la consola

### **Utilizar un IDE:**
1. Descomprimir el proyecto. (Hay que saber en qué ubicación lo estamos descomprimiendo para futuros pasos).
2. Abrir el IDE de tu elección (NetBeans, Eclipse, InteljiJ).
3. En caso de ser NetBeans, seleccionar la opción **"Open Proyect..."** del menú **"File"**. En caso de no encontrarse en NetBeans, seleccionar la opción correspondiente a **"Abrir proyecto"**.
4. Se abrirá una ventana en la que seleccionaremos nuestra carpeta. En este punto, hay que buscar la ruta en que se descomprimió el proyecto, para poder abrirlo. La carpeta debería aparecer con un **ícono** de una taza de café (**ícono de Java**), esa es la que se seleccionará.
5. Ya con el proyecto abierto en NetBeans, se selecciona el botón con el ícono de reproducción (**Run**) para correr el programa. Entonces se despliegará el resultado en la consola integrada de NetBeans.

### **Utilizar la consola:** 
Para este procedimiento, es necesario contar con el **archivo ejecutable .JAR**, de lo contrario no servirá. (Para ver el proceso de cómo crear un ejecutable [haz click aquí](https://github.com/ChatoJimenez/PJavaEv/wiki/_new#c%C3%B3mo-crear-un-archivo-jar-ejecutable).)
1. Descomprimir el proyecto. (Hay que saber en qué ubicación lo estamos descomprimiendo para futuros pasos).
2. Abrir la consola (**Símbolo del sistema**).
3. Dirigirnos a la ruta en que está el ejecutable (en la carpeta "**dist**" del proyecto), por medio de comandos (**cd <Tu ruta>/dist**).
4. Escribir el siguiente comando: java -jar "Evidencia.jar". Esto nos permitirá la correcta ejecución del programa, desde la consola. 

## ¿Cómo crear un archivo JAR ejecutable?
Para el proceso de creación de un ejecutable JAR, se necesita tener acceso a un IDE. En el procedimiento que describiré, se utilizó NetBeans, pero supongo el proceso debe ser similar en otros IDEs.

### **Pasos:**
1. Abrir el proyecto en NetBeans, como en el **paso 3** de la [ejecución por IDE](https://github.com/ChatoJimenez/PJavaEv/wiki/_new#utilizar-un-ide).
2. En el menú de "**Projects**" (usualmente se encuentra como un sidebar del lado izquierdo), da click derecho y selecciona la opción "**Properties**". 
3. Se abrirá una ventana con la configuración del proyecto. Seleccionar la opción "**Compiling**" dentro del apartado "**Build**" y asegurarse de que los primeros 5 checkboxes estén palomeados (si uno, o todos no se encuentran palomeados, dar clic sobre el checkbox correspondiente). 
4. Seleccionar la opción "**Packaging**" dentro de "**Build**" y asegurarse que los cuatro primeros checkboxes se encuentren palomeados. 
5. Dar click en el botón "**Ok**" en la esquina inferior derecha. 
6. Seleccionando el proyecto, como en el paso 2, dar click derecho y seleccionar la opción "**Clean and Build**". 
7. Ya está creado nuestro archivo .JAR, que se encuentra en una nueva carpeta llamada "**dist**". Para comprobarlo desde el IDE, en la esquina inferior izquierda, nos debería aparecer un mensaje diciendo: "**Finished building Evidencia(clean,jar)**" 
## Diagrama de flujo
![Imagen](https://lh3.googleusercontent.com/TqLJ5D61IgzrMfnkLoJf8YFV1NGnIl_yJO-H_hyTr0BBCLc0mkiIHh_BfFmYvVCLKS9dqH0a31U33cSA8aYrcS2je0TWpkXwmC80MnINAOdw_xqXkQ=w1280)

Este es el diagrama de flujo con el que se trabajó la evidencia. Sin embargo, durante la realización del programa, se hizo un paso adicional en la selección de opciones del menú, para mostrar todas las citas relacionadas.

Este cambio no pudo ser reflejado en el diagrama original debido a que se realizó con la prueba de 7 días de la versión de pago de Lucidchart. Al acabarse dicha suscripción temporal, ya no se permite modificar el proyecto, por lo que esta funcionalidad no terminó agregándose.

Adicionalmente, se agregaron ciclos de comprobación para las funciones de insertar datos a la base de datos, para comprobar que el ID ingresado no estuviera ya dentro de la base de datos. 

## Clases
Para este proyecto se utilizaron siete clases diferentes. Para cada una de ellas detallaré en seguida su propósito, la explicación de sus atributos y métodos.

### Evidencia
Esta es la clase que contiene el main, en donde se hace la ejecución. Para ello se instanció un objeto de la clase Database y un objeto de la clase Sesion, para permitir el ingreso al programa y el manejo de la base de datos. Para que el programa siga en ejecución, se realizó un ciclo while, cuya condición terminaría la ejecución del programa. Dentro del ciclo se encuentra una estructura switch-case para manejar los elementos del menú interactivo. Las opciones del menú son las siguientes: 

1. **Dar de alta pacientes:** ingresa el ID, el nombre y el problema que presenta el paciente (de manera opcional).
2. **Mostrar todos los pacientes:** muestra en forma de lista todos los pacientes con sus respectivos atributos.
3. **Dar de alta doctores:** ingresa el ID, el nombre y la especialidad del doctor.
4. **Mostrar todos los doctores:** muestra en forma de lista todos los doctores con sus respectivos atributos.
5. **Agendar citas:** ingresa el ID, la fecha y la hora de la cita.
6. **Mostrar citas:** muestra en forma de lista todas las citas con sus respectivas fechas y horarios.
7. **Relacionar citas:** mediante los ID del doctor, el paciente y la cita, crea una cita relacionada (en la base de datos).
8. **Mostrar citas relacionadas:** muestra solo aquellas citas que ya fueron relacionadas con un doctor y un paciente.
9. **Salir:** cambia el booleano que permite frenar la ejecución del ciclo.

Métodos:
* **opMenu():** Muestra el menú y registra la respuesta del usuario. 
* **agregarPaciente(), agregarDoctor(), agregarCita(), relacionarCitas():** todos estos métodos permiten que se ingresen los parámetros del método con mismo nombre, de la clase Database, y evita que se ingresen datos erróneos. Esto se hizo así para facilitar su ejecución dentro del switch-case.

***
### Database
Esta clase es la encarga del manejo de la base de datos, ya sea para ingresar datos o para obtenerlos.

Atributos:
* **db:** es un String que contiene la ruta en la que se encuentra el archivo de la base de datos.
* **connection:** es un objeto de la clase Connection utilizado para conectar el programa java con la base de datos especificada en la ruta.

Métodos: 
* **connect():** abre la conexión con la base de datos.
* **close():** cierra la conexión con la base de datos.
* **validarSesion():** hace un select a la tabla de usuarios para verificar si los atributos del parámetro sesión se encuentran en la base de datos. **Retorna un booleano.**
* **agregarPacient():** hace un insert en la base de datos con los atributos del parámetro paciente. **Retorna un booleano.**
* **mostrarPacientes():** hace un select de la tabla de pacientes e imprime sus datos en forma de lista.
* **agregarDoctor():** hace un insert en la base de datos con los atributos del parámetro doctor. **Retorna un booleano.**
* **mostrarDoctores():** hace un select de la tabla de doctores e imprime sus datos en forma de lista.
* **agregarCita():** hace un insert en la base de datos con los atributos del parámetro cita. **Retorna un booleano.**
* **mostrarCitas():** hace un select de la tabla de citas e imprime sus datos en forma de lista.
* **verificarID():** un método privado que verifica si el id introducido se encuentra en la base de datos. **Retorna un booleano.**
* **verificarTodoID:** un método privado que revisa los ID de los parámetros del método relacionar citas para verificar si se encuentran en la base de datos. **Retorna un booleano.**
* **relacionarCita():** hace un insert en la base de datos con los ID de cita, paciente y doctor, para insertarlos en la tabla de citas relacionadas, pero solo si esos ID se encuentran ya registrados en la base de datos. **Retorna un booleano.**
* **mostrarCitas():** hace un select un poco más complejo para obtener los datos completos de la cita por medio de los ID ingresados en la tabla de citas relacionadas.

***
### Sesion
Esta clase es la encargada del manejo de la sesión, permitiendo al usuario entrar al sistema, en caso de contar con un username y contraseña correctos.

Atributos:
* **user:** un String del nombre de usuario.
* **password:** un String de la contraseña asociada con el usuario.

Métodos: 
* **Sesion():** constructor de la clase.
* **iniciarSesion():** implementa el método validarSesion de un objeto de la clase Database, recibido como parámetro. Según la respeuesta del método, se imprime un mensaje de inicio de sesión o error. **Retorna un booleano.**
* **getters y setters:** permiten el acceso a la modificación o lectura de los atributos de la clase Sesión.

***
### User
Esta clase simplemente hereda los atributos a sus clases hijo (Paciente y Doctor), que necesitan diferentes atributos para su correcta clasificación.

Atributos:
* **name:** el nombre de la persona ingresada.
* **id:** identificador único.

Métodos: 
* **User():** constructor de la clase.
* **getters y setters:** permiten el acceso a la modificación o lectura de los atributos de la clase User.

***
### Paciente
Una de las clases hijo de Usuario, utilizada para definir a los pacientes que serán ingresados en la base de datos.

Atributos:
* **name:** el nombre de la persona ingresada (heredado de Usuario).
* **id:** identificador único (heredado de Usuario).
* **descProb:** una breve descripción del problema que presenta el paciente.

Métodos: 
* **Paciente():** constructor de la clase (incluye atributos heredados).
* **getters y setters:** permiten el acceso a la modificación o lectura de los atributos de la clase Paciente.

***
### Doctor
Es la otra clase hijo de Usuario, utilizada para definir a los doctores que serán ingresados en la base de datos.

Atributos:
* **name:** el nombre de la persona ingresada (heredado de Usuario).
* **id:** identificador único (heredado de Usuario).
* **especialidad:** la especialidad del doctor.
Métodos: 
* **Doctor():** constructor de la clase (incluye atributos heredados).
* **getters y setters:** permiten el acceso a la modificación o lectura de los atributos de la clase Doctor.

***
### Cita
Esta clase permite la definición de las citas que serán registradas en la base de datos, para ser relacionadas con su respectivo doctor y paciente.

Atributos:
* **idCita:** el identificador único de la cita.
* **fecha:** la fecha en que será la cita.
* **hora:** la hora en que será la cita.

Métodos: 
* **CIta():** constructor de la clase.
* **getters y setters:** permiten el acceso a la modificación o lectura de los atributos de la clase Cita.
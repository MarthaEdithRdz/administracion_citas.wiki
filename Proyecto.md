Dentro de este proyecto hay 4 clases:
-Clase principal
-Doctor
-Paciente
-Cita

Las clases de Doctor, Paciente y Cita, son clases que usamos para declarar los objetos llamados de la misma manera, en la cual le daremos cada uno de los atributos específicos de cada una de estas clases.

Atributos Clase Doctor:
-nombreDoctor
-especialidadDoctor

Atributos Clase Paciente:
-nombrePaciente

Atributos Clase Cita:
-fecha
-motivo
-doctorCita
-pacienteCita

Dentro de la clase principal, lo que se hace primero fue declarar un HashMap por cada una de las clases, el cual tendrá como dos elementos a una String que será la clave única y un objeto con sus respectivos atributos.

Así mismo, pondremos tanto el usuario como la contraseña válidas.

Las variables que se declaran para poder ingresar los datos y guardarlos también en el archivo.

Una vez que hacemos eso, se inicia una estructura if la cual usaremos para comparar las licencias con el usuario y la contraseña ingresada, en caso de que sean iguales, iniciaremos una estructura do - while en la que metermos el menú de opciones que no terminará hasta que se seleccione la opción "7" que indica la salida.

Ya que se está haciendo uso de archivos es muy importante que se usen estructuras de _try catch_ así como manejo de excepciones para que el programa no nos genere un problema en nuestros sistema.

Para cada una de las clases se crearon 4 métodos:
-load
 Carga los datos de los archivos csv, además de que en caso de no existir la carpeta llamada db en la cual almacena los archivos, creará tanto la carpeta como los tres archivos correspondientes.
-create
 Crea un nuevo registro en el archivo csv correspondiente
-save
 Ya que no se actualizará el archivo de manera automática, creamos este método para que se guarden los cambios en el archivo csv correspondiente y no se 
 sufran pérdidas de la información.
-list
 Este método se encargará de la impresión de los datos archivados en el archivo csv en forma de lista 

Por otra parte, al entrar a la opción "7", todo el programa terminará y también se cumplirá la condición para salir del do while.

Ese el funcionamiento de este programa
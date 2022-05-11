Welcome to the Evidencia-Java wiki!

Acerca de

Este proyecto es la evidencia final del curso "Computación en Java" de Tecmilenio.
Consiste en una aplicación que permite crear citas medicas, agregar doctores y pacientes a archivos, así como visualizar a los doctores, pacientes y citas creadas.



Proyecto

Flujo del programa:
![_Diagrama de flujo (4)](https://user-images.githubusercontent.com/99304513/167775586-9cdcb943-60ad-4397-a1cb-d74dfad9f981.png)
Clases:

Usuario: clase padre de administrador, doctor y paciente. Sus atributos son id y nombre. Sus métodos son getters y setters.

Administrador: clase para quienes usarán el software. Se añade el atributo contraseña. Sus métodos son el getter y el setter.

Doctor: clase para doctores. Su atributo extra es especialidad y sus métodos extra son getter y setter de este atributo.

Paciente: clase para pacientes. Se creó esta clase para que al solicitar un paciente no se pueda poner un usuario o subclase de este.

Cita: atributos: id, fecha, hora, motivo, doctor y paciente. Métodos: getters y setters.

Main: se mostrarán los métodos de la clase main:

 validarCredenciales: valida que el usuario y contraseña ingresados sean validos.

 menu: muestra el menú al usuario, registra el input de este y llama al método que hace la acción solicitada.

 cargarAdministradores: obtiene a los administradores y los pone en un arrayList.

 cargarDoctores: obtiene a los doctores de un archivo .txt y los pone en un arrayList.

 cargarPacientes: obtiene a los pacientes de un archivo .txt y los pone en un arrayList.

 cargarCitas: obtiene las citas de un archivo .txt y los pone en un arrayList.

 SaveDoctor: sobrescribe el archivo doctores.

 SavePaciente: sobrescribe el archivo pacientes.

 SaveCitas: sobrescribe el archivo citas.

 agregarDoctor: agrega un doctor al arrayList y al archivo.

 agregarPaciente: agrega un paciente al arrayList y al archivo.

 crearCita: agrega una cita al arrayList y al archivo. Solo si no hay conflicto de horario, pacientes y doctores.

 verCitas: muestra todas las citas.

 verDoctores: muestra todos los doctores registrados.

 verPacientes: muestra todos los pacientes registrados.



Guías
1. El archivo jar ya esta en el proyecto en Evidencia_3_Java\out\artifacts\Evidencia_3_Java_jar

 1.1. Si se borrará, lo que se tendrá que hacer es generar un nuevo archivo jar em un IDE

 1.2. En IntelliJ tienes que dar click a File -> Project Structure  -> + -> JAR -> From modules... -> Elegir Main class, seleccionar extract to the 
 target JAR -> Ok -> Ok

 1.3. Build -> Build Artifacts -> Build

 1.4. Ahora el jar estará en la ubicación del punto 1.

2. Entrar al simbolo del sistema.

 2.1. Para entrar basta con buscar en el buscador "cmd" y la opción aparecerá.

3. Ingresar el comando "cd" + la ubicación del jar.

4. Ingresar el comando siguiente: java -jar Evidencia_3_Java.jar

5. Ahora estas en el programa

 5.1. Ingresar usuario.

 5.2. Ingresar contraseña.

 5.3. Ingresar opción que se desee (un número del 1 al 7).

 5.4. Si se solicitan datos ingresarlos.

 5.5. Si se quiere salir ingresar 7 en el menú.
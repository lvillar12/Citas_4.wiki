Diagrama de flujo
 
[Diagrama de flujo.docx](https://github.com/lvillar12/Citas_4/files/14204497/Diagrama.de.flujo.docx)

Descripción de las class en el programa

Doctor:

Clase que representa a un médico en el sistema.
Tiene dos atributos: id para almacenar el identificador del médico y name para almacenar el nombre del médico.
Proporciona métodos para obtener el ID y el nombre del médico, y también anula el método toString() para proporcionar una representación de cadena legible para el médico.

Patient:

Clase que representa a un paciente en el sistema.
También tiene dos atributos: id para almacenar el identificador del paciente y name para almacenar el nombre del paciente.
Proporciona métodos para obtener el ID y el nombre del paciente, y anula el método toString() para proporcionar una representación de cadena legible para el paciente.

Appointment:

Clase que representa una cita médica en el sistema.
Tiene cuatro atributos: date para almacenar la fecha de la cita, time para almacenar la hora de la cita, doctor para almacenar el objeto Doctor asociado con la cita y patient para almacenar el objeto Patient asociado con la cita.
Proporciona un método toString() para proporcionar una representación de cadena legible para la cita médica.

MedicalApp:

Clase principal que contiene el método main y es la entrada principal del programa.
Gestiona todas las operaciones del sistema, como dar de alta médicos y pacientes, crear citas médicas, visualizar citas, entre otras.
Carga y guarda datos de médicos, pacientes y citas desde y hacia archivos de texto.
Proporciona un menú de opciones para que el usuario interactúe con el sistema.
También maneja la autenticación del usuario administrador antes de permitir el acceso al sistema de citas médicas.

Descripción de los métodos y variables de cada class

Doctor Class:
Variables:

id: Una variable String que almacena el identificador del médico.
name: Una variable String que almacena el nombre del médico.
Métodos:

Doctor(String id, String name): Constructor de la clase que recibe el identificador y el nombre del médico y los asigna a las variables correspondientes.
getId(): Método para devolver el identificador del médico.
getName(): Método para devolver el nombre del médico.
toString(): Sobrescritura del método toString() para devolver una representación de cadena del médico, incluyendo su ID y nombre.

Patient Class:
Variables:

id: Una variable de tipo String que almacena el identificador del paciente.
name: Una variable de tipo String que almacena el nombre del paciente.
Métodos:

Patient(String id, String name): Constructor de la clase que recibe el identificador y el nombre del paciente y los asigna a las variables correspondientes.
getId(): Método que devuelve el identificador del paciente.
getName(): Método que devuelve el nombre del paciente.
toString(): Sobrescritura del método toString() que devuelve una representación de cadena del paciente, incluyendo su ID y nombre.

Appointment Class:
Variables:

date: Una variable String almacena la fecha de la cita médica.
time: Una variable String almacena la hora de la cita médica.
doctor: Una variable Doctor almacena el objeto Doctor asociado con la cita médica.
patient: Una variable Patient almacena el objeto Patient asociado con la cita médica.
Métodos:

Appointment(String date, String time, Doctor doctor, Patient patient): Constructor de la clase para recibir la fecha, hora, objeto Doctor y objeto Patient y asigna a las variables correspondientes.
toString(): Sobrescritura del método toString() que devuelve una representación de cadena de la cita médica, incluyendo la fecha, hora, nombre del doctor y nombre del paciente.

MedicalApp Class:
Variables:

USERNAME: Una constante String para almacenar el nombre de usuario para la autenticación del administrador.
PASSWORD: Una constante String para almacenar la contraseña para la autenticación del administrador.
DOCTORS_FILE, PATIENTS_FILE, APPOINTMENTS_FILE: Constantes String que almacena rutas de los archivos que contienen los datos de médicos, pacientes y citas.
doctors: Una lista de objetos Doctor que almacena los médicos del sistema.
patients: Una lista de objetos Patient que almacena los pacientes del sistema.
appointments: Una lista de objetos Appointment que almacena las citas médicas del sistema.
Métodos:

main(String[] args): Método principal del programa donde se inicia la ejecución.
Métodos para cada opción del menú:
addDoctor(Scanner scanner): da de alta un médico.
addPatient(Scanner scanner): da de alta un paciente.
createAppointment(Scanner scanner): crea una cita médica.
showAppointments(): muestra todas las citas médicas.
listDoctors(): muestra la lista de médicos.
listPatients(): muestra la lista de pacientes.
Métodos para cargar y guardar datos desde y hacia archivos de texto:
loadDoctors(), loadPatients(), loadAppointments(): carga datos de médicos, pacientes y citas respectivamente.
saveDoctors(), savePatients(), saveAppointments(): guarda datos de médicos, pacientes y citas respectivamente.
Otros métodos:
findDoctorById(String id): encuentra un médico por su ID.
findPatientById(String id): encuentra un paciente por su ID.
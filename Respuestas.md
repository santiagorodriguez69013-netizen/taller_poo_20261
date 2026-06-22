1. En 2026 la programación está viviendo una etapa de transformación muy fuerte por la inteligencia artificial. Hoy las IA, como Copilot o ChatGPT, ayudan a los desarrolladores a escribir programas más rápido y con menos errores. Sin embargo, esto no significa que el papel del programador haya perdido valor.
El programador moderno tiene que adaptarse: ya no se trata solo de escribir código, sino de entender cómo funcionan los algoritmos, cómo se estructuran los datos y cómo mantener la calidad del software. La IA puede automatizar tareas repetitivas, pero el pensamiento lógico, el análisis de problemas y la capacidad de diseñar soluciones siguen siendo habilidades de las personas que son esenciales. Además, los lenguajes como Python, Java y JavaScript se están enfocando en la simplicidad y la interoperabilidad. Aun así, el enfoque orientado a objetos sigue siendo clave en la formación universitaria porque enseña a pensar en términos de estructura, asignar módulos y reutilización del código. En resumen, el programador moderno debe combinar la lógica tradicional con la capacidad de aprovechar las nuevas herramientas inteligentes.
2. Un sistema de control de versiones permite guardar y administrar los cambios que se hacen en el código de un proyecto. Su función principal es mantener un historial de modificaciones, para poder volver atrás si algo falla y facilitar el trabajo en equipo. Una de las herramientas más comunes es Git. Esta es la más usada porque permite trabajar de forma distribuida; es decir, cada desarrollador tiene una copia completa del proyecto.
   Las plataformas como GitHub, GitLab o Bitbucket no son sistemas de control de versiones en sí, sino servicios que alojan repositorios y permiten colaborar en línea. Por ejemplo, en un proyecto de equipo, usaría Git y GitHub ya que de esta forma: primero creó el repositorio, luego cada integrante trabaja en su propia rama. Cuando alguien termina una parte, hace un commit y un push para subir los cambios. Después se revisa el código y se integran los aportes. Si algo falla, se puede recuperar una versión anterior fácilmente.
   En resumen, el control de versiones es esencial para mantener orden, seguridad y colaboración en el desarrollo de software.
3. Cuando se desarrolla un programa en Java, el proceso empieza con el código fuente que escribimos en archivos .java. Ese código se compila con el JDK (Java Development Kit), que incluye el compilador javac. El compilador transforma el código en bytecode, que es un formato intermedio guardado en archivos .class. Ese bytecode no se ejecuta directamente en el sistema operativo, sino dentro de la JVM (Java Virtual Machine), que interpreta el bytecode y lo convierte en instrucciones que entiende el procesador. Gracias a la JVM, Java puede ejecutarse en cualquier sistema operativo sin necesidad de cambiar el código: por eso se dice que es “multiplataforma”.
   El JDK incluye la JVM, el compilador y las librerías necesarias para desarrollar y ejecutar programas.
   En cuanto a las versiones, Java se actualiza constantemente. Las versiones como Java 8, 11, 17 y 21, son las más estables y se mantienen por varios años. Las versiones salen con nuevas funciones, pero tienen soporte más corto.Desde sus primeras versiones, Java ha evolucionado mucho: pasó de ser un lenguaje principalmente orientado a objetos a incluir características modernas como expresiones lambda, streams y mejoras en rendimiento. Hoy sigue siendo uno de los lenguajes más usados por su estabilidad y compatibilidad.
4. Para resolverlo en Java, usaría un ciclo for para recorrer cada estudiante y pedir su nota. Antes de guardar la nota, aplicaría una condicional if para validar que esté entre 0.0 y 5.0. Si la nota no cumple esa condición, mostraría un mensaje de error y pediría que se ingrese nuevamente.
Las entradas serían: la cantidad de estudiantes y las notas individuales. Las variables necesarias serían: una para el número total de estudiantes, una para acumular las notas y otras dos para contar cuántos aprobaron y cuántos reprobaron. El ciclo permite repetir el proceso de leer las notas tantas veces como haya estudiantes. En el ciclo, usaría una condicional para verificar si la nota es mayor o igual a 3.0 (aprobado) o menor (reprobado). Al final, el programa calcula el promedio dividiendo la suma total de notas entre el número de estudiantes y muestra los resultados: promedio general, cantidad de aprobados y cantidad de reprobados.
Las salidas esperadas serían mensajes como:
“Promedio general del grupo: X.X”, “Estudiantes aprobados: N”, “Estudiantes reprobados: M”
En resumen, el programa combina ciclos para repetir acciones y condicionales para tomar decisiones, aplicando validaciones para asegurar que los datos sean correctos.
5. Se busca gestionar la información de cursos, docentes y estudiantes en la universidad.
   Para representarlo en un diagrama de clases UML, identificaría tres clases principales:
   Curso - Docente - Estudiante
   La clase Curso tendría los atributos: nombre, código, créditos y docente Asignado.
   La clase Docente tendría: nombre, identificación, correo Institucional y una lista de cursos que orienta.
   La clase Estudiante tendría: nombre, código Estudiantil, correo electrónico y una lista de cursos en los que está matriculado.
   En cuanto a los métodos, incluiría:
   En Curso: registrarCurso(), consultarInformacion().
   En Docente: asignarCurso(), consultarCursos().
   En estudiante: matricularCurso(), consultar Cursos Matriculados().
   Las relaciones serían:
   Asociación entre Docente y Curso (un docente puede orientar varios cursos).
   Asociación entre Estudiante y Curso (un estudiante puede estar matriculado en varios cursos).
   Este diseño aplica los principios de la programación orientada a objetos, ya que cada clase representa una entidad del sistema con sus propios atributos y comportamientos. Además, las relaciones entre clases reflejan cómo interactúan los objetos en el programa.
6. El encapsulamiento es uno de los pilares más importantes de la programación orientada a objetos. Su objetivo es proteger los datos de una clase para que no puedan ser modificados directamente desde fuera. En Java, esto se logra declarando los atributos como privados y accediendo a ellos mediante métodos get y set.
Los modificadores de acceso (private, public, protected y el acceso por defecto) definen qué partes del código pueden ver o usar esos atributos y métodos. Por ejemplo, private solo permite el acceso dentro de la misma clase, mientras que public lo permite desde cualquier parte del programa. Ahora, si tomamos una clase CuentaBancaria, tendría atributos como titular, numeroCuenta y saldo. El saldo debe estar protegido para evitar que se cambie directamente. Por eso se declara como privado y se manipula solo mediante métodos públicos como depositar() y retirar(), que incluyen validaciones para evitar errores.
7. La herencia permite crear nuevas clases basadas en una clase existente, reutilizando código y evitando duplicarlo. En Java se implementa con la palabra reservada extends, que indica que una clase hija hereda atributos y métodos de una clase padre.
El uso de super sirve para acceder a los métodos o constructores de la clase padre desde la clase hija. En un sistema de empleados, todos comparten atributos comunes como nombre, identificación y salario Base. Por eso se crea una clase general Empleado, y luego clases especializadas como Programador, Vendedor y Administrativo, que heredan de ella.
La herencia facilita la organización del código y permite crear jerarquías lógicas entre clases. 
8. El polimorfismo significa muchas formas. En POO, permite que diferentes clases respondan de manera distinta al mismo método. En Java se logra mediante la sobrescritura de métodos.
   Aunque todos los objetos se tratan como Animal por ejemplo, cada uno ejecuta su propio método hacer Sonido(). Este comportamiento es lo que se conoce como polimorfismo dinámico, y permite escribir código más flexible y reutilizable.”
   Si tenemos una clase general Animal con un método hacerSonido(), cada subclase puede implementar ese método de forma diferente. 
9. public interface Sonoro {
   void emitir Sonido();
   }
   public interface Desplazable {
   void desplazarse();
   }
   public interface Volador {
   void volar();
   }

public class Perro implements Sonoro, Desplazable {
public void emitirSonido() {
System.out.println("El perro ladra: ¡Guau!");
}
public void desplazarse() {
System.out.println("El perro corre sobre cuatro patas.");
}
}
public class Pajaro implements Sonoro, Volador {
public void emitirSonido() {
System.out.println("El pájaro canta: ¡Pío pío!");
}
public void volar() {
System.out.println("El pájaro vuela por el cielo.");
}
}
Sonoro s = new Perro();
s.emitirSonido();
10. JFrame: la ventana principal del programa.
    JPanel: el contenedor donde se organizan los elementos.
    JLabel: etiquetas para identificar cada campo.
    JTextField: cajas de texto para ingresar datos.
    JComboBox: lista desplegable para seleccionar el cargo.
    JButton: botones para realizar acciones (Registrar, Limpiar, Salir).

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class RegistroEmpleado extends JFrame {
private JTextField txtNombre, txtId, txtSalario, txtCorreo;
private JComboBox<String> comboCargo;

    public RegistroEmpleado() {
        setTitle("Registro de Empleado");
        setSize(400, 300);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new GridLayout(6, 2));

        add(new JLabel("Nombre:"));
        txtNombre = new JTextField();
        add(txtNombre);

        add(new JLabel("Identificación:"));
        txtId = new JTextField();
        add(txtId);

        add(new JLabel("Cargo:"));
        comboCargo = new JComboBox<>(new String[]{"Desarrollador", "Diseñador", "Analista"});
        add(comboCargo);

        add(new JLabel("Salario:"));
        txtSalario = new JTextField();
        add(txtSalario);

        add(new JLabel("Correo:"));
        txtCorreo = new JTextField();
        add(txtCorreo);

        JButton btnRegistrar = new JButton("Registrar");
        JButton btnLimpiar = new JButton("Limpiar");
        JButton btnSalir = new JButton("Salir");

        add(btnRegistrar);
        add(btnLimpiar);
        add(btnSalir);

        btnRegistrar.addActionListener(e -> {
            String nombre = txtNombre.getText();
            String id = txtId.getText();
            String cargo = (String) comboCargo.getSelectedItem();
            String salario = txtSalario.getText();
            String correo = txtCorreo.getText();
            JOptionPane.showMessageDialog(this, "Empleado registrado:\n" + nombre + " - " + cargo);
        });

        btnLimpiar.addActionListener(e -> {
            txtNombre.setText("");
            txtId.setText("");
            txtSalario.setText("");
            txtCorreo.setText("");
            comboCargo.setSelectedIndex(0);
        });

        btnSalir.addActionListener(e -> System.exit(0));
    }

    public static void main(String[] args) {
        new RegistroEmpleado().setVisible(true);
    }
}

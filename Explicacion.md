# Atributos, Métodos y Funciones en Java

Este documento explica de manera clara y detallada los conceptos de **atributos**, **métodos** y **funciones** en Java, con ejemplos fáciles para principiantes.

---

# ¿Qué es un atributo?

Un **atributo** es una **variable declarada dentro de una clase** que almacena datos o propiedades de los objetos creados a partir de ella.  
Por ejemplo, una clase `Persona` puede tener atributos como `nombre`, `edad` o `altura`.

Cada objeto tendrá **sus propios valores** para esos atributos.

# Características de los atributos

1. Se declaran dentro de la clase, pero **fuera de los métodos**.  
2. Representan **características** del objeto.  
3. Tienen un **tipo de dato** (`int`, `String`, `boolean`, etc.).  
4. Se acceden mediante un **objeto** o usando `this` dentro de la clase.  
5. Pueden ser **públicos**, **privados** o **protegidos** según el nivel de acceso.

# Ejemplos de atributos

```java
// Atributos básicos

//Son los atributos más simples: solo se declaran y se usan para almacenar información de cada objeto.

public class Persona {
    String nombre;
    int edad;
    double altura;
}

//Cada objeto de Persona tendrá su propio nombre y edad. Si creas dos personas, cada una tendrá valores distintos.

---

// Atributos con valor inicial

//Se les asigna un valor por defecto cuando se crea el objeto, así no están vacíos
public class Perro {
    String raza = "Labrador";
    int edad = 3;
}

//un perro siempre empieza siendo “Labrador” y cuenta con 3 años 

---

// Atributos públicos

//Pueden ser accedidos desde cualquier parte del programa, incluso fuera de la clase.
public class Auto {
    public String marca;
    public int año;
}

//Puedes cambiar o leer marca y año desde otro objeto o clase, sin restricciones.

---

// Atributos privados

//Solo pueden ser accedidos dentro de la misma clase. Para leer o modificar, se usan métodos especiales (getters y setters).
public class Cuenta {
    private double saldo;
}

//Nadie fuera de Cuenta puede tocar saldo directamente; se protege para evitar errores o accesos indebidos.

---

// Atributos estáticos

//Son compartidos por todos los objetos de la clase, no dependen de cada objeto individual.
public class Contador {
    static int totalObjetos = 0;
}

//Si creas 3 objetos de Contador, todos comparten totalObjetos. No pertenece a cada objeto, sino a la clase completa.

# ¿Qué es un método?

Un **método** es un **bloque de código definido dentro de una clase** que realiza una acción o tarea específica.  
Permite que los objetos creados a partir de la clase **realicen comportamientos o interactúen con sus atributos**.

# Características de los métodos

1. Se declaran dentro de la clase, pero **pueden usar o modificar los atributos** del objeto.  
2. Representan **acciones o comportamientos** del objeto.  
3. Pueden **recibir parámetros** y **devolver valores** (o no devolver nada).  
4. Se ejecutan mediante un **objeto** (`objeto.metodo()`) o, si son estáticos, mediante la **clase** (`Clase.metodo()`).  
5. Pueden ser **públicos**, **privados** o **protegidos**.  
6. Pueden ser **void** (no devuelven nada) o **con retorno** (devuelven un valor).

# Tipos de métodos

1. **Métodos sin retorno** (`void`): Ejecutan una acción pero no devuelven ningún valor.  
2. **Métodos con retorno**: Ejecutan una acción y devuelven un valor.  
3. **Métodos con parámetros**: Reciben información externa para usarla dentro del método.  
4. **Métodos estáticos**: Pertenecen a la clase, no al objeto.  
5. **Métodos privados**: Solo se usan dentro de la misma clase.

```

# Ejemplo 1: Método sin retorno
```java
// Este método imprime un saludo simple, no devuelve ningún valor
public class Persona {
    void saludar() {
        System.out.println("¡Hola! Soy Juan.");
    }
}
```

# Ejemplo 2: Método con retorno
```java
// Este método devuelve la suma de dos números enteros
public class Calculadora {
    int sumar(int a, int b) {
        return a + b;
    }
}
```

# Ejemplo 3: Método que modifica un atributo
```java
// Este método incrementa la edad de la persona en 1
public class Persona {
    int edad = 20;

    void cumplirAños() {
        edad += 1;
        System.out.println("Ahora tengo " + edad + " años.");
    }
}
```

# Ejemplo 4: Método con parámetro
```java
// Este método recibe un nombre y lo imprime
public class Saludo {
    void decirHola(String nombre) {
        System.out.println("Hola " + nombre + "!");
    }
}
```

# Ejemplo 5: Método estático
```java
// Este método pertenece a la clase, no a un objeto
public class Utilidad {
    static void mostrarMensaje() {
        System.out.println("Este es un mensaje general.");
    }
}
```

---

# ¿Qué es una función?

En Java, una **función** se puede considerar como un **método que realiza un cálculo o tarea específica y puede devolver un valor**, generalmente **independiente de un objeto**.  
En la práctica, las funciones suelen ser **métodos estáticos** que no dependen de atributos de un objeto.

# Tipos de funciones

1. **Funciones sin retorno** (`void`): Realizan una acción pero no devuelven ningún valor.  
2. **Funciones con retorno**: Devuelven un valor después de ejecutar una operación.  
3. **Funciones con parámetros**: Reciben datos externos para procesarlos.  
4. **Funciones estáticas**: Pertenecen a la clase y se llaman sin crear un objeto.  
5. **Funciones privadas**: Solo pueden llamarse dentro de la misma clase.

# Ejemplo 1: Función sin retorno
```java
// Función que imprime un mensaje
public class Funciones {
    static void mostrarBienvenida() {
        System.out.println("Bienvenido a Java!");
    }
}
```

# Ejemplo 2: Función con retorno
```java
// Función que devuelve el cuadrado de un número
public class Funciones {
    static int cuadrado(int num) {
        return num * num;
    }
}
```

# Ejemplo 3: Función con parámetro
```java
// Función que recibe un nombre y lo saluda
public class Funciones {
    static void saludar(String nombre) {
        System.out.println("Hola " + nombre);
    }
}
```

# Ejemplo 4: Función estática
```java
// Función que se puede llamar directamente sin objeto
public class Util {
    static void mostrarMensaje(String mensaje) {
        System.out.println(mensaje);
    }
}
```

# Ejemplo 5: Función privada
```java
// Función privada usada dentro de la misma clase
public class EjemploPrivado {
    private static void mensajeSecreto() {
        System.out.println("Este mensaje es secreto.");
    }
    
    static void mostrarSecreto() {
        mensajeSecreto(); // se llama desde la misma clase
    }
}
```

---

# Diferencia entre métodos y funciones

| Característica      | Método                    | Función                          |
|--------------------|---------------------------|---------------------------------|
| Pertenece a         | Un objeto o clase         | Generalmente a la clase (estática) |
| Accede a atributos  | Sí                        | No directamente                 |
| Necesita objeto     | Sí                        | No necesariamente                |
| Se ejecuta con      | `objeto.metodo()`         | `Clase.funcion()`               |
| Uso común           | Acciones de objetos       | Cálculos o utilidades           |

---

# Resumen

- **Atributo**: almacena datos del objeto.  
- **Método**: define comportamientos del objeto.  
- **Función**: realiza una tarea específica, usualmente independiente de un objeto.  
- Los métodos y funciones pueden ser **con retorno, sin retorno, con parámetros o estáticos**.  
- La diferencia principal es que los métodos dependen de un objeto y pueden manipular sus atributos, mientras que las funciones suelen ser independientes.








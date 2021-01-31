# PATRONES DE DISEÑO 
## Introducción
Los patrones de diseño son una solución general y reutilizable aplicable a diferentes problemas de diseño de software que **usan plantillas que identifican problemas en el sistema y proporciona soluciones apropiadas a problemas generales a los que se han enfrentado los desarrolladores durante un largo periodo de tiempo**, a través de prueba y error.

***

## ¿Por qué usar patrones de diseño?
Antes se requería completar todo el software antes de realizar pruebas, lo que suponía encontrarse con problemas. Para ahorrar tiempo y evitar volver a la etapa de desarrollo una vez que este ha finalizado, se introdujo una práctica de prueba durante la fase de desarrollo. 
Esta práctica se usa para identificar condiciones de error y problemas en el código que pueden no ser evidentes en ese momento.
Finalmente, los patrones de diseño **te ayudan a estar seguro de la validez de tu código, ya que son soluciones que funcionan y han sido probados por muchos desarrolladores** siendo menos propensos a errores.

***

## Tipos de patrones de diseño
### Patrones creacionales
Los patrones de creación proporcionan diversos mecanismos de creación de objetos, que aumentan la flexibilidad y la reutilización del código existente de una manera adecuada a la situación.
**Esto le da al programa más flexibilidad para decidir qué objetos deben crearse para un caso de uso dado.**

### Patrones estructurales
**Facilitan soluciones y estándares eficientes con respecto a las composiciones de clase y las estructuras de objetos.** El concepto de herencia se utiliza para componer interfaces y definir formas de componer objetos para obtener nuevas funcionalidades.

### Patrones de comportamiento
El patrón de comportamiento se ocupa de la comunicación entre objetos de clase. Se utilizan para detectar la presencia de patrones de comunicación ya presentes y pueden manipular estos patrones. **Estos patrones de diseño están específicamente relacionados con la comunicación entre objetos.**

***

# EJEMPLOS DE PATRONES DE DISEÑO
## Patrones Creacionales
### PROTOTYPE
Tiene como objetivo crear a partir de un modelo. Especificar el tipo de objetos que se crearán mediante una instancia prototípica, y crear nuevo objetos copiando este prototipo.

Tienen gran simplicidad ya que su concepto es de hacer una copia exacta de otro objeto, esto en lugar de crear uno nuevo, permite crear los objetos prediseñados sin la necesidad de conocer los detalles de la creación.

**¿Cuándo se utiliza Prototype?**

Cuando hablamos de la creación de objetos en los que podemos encontrar una manera óptima de instanciarlos, y es donde entra en juego la clonación. Si el costo de la creación de un nuevo objeto es grande y la creación es intensivo en recursos, clonamos el objeto.

El patrón de diseño Prototype funciona para esto, permite que un objeto pueda crear una copia de si mismo sin conocer su clase o ningún detalle sobre cómo crearlos.

**Aplicabilidad:**

* Utiliza el patrón Prototype cuando tu código no deba depender de las clases concretas de objetos que necesites copiar.
* Utiliza el patrón cuando quieras reducir la cantidad de subclases que solo se diferencian en la forma en que inicializan sus respectivos objetos. Puede ser que alguien haya creado estas subclases para poder crear objetos con una configuración específica.


**Cómo implementarlo:**

1. Crea la interfaz del prototipo y declara el método `clonar` en ella, o, simplemente, añade el método a todas las clases de una jerarquía de clase existente, si la tienes.
2. Una clase de prototipo debe definir el constructor alternativo que acepta un objeto de dicha clase como argumento. El constructor debe copiar los valores de todos los campos definidos en la clase del objeto que se le pasa a la instancia recién creada. Si deseas cambiar una subclase, debes invocar al constructor padre para permitir que la superclase gestione la clonación de sus campos privados.

Si el lenguaje de programación que utilizas no soporta la sobrecarga de métodos, puedes definir un método especial para copiar la información del objeto. El constructor es el lugar más adecuado para hacerlo, porque entrega el objeto resultante justo después de invocar el operador `new`.

3. Normalmente, el método de clonación consiste en una sola línea que ejecuta un operador `new` con la versión prototípica del constructor. Observa que todas las clases deben sobreescribir explícitamente el método de clonación y utilizar su propio nombre de clase junto al operador `new`. De lo contrario, el método de clonación puede producir un objeto a partir de una clase madre.
4. Opcionalmente, puedes crear un registro de prototipos centralizado para almacenar un catálogo de prototipos de uso frecuente.

Puedes implementar el registro como una nueva clase de fábrica o colocarlo en la clase base de prototipo con un método estático para buscar el prototipo. Este método debe buscar un prototipo con base en el criterio de búsqueda que el código cliente pase al método. El criterio puede ser una etiqueta tipo string o un grupo complejo de parámetros de búsqueda. Una vez encontrado el prototipo adecuado, el registro deberá clonarlo y devolver la copia al cliente.

Por último, sustituye las llamadas directas a los constructores de las subclases por llamadas al método de fábrica del registro de prototipos.

**Implementación:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Fw0b16D/Implementacion-Prototype.png" alt="Implementacion-Prototype" border="0"></a>

El diagrama representa de forma básica la estructura de prototype, el cual se clasifica en 3 partes:

* **Client:** Es la clase encargada de solicitar al prototipo que realice la clonación necesaria.
* **Prototype:** Se declara una interfaz o clase abstracta en la cual definiremos la operación de clonado que será la utilizada para el proceso de clonación.
* **ConcretePrototypeN:** Implementa la Prototype y hace uso del método clone para realizar el clonado de la nueva clase deseada.

**Ejemplo:**

**index.php**

```
<?php

namespace RefactoringGuru\Prototype\Conceptual;

/**
 * La clase de ejemplo tiene capacidad de clonación. 
 * Veremos cómo se clonarán los valores de campo con diferentes tipos.
 */
class Prototype
{
    public $primitive;
    public $component;
    public $circularReference;

    /**
     * PHP tiene soporte de clonación incorporado. Puede "clonar" un objeto sin definir ningún método especial 
     * siempre que tenga campos de tipos primitivos.
     * Los campos que contienen objetos conservan sus referencias en un objeto clonado.
     * Por lo tanto, en algunos casos, es posible que desee clonar también esos objetos referenciados. Puede 
     * hacer esto en un método especial `__clone ()`.
     */
    public function __clone()
    {
        $this->component = clone $this->component;

        // La clonación de un objeto que tiene un objeto anidado con referencia inversa requiere 
        // un tratamiento especial. Una vez completada la clonación, el objeto anidado debe 
        // apuntar al objeto clonado, en lugar del objeto original.

        $this->circularReference = clone $this->circularReference;
        $this->circularReference->prototype = $this;
    }
}

class ComponentWithBackReference
{
    public $prototype;

    /**
     * Tenga en cuenta que el constructor no se ejecutará durante la clonación. Si tiene lógica 
     * compleja dentro del constructor, es posible que deba ejecutarla también en el método `__clone`.
     */

    public function __construct(Prototype $prototype)
    {
        $this->prototype = $prototype;
    }
}

/**
 * El código de cliente.
 */

function clientCode()
{
    $p1 = new Prototype();
    $p1->primitive = 245;
    $p1->component = new \DateTime();
    $p1->circularReference = new ComponentWithBackReference($p1);

    $p2 = clone $p1;
    if ($p1->primitive === $p2->primitive) {
        echo "Primitive field values have been carried over to a clone. Yay!\n";
    } else {
        echo "Primitive field values have not been copied. Booo!\n";
    }
    if ($p1->component === $p2->component) {
        echo "Simple component has not been cloned. Booo!\n";
    } else {
        echo "Simple component has been cloned. Yay!\n";
    }

    if ($p1->circularReference === $p2->circularReference) {
        echo "Component with back reference has not been cloned. Booo!\n";
    } else {
        echo "Component with back reference has been cloned. Yay!\n";
    }

    if ($p1->circularReference->prototype === $p2->circularReference->prototype) {
        echo "Component with back reference is linked to original object. Booo!\n";
    } else {
        echo "Component with back reference is linked to the clone. Yay!\n";
    }
}

clientCode();
```

**Output.txt**

```
Primitive field values have been carried over to a clone. Yay!
Simple component has been cloned. Yay!
Component with back reference has been cloned. Yay!
Component with back reference is linked to the clone. Yay!
```

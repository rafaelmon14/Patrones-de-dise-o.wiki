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

## Patrones Creacionales
### SINGLETON

Singleton es un patrón de diseño creacional que nos permite asegurarnos de que una clase tenga una única instancia, a la vez que proporciona un punto de acceso global a dicha instancia.

**¿Cuándo se utiliza Singleton?**

Utilizaremos el patrón Singleton cuando por alguna razón necesitemos que exista sólo una instancia (un objeto) de una determinada Clase.

Dicha clase se creará de forma que tenga una propiedad estática y un constructor privado, así como un método público estático que será el encargado de crear la instancia (cuando no exista) y guardar una referencia a la misma en la propiedad estática (devolviendo ésta).

**Aplicabilidad:**

* Utiliza el patrón Singleton cuando una clase de tu programa tan solo deba tener una instancia disponible para todos los clientes; por ejemplo, un único objeto de base de datos compartido por distintas partes del programa.

* Utiliza el patrón Singleton cuando necesites un control más estricto de las variables globales.

**Cómo implementarlo:**

1. Añade un campo estático privado a la clase para almacenar la instancia Singleton.

2. Declara un método de creación estático público para obtener la instancia Singleton.

3. Implementa una inicialización diferida dentro del método estático. Debe crear un nuevo objeto en su primera llamada y colocarlo dentro del campo estático. El método deberá devolver siempre esa instancia en todas las llamadas siguientes.

4. Declara el constructor de clase como privado. El método estático de la clase seguirá siendo capaz de invocar al constructor, pero no a los otros objetos.

5. Repasa el código cliente y sustituye todas las llamadas directas al constructor de la instancia Singleton por llamadas a su método de creación estático.

**Implementación:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xHTnLPQ/Implementacion-Singleton.png" alt="Implementacion-Singleton" border="0"></a>

1. La clase Singleton declara el método estático `obtenerInstancia` que devuelve la misma instancia de su propia clase.

El constructor del Singleton debe ocultarse del código cliente. La llamada al método `obtenerInstancia `debe ser la única manera de obtener el objeto de Singleton.

**Ejemplo:**

**index.php**

```
<?php

namespace RefactoringGuru\Singleton\Conceptual;

/**
 * La clase Singleton define el método `GetInstance` que sirve 
 * como alternativa al constructor y permite a los clientes acceder a 
 * la misma instancia de esta clase una y otra vez.
 */
class Singleton
{
    /**
     * La instancia de Singleton se almacena en un campo estático. Este campo es una matriz, 
     * porque permitiremos que nuestro Singleton tenga subclases. Cada elemento de esta matriz será una 
     * instancia de una subclase de Singleton específica. Verás cómo funciona esto en un momento.
     */
    private static $instances = [];

    /**
     * El constructor de Singleton siempre debe ser privado para evitar llamadas de 
     * construcción directas con el operador `new`.
     */
    protected function __construct() { }

    /**
     * El Singleton no deben ser clonables.
     */
    protected function __clone() { }

    /**
     * El Singleton no deben poder restaurarse a partir de cadenas.
     */
    public function __wakeup()
    {
        throw new \Exception("Cannot unserialize a singleton.");
    }

    /**
     * Este es el método estático que controla el acceso a la instancia de singleton. 
     * En la primera ejecución, crea un objeto singleton y lo coloca en el campo estático. En ejecuciones 
     * posteriores, devuelve el objeto existente del cliente almacenado en el campo estático.
     *
     * Esta implementación le permite crear una subclase de la clase Singleton 
     * mientras mantiene solo una instancia de cada subclase.
     */
    public static function getInstance(): Singleton
    {
        $cls = static::class;
        if (!isset(self::$instances[$cls])) {
            self::$instances[$cls] = new static();
        }

        return self::$instances[$cls];
    }

    /**
     * Finalmente, cualquier singleton debe definir alguna lógica empresarial, 
     * que se puede ejecutar en su instancia.
     */
    public function someBusinessLogic()
    {
        // ...
    }
}

/**
 * El código de cliente.
 */
function clientCode()
{
    $s1 = Singleton::getInstance();
    $s2 = Singleton::getInstance();
    if ($s1 === $s2) {
        echo "Singleton works, both variables contain the same instance.";
    } else {
        echo "Singleton failed, variables contain different instances.";
    }
}

clientCode();
```

**Output.txt**

```
Singleton works, both variables contain the same instance.
```
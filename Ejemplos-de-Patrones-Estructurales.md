# EJEMPLOS DE PATRONES DE DISEÑO
## Patrones Estructurales
### DECORATOR

Decorator es un patrón de diseño estructural que te permite añadir funcionalidades a objetos colocando estos objetos dentro de objetos encapsuladores especiales que contienen estas funcionalidades.

**¿Cuándo se utiliza Decorator?**

Utilizaremos Decoratos cuando necesitemos añadir responsabilidades a objetos individuales de forma dinámica y transparente, se puede revocar responsabilidades antes asignadas a nuestros objetos.

La extensión mediante herencia viola los principios SOLID. Necesitamos extender la funcionalidad de una clase pero la herencia no es una solución viable.

Necesitamos extender la funcionalidad de un objeto en tiempo de ejecución e incluso eliminarla si fuera necesario.

**Aplicabilidad:** 

* Utiliza el patrón Decorator cuando necesites asignar funcionalidades adicionales a objetos durante el tiempo de ejecución sin descomponer el código que utiliza esos objetos.

* Utiliza el patrón cuando resulte extraño o no sea posible extender el comportamiento de un objeto utilizando la herencia.

**Cómo implementarlo:**

1. Asegúrate de que tu dominio de negocio puede representarse como un componente primario con varias capas opcionales encima.

2. Decide qué métodos son comunes al componente primario y las capas opcionales. Crea una interfaz de componente y declara esos métodos en ella.

3. Crea una clase concreta de componente y define en ella el comportamiento base.

4. Crea una clase base decoradora. Debe tener un campo para almacenar una referencia a un objeto envuelto. El campo debe declararse con el tipo de interfaz de componente para permitir la vinculación a componentes concretos, así como a decoradores. La clase decoradora base debe delegar todas las operaciones al objeto envuelto.

5. Asegúrate de que todas las clases implementan la interfaz de componente.

6. Crea decoradores concretos extendiéndolos a partir de la decoradora base. Un decorador concreto debe ejecutar su comportamiento antes o después de la llamada al método padre (que siempre delega al objeto envuelto).

7. El código cliente debe ser responsable de crear decoradores y componerlos del modo que el cliente necesite.

**Implementación:**

<a href="https://ibb.co/smxJ6tD"><img src="https://i.ibb.co/xC98f3c/Decorator.png" alt="Decorator" border="0"></a>

* **Component:** Clase abstracta o interfaz que deben poseer los objetos que necesiten ser 'decorados'.

* **ConcreteComponent:** Componente real al cual se la pueden añadir responsabilidades adicionales.

* **Decorator:** Se trata de una clase abstracta que contiene una referencia al componente asociado. Debe implementar a la interfaz Componente, en la que delegará la funcionalidad real.

* **ConcreteDecorator:** Elemento real que añadirá las funcionalidades y/o responsabilidades al componente objetivo.

**Ejemplo:**

**index.php**

```
<?php

namespace RefactoringGuru\Decorator\Conceptual;

/**
 * La interfaz del componente base define las operaciones 
 *que los decoradores pueden modificar.
 */
interface Component
{
    public function operation(): string;
}

/**
 * Los componentes concretos proporcionan implementaciones predeterminadas de las operaciones. 
 *Puede haber varias variaciones de estas clases.
 */
class ConcreteComponent implements Component
{
    public function operation(): string
    {
        return "ConcreteComponent";
    }
}

/**
 * La clase base Decorator sigue la misma interfaz que los otros componentes.
 * El propósito principal de esta clase es definir la interfaz de envoltura para todos los 
 * decoradores de concreto. La implementación predeterminada del código de empaquetado 
 * puede incluir un campo para almacenar un componente empaquetado y los medios para inicializarlo.
 */
class Decorator implements Component
{
    /**
     * @var Component
     */
    protected $component;

    public function __construct(Component $component)
    {
        $this->component = $component;
    }

    /**
     * El decorador delega todo el trabajo al componente envuelto.
     */
    public function operation(): string
    {
        return $this->component->operation();
    }
}

/**
 * Los decoradores de hormigón llaman al objeto envuelto y alteran su resultado de alguna manera.
 */
class ConcreteDecoratorA extends Decorator
{
    /**
     * Los decoradores pueden llamar a la implementación principal de la operación, en lugar de 
     * llamar directamente al objeto envuelto. Este enfoque simplifica la extensión de las 
     * clases de decoradores.
     */
    public function operation(): string
    {
        return "ConcreteDecoratorA(" . parent::operation() . ")";
    }
}

/**
 * Los decoradores pueden ejecutar su comportamiento antes o después de 
 * la llamada a un objeto envuelto.
 */
class ConcreteDecoratorB extends Decorator
{
    public function operation(): string
    {
        return "ConcreteDecoratorB(" . parent::operation() . ")";
    }
}

/**
 * El código del cliente funciona con todos los objetos que utilizan la interfaz del componente. 
 * De esta manera, puede permanecer independiente de las clases concretas de componentes 
 * con los que trabaja.
 */
function clientCode(Component $component)
{
    // ...

    echo "RESULT: " . $component->operation();

    // ...
}

/**
 * De esta manera, el código del cliente puede admitir ambos componentes simples ...
 */
$simple = new ConcreteComponent();
echo "Client: I've got a simple component:\n";
clientCode($simple);
echo "\n\n";

/**
 * ... Así como los decorados.
 *
 * Tenga en cuenta cómo los decoradores pueden envolver no solo componentes simples sino 
 * también a los demás decoradores.
 */
$decorator1 = new ConcreteDecoratorA($simple);
$decorator2 = new ConcreteDecoratorB($decorator1);
echo "Client: Now I've got a decorated component:\n";
clientCode($decorator2);

```

**Output.txt**

```
Client: I've got a simple component:
RESULT: ConcreteComponent

Client: Now I've got a decorated component:
RESULT: ConcreteDecoratorB(ConcreteDecoratorA(ConcreteComponent))
```

## PATRONES ESTRUCTURALES

### FLYWEIGHT

Flyweight es un patrón de diseño estructural que te permite mantener más objetos dentro de la cantidad disponible de RAM compartiendo las partes comunes del estado entre varios objetos en lugar de mantener toda la información en cada objeto.

**¿Cuándo se utiliza Flyweight?**

Este patrón resulta tremendamente útil para evitar crear un gran número de objetos similares, mejorando con ello el rendimiento de la aplicación.

No se trata de crear muchos objetos de forma dinámica, sino de crear sólo un objeto intermedio para cada entidad concreta.
El patrón Flyweight es simplemente una optimización. **Antes de aplicarlo, asegúrate de que tu programa tenga un problema de consumo de RAM** provocado por tener una gran cantidad de objetos similares en la memoria al mismo tiempo. Asegúrate de que este problema no se pueda solucionar de otra forma sensata.

**Aplicabilidad** 

* Utiliza el patrón Flyweight únicamente cuando tu programa deba soportar una enorme cantidad de objetos que apenas quepan en la RAM disponible.

**Cómo implementarlo:**

1. Divide los campos de una clase que se convertirá en flyweight en dos partes:

    * el estado intrínseco: los campos que contienen información invariable duplicada a través de varios objetos

    * el estado extrínseco: los campos que contienen información contextual única de cada objeto

2. Deja los campos que representan el estado intrínseco en la clase, pero asegúrate de que sean inmutables. Deben llevar sus valores iniciales únicamente dentro del constructor.

3. Repasa los métodos que utilizan campos del estado extrínseco. Para cada campo utilizado en el método, introduce un nuevo parámetro y utilízalo en lugar del campo.

4. Opcionalmente, crea una clase fábrica para gestionar el grupo de objetos flyweight, buscando uno existente antes de crear uno nuevo. Una vez que la fábrica esté en su sitio, los clientes sólo deberán solicitar objetos flyweight a través de ella. Deberán describir el flyweight deseado pasando su estado intrínseco a la fábrica.

5. El cliente deberá almacenar o calcular valores del estado extrínseco (contexto) para poder invocar métodos de objetos flyweight. Por comodidad, el estado extrínseco puede moverse a una clase contexto separada junto con el campo referenciador del flyweight.

**Implementación:**

<a href="https://ibb.co/Qn9VsQk"><img src="https://i.ibb.co/mtJKQT0/Flyweight.png" alt="Flyweight" border="0"></a>

* La clase **FabricaDeLineas** (**FabricaDePesosLigeros** en el diagrama anterior) guardará referencias a objetos **ILineaLigera** (**PesoLigero** en el diagrama anterior) (los cuales son creados una sola vez por cada tipo de línea).

* Así según el ejemplo, cuando se desea dibujar una línea de color azul se crea un objeto **ILineaLigera** (**PesoLigero** en el diagrama anterior), pero cuando se quiere crear otra similar se accede al objeto ya almacenado en la lista (observa que para ello hace uso del patrón Singleton).

* De este modo si por ejemplo se desean crear mil líneas... no es necesario crear un objeto para cada una de ellas.

**Ejemplo:**


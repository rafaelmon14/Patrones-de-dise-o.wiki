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

**main.py**

```
class Component():
    """
    La interfaz del componente base define las operaciones que los decoradores pueden modificar.
    """

    def operation(self) -> str:
        pass


class ConcreteComponent(Component):

    """
    Los componentes concretos proporcionan implementaciones predeterminadas de las operaciones. 
    Puede haber varias variaciones de estas clases.
    """

    def operation(self) -> str:
        return "ConcreteComponent"


class Decorator(Component):

    """
    La clase base Decorator sigue la misma interfaz que los otros componentes. El propósito principal de 
    esta clase es definir la interfaz de envoltura para todos los decoradores de concreto. La implementación 
    predeterminada del código de empaquetado puede incluir un campo para almacenar un componente empaquetado y los 
    medios para inicializarlo.
    """

    _component: Component = None

    def __init__(self, component: Component) -> None:
        self._component = component

    @property
    def component(self) -> str:

        """
        El decorador delega todo el trabajo al componente envuelto.
        """

        return self._component

    def operation(self) -> str:
        return self._component.operation()


class ConcreteDecoratorA(Decorator):

    """
   Los decoradores de hormigón llaman al objeto envuelto y alteran su resultado de alguna manera.
    """

    def operation(self) -> str:

        """
        Los decoradores pueden llamar a la implementación principal de la operación, en lugar de llamar 
        directamente al objeto envuelto. Este enfoque simplifica la extensión de las clases de decoradores.
        """
        return f"ConcreteDecoratorA({self.component.operation()})"


class ConcreteDecoratorB(Decorator):

    """
    Los decoradores pueden ejecutar su comportamiento antes o después de la llamada a un objeto envuelto.
    """

    def operation(self) -> str:
        return f"ConcreteDecoratorB({self.component.operation()})"


def client_code(component: Component) -> None:
    """
    El código del cliente funciona con todos los objetos que utilizan la interfaz del componente. 
    De esta manera, puede permanecer independiente de las clases concretas de componentes con los que trabaja.
    """

    # ...

    print(f"RESULT: {component.operation()}", end="")

    # ...


if __name__ == "__main__":
    # De esta manera, el código del cliente puede admitir ambos componentes simples...
    simple = ConcreteComponent()
    print("Client: I've got a simple component:")
    client_code(simple)
    print("\n")

    # ... Así como los decorados.
    #
    # Tenga en cuenta cómo los decoradores pueden envolver no solo componentes simples sino 
    # también a los demás decoradores.

    decorator1 = ConcreteDecoratorA(simple)
    decorator2 = ConcreteDecoratorB(decorator1)
    print("Client: Now I've got a decorated component:")
    client_code(decorator2)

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

**main.py**

```
import json
from typing import Dict


class Flyweight():
    """
    Flyweight almacena una parte común del estado (también llamada estado intrínseco) que pertenece 
    a múltiples entidades comerciales reales. Flyweight acepta el resto del estado (estado extrínseco, 
    único para cada entidad) a través de sus parámetros de método.
    """

    def __init__(self, shared_state: str) -> None:
        self._shared_state = shared_state

    def operation(self, unique_state: str) -> None:
        s = json.dumps(self._shared_state)
        u = json.dumps(unique_state)
        print(f"Flyweight: Visualización compartida ({s}) estado único ({u}).", end="")


class FlyweightFactory():
    """
    Flyweight Factory crea y gestiona los objetos Flyweight. Asegura que los pesos mosca se compartan 
    correctamente. Cuando el cliente solicita un peso mosca, la fábrica devuelve una instancia 
    existente o crea una nueva, si aún no existe.
    """

    _flyweights: Dict[str, Flyweight] = {}

    def __init__(self, initial_flyweights: Dict) -> None:
        for state in initial_flyweights:
            self._flyweights[self.get_key(state)] = Flyweight(state)

    def get_key(self, state: Dict) -> str:

        """
        Devuelve un hash de cadena Flyweight para un estado determinado.
        """

        return "_".join(sorted(state))

    def get_flyweight(self, shared_state: Dict) -> Flyweight:

        """
        Devuelve un peso mosca existente con un estado determinado o crea uno nuevo.
        """

        key = self.get_key(shared_state)

        if not self._flyweights.get(key):
            print("FlyweightFactory: No puedo encontrar un flyweight, creando uno nuevo.")
            self._flyweights[key] = Flyweight(shared_state)
        else:
            print("FlyweightFactory: Reutilizando el flyweight existente.")

        return self._flyweights[key]

    def list_flyweights(self) -> None:
        count = len(self._flyweights)
        print(f"FlyweightFactory: Tengo {count} flyweights:")
        print("\n".join(map(str, self._flyweights.keys())), end="")


def add_car_to_police_database(
    factory: FlyweightFactory, plates: str, owner: str,
    brand: str, model: str, color: str
) -> None:
    print("\n\nClient: Agregando un automóvil a la base de datos.")
    flyweight = factory.get_flyweight([brand, model, color])

    # El código del cliente almacena o calcula el estado extrínseco y lo pasa a los métodos de flyweight.

    flyweight.operation([plates, owner])


if __name__ == "__main__":

    """
    El código del cliente generalmente crea un montón de flyweights precargados en la etapa 
    de inicialización de la aplicación.
    """

    factory = FlyweightFactory([
        ["Chevrolet", "Camaro2018", "pink"],
        ["Mercedes Benz", "C300", "black"],
        ["Mercedes Benz", "C500", "red"],
        ["BMW", "M5", "red"],
        ["BMW", "X6", "white"],
    ])

    factory.list_flyweights()

    add_car_to_police_database(
        factory, "CL234IR", "James Doe", "BMW", "M5", "red")

    add_car_to_police_database(
        factory, "CL234IR", "James Doe", "BMW", "X1", "red")

    print("\n")

    factory.list_flyweights()

```

**Output.txt**

```
FlyweightFactory: Tengo 5 flyweights:
Camaro2018_Chevrolet_pink
C300_Mercedes Benz_black
C500_Mercedes Benz_red
BMW_M5_red
BMW_X6_white

Client: Agregando un automóvil a la base de datos.
FlyweightFactory: Reutilizando el flyweight existente.
Flyweight: Visualización compartida (["BMW", "M5", "red"]) estado único (["CL234IR", "James Doe"]).

Client: Agregando un automóvil a la base de datos.
FlyweightFactory: No puedo encontrar un flyweight, creando uno nuevo.
Flyweight: Visualización compartida (["BMW", "X1", "red"]) estado único (["CL234IR", "James Doe"]).

FlyweightFactory: Tengo 6 flyweights:
Camaro2018_Chevrolet_pink
C300_Mercedes Benz_black
C500_Mercedes Benz_red
BMW_M5_red
BMW_X6_white
BMW_X1_red

```
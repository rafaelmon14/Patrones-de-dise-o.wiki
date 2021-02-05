# EJEMPLOS DE PATRONES DE DISEÑO
## Patrones de comportamiento

### COMMAND

El patrón Command nos permite abstraer el código de tal manera que podamos tratar a los objetos como si fueran las ordenes que introducimos un la CLI (Interfaz de Línea de Comandos) del sistema operativo. De esta manera podemos establecer un orden en las peticiones a ciertas órdenes y tratarlas con una cola o estructura general.

Esta transformación te permite parametrizar los métodos con diferentes solicitudes, retrasar o poner en cola la ejecución de una solicitud y soportar operaciones que no se pueden realizar.

**¿Cuándo se utiliza Command?**

Se puede usar el patrón de diseño Command cuando debamos realizar estas acciones:
* Precisamos de colas, pilas u otras estructuras para gestionar las invocaciones.
* Exista la posibilidad de cancelar operaciones.
* Se necesite parametrizar de manera uniforme las invocaciones.
* El momento de ejecución del subprograma o subproceso deba de ser independiente del contexto en el que se invoca.
* Necesitemos realizar llamadas a órdenes cuyos parámetros puedan ser otras órdenes (callbacks).
* Las órdenes que debemos desarrollar son de alto nivel y por debajo son implementadas por órdenes simples (primitivas).

**Aplicabilidad:**

* Utiliza el patrón Command cuando quieras parametrizar objetos con operaciones.
* Utiliza el patrón Command cuando quieras poner operaciones en cola, programar su ejecución, o ejecutarlas de forma remota.
* Utiliza el patrón Command cuando quieras implementar operaciones reversibles.

**Cómo implementarlo:**
1. Declara la interfaz de comando con un único método de ejecución.

2. Empieza extrayendo solicitudes y poniéndolas dentro de clases concretas de comando que implementen la interfaz de comando. Cada clase debe contar con un grupo de campos para almacenar los argumentos de las solicitudes junto con referencias al objeto receptor. Todos estos valores deben inicializarse a través del constructor del comando.

3. Identifica clases que actúen como emisoras. Añade los campos para almacenar comandos dentro de estas clases. Las emisoras deberán comunicarse con sus comandos tan solo a través de la interfaz de comando. Normalmente las emisoras no crean objetos de comando por su cuenta, sino que los obtienen del código cliente.

4. Cambia las emisoras de forma que ejecuten el comando en lugar de enviar directamente una solicitud al receptor.

5. El cliente debe inicializar objetos en el siguiente orden:
   * Crear receptores.
   * Crear comandos y asociarlos con receptores si es necesario.
   * Crear emisores y asociarlos con comandos específicos.

**Implementación:**

<a href="https://ibb.co/6D2trS1"><img src="https://i.ibb.co/HG0PByx/Command.png" alt="Command" border="0"></a>

Donde:

**Command:** interfaz que representa la orden que se pretende ejecutar de manera desacoplada, permitiendo su ejecución mediante el método execute.

**Concrete Command:** implementa **Command** y contiene una referencia al objeto Receiver, el cual contiene la auténtica funcionalidad. La implementación de execute se compondrá de una serie de acciones realizadas por Receiver.

**Receiver:** Objeto que implementa la funcionalidad que deseamos implementar en el **Command**. Uno o varios de sus métodos serán llamados a la hora de invocar a la función execute del **Command**.

**Invoker:** clase encargada de invocar el método **Command.execute()**.

**Client:** Establece la configuración del **ConcreteCommand** y el **Receiver**.

**Ejemplo:**

**main.rb**

```
# La interfaz de comandos declara un método para ejecutar un comando.
class Command
  # @abstract
  def execute
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end
end

# Algunos comandos pueden implementar operaciones simples por sí mismos.
class SimpleCommand < Command
  # @param [String] payload
  def initialize(payload)
    @payload = payload
  end

  def execute
    puts "SimpleCommand: See, I can do simple things like printing (#{@payload})"
  end
end

# Sin embargo, algunos comandos pueden delegar operaciones más complejas a otros objetos, 
# llamados "receptores".
class ComplexCommand < Command
  # Los comandos complejos pueden aceptar uno o varios objetos receptores junto con 
  # cualquier dato de contexto a través del constructor.
  def initialize(receiver, a, b)
    @receiver = receiver
    @a = a
    @b = b
  end

  # Los comandos pueden delegar a cualquier método de un receptor.
  def execute
    print 'ComplexCommand: Complex stuff should be done by a receiver object'
    @receiver.do_something(@a)
    @receiver.do_something_else(@b)
  end
end

# Las clases Receiver contienen una lógica empresarial importante. Saben realizar todo 
# tipo de operaciones, asociadas a la realización de una solicitud. De hecho, cualquier 
# clase puede servir como Receptor.
class Receiver
  # @param [String] a
  def do_something(a)
    print "\nReceiver: Working on (#{a}.)"
  end

  # @param [String] b
  def do_something_else(b)
    print "\nReceiver: Also working on (#{b}.)"
  end
end

# El invocador está asociado con uno o varios comandos. Envía una solicitud al comando.

class Invoker
  # Initialize commands.

  # @param [Command] command
  def on_start=(command)
    @on_start = command
  end

  # @param [Command] command
  def on_finish=(command)
    @on_finish = command
  end

  # El Invoker no depende de clases concretas de comandos o receptores. El Invocador pasa una 
  # solicitud a un receptor indirectamente, ejecutando un comando.

  def do_something_important
    puts 'Invoker: Does anybody want something done before I begin?'
    @on_start.execute if @on_start.is_a? Command

    puts 'Invoker: ...doing something really important...'

    puts 'Invoker: Does anybody want something done after I finish?'
    @on_finish.execute if @on_finish.is_a? Command
  end
end

# El código del cliente puede parametrizar un invocador con cualquier comando.
invoker = Invoker.new
invoker.on_start = SimpleCommand.new('Say Hi!')
receiver = Receiver.new
invoker.on_finish = ComplexCommand.new(receiver, 'Send email', 'Save report')

invoker.do_something_important

```

**Output.txt**

```
Invoker: Does anybody want something done before I begin?
SimpleCommand: See, I can do simple things like printing (Say Hi!)
Invoker: ...doing something really important...
Invoker: Does anybody want something done after I finish?
ComplexCommand: Complex stuff should be done by a receiver object
Receiver: Working on (Send email.)
Receiver: Also working on (Save report.)
```


## Patrones de comportamiento

### STRATEGY

Strategy es un patrón de diseño de comportamiento que te permite definir una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables.

**¿Cuándo se utiliza Strategy?**

Podemos hacer uso de este patrón para crear un objeto que pueda comportarse de formas diferentes (lo cual se definirá en el momento de su instanciación o creación).

**Aplicabilidad:**

* Utiliza el patrón Strategy cuando quieras utiliza distintas variantes de un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución.

* Utiliza el patrón Strategy cuando tengas muchas clases similares que sólo se diferencien en la forma en que ejecutan cierto comportamiento.

* Utiliza el patrón para aislar la lógica de negocio de una clase, de los detalles de implementación de algoritmos que pueden no ser tan importantes en el contexto de esa lógica.

* Utiliza el patrón cuando tu clase tenga un enorme operador condicional que cambie entre distintas variantes del mismo algoritmo.

**Cómo implementarlo:**

1. En la clase contexto, identifica un algoritmo que tienda a sufrir cambios frecuentes. También puede ser un enorme condicional que seleccione y ejecute una variante del mismo algoritmo durante el tiempo de ejecución.

2. Declara la interfaz estrategia común a todas las variantes del algoritmo.

3. Uno a uno, extrae todos los algoritmos y ponlos en sus propias clases. Todas deben implementar la misma interfaz estrategia.

4. En la clase contexto, añade un campo para almacenar una referencia a un objeto de estrategia. Proporciona un modificador set para sustituir valores de ese campo. La clase contexto debe trabajar con el objeto de estrategia únicamente a través de la interfaz estrategia. La clase contexto puede definir una interfaz que permita a la estrategia acceder a sus datos.

5. Los clientes de la clase contexto deben asociarla con una estrategia adecuada que coincida con la forma en la que esperan que la clase contexto realice su trabajo principal.

**Implementación:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vBTjr9F/Strategy.png" alt="Strategy" border="0"></a>

* Se crea la interface **IAritmetica** (**IEstrategia** en el diagrama anterior), en la que definimos el método que deberán contener las clases que la implementen.

* La clase **OperacionAritmetica** (**Contexto** en el diagrama anterior) contiene una referencia a un objeto de tipo **IAritmetica** (**IEstrategia** en el diagrama anterior), para así poder utilizarlo cuando sea necesario.

* Al inicio del programa creamos tres instancias de **OperacionAritmetica** (**Contexto** en el diagrama anterior), indicando el comportamiento que deberá tener cada una de ellas.

* A continuación se realizan las operaciones y se muestra el resultado.

**Ejemplos:** 

```
# El contexto define la interfaz de interés para los clientes.
class Context
  # El contexto mantiene una referencia a uno de los objetos de estrategia. El Contexto no 
  # conoce la clase concreta de una estrategia. Debería funcionar con todas las estrategias 
  # a través de la interfaz de estrategia.
  attr_writer :strategy

  # Por lo general, el contexto acepta una estrategia a través del constructor, 
  # pero también proporciona un establecedor para cambiarlo en tiempo de ejecución.
  def initialize(strategy)
    @strategy = strategy
  end

  # Por lo general, el contexto permite reemplazar un objeto de estrategia en tiempo de ejecución.
  def strategy=(strategy)
    @strategy = strategy
  end

  # El contexto delega parte del trabajo al objeto Estrategia en lugar de implementar 
  # varias versiones del algoritmo por sí solo.
  def do_some_business_logic
    # ...

    puts 'Context: Sorting data using the strategy (not sure how it\'ll do it)'
    result = @strategy.do_algorithm(%w[a b c d e])
    print result.join(',')

    # ...
  end
end

# La interfaz de la estrategia declara operaciones comunes a todas las versiones 
# compatibles de algún algoritmo.
#
# El contexto utiliza esta interfaz para llamar al algoritmo definido por Concrete Strategies.
class Strategy
  # @abstract
  #
  # @param [Array] data
  def do_algorithm(_data)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end
end

# Las estrategias concretas implementan el algoritmo siguiendo la interfaz básica de la estrategia. 
# La interfaz los hace intercambiables en Context.

class ConcreteStrategyA < Strategy
  # @param [Array] data
  #
  # @return [Array]
  def do_algorithm(data)
    data.sort
  end
end

class ConcreteStrategyB < Strategy
  # @param [Array] data
  #
  # @return [Array]
  def do_algorithm(data)
    data.sort.reverse
  end
end

# El código del cliente elige una estrategia concreta y la pasa al contexto. 
# El cliente debe conocer las diferencias entre estrategias para poder tomar la decisión correcta.

context = Context.new(ConcreteStrategyA.new)
puts 'Client: Strategy is set to normal sorting.'
context.do_some_business_logic
puts "\n\n"

puts 'Client: Strategy is set to reverse sorting.'
context.strategy = ConcreteStrategyB.new
context.do_some_business_logic

```

**Output.txt**

```
Client: Strategy is set to normal sorting.
Context: Sorting data using the strategy (not sure how it'll do it)
a,b,c,d,e

Client: Strategy is set to reverse sorting.
Context: Sorting data using the strategy (not sure how it'll do it)
e,d,c,b,a
```
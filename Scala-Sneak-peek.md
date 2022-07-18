<h1> Un pequeño vistazo a Scala</h1>
<p>
  El objetivo de esta pagina es tener un primer acercamiento a los conceptos principales de Scala varios ejemplos para ilustrar cada concepto.
</p>

## Reglas de evaluacion

- Llamado por valor: evalua los argumentos de la funcion antes de llamar a la funcion. 
- Llamado por nombre: evalua la funcion y luego evalua los argumentos si es necesario. 

<!-- code -->
```scala
    def example = 2      // evaluated when called
    val example = 2      // evaluated immediately
    lazy val example = 2 // evaluated once when needed

    def square(x: Double)    // call by value
    def square(x: => Double) // call by name
    def myFct(bindings: Int*) =  ...  // bindings is a sequence of int, containing a varying # of arguments
```

## Funciones de orden superior

Estas son funciones que reciben funciones como parametros o retornan otras funciones.
```scala
    // sum takes a function that takes an integer and returns an integer then
    // returns a function that takes two integers and returns an integer
    def sum(f: Int => Int): (Int, Int) => Int =
      def sumf(a: Int, b: Int): Int = f(a) + f(b)
      sumf

    // same as above. Its type is (Int => Int) => (Int, Int) => Int
    def sum(f: Int => Int)(a: Int, b: Int): Int =  ...

    // Called like this
    sum((x: Int) => x * x * x)          // Anonymous function, i.e. does not have a name
    sum(x => x * x * x)                 // Same anonymous function with type inferred

    def cube(x: Int) = x * x * x
    sum(x => x * x * x)(1, 10) // sum of 1 cubed and 10 cubed
    sum(cube)(1, 10)           // same as above
```

## Currying

Consiste en convertir una funcion con multiples argumentos en una funcion que tiene 
un solo argumento y retorna otra funcion.
```scala
    def f(a: Int, b: Int): Int // uncurried version (type is (Int, Int) => Int)
    def f(a: Int)(b: Int): Int // curried version (type is Int => Int => Int)
```
Aplicando curry a una funcion existente :
```scala
    val f2: (Int, Int) => Int = f // uncurried version (type is (Int, Int) => Int)
    val f3: Int => Int => Int = f2.curried // transform it to a curried version (type is Int => Int => Int)
    val f4: (Int, Int) => Int = Function.uncurried(f3) // go back to the uncurried version (type is (Int, Int) => Int)
```

## Clases
Al igual que en Java, en Scala se pueden codificar clases y crear instancias de las mismas 
```scala
    class MyClass(x: Int, val y: Int,
                          var z: Int):        // Defines a new type MyClass with a constructor
                                              // x will not be available outside MyClass
                                              // val will generate a getter for y
                                              // var will generate a getter and a setter for z
      require(y > 0, "y must be positive")    // precondition, triggering an IllegalArgumentException if not met
      def this (x: Int) =  ...                // auxiliary constructor
      def nb1 = x                             // public method computed every time it is called
      private def test(a: Int): Int =  ...    // private method
      val nb3 = x + y                         // computed only once
      override def toString =                 // overridden method
          x + ", " + y
    end MyClass

    new MyClass(1, 2, 3) // creates a new object of type
```

`this` hace referencia al objeto actual, `assert(<condition>)` valida posible errores `AssertionError` se usa en caso de que no se cumpla la condicion del `assert(<condition>)`. Consulte [`scala.Predef`](https://www.scala-lang.org/api/current/scala/Predef$.html) para más informacion respecto `require`, `assume` y `assert`.

## End markers
Cuando el contenido de una clase, objeto, trait method or valor se vuelve largo, ver
donde termina puede ser dificil. 

En estas situaciones , Scala permite marcar explicitamente donde se termina el contenido  usando la palabra reservada `end` con el nombre de la definicion:

```scala
    class MyClass(a: Int, b: String):
      // body
    end MyClass

    object MyObject:
      // body
    end MyObject

    trait MyTrait:
      // body
    end MyTrait

    def myMethod(name: String): Unit =
      println(s"Hello $name")
    end myMethod

    val myVal: Int =
      42
    end myVal
```

## Operadores

`myObject myMethod 1` es lo mismo que hacer `myObject.myMethod(1)`

Los nombres de los operadores pueden ser alfanumeros o simbolicos (e.g. `x1`, `*`, `+?%&`, `vector_++`, `counter_=`)

La precedencia de un operador está determinada por su primer carácter, con el siguiente orden creciente de prioridad:

    (all letters)
    |
    ^
    &
    < >
    = !
    :
    + -
    * / %
    (all other special characters)

La asociatividad de un orepador está determinada por su ultimo caracter:
Esta asociatvidad es por la derecha si el operador termina en `:`, en caso contrario es asociativo por la izquierda.


## Jerarquia de Clases
```scala
    abstract class TopLevel:     // abstract class
      def method1(x: Int): Int   // abstract method
      def method2(x: Int): Int =  ...
    end TopLevel

    class Level1 extends TopLevel:
      def method1(x: Int): Int = ...
      override def method2(x: Int): Int = ... // TopLevel's method2 needs to be explicitly overridden
    end Level1

    object MyObject extends TopLevel:
      ...  // defines a singleton object. No other instance can be created
```

Para hacer una aplicacion ejecutable en Scala se puede usar
:

```scala
    @main def run(args: Array[String]) =
      println("Hello world")
```

o
```scala
    object Hello extends App:
      println("Hello World")
```

## Organizacion de clases 

- Las clases y los objetos estan ordenados en paquetes (`package myPackage`).

- Estos paquetes pueden ser referenciados por medio de `imports`  (`import myPackage.MyClass`, `import myPackage.*`,
`import myPackage.{MyClass1, MyClass2}`, `import myPackage.{MyClass1 => A}`)

- Tambien pueden ser referenciados por medio del nombre del paquete (`new myPackage.MyClass1`).

- Todas las clases de los pauqtes `scala` and `java.lang` asi como los del objeto `scala.Predef` son importados automaticamente.

- Los Traits son similares a las interfaces de Java, excepto que los Traits si pueden tener atributos no abstractos:
```scala
        trait Planar:
	   ...
        class Square extends Shape with Planar
```

## Tipos parametrizados 

Son similares a las clases genericas de Java. Estas puede aplicar a clases y traits o funciones.
```scala
    class MyClass[T](arg1: T):
      ...

    MyClass[Int](1)
    MyClass(1)   // the type is being inferred, i.e. determined based on the value arguments
```

Es posible poner una restriccion sobre los tipos que se pueden usar, e.g.
```scala
    def myFct[T <: TopLevel](arg: T): T = ... // T must derive from TopLevel or be TopLevel
    def myFct[T >: Level1](arg: T): T = ...   // T must be a supertype of Level1
    def myFct[T >: Level1 <: TopLevel](arg: T): T = ...
```

## Varianza
<p>
  Este concepto hace refencia a la correlación de relaciones de subtipificación de tipos complejos y las relaciones de subtipificación de sus tipos componentes. Scala admite anotaciones de varianza de parámetros de tipo de clases genéricas, para permitirles ser covariantes, contravariantes o invariantes si no se utilizan anotaciones.
</p>

Dado `A <: B`

Si `C[A] <: C[B]`, `C` es covariante

Si `C[A] >: C[B]`, `C` es contravariante

En caso contrario  C es invariante> 
```scala
    class C[+A]  // C is covariant
    class C[-A]  // C is contravariant
    class C[A]   // C is nonvariant
```

Para una funcion, si `A2 <: A1` y `B1 <: B2`, entonces `A1 => B1 <: A2 => B2`.

Las funciones deben ser  contravariantes en sus argumentos y covariantes en el tipo de sus resultados, e.g.
```scala
    trait Function1[-T, +U]:
      def apply(x: T): U
    // Variance check is OK because T is contravariant and U is covariant

    class Array[+T]:
      def update(x: T) // variance checks fails
```

## Pattern Matching

Pattern matching es usado para descomponer estructuras de datos :
```scala
    unknownObject match
      case MyClass(n) => ...
      case MyClass2(a, b) => ...
```

Acá hay unos ejemplos: 
```scala
    (someList: List[T]) match
      case Nil => ...          // empty list
      case x :: Nil => ...     // list with only one element
      case List(x) => ...      // same as above
      case x :: xs => ...      // a list with at least one element. x is bound to the head,
                               // xs to the tail. xs could be Nil or some other list.
      case 1 :: 2 :: cs => ... // lists that starts with 1 and then 2
      case (x, y) :: ps => ... // a list where the head element is a pair
      case _ => ...            // default case if none of the above matches
```

El ultimo ejemplo nos muestra que cada patron consiste de sub-patrones: solo coincide con la lista cuando por lo menos un elemento es un par ordenado. Y `x` e `y` son patrones que coinciden con un tipo especifico.

### Options

Pattern matching  tambien puede ser usado para valores `Option`. Algunas 
funciones (como `Map.get`) retornan un valor de tipo `Option[T]` el cual 
puede ser de tipo `Some[T]` o de tipo `None`:
```scala
    val myMap = Map("a" -> 42, "b" -> 43)

    def getMapValue(s: String): String =
      myMap get s match
        case Some(nb) => "Value found: " + nb
        case None => "No value found"

    getMapValue("a")  // "Value found: 42"
    getMapValue("c")  // "No value found"
```
La mayoria de las veces cuando se escribe un pattern match en un valor de option,
la misma expresion puede escrita usando el combinador de metodos de la clase `Option`.
Por ejemplo, la funcion `getMapValue`puede ser escrita de la siguiente forma:

```scala
    def getMapValue(s: String): String =
      myMap.get(s).map("Value found: " + _).getOrElse("No value found")
```

### Pattern Matching en funciones anonimas 

Pattern matches tambien son usados frecuentemente en funciones anonimas:
```scala
    val options: List[Option[Char]] = Some('a') :: None :: Some('b') :: Nil
    val chars: List[Char] = options.map(o => o match {
      case Some(ch) => ch
      case None => 'z'
    })
```

El lugar de  `o => o match { case ... }`, se puede escribir `{case ...}`, asi es ejemplo anterior se hace más conciso. 
```scala
    val chars: List[Char] = options.map {
      case Some(ch) => ch
      case None => 'z'
    }
```

## Colecciones

Scala define varias clases de colecciones :

### Clases base

- [`Iterable`](https://www.scala-lang.org/api/current/scala/collection/Iterable.html) (collections you can iterate on)
- [`Seq`](https://www.scala-lang.org/api/current/scala/collection/Seq.html) (ordered sequences)
- [`Set`](https://www.scala-lang.org/api/current/scala/collection/Set.html)
- [`Map`](https://www.scala-lang.org/api/current/scala/collection/Map.html) (lookup data structure)

###  Collecciones Immutables

- [`List`](https://www.scala-lang.org/api/current/scala/collection/immutable/List.html) (linked list, provides fast sequential access)
- [`Stream`](https://www.scala-lang.org/api/current/scala/collection/immutable/Stream.html) (same as List, except that the tail is evaluated only on demand)
- [`Vector`](https://www.scala-lang.org/api/current/scala/collection/immutable/Vector.html) (array-like type, implemented as tree of blocks, provides fast random access)
- [`Range`](https://www.scala-lang.org/api/current/scala/collection/immutable/Range.html) (ordered sequence of integers with equal spacing)
- [`String`](http://docs.oracle.com/javase/1.5.0/docs/api/java/lang/String.html) (Java type, implicitly converted to a character sequence, so you can treat every string like a `Seq[Char]`)
- [`Map`](https://www.scala-lang.org/api/current/scala/collection/immutable/Map.html) (collection that maps keys to values)
- [`Set`](https://www.scala-lang.org/api/current/scala/collection/immutable/Set.html) (collection without duplicate elements)

### Colecciones mutables

- [`Array`](https://www.scala-lang.org/api/current/scala/Array.html) (Scala arrays are native JVM arrays at runtime, therefore they are very performant)


### Ejemplos

```scala
    val fruitList = List("apples", "oranges", "pears")
    // Alternative syntax for lists
    val fruit = "apples" :: ("oranges" :: ("pears" :: Nil)) // parens optional, :: (pronounced cons) is right-associative
    fruit.head   // "apples"
    fruit.tail   // List("oranges", "pears")
    val empty = List()
    val empty = Nil

    val nums = Vector("louis", "frank", "hiromi")
    nums(1)                     // element at index 1, returns "frank", complexity O(log(n))
    nums.updated(2, "helena")   // new vector with a different string at index 2, complexity O(log(n))

    val fruitSet = Set("apple", "banana", "pear", "banana")
    fruitSet.size    // returns 3: there are no duplicates, only one banana

    val r: Range = 1 until 5 // 1, 2, 3, 4
    val s: Range = 1 to 5    // 1, 2, 3, 4, 5
    1 to 10 by 3  // 1, 4, 7, 10
    6 to 1 by -2  // 6, 4, 2

    val s = (1 to 6).toSet
    s.map(_ + 2) // adds 2 to each element of the set

    val s = "Hello World"
    s filter (c => c.isUpper) // returns "HW"; strings can be treated as Seq[Char]

    // Operations on sequences
    val xs = List(...)
    xs.length         // number of elements, complexity O(n)
    xs.last           // last element (exception if xs is empty), complexity O(n)
    xs.init           // all elements of xs but the last (exception if xs is empty), complexity O(n)
    xs take n         // first n elements of xs
    xs drop n         // the rest of the collection after taking n elements
    xs splitAt n      // same as (xs take n, xs drop n)
    xs(n)             // the nth element of xs, complexity O(n)
    xs ++ ys          // concatenation, complexity O(n)
    xs.reverse        // reverse the order, complexity O(n)
    xs updated(n, x)  // same list as xs, except at index n where it contains x, complexity O(n)
    xs indexOf x      // the index of the first element equal to x (-1 otherwise)
    xs contains x     // same as xs indexOf x >= 0
    xs filter p       // returns a list of the elements that satisfy the predicate p
    xs filterNot p    // filter with negated p
    xs partition p    // same as (xs filter p, xs filterNot p)
    xs takeWhile p    // the longest prefix consisting of elements that satisfy p
    xs dropWhile p    // the remainder of the list after any leading element satisfying p have been removed
    xs span p         // same as (xs takeWhile p, xs dropWhile p)

    List(x1, ..., xn) reduceLeft op    // (...(x1 op x2) op x3) op ...) op xn
    List(x1, ..., xn).foldLeft(z)(op)  // (...( z op x1) op x2) op ...) op xn
    List(x1, ..., xn) reduceRight op   // x1 op (... (x{n-1} op xn) ...)
    List(x1, ..., xn).foldRight(z)(op) // x1 op (... (    xn op  z) ...)

    xs exists p    // true if there is at least one element for which predicate p is true
    xs forall p    // true if p(x) is true for all elements
    xs zip ys      // returns a list of pairs which groups elements with same index together
    xs.unzip       // opposite of zip: returns a pair of two lists
    xs flatMap f   // applies the function to all elements and concatenates the result
    xs.sum         // sum of elements of the numeric collection
    xs.product     // product of elements of the numeric collection
    xs.max         // maximum of collection
    xs.min         // minimum of collection
    xs.flatten     // flattens a collection of collection into a single-level collection
    xs groupBy f   // returns a map which points to a list of elements
    xs.distinct    // sequence of distinct entries (removes duplicates)

    x +: xs  // creates a new collection with leading element x
    xs :+ x  // creates a new collection with trailing element x

    // Operations on maps
    val myMap = Map("I" -> 1, "V" -> 5, "X" -> 10)  // create a map
    myMap("I")      // => 1
    myMap("A")      // => java.util.NoSuchElementException
    myMap get "A"   // => None
    myMap get "I"   // => Some(1)
    myMap.updated("V", 15)  // returns a new map where "V" maps to 15 (entry is updated)
                            // if the key ("V" here) does not exist, a new entry is added

    // Operations on LazyLists
    val xs = LazyList(1, 2, 3)
    val xs = LazyList.cons(1, LazyList.cons(2, LazyList.cons(3, LazyList.empty))) // same as above
    (1 to 1000).to[LazyList] // => Stream(1, ?)
    x #:: xs // Same as LazyList.cons(x, xs)
             // In the LazyList's cons operator, the second parameter (the tail)
             // is defined as a "call by name" parameter.
             // Note that x::xs always produces a List
    def integers(start: Int = 0): LazyList[Int] = start #:: integers(start + 1) // infinite sequence of integers starting at "start"
    integers(0) drop 10 take 100 // New lazylist starting at 10
```

## Pairs 
```scala
    val pair = ("answer", 42)   // type: (String, Int)
    val (label, value) = pair   // label = "answer", value = 42
    pair(0) // "answer"
    pair(1) // 42
```

## Ordenamiento
Ya hay un clase en la libreria estandar que representa ordenamientos: `scala.math.Ordering[T]` la cual contiene funciones de comparacion tales como 
`lt()` y `gt()` para tipos estandar. Tipos con un orden naturak que puede ser inferido del trait `scala.math.Ordered[T]`.

```scala
    import math.Ordering

    def msort[T](xs: List[T])(using Ordering[T]) = ...
    msort(fruits)(using Ordering.String)
    msort(fruits)  // the compiler figures out the right ordering
```


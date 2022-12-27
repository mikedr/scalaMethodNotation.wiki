# Method notations

## Infix notation
Cuando un método solo tiene un parámetro se lo puede llamar casi como lenguaje natural. Supongamos la siguiente clase:

```
class Person(val name: String, favoriteMovie: String) {
  def likes(movie: String): Boolean = movie == favoriteMovie
  def hangOutWith(otherPerson: Person): String = s"$name hang outs with ${otherPerson.name}"
}
```

El método `likes` se puede invocar:

`println(miguel likes "The Godfather")`

Lo que se denomina **infix notation**

También se llama **operator notation** porque se lo puede ver como un operador entre dos objetos:

```
  val miguel = new Person("Miguel", "The Godfather")
  val gabriela = new Person("Gabriela", "Back to the future")
  println(miguel hangOutWith gabriela)
```

Un tercer nombre para esta notación es "syntactic sugar"

## Prexfix notation
Se puede definir un operador unario así:

`def unary_! : String = s"$name unary operator!"`

Luego se lo puede invocar de dos formar:

```
  println(!miguel) //tipo de invoación 1
  println(gabriela.unary_!) //tipo de invoación 2
```

Solo se puede usar esta notación con los operadores: + , - , ! , ~

## Postfix notation
Solo disponible para métodos sin parámetros. Por ejemplo el método:

  `def isAlive: Boolean = true`

Puede ser usado con **postfix notation**:

`  println(miguel isAlive)`


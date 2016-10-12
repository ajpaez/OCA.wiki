#Declarando una interfaz
Una interfaz define  un contrato sobre lo que tiene que hacer una clase, sin indicar nada acerca de como lo hará la clase. 
Una interfaz puede ser implementada por cualquier clase desde cualquier árbol de herencia. Esto permite tomar diferentes clases y darle una característica común. Una interfaz es una clase 100% abstracta ,es decir no puede tener metodos no  abstractos.

Lo que se declara:
```java 
interface Bounceable
void bounce( );
void setBounceFactor(int bf);
```

Lo que el compilador ve:
```java 
interface Bounceable
Class Tire implements Bounceable
public void bounce( ){...}
```

Lo que una clase que implente una interfaz debe tener:
```java 
Class Tire implements Bounceable
public void bounce( ){...}
public void setBounceFactor(int bf){ }
```

Reglas a la hora de declarar una interfaz:
+ Todos los métodos de una interfaz son de forma implícita public and abstract. 
+ Todas  las variables definidas en una interfaz deben ser public, static y final, por tanto no son variables, son constatntes.
+ Los metodos de una interfaz no deben ser static.
+ Puesto que los metodos de una interfaz son publicos y abstractos, no pueden ser marcados como final, strictfo o native.
+ Una interfaz puede extender una o mas interfaces.
+ Una interfaz solo pueden extender otras interfaces.
+ Una interfaz no puede implementar ninguna interfaz o clase.
+ Una interfaz debe ser declarada con la keywords interface.
+ Los tipos interfaz puedes ser usados polimorficamente.

Declaracion de una interfaz:
> public abstract interface Rollable{}
> public interface Rollable {}

Declaracion de metodos dentro de una interfaz:
```java
public interface Bounceable {
    public abstract void bounce();
    public abstract void setBounceFactor(int bf);
}
```
Los  modificadores public y abstrac son redundantes.

> RECUERDA: TODOS LOS METODOS DE UNA INTERFAZ SON PUBLICOS Y ABSTRACTOS

Las siguientes declaraciones de metodos no compilan:
> final void bounce();        // final and abstract can never be used together, and abstract is implied
> static void bounce();       // interfaces define instance methods
> private void bounce();      // interface methods are always public
> protected void bounce();    // (same as above)


#Declarando constantes de interfaz


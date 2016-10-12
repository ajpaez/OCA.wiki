Los métodos y variables de instancia (no locales) se conocen colectivamente como miembros. Dichos miembros pueden ser declarados con modificadores de acceso y no de acceso.

#Modificadores de acceso
Los miembros de una clase pueden usar cuatro modificadores:
+ public
+ protected
+ default
+ private

El modificador por defecto es el que se tiene cuando no se escribe ningún modificador de acceso en la declaración del miembro.

Es necesario comprender dos accesos diferentes:
+ Cuando el código de un método en una clase puede acceder a miembros de otra clase
+ Cuando una subclase puede heredar miembros de su superclase.

El primer tipo de acceso se produce cuando un método de una clase intenta acceder a un método o una variable de otra clase, usando el operador punto (.) para invocar a un método o recuperar una variable. Por ejemplo:
```java
class Zoo {
  public String coolMethod() {
    return "Wow  baby";
  }
}
class Moo {
  public void useAZoo() {
    Zoo z = new Zoo();
    // If the preceding line compiles Moo has access to the Zoo class
    // But... does it have access to the coolMethod()?
    System.out.println("A Zoo says, " + z.coolMethod());
    // The preceding line works because Moo can access the public method
  }
}
```

El segundo tipo de acceso gira entorno a los miembros de una superclase que son accedidos desde una subclase por herencia. Estamos viendo como una hereda un miembro exactamente como si la subclase lo hubiese implementado.
```java
class Zoo {
  public String coolMethod() {
    return "Wow  baby";
 }
}
class Moo extends Zoo {
  public void useMyCoolMethod() {
    // Does an instance of Moo inherit the coolMethod()?
    System.out.println("Moo says, " + this.coolMethod());
    // The preceding line works because Moo can inherit the public method
    // Can an instance of Moo invoke coolMethod() on an instance of Zoo?
    Zoo z = new Zoo();
    System.out.println("Zoo says, " + z.coolMethod());
    // coolMethod() is public, so Moo can invoke it on a Zoo reference
  }
}
```

##Miembros públicos
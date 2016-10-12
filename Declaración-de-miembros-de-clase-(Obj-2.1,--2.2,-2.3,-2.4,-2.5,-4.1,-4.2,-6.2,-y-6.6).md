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
Cuando un miembro, bien una variable o un método, es declarado como publico, esto significa que todas las otras clases, independientemente del paquete al que pertenezcan, puede ser accedido (suponiendo que la clase es visible).
Para una subclase, si un miembro de la superclase es declarado como publico, la subclase lo hereda aunque no se encuentre en el mismo paquete.
##Miembros privados
Los miembros declarados como privados solo pueden ser accedidos desde el miembro que lo declare. Si se intentan llamar desde otra clase, es como si no existiesen. 
¿Qué ocurre con la herencia de métodos privados?
Cuando se declara un miembro como privado este no puede heredarse. Por tanto una subclase no podrá ver ni utilizar un miembro privado de la superclase. Por todo lo anterior, puede existir en la subclase un método que se llame igual al privado de la superclase, esto no se considera overriding!!. 
##Miembros protected y default
Ambos modificadores de control de acceso son casi idénticos, pero con una diferencia. Un miembro default puede ser accecido solo si la clase que quiere acceder a el está en el mismo paquete, mientras que un miembro protected puede ser accedido por herencia por una subclase incluso si la subclase esta en un paquete diferente. 
La subclase puede acceder a el a través de this, por ejemplo, pero no a través del operador punto, no puede instanciar un objeto de la superclase y esperar poder utilizar el miembro protected. A grandes rasgos protected=herencia.
Las clases que hereden de la subclase que ya heredaba de la superclase que contiene el miembro protected no tienen acceso a los miembros protecteds.

##Variables locales y modificadores de acceso.
Los modificadores de acceso nunca aplican a varables locales.

Combinaciones de modificadores de acceso y su visibilidad:

| Visibility | Public | Protected | Default | Private|
| ------ | ------  | ------ | ------ | ------ |
| From the same class | Yes | Yes | Yes | Yes |
| From any class in the same package | Yes | Yes | Yes | No |
| From a subclass in the same package | Yes | Yes | Yes | No |
| From a subclass outside the same package  | Yes | Yes, through inheritance | No | No |
| From any nonsubclass class outside the package | Yes | No | No | No|

# Modificadores de no acceso
















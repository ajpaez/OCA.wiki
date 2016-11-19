>(OCA Objective 8.5)

La intención de este Objetivo es asegurarse de que está familiarizado con algunas de las excepciones y errores mas comunes que encontrarás como programador Java.

# De donde proviene las excepciones
Las excecpciones son lanzadas desde dos visa distintas:

* Excepciones de la JVM: Estas excepciones o errores son exclusivamente lanzadas por la JVM
* Excepciones programáticas: son excepciones lanzadas explícitamente por la aplicación y/o los programadores.

#Excepciones lanzadas por la JVM

Comenzaremos con un ejemplo claro, NullPointerException, esto ocurre cuando intentamos acceder aun objeto usando una variable de referencia con un valor actual de null, no hay forma de que el compilador encuentre estos errores antes de ejecutar el programa. 
Otro ejemplo, de estas excepciones puede ser StackOverflowError, que se produce cuando la JVM se queda sin memoria.


#Excepciones lanzadas programática-mente

Supongamos que queremos crear nuestro propio metodo para convertir objetos de tipo String a objetos de tipo Integer y decidmos que si no se posible lanzamos una excepcion de tipo NumberFormatException(), esta sería nuestra excepcion a lanzar, o incluso si detectamos que los arguemntos pasados a nuestro metodo no cumplen con algun patron, lanzamos una excepcion de tipo IlegalArgumentException, nuestro codigo quedará como se muestra a continuacion:

```java
Integer parseInt(String s) throws NumberFormatException, IllegalArgumentException {
		boolean parseSuccess = false;

		if (!s.contains("."))
			throw new IllegalArgumentException();

		Integer result = 0;
		// do complicated parsing

		if (!parseSuccess) // if the parsing failed
			throw new NumberFormatException();
		return result;
	}
```

#A Summary of the Exam's Exceptions and Errors


| Exception                                 | Exception Description                                                                                                             | Thrown by        |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|------------------|
| ArrayIndexOutOfBoundsException(Chapter 5) | Thrown when attempting to access anarray with an invalid index value (eithernegative or beyond the length of thearray).           | JVM              |
| ClassCastException(Chapter 2)             | Thrown when attempting to cast areference variable to a type that fails theIS-A test.                                             | JVM              |
| IllegalArgumentException                  | Thrown when a method receives anargument formatted differently than themethod expects.                                            | Programmatically |
| IllegalStateException                     | Thrown when the state of theenvironment doesn't match theoperation being attempted—forexample, using a scanner that's beenclosed. | Programmatically |
| NullPointerException(Chapter 3)           | Thrown when attempting to invoke a method on, or access a property from, areference variable whose current value is null.         | JVM              |
| NumberFormatException(Chapter 6)          | Thrown when a method that converts a String to a number receives a Stringthat it cannot convert.                                  | Programmatically |
| AssertionError                            | Thrown when an assert statement's boolean test returns false                                                                      | Programmatically |
| ExceptionInInitializerError(Chapter 2)    | Thrown when attempting to initialize astatic variable or an initialization block.                                                 | JVM              |
| StackOverflowError(Chapter 6)             | Typically thrown when a methodrecurses too deeply. (Each invocation isadded to the stack.)                                        | JVM              |
| NoClassDefFoundError                      | Thrown when the JVM can't find aclass it needs, because of a commandlineerror,a classpath issue, or a missing .class file.        | JVM              |
* Regularidad discernible
* Un patrón es algo que se repite o que es común.
* Cuando no se sabe que hacer es buena idea apoyarse en ciertos principios (1. ¿Por qué hago esto?, 2. ¿Lo que hago tiene sentido? y 3. No reinventar la rueda (si la solución al problema existe, úsala)
* Los diseñadores experimentados usan soluciones que les funcionan según la situación (Basados en nuevos diseños o experiencia)
* Los patrones son bien conocidos alrededor del mundo (además de ser una buena práctica)
* Los patrones se dividen en propósito y alcance (Propósito siendo lo que hace y alcance a que situaciones aplica)
* 2 propósitos principales: Encapsular el conocimiento y entender como se crearon las clases.

OBSERVER

* Define una o varias dependencias entre objetos para que cuando un objeto cambie de estado notifique y actualice a todos los dependientes

SINGLETON

* También llamado instancia única
* Punto de acceso global
* Restringe la creación de objetos pertenecientes a una sola clase
*No permite que mas de 1 instancia sea creada
* La propia clase crea la instancia
* Declara privado el constructor de clase

ABSTRACT FACTORY

* Crea clases abstractas (Por ello su nombre)
* Recomendable cuando hay que crear los diferentes objetos de la misma familia
* Ejemplo: Una clase que crea pizzas, de diferentes ingredientes y lugares

FACADE

* Necesidad de estructurar un entorno de programación y reducir su complejidad
* Se usa cuando se necesita una interfaz simple
* También cuando se requiere desacoplar un sistema de sus clientes

ADAPTER

* Proviene de "Adaptar"
* Se usa para transformar de una interfaz a otra
* Permite a clases incompatibles por interfaz trabajar juntas
* Recomendable usarse cuando se desea usar una clase existente pero en otra interfaz

# Código

### Singleton

`public class EagerInitializedSingleton {
    
    private static final EagerInitializedSingleton instance = new EagerInitializedSingleton();
    
    //private constructor to avoid client applications to use constructor
    private EagerInitializedSingleton(){}

    public static EagerInitializedSingleton getInstance(){
        return instance;
    }
}`

### Observer

`public abstract class Observer {

    protected Sujeto sujeto;

    public abstract void update();

}`

### BinObserver

`public class BinObserver extends Observer {

    public BinObserver(Sujeto subject) {

        this.sujeto = subject;

        this.sujeto.add(this);

    }



    public void update()

    {

        System.out.print(" " + Integer.toBinaryString(sujeto.getState()));

    }

}`

### HexObserver

`public class HexObserver extends Observer {

    public HexObserver(Sujeto subject) {

        this.sujeto = subject;

        this.sujeto.add(this);

    }



    public void update() {

        System.out.print(" " + Integer.toHexString(sujeto.getState()));

    }

}`

### OctObserver

`public class HexObserver extends Observer {

    public HexObserver(Sujeto subject) {

        this.sujeto = subject;

        this.sujeto.add(this);

    }



    public void update() {

        System.out.print(" " + Integer.toHexString(sujeto.getState()));

    }

}`

### AbstractFactory

`public abstract class AbstractFactory {

	   abstract Color getColor(String color);

	   abstract Shape getShape(String shape) ;

}`




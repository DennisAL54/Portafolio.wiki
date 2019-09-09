* Primero en entrar ultimo en salir
* Permite acceso a solo un ítem, el ultimo insertado
* Si se remueve el último da acceso al anterior
* Juegan un rol vital en muchas situaciones
* Los procesadores las usan de forma intensiva
* Los compiladores las usan para interpretar el lenguaje
* Muchos algoritmos necesitan usar pilas
* Funciones principales:
1. Pop: Lee elemento y lo saca
2. Push: Añade elemento
3. Peek: Lee elemento

# Código 

### StackArray

`public class StackArray {

        private int maxSize;

        private Object[] stackArray;

        private int top = 0;



        public StackArray(int maxSize){

            this.maxSize = maxSize;

            stackArray = new Object[maxSize];

        }



        public void push(Object newObject){

            if (top < maxSize) {

                this.stackArray[++top] = newObject;

            } else {

                System.out.println("StackArray is full");

            }

        }



        public Object pop() {

            return this.stackArray[top--];

        }



        public Object peek() {

            return this.stackArray[top];

        }



        public boolean isEmpty(){

            return top == 0;

        }



        public static void main(String[] args){

            StackArray stackArray = new StackArray(10);

            stackArray.push("Dato1");

            stackArray.push("Dato2");

            stackArray.push("Dato3");



            while (!stackArray.isEmpty()){

                System.out.println(stackArray.pop());

            }



            System.out.println("------");

        }

}`

### StackList

`package linear;



import linear.simple.LinkedList;

import linear.simple.Node;



public class StackList<T> {

    private LinkedList<T> stackList = new LinkedList();



    public void push(T newElement) {

        this.stackList.insertFirst(newElement);

    }



    public Node<T> pop() {

        return this.stackList.deleteFirst();

    }



    public Node<T> peek() {

        return this.stackList.getHead();

    }



    public boolean isEmpty(){

        return this.stackList.isEmpty();

    }



    public static void main(String[] args){

        StackList stackList = new StackList();

        stackList.push("Dato1");

        stackList.push("Dato2");

        stackList.push("Dato3");



        while (!stackList.isEmpty()){

            System.out.println(stackList.pop().getData());

        }



        System.out.println("------");

    }



}`
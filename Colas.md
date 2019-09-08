* Usado para abstraer en muchas situaciones reales
* El primer elemento en entrar es el primero en salir
* Funciones:
1. Enqueue: Añade un elemento al final de la lista
2. Dequeue: remueve un elemento del frente de la lista
3. Peek: Obtiene un elemento sin removerlo

## Código

### QueueArray


`package linear;



import linear.simple.Node;



public class QueueArray {

        private int maxSize;

        private Object[] queueArray;

        private int front = 0;

        private int rear = 0;

        private int nItems = 0;



        public QueueArray(int maxSize){

            this.maxSize = maxSize;

            queueArray = new Object[maxSize];

        }



        public void enqueue(Object element) {





            System.out.println("Front: " + (this.front + 1) % this.maxSize);

            this.queueArray[this.front] = element;

            this.front = (this.front + 1) % this.maxSize;

            this.nItems++;

        }



        public Object dequeue() {

            Object toReturn = this.queueArray[this.rear];

            this.queueArray[this.rear] = null;

            System.out.println("Rear: " + (this.rear + 1) % this.maxSize);

            this.rear = (this.rear + 1) % this.maxSize;

            this.nItems--;

            return toReturn;

        }



        public boolean isEmpty(){

            return nItems == 0;

        }



    public static void main(String[] args){

        QueueArray queueArray = new QueueArray(10);



        queueArray.enqueue("Dato1");

        queueArray.enqueue("Dato2");

        queueArray.enqueue("Dato3");

        queueArray.enqueue("Dato4");

        while (!queueArray.isEmpty()){

            System.out.println(queueArray.dequeue());

        }

        queueArray.enqueue("Dato5");

        while (!queueArray.isEmpty()){

            System.out.println(queueArray.dequeue());

        }

        System.out.println("------");

    }



}
`

### QueueList

`package linear;





import linear.simple.Node;



public class QueueList<T> {

        private Node<T> head = null;

        private Node<T> tail = null;



        public void enqueue(T item) {

            Node newBNode = new Node(item);

            if (isEmpty()) {

                head = newBNode;

            } else {

                tail.next = newBNode;

            }

            tail = newBNode;

        }



        public T dequeue() {

            if (isEmpty()) {

                return null;

            }

            T item = head.getData();

            if (tail == head) {

                tail = null;

            }

            head = head.next;

            return item;

        }



        public T peek() {

            if (head == null) {

                return null;

            }

            return head.getData();

        }



        public int size() {

            int count = 0;

            for (Node node = head; node != null; node = node.next) {

                count++;

            }

            return count;

        }



        public boolean isEmpty() {

            return head == null;

        }



    public static void main(String[] args){

        QueueList queueList = new QueueList();



        queueList.enqueue("Dato1");

        queueList.enqueue("Dato2");

        queueList.enqueue("Dato3");

        queueList.enqueue("Dato4");

        while (!queueList.isEmpty()){

            System.out.println(queueList.dequeue());

        }

        queueList.enqueue("Dato5");

        while (!queueList.isEmpty()){

            System.out.println(queueList.dequeue());

        }

        System.out.println("------");

    }



}`


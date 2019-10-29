### ¿Como se compara la eficiencia?

* Elige la operación central del algoritmo
* Mide la eficiencia según el # de elementos

### Selection Sort

* Se selecciona el elemento mas bajo
* Comenzando por el inicio, se busca el elemento mas bajo y se coloca en la posición seleccionada
* Se avanza una posición y se repite el proceso

### Bubble sort 

* Compara elementos por parejas
* Si el elemento menor está después del mayor, las posiciones se cambian (swap)
* Se repite el proceso con todos los elementos de la lista
* El proceso acaba cuando se recorre la lista sin realizar ningún swap

### Quick Sort
* Conocido como ordenamiento rápido
* Se elige un pivote, seguidamente se colocan los elementos mayores a la derecha y los menores a la izquierda.
* Luego se aplica el proceso recursivamente a las listas resultantes
* La lista estará ordenada cuando solo haya listas de 1 elemento

### Insertion Sort

* Elige un elemento y lo compara con el resto en reversa (De su posición al inicio)
* El elemento se "inserta" en la posición que le corresponde

### Shell Sort

* Propuesto por Donald L. Shell en 1959
* Basado en Insertion Sort, pero con características que aumentan dramáticamente su rendimiento
* Bueno para Arrays de tamaño medio

### Merge Sort

* Merge significa "Mezcla" o "Unión"
* En el merge sort, la lista se considera ordenada si es de largo 1 o 0
* Cuando es una lista con mas elementos, el metodo merge divide en 2 la lista a ordenar
* Se aplica merge sort recursivamente a las listas nuevas, cuando las listas estan logradas, se mezclan

### Radix Sort
* Usa una aproximación diferente a otros algoritmos
* Mientras que otros algoritmos utilizan una "llave" en el algoritmo como una unidad atómica, radix la descompone en dígitos y ordena el algoritmo basado en ello

# Código

### Selection Sort

`
public class SelectionSort {

    public static int[] doSelectionSort(int[] arr){



        for (int i = 0; i < arr.length - 1; i++){

            int index = i;

            for (int j = i + 1; j < arr.length; j++)

                if (arr[j] < arr[index])

                    index = j;

            int smallerNumber = arr[index];

            arr[index] = arr[i];

            arr[i] = smallerNumber;

        }

        return arr;

    }



    public static void main(String a[]){



        int[] arr1 = {2,34,10,7};

        int[] arr2 = doSelectionSort(arr1);

        for(int i:arr2){

            System.out.print(i);

            System.out.print(", ");

        }

    }

}`

### Bubble Sort

`
public class BubbleSort {

        public static void bubble_srt(int array[]) {

            int n = array.length;

            int k;

            for (int m = 0; m < n; m++) {

                for (int i = 0; i < n - 1; i++) {

                    k = i + 1;

                    if (array[i] > array[k]) {

                        int temp;

                        temp = array[i];

                        array[i] = array[k];

                        array[k] = temp;

                    }

                }

                printNumbers(array);

            }

        }

        private static void swapNumbers(int i, int j, int[] array) {



        }



        private static void printNumbers(int[] input) {

            for (int i = 0; i < input.length; i++) {

                System.out.print(input[i] + ", ");

            }

            System.out.println("\n");

        }



        public static void main(String[] args) {

            int[] input = { 4, 2, 9, 6, 23, 12, 34, 0, 1 };

            bubble_srt(input);

        }

    }`

### Quick Sort

`public class Quicksort  {

        private int[] numbers;

        private int number;

        public void sort(int[] values) {

            // check for empty or null array

            if (values ==null || values.length==0){

                return;

            }

            this.numbers = values;

            number = values.length;

            quicksort(0, number - 1);

        }

        private void quicksort(int low, int high) {

            int i = low, j = high;

            int pivot = numbers[low + (high-low)/2];

            while (i <= j) {

                while (numbers[i] < pivot) {

                    i++;

                }

                while (numbers[j] > pivot) {

                    j--;

                }

                if (i <= j) {

                    exchange(i, j);

                    i++;

                    j--;

                }

            }

            if (low < j)

                quicksort(low, j);

            if (i < high)

                quicksort(i, high);

        }

        private void exchange(int i, int j) {

            int temp = numbers[i];

            numbers[i] = numbers[j];

            numbers[j] = temp;

        }

    }`

### Insertion Sort

`public class InsertionSort {



    void sort(int arr[]){

        int n = arr.length;

        for (int i=1; i<n; ++i){

            int key = arr[i];

            int inicio = i-1;

            while (inicio>=0 && arr[inicio] > key){

                arr[inicio+1] = arr[inicio];

                inicio = inicio-1;

            }

            arr[inicio+1] = key;

            printArray(arr, inicio, i + 1);

        }

    }



    public static int[] doInsertionSort(int[] input){

        int temp;

        for (int i = 1; i < input.length; i++) {

            for(int j = i ; j > 0 ; j--){

                if(input[j-1] > input[j]){

                    temp = input[j];

                    input[j] = input[j-1];

                    input[j-1] = temp;

                    printArray(input, j-1, j);

                }

            }



        }

        return input;

    }



    static void printArray(int arr[], int i1, int i2){

        int n = arr.length;

        for (int i=0; i<n; ++i)

            if(i == i1)

                System.out.print(arr[i] + " " + i1 + "-" + i2 + " ");

            else System.out.print(arr[i] + " ");

        System.out.println();

    }



    public static void main(String args[]){

        int arr[] = {14, 33, 27, 10, 35, 19, 42, 44};



        InsertionSort ob = new InsertionSort();

        printArray(arr, 0, 0);

        System.out.println("----------------------------");

        ob.doInsertionSort(arr);





    }

`
### Shell Sort

`public class ShellSort {

    static void printArray(int arr[]){

        int n = arr.length;

        for (int i=0; i<n; ++i)

            System.out.print(arr[i] + " ");

        System.out.println();

    }



    public int sort(int arr[]){

        int n = arr.length;

        for (int gap = n/2; gap > 0; gap /= 2){

            for (int i = gap; i < n; i += 1){

                int temp = arr[i];

                 int j = 0;

                for (j = i; j >= gap && arr[j - gap] > temp; j -= gap)

                    arr[j] = arr[j - gap];

                arr[j] = temp;

            }

        }

        return 0;

    }



    public static void main(String args[]){

        int arr[] = {14, 7, 3, 12, 9, 11, 6, 2};

        System.out.println("Antes de ordenar");

        printArray(arr);



        ShellSort ob = new ShellSort();

        ob.sort(arr);



        System.out.println("Después de ordenar");

        printArray(arr);

    }`

### Merge Sort

`public class MergeSort {

    private int[] numeros;

    private int[] auxiliar;



    private int longitud;



    public void sort(int[] valores) {

        this.numeros = valores;

        longitud = valores.length;

        this.auxiliar = new int[longitud];

        mergesort(0, longitud - 1);

        print();

    }



    private void print(){

        for(int i = 0; i < longitud; i++){

            System.out.print(this.numeros[i] + " ");

        }



    }



    private void mergesort(int primero, int ultimo) {

        if (primero < ultimo) {

            int mitad = primero + (ultimo - primero) / 2;

            mergesort(primero, mitad);

            mergesort(mitad + 1, ultimo);

            merge(primero, mitad, ultimo);

        }

    }



    private void merge(int primero, int mitad, int ultimo) {

        for (int i = primero; i <= ultimo; i++) {

            auxiliar[i] = numeros[i];

        }



        int i = primero;

        int j = mitad + 1;

        int k = primero;

        while (i <= mitad && j <= ultimo) {

            if (auxiliar[i] <= auxiliar[j]) {

                numeros[k] = auxiliar[i];

                i++;

            } else {

                numeros[k] = auxiliar[j];

                j++;

            }

            k++;

        }

        while (i <= mitad) {

            numeros[k] = auxiliar[i];

            k++;

            i++;

        }

     }

    public static void main(String[] args){

        MergeSort mergeSort = new MergeSort();

        int[] valores =  {12, 34, 54, 2, 3, 4, 21, 1};

        mergeSort.sort(valores);

### Radix Sort

`public class RadixSort {

        // A utility function to get maximum value in arr[]

        static int getMax(int arr[], int n)

        {

            int mx = arr[0];

            for (int i = 1; i < n; i++)

                if (arr[i] > mx)

                    mx = arr[i];

            return mx;

        }



        // A function to do counting sort of arr[] according to

        // the digit represented by exp.

        static void countSort(int arr[], int n, int exp)

        {

            int output[] = new int[n]; // output array

            int i;

            int count[] = new int[10];

            Arrays.fill(count,0);



            // Store count of occurrences in count[]

            for (i = 0; i < n; i++)

                count[ (arr[i]/exp)%10 ]++;



            // Change count[i] so that count[i] now contains

            // actual position of this digit in output[]

            for (i = 1; i < 10; i++)

                count[i] += count[i - 1];



            // Build the output array

            for (i = n - 1; i >= 0; i--)

            {

                output[count[ (arr[i]/exp)%10 ] - 1] = arr[i];

                count[ (arr[i]/exp)%10 ]--;

            }



            // Copy the output array to arr[], so that arr[] now

            // contains sorted numbers according to curent digit

            for (i = 0; i < n; i++)

                arr[i] = output[i];

        }



        // The main function to that sorts arr[] of size n using

        // Radix Sort

        static void radixsort(int arr[], int n)

        {

            // Find the maximum number to know number of digits

            int m = getMax(arr, n);



            // Do counting sort for every digit. Note that instead

            // of passing digit number, exp is passed. exp is 10^i

            // where i is current digit number

            for (int exp = 1; m/exp > 0; exp *= 10)

                countSort(arr, n, exp);

        }



        // A utility function to print an array

        static void print(int arr[], int n)

        {

            for (int i=0; i<n; i++)

                System.out.print(arr[i]+" ");

        }





        /*Driver function to check for above function*/

        public static void main (String[] args)

        {

            int arr[] = {170, 45, 75, 90, 802, 24, 2, 66};

            int n = arr.length;

            radixsort(arr, n);

            print(arr, n);

        }

    }`



    }`

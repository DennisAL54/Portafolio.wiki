* Encuentra un número en un array ORDENADO
* Compara el input con el elemento del centro
* Si el input concuerda, regresa el index a ese elemento
* Se puede ejecutar con el subarray derecho o izquierdo, dependiendo del elemento medio
* El array debe estar ordenado
* O(log(N))

### Código

`public class BinarySearch {

    int[] data = {20, 14, 54,90,99};

    int size = data.length;



    public boolean search(int key){

        int low = 0;

        int high = size - 1;

        while(high >= low) {

            int middle = (low + high) / 2;

            if(data[middle] == key) {

                return true;

            }

            if(data[middle] < key) {

                low = middle + 1;

            }

            if(data[middle] > key) {

                high = middle - 1;

            }

        }

        return false;

    }



    public static void main(String[] args){

        BinarySearch bs = new BinarySearch();

        int key = 99;

        System.out.println("El número " + key + " se encuentra en el array: " + bs.search(key));

    }

}`
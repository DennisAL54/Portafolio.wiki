* Produce valores hash para datos
* Un valor hash es un número genera de un string
* El hash es más pequeño que el texto y la formula usada para generarlo asegura que sea extremadamente improbable formar otro igual
* Método de búsqueda rápido
* La función básica para números es la función identidad
* Se recomiendan números primos
* Algunas desventajas incluyen colisiones inevitables, Dos o más keys con el mismo index y el uso de la función incorrecta

### Código

`public class HashTest {

        public static void main(String args[]){

            HashMap<Integer,String> hm = new HashMap<Integer,String>();

            hm.put(100,"Pedro");

            hm.put(101,"Mario");

            hm.put(102,"Raúl");

            for(Map.Entry m: hm.entrySet()){

                System.out.println(m.getKey()+" "+m.getValue());

            }

        }

}`
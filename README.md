# 28-10-2024

```java
/**
 * 1. Devuelve la suma de todos los números impares contenidos 
 *    en el intervalo cerrado [a, b].
 *    Si a > b, devuelve 0.
 */
public static int sumaImpares(int a, int b) {
    // Si el inicio es mayor que el fin, la suma es 0
    if (a > b) {
        return 0;
    }

    int suma = 0;
    // Recorre el intervalo cerrado [a, b]
    for (int i = a; i <= b; i++) {
        // Comprueba si 'i' es impar
        if (i % 2 != 0) {
            suma += i;
        }
    }
    return suma;
}

/**
 * 2. Comprueba si un número entero es primo.
 *    Devuelve verdadero si es primo, falso en caso contrario.
 *    Nota: 1, 0 y negativos no son primos.
 *
 */
public static boolean esPrimo(int numero) {
    // Los números menores o iguales a 1 no son primos
    if (numero <= 1) {
        return false;
    }
    
    // Se comprueban todos los posibles divisores desde 2
    // hasta el número anterior a él (numero - 1).
    for (int i = 2; i < numero; i++) {
        // Si encontramos un divisor, significa que no es primo
        if (numero % i == 0) {
            return false;
        }
    }
    
    // Si el bucle termina sin encontrar divisores,
    // el número es primo (exceptuando el caso 1, ya manejado).
    return true;
}

/**
 * 3. Devuelve un array de tamaño fijo (clásico) con los números primos
 *    comprendidos entre dos números, de menor a mayor.
 *    Utiliza el método esPrimo.
 *    El orden de los parámetros no importa.
 */
public static int[] buscaPrimosEntre(int num1, int num2) {
    // Determinamos el rango correcto (de menor a mayor)
    int min = Math.min(num1, num2);
    int max = Math.max(num1, num2);
    
    // --- PRIMER RECORRIDO: Contar cuántos primos hay ---
    // Necesario para crear un array de "tamaño fijo" 
    // sin usar ArrayList.
    int contadorPrimos = 0;
    for (int i = min; i <= max; i++) {
        if (esPrimo(i)) { // Reutilizamos el ejercicio 2
            contadorPrimos++;
        }
    }
    
    // --- SEGUNDO RECORRIDO: Crear y rellenar el array ---
    
    // Creamos el array con el tamaño exacto que necesitamos
    int[] primosEncontrados = new int[contadorPrimos];
    
    // Si no hay primos, el array tendrá tamaño 0 (y se devolverá)
    
    int indiceArray = 0; // Índice para rellenar el array
    for (int i = min; i <= max; i++) {
        if (esPrimo(i)) {
            primosEncontrados[indiceArray] = i;
            indiceArray++;
        }
    }
    
    return primosEncontrados;
}

/**
 * 4. Devuelve el número de enteros positivos primos hasta 'ulti' (incluido).
 *    Debe utilizar el método esPrimo.
 */
public static int numeroPrimosHasta(int ulti) {
    
    int contador = 0;
    // Recorremos desde 1 hasta ulti
    for (int i = 1; i <= ulti; i++) {
        if (esPrimo(i)) { // Usamos el método del ejercicio 2
            contador++;
        }
    }
    // Ejemplo: (1) -> 0 esPrimo(1) es false, contador = 0. Correcto.
    // Ejemplo: (3) -> 2 esPrimo(2) y esPrimo(3) son true. Correcto.
    return contador;
}

/**
     * 5. Invierte la posición de los dígitos de un número entero positivo.
     * Ej: 3974 -> 4793.
*/
    public static int invertirNumero(int numero) {
        int numeroInvertido = 0;
        int resto;

        // Mientras queden dígitos en el número original
        while (numero > 0) {
            // 1. Obtenemos el último dígito
            resto = numero % 10;
            
            // 2. Construimos el número invertido "empujando" los dígitos
            // anteriores una posición a la izquierda (multiplicando por 10)
            // y sumando el nuevo último dígito.
            numeroInvertido = (numeroInvertido * 10) + resto;
            
            // 3. Eliminamos el último dígito del número original
            numero = numero / 10;
        }
        
        return numeroInvertido;
    }



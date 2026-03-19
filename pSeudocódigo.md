    // Procedimiento TreeSort 
    
    (lista: arreglo de elementos comparables)

    // 1. Crear un árbol binario de búsqueda vacío
    árbol ← ÁrbolBinarioBúsqueda vacío

    // 2. Insertar todos los elementos del arreglo en el árbol
    Para cada elemento en lista hacer
        Insertar(elemento, árbol)
    Fin Para

    // 3. Realizar recorrido inorden para obtener la lista ordenada
    listaOrdenada ← arreglo vacío
    RecorridoInorden(raíz del árbol, listaOrdenada)

    // 4. Devolver o copiar la lista ordenada al arreglo original (opcional)
    Copiar listaOrdenada a lista

    Fin Procedimiento

    // Subprocedimiento: Insertar un valor en el BST
    Procedimiento Insertar(valor, nodo)
    Si nodo es nulo Entonces
        nodo ← nuevo Nodo(valor)
    Sino Si valor < nodo.valor Entonces
        Insertar(valor, nodo.izquierda)
    Sino Si valor > nodo.valor Entonces
        Insertar(valor, nodo.derecha)
    Sino
        // Manejo de duplicados (opcional: ignorar, agregar a derecha, etc.)
        Insertar(valor, nodo.derecha)  // o manejar según criterio
    Fin Si
    Fin Procedimiento

    // Subprocedimiento: Recorrido Inorden (izquierda-raíz-derecha)
    Procedimiento RecorridoInorden(nodo, lista)
    Si nodo no es nulo Entonces
        RecorridoInorden(nodo.izquierda, lista)
        Agregar nodo.valor a lista
        RecorridoInorden(nodo.derecha, lista)
    Fin Si
    // Fin Procedimiento### 
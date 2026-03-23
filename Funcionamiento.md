# 🔧 Cómo funciona Tree Sort – Explicación detallada

**Tree Sort** (también llamado **Binary Tree Sort** o **BST Sort**) es un algoritmo de ordenamiento que aprovecha las propiedades de orden de un **Árbol Binario de Búsqueda (BST)**.

La idea central es muy simple y elegante:

> Construyes un BST insertando todos los elementos → el árbol ya contiene los datos ordenados internamente → solo lees el árbol en **orden in-order** y obtienes la lista ordenada.

## Los 3 pasos fundamentales

1. Crear un **árbol binario de búsqueda vacío**
2. **Insertar** cada elemento del arreglo en el BST (siguiendo la regla BST)
3. Realizar un **recorrido in-order** (izquierda → raíz → derecha) para obtener los elementos ya ordenados

## Regla clave del BST (propiedad fundamental)

Para cada nodo del árbol se cumple siempre:

- Todos los valores en el **subárbol izquierdo** son **menores** que el valor del nodo
- Todos los valores en el **subárbol derecho** son **mayores** que el valor del nodo
- No se permiten duplicados (o se manejan de forma especial según implementación)

Esta propiedad garantiza que el recorrido **in-order** siempre produzca los valores en orden **ascendente**.

## Pseudocódigo completo

```pseudocode
función treeSort(arreglo):
    raíz = null
    
    // Paso 1 y 2: Construir el BST
    para cada elemento en arreglo:
        raíz = insertar(raíz, elemento)
    
    // Paso 3: Recorrer in-order y recolectar resultado
    resultado = []
    recorridoInOrder(raíz, resultado)
    retornar resultado

función insertar(nodo, valor):
    si nodo es null:
        crear nuevo nodo con valor
        retornar nuevo nodo
    
    si valor < nodo.valor:
        nodo.izquierda = insertar(nodo.izquierda, valor)
    sino:
        nodo.derecha = insertar(nodo.derecha, valor)
    
    retornar nodo

función recorridoInOrder(nodo, lista):
    si nodo es null:
        retornar
    
    recorridoInOrder(nodo.izquierda, lista)     // izquierda primero
    agregar nodo.valor a lista                   // raíz después
    recorridoInOrder(nodo.derecha, lista)       // derecha al final
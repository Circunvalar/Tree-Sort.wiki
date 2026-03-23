# 🌳 Tree Sort

**Tree Sort** (también conocido como **BST Sort** o **Binary Tree Sort**) es un algoritmo de ordenamiento basado en **Binary Search Tree (BST)**.  

Inserta todos los elementos en un BST y luego realiza un **recorrido In-Order** para obtener la lista ordenada.

> **"El árbol ya guarda los elementos ordenados; solo hay que leerlos en el orden correcto."**

## 📋 Índice rápido
- [Historia →](./Historia)
- [Cómo funciona →](./Funcionamiento)
- [Complejidad →](./Complejidad)

# 🌳 Tree Sort (Ordenamiento por Árbol Binario de Búsqueda)

**Tree Sort** es un algoritmo de ordenamiento que utiliza un **Árbol Binario de Búsqueda (BST – Binary Search Tree)** para ordenar una lista de elementos.

**Definición principal:**

> Tree Sort consiste en:
> 1. Insertar todos los elementos de la lista en un árbol binario de búsqueda (BST).
> 2. Realizar un **recorrido in-order** (izquierda → raíz → derecha) del árbol.
>  
> El resultado del recorrido in-order es precisamente la lista ordenada de forma ascendente.

Es un algoritmo **estable** (en su implementación básica), **online** (puede procesar elementos a medida que llegan) y muy intuitivo para entender el concepto de ordenamiento basado en estructuras de datos dinámicas.

## ¿Por qué se llama "Tree Sort"?

Porque transforma el problema de ordenamiento en un problema de **construcción y recorrido de un árbol**.  
El BST mantiene automáticamente la propiedad de orden: todos los nodos a la izquierda de uno son menores, y todos a la derecha son mayores.

## Ejemplo visual rápido

**Entrada**: [5, 2, 8, 1, 9, 3]

Después de insertar en BST y hacer in-order → resultado: [1, 2, 3, 5, 8, 9]

![Ejemplo de Binary Search Tree usado en Tree Sort](https://media.geeksforgeeks.org/wp-content/uploads/20240502183132/BST.webp)

*(Árbol BST clásico – el recorrido in-order da los valores en orden ascendente)*

Otro ejemplo visual de estructura BST correcta vs incorrecta:

![BST válido vs inválido](https://cdn.programiz.com/sites/tutorial2program/files/bst-vs-not-bst.png)

*(Izquierda: BST correcto → Tree Sort funciona. Derecha: estructura inválida → no sirve para ordenar)*

## Características clave

- **Ventaja principal**: Muy fácil de entender y enseñar (ideal para aprender estructuras de datos).
- **Complejidad promedio**: O(n log n) tiempo y O(n) espacio.
- **Peor caso**: O(n²) si los datos ya están ordenados (árbol degenerado en línea).
- **Variantes modernas**: Usar AVL, Red-Black o Splay Tree para garantizar O(n log n) siempre.
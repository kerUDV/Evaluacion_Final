Kerwin Mendez -- 202200969
# Árbol Binario de Búsqueda (BST) — Java

Implementación de un Árbol Binario de Búsqueda desde cero en Java, sin librerías nativas de árboles.

## Estructura del proyecto

```
src/
├── Nodo.java   # Clase del nodo (valor, hijo izquierdo, hijo derecho)
├── BST.java    # Lógica del árbol (insert, search, delete, recorridos)
└── Main.java   # Demostración completa de todos los métodos
```

## Métodos implementados

| Método | Descripción | Complejidad promedio |
|---|---|---|
| `insert(int valor)` | Inserta un nodo en la posición correcta | O(log n) |
| `search(int valor)` | Retorna true/false si el valor existe | O(log n) |
| `delete(int valor)` | Elimina un nodo manejando los 3 casos | O(log n) |
| `recorridoInOrder()` | Imprime los valores en orden ascendente | O(n) |
| `recorridoPreOrder()` | Raíz → Izquierdo → Derecho | O(n) |
| `recorridoPostOrder()` | Izquierdo → Derecho → Raíz | O(n) |

## Los 3 casos de eliminación

- **Caso 1 — Nodo hoja:** se elimina directamente.
- **Caso 2 — Nodo con un hijo:** se reemplaza por su único hijo.
- **Caso 3 — Nodo con dos hijos:** se reemplaza por el sucesor in-order (el valor mínimo del subárbol derecho).

## Cómo ejecutar

1. Clonar el repositorio
2. Abrir en IntelliJ IDEA
3. Ejecutar `Main.java`

## Video de demostración
https://universidaddavincid-my.sharepoint.com/:f:/g/personal/202200969_estudiante_udv_edu_gt/IgC0Z39zlcfaSLZdyw3vZ6x-AZGH5uLNGlskD-B1JIMcO3w?e=KXfDTM


---

Universidad Da Vinci de Guatemala — Estructuras de Datos

# Arquitectura y Diseño de Datos

**Duración:** 90 minutos  
**Modalidad:** Análisis de Caso (Sin código)

## El Escenario
**"MediFast - Sistema de Logística de Emergencias"**  
Una empresa de suministros médicos urgentes necesita rediseñar el núcleo de su sistema "MediFast". El sistema actual es lento y desorganizado. Su tarea es diseñar la estructura lógica de la nueva versión para gestionar el inventario, los envíos urgentes y las rutas de las ambulancias de entrega.

---

## Requerimientos del Sistema
1. Gestionar un inventario de medicinas (miles de productos) con búsqueda rápida por código de barras.  
2. Manejar las solicitudes de envío que llegan constantemente; algunas son "Código Rojo" (prioridad máxima) y otras son estándar.  
3. Organizar las cajas dentro de las camionetas de reparto (la última caja que entra debe ser la primera en salir para facilitar la descarga).  
4. Calcular la ruta más rápida entre el almacén central y los hospitales en una ciudad con tráfico.  
5. Mantener un historial de cambios en el sistema para poder hacer "Deshacer" (Undo) si un operador comete un error.

---

## Sección I: Selección y Justificación de Estructuras (30%)
(Basado en: Diseño de proyectos, Selección según contexto)

Para cada uno de los siguientes módulos, seleccione la estructura de datos más adecuada (Lista, Pila, Cola, Cola de Prioridad, Árbol, Tabla Hash o Grafo) y justifique su respuesta basándose en la naturaleza de los datos y las operaciones principales (inserción, búsqueda, eliminación).

1. **Módulo de Inventario:** Se necesita consultar si un medicamento existe usando su ID único. La velocidad de búsqueda es crítica. ¿Qué estructura usa y por qué?  
2. **Módulo de Despacho:** Llegan pedidos constantemente. Los pedidos "Código Rojo" deben ser atendidos antes que los pedidos normales, sin importar el orden de llegada. ¿Qué estructura usa y por qué?  
3. **Módulo de Carga de Camión:** Los operarios cargan cajas una encima de otra. Al llegar al destino, deben descargar la caja que está arriba (la última que pusieron). ¿Qué estructura modela este comportamiento físico?

---

## Sección II: Integración de Estructuras (25%)
(Basado en: Integración de Listas, Pilas, Colas y Árboles)

El sistema no funciona con estructuras aisladas. Describa cómo interactúan las estructuras seleccionadas en el siguiente flujo de trabajo:

"Un operador recibe una solicitud, busca el medicamento, lo saca del inventario y lo asigna a una camioneta para su ruta."

**Pregunta:**  
Explique el flujo de datos paso a paso mencionando las estructuras.  
Ejemplo: "El ID entra a la [Estructura A] para validar existencia, si es positivo, se crea un objeto Pedido que entra a la [Estructura B]..."

---

## Sección III: Grafos y Algoritmos de Recorrido (20%)
(Basado en: Implementación de Grafos y Algoritmos)

La ciudad se modela como un conjunto de puntos (Hospitales y Almacenes) conectados por calles con pesos (tiempo de tráfico).

1. **Modelado:** ¿Qué representan los Nodos y qué representan las Aristas en este grafo? ¿Es un grafo dirigido o no dirigido? ¿Ponderado o no ponderado?  
2. **Algoritmo:** Hay un accidente en una avenida principal (una arista bloqueada). El sistema necesita recalcular la ruta más corta desde el Almacén A hasta el Hospital B inmediatamente.  
    - ¿Qué algoritmo de recorrido o camino más corto aplicaría (Dijkstra, Floyd-Warshall, BFS, DFS)? Justifique por qué ese algoritmo es mejor que los otros para este caso específico.

---

## Sección IV: Análisis de Eficiencia (15%)
(Basado en: Análisis de eficiencia en soluciones)

Se propone cambiar la estructura del Historial de Operaciones (usado para la función "Deshacer").

- **Opción A:** Usar una Lista Enlazada Simple donde cada nueva acción se agrega al final.  
- **Opción B:** Usar una Pila (Stack).

**Pregunta:**  
Analice la complejidad temporal (Big O Notation) de la operación "Deshacer" (recuperar el último estado) para ambas opciones. ¿Cuál es más eficiente O(1) vs O(n) y por qué?

---

## Sección V: Documentación Técnica (10%)
(Basado en: La importancia de la documentación)

Usted debe entregar este diseño a un equipo de programadores Junior. Redacte una breve entrada de documentación técnica para el módulo de Grafos (Rutas). La entrada debe incluir:

1. **Descripción del problema:** Qué resuelve este módulo.  
2. **Estructura elegida:** Por qué se eligió.  
3. **Limitaciones conocidas:** Ej.: ¿Qué pasa si una calle no tiene conexión?

---

## Criterios de Evaluación
- Claridad Conceptual: ¿Entiende la diferencia entre LIFO, FIFO y acceso aleatorio?  
- Coherencia: ¿Las estructuras elegidas funcionan bien juntas?  
- Justificación: ¿Usa argumentos de eficiencia (tiempo/memoria) para defender sus ideas?
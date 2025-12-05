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


---
# Respuestas - Arquitectura y Diseño de Datos
## MediFast - Sistema de Logística de Emergencias

---

## Sección I: Selección y Justificación de Estructuras (30%)

### 1. Módulo de Inventario
**Estructura seleccionada:** Tabla Hash (HashMap/Dictionary)

**Justificación:**
- **Búsqueda O(1):** La tabla hash proporciona acceso en tiempo constante promedio usando el ID único (código de barras) como clave.
- **Eficiencia crítica:** Con miles de productos, la búsqueda debe ser instantánea. Otras estructuras como listas O(n) o árboles O(log n) serían más lentas.
- **Operaciones principales:** Inserción O(1), búsqueda O(1), eliminación O(1).
- **Caso de uso ideal:** Cada medicamento tiene un identificador único (código de barras), perfecto para usar como clave hash.

**Alternativa complementaria:** Si además se necesita mantener un orden o realizar búsquedas por rangos, se podría usar un Árbol B+ o un índice secundario, pero la tabla hash es la estructura principal óptima.

---

### 2. Módulo de Despacho
**Estructura seleccionada:** Cola de Prioridad (Priority Queue) implementada con Heap Binario

**Justificación:**
- **Priorización automática:** Permite asignar prioridades numéricas (ej: Código Rojo = 1, Normal = 5).
- **Eficiencia:** Inserción O(log n), extracción del elemento más prioritario O(log n).
- **Manejo dinámico:** Los pedidos llegan constantemente y deben ser procesados según prioridad, no según orden de llegada (FIFO simple no sirve).
- **Justicia en emergencias:** Garantiza que todos los pedidos "Código Rojo" se atiendan antes que cualquier pedido normal.

**Implementación recomendada:** Min-Heap donde el valor más pequeño (mayor prioridad) está en la raíz. Estructura interna: array dinámico para aprovechar localidad de memoria.

---

### 3. Módulo de Carga de Camión
**Estructura seleccionada:** Pila (Stack) - LIFO (Last In, First Out)

**Justificación:**
- **Modelo físico perfecto:** Replica exactamente el comportamiento de apilar cajas (la última que entra es la primera que sale).
- **Operaciones principales:** Push O(1) para cargar, Pop O(1) para descargar.
- **Simplicidad operativa:** Los operarios no necesitan reorganizar la carga, simplemente toman la caja superior.
- **Restricción física real:** Es prácticamente imposible sacar una caja del medio sin descargar las superiores primero.

**Implementación:** Puede ser con lista enlazada (operaciones en un extremo) o array dinámico con puntero al tope.

---

## Sección II: Integración de Estructuras (25%)

### Flujo de Trabajo Completo: "Procesamiento de Solicitud"

**Paso 1: Recepción de Solicitud**
- La solicitud llega con datos: {ID_Medicamento, Cantidad, Prioridad, Hospital_Destino}.
- El sistema crea un objeto `Pedido` con timestamp.

**Paso 2: Validación en Inventario**
- El ID_Medicamento se busca en la **Tabla Hash de Inventario**.
- Operación: `inventario.buscar(ID_Medicamento)` → O(1)
- Si existe y hay stock suficiente, se procede. Si no, se genera alerta de "Stock Insuficiente".

**Paso 3: Actualización de Inventario**
- Se actualiza la cantidad disponible en la **Tabla Hash**.
- Operación: `inventario[ID_Medicamento].cantidad -= cantidad_solicitada` → O(1)

**Paso 4: Encolado por Prioridad**
- El objeto `Pedido` completo se inserta en la **Cola de Prioridad del Módulo de Despacho**.
- Operación: `colaDespacho.insertar(pedido, prioridad)` → O(log n)
- Los pedidos "Código Rojo" automáticamente se posicionan al frente.

**Paso 5: Asignación a Camioneta**
- El despachador extrae el pedido de mayor prioridad de la **Cola de Prioridad**.
- Operación: `pedido_urgente = colaDespacho.extraerMax()` → O(log n)
- Se identifica la camioneta más cercana al destino usando el **Grafo de Rutas**.

**Paso 6: Cálculo de Ruta Óptima**
- Se ejecuta algoritmo de camino más corto en el **Grafo** (Dijkstra).
- Input: Nodo_Almacén, Nodo_Hospital_Destino.
- Output: Secuencia de calles con tiempo estimado.

**Paso 7: Carga Física**
- El operario prepara las cajas y las carga en la camioneta.
- Cada caja se registra en la **Pila de Carga** de esa camioneta específica.
- Operación: `cargaCamion.push(caja)` → O(1)
- La última caja cargada (medicamento más crítico) queda arriba para descarga rápida.

**Paso 8: Registro en Historial**
- Toda la operación se registra en una **Pila de Historial** para función Deshacer.
- Se guarda un snapshot del estado: {ID_Operación, Tipo, Timestamp, DatosAnteriores}.

---

## Sección III: Grafos y Algoritmos de Recorrido (20%)

### 1. Modelado del Grafo

**Componentes:**
- **Nodos (Vértices):** Representan ubicaciones físicas:
  - Almacenes centrales
  - Hospitales
  - Puntos de entrega
  - Intersecciones importantes (opcional para mayor precisión)

- **Aristas (Edges):** Representan las calles/rutas que conectan ubicaciones.
  - **Peso:** Tiempo de tráfico en minutos (puede ser dinámico según hora del día).
  - **Atributos adicionales:** Distancia en km, estado (abierta/bloqueada), tipo de vía.

**Características del Grafo:**
- **Dirigido:** SÍ. Las calles pueden tener sentido único o diferente tiempo de recorrido según dirección (tráfico asimétrico).
- **Ponderado:** SÍ. Cada arista tiene un peso que representa el tiempo de viaje.
- **Conexo:** Idealmente sí, pero pueden existir zonas aisladas temporalmente por construcciones.

**Representación recomendada:** Lista de adyacencia con pesos. Cada nodo mantiene una lista de tuplas (nodo_destino, peso_arista). Es más eficiente en memoria que matriz de adyacencia para grafos sparse (ciudades reales).

---

### 2. Algoritmo para Recalculo de Ruta

**Algoritmo seleccionado:** Dijkstra con Heap Binario (Priority Queue)

**Justificación detallada:**

**¿Por qué Dijkstra?**
1. **Pesos positivos:** Los tiempos de tráfico siempre son positivos, requisito de Dijkstra.
2. **Camino más corto desde un origen:** Necesitamos la ruta desde Almacén A hasta Hospital B específico.
3. **Eficiencia:** O((V + E) log V) con heap binario, óptimo para grafos densos urbanos.
4. **Recalculo rápido:** Puede ejecutarse en tiempo real tras bloquear una arista.

**Comparación con otras opciones:**

- **Floyd-Warshall:** O(V³)
  - ❌ **Descartado:** Calcula todos los pares de caminos más cortos, innecesario y extremadamente lento para recalcular cada vez.
  - ✅ **Útil solo para:** Precalcular una matriz de tiempos completa offline, pero no para reaccionar a cambios dinámicos.

- **BFS (Breadth-First Search):** O(V + E)
  - ❌ **Descartado:** Solo funciona con grafos no ponderados (todas las aristas con peso 1).
  - ❌ No considera el tiempo de tráfico, encontraría el camino con menos calles, no el más rápido.

- **DFS (Depth-First Search):** O(V + E)
  - ❌ **Descartado:** No garantiza encontrar el camino más corto.
  - ❌ Puede explorar rutas largas innecesarias antes de encontrar la óptima.

- **A* (Alternativa avanzada):**
  - ✅ **Mejor opción si disponible:** O(E) en promedio con buena heurística.
  - Usa coordenadas GPS para dirigir la búsqueda hacia el destino (distancia euclidiana como heurística).
  - ✅ Más rápido que Dijkstra para rutas específicas origen-destino.
  - Requiere información adicional (coordenadas geográficas).

**Implementación del recalculo:**
```
1. Al detectar bloqueo de calle (arista):
   - Marcar arista como deshabilitada en el grafo
   - O eliminar temporalmente de la lista de adyacencia

2. Ejecutar Dijkstra(Almacén_A, Hospital_B):
   - Usar Priority Queue (Min-Heap) para explorar nodos
   - Ignorar aristas bloqueadas
   - Retornar secuencia de nodos y tiempo total

3. Si no existe camino alternativo:
   - Retornar error "RUTA_NO_DISPONIBLE"
   - Asignar pedido a otra ambulancia/almacén
```

---

## Sección IV: Análisis de Eficiencia (15%)

### Comparación: Lista Enlazada vs Pila para Historial Undo

**Contexto:** Necesitamos almacenar operaciones y recuperar la más reciente para deshacer.

---

#### Opción A: Lista Enlazada Simple (agregar al final)

**Estructura:**
```
HEAD → Operación1 → Operación2 → ... → OperaciónN → NULL
```

**Operación "Deshacer" (recuperar último estado):**
- Necesitamos acceder al último nodo (OperaciónN).
- Debemos recorrer toda la lista desde HEAD hasta el último nodo.
- **Complejidad temporal:** **O(n)** donde n = número de operaciones.
- **Espacio adicional:** O(1) para el recorrido.

**Problemas:**
- Ineficiente para historiales largos (miles de operaciones).
- Cada Undo requiere recorrer toda la lista.

**Optimización posible:** Usar Lista Doblemente Enlazada con puntero al final (tail).
- Acceso al último: O(1)
- Eliminación del último: O(1)
- Pero añade complejidad de mantenimiento de puntero tail.

---

#### Opción B: Pila (Stack)

**Estructura:**
```
TOP → OperaciónN → OperaciónN-1 → ... → Operación1
```

**Operación "Deshacer":**
- Acceso directo al tope de la pila (último elemento añadido).
- **Complejidad temporal:** **O(1)** constante.
- **Operaciones:**
  - `estado = pila.pop()` → O(1)
  - `pila.peek()` (ver sin remover) → O(1)

**Ventajas:**
- Implementación simple y directa.
- LIFO es el comportamiento exacto que necesitamos (último cambio se deshace primero).
- No requiere recorridos ni búsquedas.

---

#### Conclusión y Recomendación

**Ganador: Opción B - Pila**

**Razones:**
1. **Eficiencia:** O(1) vs O(n) es una diferencia crítica.
2. **Semántica natural:** "Deshacer" conceptualmente es "eliminar la última acción" = comportamiento LIFO.
3. **Escalabilidad:** Con miles de operaciones, O(1) garantiza respuesta instantánea.
4. **Simplicidad:** Menos propensa a errores que mantener punteros adicionales.

**Análisis de memoria:**
- Ambas opciones usan O(n) espacio para almacenar n operaciones.
- La pila no tiene overhead adicional significativo.

**Extensión: Redo (Rehacer):**
Si se necesita también "Rehacer", se usan **dos pilas**:
- `pilaUndo`: Operaciones activas
- `pilaRedo`: Operaciones deshechas

```
Undo:
  operacion = pilaUndo.pop()    # O(1)
  pilaRedo.push(operacion)       # O(1)

Redo:
  operacion = pilaRedo.pop()     # O(1)
  pilaUndo.push(operacion)       # O(1)
```

---

## Sección V: Documentación Técnica (10%)

---

### Módulo de Grafos - Sistema de Rutas MediFast

**Versión:** 2.0  
**Última actualización:** Diciembre 2025  
**Responsable:** Equipo de Arquitectura de Datos

---

#### 1. Descripción del Problema

Este módulo resuelve el **cálculo de rutas óptimas** para ambulancias de entrega en entornos urbanos con tráfico variable. El objetivo es minimizar el tiempo de llegada desde almacenes centrales hasta hospitales y puntos de entrega, considerando:

- Distancias reales entre ubicaciones
- Condiciones de tráfico en tiempo real
- Calles bloqueadas por accidentes o construcciones
- Restricciones de sentido único (vías dirigidas)

**Problema específico:** Dados un punto de origen (almacén) y un punto de destino (hospital), determinar la secuencia de calles que minimiza el tiempo total de viaje.

---

#### 2. Estructura Elegida

**Grafo Dirigido Ponderado representado como Lista de Adyacencia**

**Componentes:**

**Nodos (Clase `Ubicacion`):**
```
- id: String (identificador único)
- nombre: String (ej: "Hospital Central")
- coordenadas: (latitud, longitud)
- tipo: Enum {ALMACEN, HOSPITAL, INTERSECCION}
```

**Aristas (Clase `Calle`):**
```
- origen: Ubicacion
- destino: Ubicacion
- peso: Float (tiempo en minutos)
- distancia: Float (km)
- estado: Enum {ABIERTA, BLOQUEADA, CONGESTION}
```

**Estructura principal:**
```
grafo: HashMap<String, List<Arista>>
Clave: ID del nodo origen
Valor: Lista de aristas salientes
```

---

**Justificación de la elección:**

1. **Eficiencia espacial:** O(V + E) - Solo almacena conexiones existentes, no todas las posibles combinaciones.
   - Una ciudad con 100 ubicaciones y 300 calles usa ~400 entradas, no 10,000 (matriz completa).

2. **Recorrido rápido:** Acceder a vecinos de un nodo es O(1) con hash + O(k) donde k = grado del nodo.

3. **Flexibilidad:** Fácil agregar/eliminar calles dinámicamente (construcciones nuevas, cierres temporales).

4. **Dirigido:** Modela correctamente calles de sentido único y tráfico asimétrico.

5. **Ponderado:** Los pesos permiten optimizar por tiempo, no solo por distancia física.

---

**Algoritmo principal: Dijkstra modificado**

- **Input:** `origen: String, destino: String`
- **Output:** `Ruta {nodos: List<String>, tiempoTotal: Float, distancia: Float}`
- **Complejidad:** O((V + E) log V) con heap binario

**Pseudocódigo simplificado:**
```
función calcularRutaMásRápida(origen, destino):
    distancias[origen] = 0
    cola_prioridad.insertar(origen, 0)
    
    mientras cola_prioridad no esté vacía:
        nodo_actual = cola_prioridad.extraerMínimo()
        
        si nodo_actual == destino:
            retornar reconstruirCamino(destino)
        
        para cada vecino en grafo[nodo_actual]:
            si vecino.estado == ABIERTA:
                nuevo_tiempo = distancias[nodo_actual] + vecino.peso
                
                si nuevo_tiempo < distancias[vecino.destino]:
                    distancias[vecino.destino] = nuevo_tiempo
                    padres[vecino.destino] = nodo_actual
                    cola_prioridad.insertar(vecino.destino, nuevo_tiempo)
```

---

#### 3. Limitaciones Conocidas

**Limitación 1: Grafos no conexos**
- **Problema:** Si una calle crítica se bloquea, puede dejar zonas aisladas sin ruta alternativa.
- **Comportamiento:** Dijkstra retornará `null` o distancia infinita.
- **Mitigación:** 
  - Implementar verificación previa: `grafo.esConexo(origen, destino)` con DFS/BFS antes de calcular.
  - Mostrar mensaje: "No existe ruta disponible. Considere reasignar a otro almacén."
  - Mantener una tabla de backup de almacenes alternativos por zona.

**Limitación 2: Pesos negativos no soportados**
- **Problema:** Dijkstra falla con pesos negativos (ej: si se modelara un "descuento de tiempo" por corredores exclusivos).
- **Restricción:** Todos los tiempos de viaje deben ser ≥ 0.
- **Alternativa:** Si se necesitan pesos negativos, usar algoritmo de Bellman-Ford O(VE).

**Limitación 3: Actualizaciones de tráfico en tiempo real**
- **Problema:** Los pesos de aristas pueden cambiar constantemente (tráfico dinámico).
- **Solución actual:** Recalcular ruta completa si el cambio es significativo (>20% del peso original).
- **Optimización futura:** Implementar D* Lite (Dijkstra incremental) para recalcular solo la porción afectada.

**Limitación 4: Escalabilidad a ciudades grandes**
- **Problema:** Con >10,000 nodos (ciudad completa con intersecciones), Dijkstra puede tardar >100ms.
- **Mitigación:**
  - Uso de A* con heurística de distancia euclidiana (5-10x más rápido).
  - Preprocesamiento: Contraction Hierarchies para consultas ultra-rápidas (<1ms).
  - Limitación geográfica: Solo considerar nodos en radio de 20km del origen.

**Limitación 5: No considera múltiples criterios simultáneos**
- **Problema:** El sistema actual optimiza solo tiempo. No considera: costo de combustible, desgaste del vehículo, preferencias del conductor.
- **Extensión posible:** Implementar Dijkstra multi-objetivo o Pareto-optimal paths para balancear múltiples métricas.

---

#### 4. Casos de Uso y Ejemplos

**Caso 1: Ruta normal**
```
Input: origen="Almacén_Central", destino="Hospital_San_Juan"
Output: {
  nodos: ["Almacén_Central", "Intersección_5", "Av_Principal", "Hospital_San_Juan"],
  tiempo: 12.5 minutos,
  distancia: 8.3 km
}
```

**Caso 2: Calle bloqueada**
```
# Antes del cálculo
grafo.bloquearCalle("Av_Principal", "Hospital_San_Juan")

Input: origen="Almacén_Central", destino="Hospital_San_Juan"
Output: {
  nodos: ["Almacén_Central", "Calle_Secundaria", "Desvío_Norte", "Hospital_San_Juan"],
  tiempo: 18.2 minutos,
  distancia: 11.1 km,
  advertencia: "Ruta alternativa por bloqueo"
}
```

**Caso 3: Zona aislada**
```
Input: origen="Almacén_Este", destino="Hospital_Zona_Inundada"
Output: {
  error: "NO_HAY_RUTA_DISPONIBLE",
  mensaje: "El destino está aislado. Reasignando a Almacén_Norte..."
}
```

---

#### 5. Mantenimiento y Operaciones

**Actualización de pesos (tráfico):**
```
grafo.actualizarPeso("Nodo_A", "Nodo_B", nuevo_tiempo)
```
- Periodicidad: Cada 5 minutos desde sistema de tráfico externo.
- Impacto: Rutas activas se recalculan si el cambio supera el 15%.

**Agregar nueva calle:**
```
grafo.agregarArista("Hospital_Nuevo", "Intersección_12", tiempo=7.5, distancia=4.2)
```

**Verificación de integridad:**
- Ejecutar semanalmente: `grafo.verificarConexiones()`
- Detecta nodos huérfanos o componentes desconectados.

---

#### 6. Dependencias y Requisitos

**Bibliotecas requeridas:**
- Java: `java.util.PriorityQueue`, `java.util.HashMap`
- Python: `heapq`, `collections.defaultdict`

**Datos de entrada:**
- Archivo CSV con nodos: `ubicaciones.csv`
- Archivo CSV con aristas: `calles.csv`
- API externa para actualizaciones de tráfico (opcional)

**Requisitos de hardware:**
- Mínimo: 2GB RAM para ciudades <5000 nodos
- Recomendado: 4GB RAM + SSD para respuestas <50ms

---

#### 7. Testing y Validación

**Tests unitarios obligatorios:**
1. `test_rutaDirectaExiste()`: Verificar camino más corto conocido.
2. `test_rutaConBloqueo()`: Validar recalculo al bloquear arista.
3. `test_grafoDexconexo()`: Manejar destinos inalcanzables.
4. `test_rendimientoGrafoGrande()`: 10,000 nodos, <100ms.

**Casos edge:**
- Origen == Destino → Retornar ruta vacía, tiempo=0.
- Nodo no existe en grafo → Lanzar `NodoInexistenteException`.
- Todas las rutas bloqueadas → Retornar error específico.

---
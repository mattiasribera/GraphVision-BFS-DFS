# Graph Vision — BFS y DFS

Visualizador interactivo de recorridos BFS y DFS sobre grafos no dirigidos, hecho en C# con Windows Forms (.NET 8).

Proyecto final de la materia Estructura de Datos.

## Qué hace

### Algoritmos

- **BFS (búsqueda en anchura)** con cola FIFO. Registra el nivel de cada nodo y muestra el estado de la cola en cada paso.
- **DFS iterativo** con pila explícita. Marca las aristas de retroceso (*back edges*), que indican ciclos.
- **DFS recursivo** que muestra la pila de llamadas simulada en cada paso, incluido el *backtracking*.

Cada algoritmo devuelve un `TraversalResult` con el orden de visita, las aristas del árbol de recorrido, las aristas de retroceso y una lista de pasos que la interfaz reproduce.

### Editor de grafos

| Acción | Cómo |
|---|---|
| Agregar nodo | Click en un espacio vacío del lienzo |
| Conectar nodos | Click en el nodo A y luego click en el nodo B |
| Elegir nodo de origen | Click dos veces seguidas sobre el mismo nodo |
| Mover nodo | Arrastrarlo con el botón izquierdo |
| Eliminar nodo | Click derecho sobre el nodo |
| Zoom | Rueda del mouse (de 0.2× a 5×, centrado en el cursor) |
| Desplazar la vista | Arrastrar con el botón central |

También se pueden cargar grafos de ejemplo: un árbol de 8 nodos, un grafo de 9 nodos con ciclos y grafos aleatorios de 10 o 15 nodos.

### Animación

- **Ejecutar** reproduce el recorrido paso a paso; **Pausa** lo detiene y reanuda; **Detener** limpia la visualización.
- Velocidad ajustable: 0.5×, 1×, 2× y 4×.
- Botones Anterior/Siguiente para revisar los pasos manualmente.
- Atajos de teclado: `Espacio` (pausa), `←`/`→` (paso anterior/siguiente), `Esc` (detener).
- Aristas del árbol de recorrido resaltadas en celeste y aristas de retroceso en magenta punteado.

### Distribuciones (layouts)

- **Circular**: nodos repartidos uniformemente en un círculo.
- **Árbol**: niveles calculados con BFS desde el primer nodo.
- **Force-Directed**: versión simplificada de Fruchterman-Reingold con fuerzas de atracción y repulsión.

## Stack

- C# 12 / .NET 8 (`net8.0-windows`)
- Windows Forms con dibujo propio mediante GDI+ (`System.Drawing`)
- Sin dependencias externas

## Ejecutar localmente

Requisitos: Windows 10/11 y el [SDK de .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
git clone https://github.com/mattiasribera/GraphVision-BFS-DFS.git
cd GraphVision-BFS-DFS
dotnet run
```

También se puede abrir `GraphTraversal.csproj` en Visual Studio 2022 o posterior y ejecutar con `F5`.

La aplicación solo corre en Windows. En Linux o macOS el proyecto compila, pero no se puede ejecutar:

```bash
dotnet build -p:EnableWindowsTargeting=true
```

## Estructura

```
├── Algorithms/
│   ├── BFS.cs              # BFS con captura de pasos
│   └── DFS.cs              # DFS iterativo y recursivo con detección de aristas de retroceso
├── Models/
│   ├── Graph.cs            # lista de adyacencia y algoritmos de layout
│   ├── GraphNode.cs        # vértice con posición y estado visual
│   └── TraversalResult.cs  # resultado del recorrido y pasos (StepSnapshot)
├── Forms/
│   └── MainForm.cs         # interfaz, dibujo del lienzo y animación
├── Utils/
│   └── GraphGenerator.cs   # grafos de ejemplo y aleatorios
├── Program.cs
└── GraphTraversal.csproj
```

## Estado

Proyecto académico.

- No hay pruebas automatizadas.
- Toda la interfaz está en un solo formulario (`MainForm.cs`, unas 960 líneas).

## Referencias

- Cormen, T. H. et al. (2009). *Introduction to Algorithms* (3.ª ed.). MIT Press.
- Sedgewick, R. y Wayne, K. (2011). *Algorithms* (4.ª ed.). Addison-Wesley.
- Fruchterman, T. M. J. y Reingold, E. M. (1991). *Graph Drawing by Force-Directed Placement*. Software: Practice and Experience, 21(11), 1129–1164.

## Licencia

Código bajo licencia MIT: ver [`LICENSE`](./LICENSE).

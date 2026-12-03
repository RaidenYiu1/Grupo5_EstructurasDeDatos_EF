
# Sistema de Ventas, Inventario y Reparto - Minimarket Doña Luz

Proyecto final del curso **Estructura de Datos (CIIN1190P)** de la Universidad Privada del Norte (UPN - Cajamarca, 2026-2).  
Implementa en **C# (.NET Framework 4.7.2)** una aplicación de consola interactiva (`TiendaDoñaLuz`) con **siete estructuras de datos dinámicas programadas desde sus nodos**, sin utilizar colecciones prefabricadas de .NET (`List<T>`, `Stack<T>`, `Queue<T>` ni `Dictionary`).

## Integrantes y roles (100 % participación)

| Integrante | Rol asignado | Aportes principales |
| :--- | :--- | :--- |
| Chuquiruna Rodriguez, Jhonatan Daniel | Arquitectura y Estructuras Lineales | `Producto.cs`, `Venta.cs`, `ListaSimpleInventario`, `ListaDobleHistorial` y depuración de `Program.cs` |
| Sánchez Ramos, Edwin Guissep | Pilas, Colas y Validación | `PilaPersonalizada<T>`, `ValidadorExpresionesMontos`, `ColaHorasPico` y pruebas de estrés |
| Huingo Santillan, Edith Elizabeth | Árboles, Pruebas y Campo | `ArbolBinarioProductos`, observación cronometrada en campo y registro de casos TA-01 a TA-10 |
| Juape Altamirano, Ronal Gustavo | Grafos, Lista Circular e Informe | `ListaCircularTemporizador`, `GrafoRedDonaLuz` (Dijkstra), diagramas UML y consolidación técnica |

**Docente:** Ing. Edgard Antony Ramirez Huaccha

## Estructura del proyecto

```text
EP.slnx
└── EP/
    ├── EP.csproj             # Proyecto C# (.NET Framework 4.7.2)
    ├── Producto.cs           # Entidad Producto y serialización para productos.txt
    ├── Venta.cs              # Entidad Venta y serialización para ventas.txt
    ├── EstructurasDatos.cs   # Implementación propia de las 7 estructuras dinámicas
    └── Program.cs            # Menú interactivo por consola, validaciones y experimento
```

## Estructuras dinámicas y complejidad real

| Módulo | Estructura | Clase / Nodo | Operación clave | Complejidad real |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Lista Enlazada Simple | `ListaSimpleInventario` / `NodoSimple` | `Insertar` / `BuscarLineal` | O(N) / O(N) |
| 2 | Lista Doblemente Enlazada | `ListaDobleHistorial` / `NodoDoble` | `RegistrarMovimiento` / `EliminarUltimoPorId` | O(1) / O(N) |
| 3 | Lista Enlazada Circular | `ListaCircularTemporizador` / `NodoCircular` | Avance de nodo / Ciclos acotados | O(1) / O(M × C) |
| 4 | Pila LIFO y Evaluador | `PilaPersonalizada<T>` / `ValidadorExpresionesMontos` | `Push`, `Pop`, `Peek` / Reversión completa | O(1) / O(h) + O(N) |
| 5 | Cola FIFO Dinámica | `ColaHorasPico` / `NodoCola` | `EncolarPedido` / `AtenderSiguiente` | O(1) / O(1) |
| 6 | Árbol Binario de Búsqueda | `ArbolBinarioProductos` / `NodoABB` | `BuscarPorCodigo` / `Insertar` | O(log N) prom., O(N) peor |
| 7 | Grafo Ponderado (Dijkstra) | `GrafoRedDonaLuz` / `NodoVertice`, `Arista` | `CalcularRutaMinimaDijkstra` | O(V² + E) |

*Nota sobre reversión:* `Pop()` en `PilaPersonalizada<Venta>` cuesta O(1), pero la reversión completa de una venta también busca el producto en el ABB (O(h)) para restituir el stock y elimina el asiento en `ListaDobleHistorial` (O(N)).

## Persistencia en archivos planos

El sistema guarda y recupera datos en formato UTF-8 delimitado por `;`:

- **`productos.txt`:** si no existe al iniciar, el programa genera una semilla de 8 productos (códigos `101` a `108` partiendo de la mediana `104`). En el entorno operativo actual del proyecto almacena **100 productos** (códigos `101` a `200`).
- **`ventas.txt`:** guarda cada venta o abono registrado. Al iniciar el programa, `CargarDatosDesdeArchivos()` lee `ventas.txt` en orden cronológico y reconstruye tanto `ListaDobleHistorial` como `pilaReversiones` (dejando la operación más reciente en el tope para `Pop()`).
- **Límite conocido:** los pedidos pendientes en `ColaHorasPico` se mantienen solo en memoria durante la ejecución y no se guardan al cerrar la consola.

## Resultados experimentales verificados (.NET Framework 4.7.2)

Resultados reproducibles ejecutando la **Opción 6 -> Subopción 3** (`EjecutarExperimentoEscalado450()`), usando datos sintéticos temporales en memoria sin modificar `productos.txt`:

- **Catálogo semilla (N = 8):** Búsqueda lineal promedia **4.50** pasos (79.4 ticks) frente a **2.63** comparaciones en ABB (27.3 ticks).
- **Catálogo extendido (N = 450 SKU):**
  - Búsqueda Lineal (`ListaSimpleInventario`): **225.50** comparaciones promedio.
  - ABB Degenerado (orden correlativo ascendente): altura **450**, **225.50** comparaciones promedio.
  - ABB Aleatorio (Semilla 184): altura **19**, **9.66** comparaciones promedio.
  - ABB Balanceado (inserción por bisección): altura **9**, **7.88** comparaciones promedio.
- **Prueba de 1,000 pedidos en hora punta:** `ColaHorasPico` realiza **0** desplazamientos en memoria frente a **501,050** desplazamientos estimados para un arreglo estático con redimensionamiento y corrimiento.
- **Rutas con Dijkstra (red de prueba de 5 nodos):** `AlmacenCentral -> TiendaDonaLuz -> MercadoMayorista` (**6 km**, descartando el tramo directo de 7 km) y `AlmacenCentral -> TiendaDonaLuz -> AgenciaBancaria -> SucursalNorte` (**9 km** frente a 15 km por MercadoMayorista).

## Cómo ejecutar el proyecto

1. Clonar o descargar el repositorio y abrir `EP.slnx` en **Visual Studio 2022**.
2. Verificar que el proyecto `EP` compile bajo **.NET Framework 4.7.2**.
3. Presionar **F5** (o **Iniciar**) para abrir el menú interactivo en consola con los 7 módulos.

## Ética y privacidad

Durante el desarrollo y las pruebas no se utilizaron datos personales reales (DNI, teléfonos ni cuentas bancarias), siguiendo criterios preventivos alineados a la **Ley N.° 29733** y al **Decreto Legislativo N.° 1412**. El prototipo es de carácter académico y monousuario local.

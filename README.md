# @victorequena22/utiles

Utilidades de formato, búsqueda, ordenamiento y fechas que uso en mis proyectos.

Dependencia de `component-bootstrap`, `tabla-bootstrap` y `slate-bootstrap`.

## Instalación

```shell
npm install @victorequena22/utiles
```

```ts
import { formatoFecha, numberFormat, busqueda, ordenar } from '@victorequena22/utiles'
```

Requiere **dayjs** (se instala automáticamente como dependencia).

## Formato (`Formatos`)

| Función | Descripción |
| --- | --- |
| `zfill(numero, width = 6)` | Rellena con ceros a la izquierda |
| `numberFormat(numero, decimal = 2)` | Número con separador de miles y coma decimal (`1234.5` → `1.234,50`) |
| `timeFormat(segundos, decimal = 2)` | Segundos → `MM:SS` |
| `timeFormatAtHora(segundos, decimal = 2)` | Segundos → `HH:MM:SS` |
| `formatoFecha(fecha)` | `DD/MM/YYYY` |
| `formatoHora(fecha?)` | `hh:mm a` |
| `solicitud()` | Fecha y hora actual: `YYYY-MM-DD/HH:mm:ss` |
| `fechaToNumber(fecha?)` | Fecha → `YYYYMMDDHHmmss` (número) |
| `diaToNumber(fecha?)` | Fecha → `YYYYMMDD` (número) |
| `parseDia(fecha?)` | `DD-MM-YYYY` |
| `getSegundos(fecha?)` | Hora del día en segundos |

```ts
numberFormat(1234.5)          // '1.234,50'
formatoFecha('2026-12-08')    // '08/12/2026'
timeFormat(75)                // '01:15'
zfill(42, 4)                  // '0042'
```

## Listas (`Listas`)

| Función | Descripción |
| --- | --- |
| `busqueda(itens, buscar, labels, fechas?)` | Filtra por texto en varios campos (soporta varios términos separados por espacio) |
| `ordenar(itens, by, orden, fechas?)` | Ordena por un campo: `'asc'` \| `'desc'` (detecta números, strings y fechas) |
| `filtro(itens, value, label)` | Filtra por igualdad; `value === -1` devuelve todo |
| `indexOfCallback(arr, callback, startIndex?)` | `findIndex` con callback y offset inicial |
| `actualizarLista(nuevo, lista, label)` | Mezcla dos arreglos por clave: actualiza existentes y agrega nuevos |

```ts
const filtrados = busqueda(usuarios, 'ana', ['nombre', 'correo'])
const ordenados = ordenar(usuarios, 'nombre', 'asc')
```

## Comparaciones (`Comparaciones`)

| Función | Descripción |
| --- | --- |
| `compareOBJ(a, b)` | Compara dos objetos por JSON |
| `ordenNumero(a, b, orden)` | Comparador numérico |
| `ordenString(a, b, orden)` | Comparador de texto |
| `ordenFecha(a, b, orden)` | Comparador de fechas |
| `buscarTexto(a, b)` | `a` contiene `b` (sin distinguir mayúsculas) |
| `MobileUserAgent()` | `true` si el navegador es móvil |
| `inRangeFechas(inicio, fin, fecha?)` | `true` si la fecha está en el rango |

## Conversiones (`Converciones`)

| Función | Descripción |
| --- | --- |
| `ToRGB(hex)` | `#rrggbb[aa]` → `{ r, g, b, a }` |
| `getMes(m)` | Número de mes (1–12) → nombre en mayúsculas |

## Acciones (`Acciones`)

| Función | Descripción |
| --- | --- |
| `portapapeles(str)` | Copia un texto al portapapeles y lo devuelve |
| `focusId(id)` | Enfoca el elemento con ese `id` (con un pequeño delay) |

Estas dos usan el DOM: solo en el cliente.

## Otros

| Función | Descripción |
| --- | --- |
| `sha256(texto)` | Hash SHA-256 (acepta solo ASCII) |
| `semaforo()` | Turnos coordinados compartidos (singleton): `add`, `clean`, `isTurn`, `forceTurn`, `next` |

```ts
import { semaforo } from '@victorequena22/utiles'

const s = semaforo()
s.add('A'); s.add('B')
if (s.isTurn('A')) s.next()
```

## Licencia

ISC © Victor Requena

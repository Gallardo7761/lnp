# LNPv1

5 de octubre de 2026 a las 9:00


---

El protocolo **LNP** está diseñado para redes inalámbricas de sensores de bajo consumo. Provee de un formato de trama, dirección y encaminamiento detallados a continuación:

## Trama


---

![](https://cdn.miarma.net/files/img/lnpv1-frame.png "left-50 =642x282")

* Versión: 4 bits (actualmente `1`)
* Tipo: 4 bits
* Length: 1B
* TTL: 1B
* SN: 1B
* Source address: 2B
* Destination address: 2B
* Previous hop: 2B
* Next hop: 2B

La cabecera ocupa **12B**, así que en LoRa (255B máximo) quedan **243B** de payload. Los campos de 2B viajan en *little-endian*.

* **Previous hop**: el nodo que transmite la trama en este salto. Sirve para aprender el camino de vuelta.
* **Next hop**: el único nodo que debe procesar la trama. El resto la ignora.
* **SN**: lo incrementa el origen en cada trama. El par (origen, SN) sirve para descartar duplicados.

### Tipos de trama

* `0` → Datos
* `1` → Control (*beacon frames → tramas baliza*)

## Dirección


---

| Tipo\* | Zona | Nodo |
|:-----:|:----:|:----:|
| 2 bits | 10 bits | 4 bits |

\*aunque en protocolos tipo IPv4 valores como el tipo (de dispositivo en este caso) se identificarían en la cabecera, en este protocolo se identifican en la propia dirección para filtrar el tráfico ajeno en un sólo ciclo de CPU, reduciendo el consumo de batería.

### Tipos

* `00` → Gateway ( ‘g’ )
* `01` → Root ( ‘r’ )
* `10` → Leaf ( ‘l’ )
* `11` → Reservado ( ‘#’ )

### Zona y nodos

Hay espacio hasta para 1024 zonas distintas, cada una con hasta 16 nodos distintos. El nodo `0` identifica la zona y el `F` es broadcast, así que quedan 14 asignables (`1` - `E`).

## Formato


---

| Ejemplo | Base 2 | Formato | Asignable |
|---------|--------|---------|-----------|
| **Identificador** de zona 9 | `1100 0000 1001 0000` | `#.009.0` | `*.009.1` - `*.009.E` → 14 nodos |
| Un nodo root en la zona 7 con ID 1 | `0100 0000 0111 0001` | `r.007.1` | -         |
| Un nodo gateway **sin zona** con ID 1 | `0011 1111 1111 0001` | `g.3FF.1` | -         |
| Sin dirección asignada | `1100 0000 0000 0000` | `#.000.0` | -         |
| **Broadcast** **de zona** 123 | `1100 0111 1011 1111` | `#.07B.F` | `*.07B.1` - `*.07B.E` → 14 nodos |
| **Broadcast** | `1111 1111 1111 1111` | `#.3FF.F` | -         |
| Zonas asignables | -      | -       | `0x001` - `0x3FE` |

## Enrutamiento


---

La red es un árbol: todos los nodos buscan un camino hacia el **gateway**.

### Roles

El tipo de la dirección decide qué hace cada nodo:

| Tipo | Elige padre | Emite beacons | Reenvía datos |
|------|:-----------:|:-------------:|:-------------:|
| Gateway | No (es la raíz, coste `0`) | Sí, y es el único que crea seq nuevos | Solo hacia abajo |
| Root | Sí | Sí, si tiene ruta | Sí |
| Leaf | Sí, solo entre gateways y roots | No | No |

Los leaf ignoran los beacons de otros leaf y descartan el tráfico que no va dirigido a ellos, para ahorrar batería.

### Beacons

El gateway y los roots con ruta emiten beacons periódicos, cada uno con su propio temporizador. Un beacon recibido **no se retransmite**: cada nodo anuncia en su siguiente beacon su coste y el último seq que aceptó. Conviene añadir *jitter* al temporizador para evitar colisiones. Un beacon es una trama de tipo `1` con destino `#.3FF.F`, TTL 1 y 5B de payload:

* Coste: 1B, saltos hasta el gateway (`255` = sin ruta)
* Seq: 2B, lo crea **solo el gateway** y los demás lo repiten tal cual
* Gateway ID: 2B, dirección del gateway raíz del árbol

Reglas de cada nodo:

* Coste ofrecido = coste anunciado + 1.
* Un beacon con coste `255` (*poison*) solo se tiene en cuenta si viene del padre: el nodo pierde la ruta.
* Del **padre** acepta cualquier beacon con seq **más nuevo**, aunque el coste haya empeorado.
* **Sin ruta**, acepta el primer beacon con seq **estrictamente más nuevo** que el último conocido. Los beacons con seq igual o antiguo pueden venir de sus propios hijos, que aún anuncian un camino a través de él, así que se ignoran para no crear bucles.
* **Con ruta**, cambia a otro vecino solo si el seq es igual o más nuevo **y** el coste es **estrictamente menor** (con empate no cambia).
* El seq se compara con aritmética serial de 16 bits, así que el paso de `65535` a `0` funciona.
* Si no acepta un beacon nuevo de su padre en **5 min**, pierde la ruta y emite **3** beacons con coste `255` para que sus hijos la pierdan también.
* Recibir varias veces el mismo seq **no** renueva la ruta. Lo que la mantiene viva es el periodo de beacon del gateway, que debe ser bastante menor que 5 min.
* Si pasa **15 min** sin ruta, el nodo olvida el último seq. Así acepta de nuevo a un gateway reiniciado cuyo seq haya vuelto atrás. Para evitar esa espera, el gateway debería arrancar con un seq aleatorio o guardado en memoria no volátil.

### Reenvío

Al recibir una trama, un nodo hace esto en orden:


1. Es un beacon → se procesa y no se reenvía. Si es de un tipo desconocido → se descarta.
2. El Next hop no soy yo (ni es broadcast para mí) → se ignora (LoRa es un medio compartido).
3. El origen soy yo → se descarta (mi propia trama ha vuelto: hay un bucle).
4. Es un duplicado (origen, SN) → se descarta.
5. Aprende el camino de vuelta: el origen se alcanza por el Previous hop.
6. El destino soy yo (o es broadcast para mí) → se entrega. Los broadcasts de datos no se reenvían.
7. Soy leaf → se descarta.
8. TTL ≤ 1 → se descarta. Si no, se resta 1.
9. Elige el siguiente salto, en este orden:
   * Ruta aprendida hacia el destino
   * Misma zona → directo al destino
   * Hacia el padre (el gateway no tiene padre)
   * Sin ruta → se descarta
10. Si el siguiente salto es el nodo del que vino → se descarta (una trama nunca se devuelve).
11. Previous hop = yo → se transmite.

Las tramas originadas por el propio nodo eligen el siguiente salto con las mismas reglas del paso 9.

### Rutas hacia abajo

Las rutas hacia los nodos se aprenden al reenviar tráfico (paso 5), así que el gateway solo conoce a un nodo si este ha transmitido algo. Los nodos deben enviar datos periódicamente.

### Parámetros

| Parámetro | Valor |
|-----------|-------|
| TTL por defecto | 8     |
| Timeout de beacon | 5 min |
| Beacons de poison al perder la ruta | 3     |
| Olvido del seq sin ruta | 15 min |
| Caducidad de rutas aprendidas | 60 min |
| Rutas aprendidas por nodo | 128   |
| Caché de duplicados | 16    |
| Caducidad de duplicados | 10 min |

## Limitaciones


---

* Se asume que todos los nodos de una misma zona se oyen entre sí (todos los de una zona se instalan lo suficientemente cerca físicamente).
* Todavía no hay cifrado ni autenticación.




<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño de la solución</h1>
<p><a href="https://claude.ai/chat/Home">← Volver al inicio</a></p>
<hr>
<h2>1. Topología elegida</h2>
<p><img src="https://claude.ai/chat/imagenes/topologia-diagrama.png" alt="Diagrama lógico de la topología">
<em>Figura 2. Diagrama lógico con los tres segmentos identificados.</em></p>
<p>Escogimos una topología en <strong>estrella extendida</strong> con estructura jerárquica. Cada dispositivo final tiene su propio enlace hacia un concentrador (el switch o el punto de acceso), y esos concentradores se conectan a un router que da salida al exterior.</p>
<p>Por qué descartamos las otras opciones:</p>

Topología | Por qué no
-- | --
Bus | Todos comparten un solo medio. Una falla en el troncal deja sin servicio a toda la casa y las colisiones aumentan con cada equipo que se conecta. Está en desuso [1].
Anillo | Cada nodo tiene que retransmitir al siguiente, así que una desconexión rompe el anillo. No sirve con equipos que se apagan o se llevan, como el portátil y el celular.
Malla | Muy buena redundancia, pero la cantidad de enlaces crece de forma cuadrática con los nodos. No se justifica el costo para cinco equipos domésticos.
Estrella extendida | La que usamos. Una falla en un enlace solo afecta a ese equipo, la administración queda centralizada y agregar un dispositivo es conectar un puerto más [1], [2].


<p>La diferencia de fondo es que un diseño SOHO prioriza costo y simplicidad y a cambio acepta puntos únicos de falla, mientras que uno empresarial prioriza disponibilidad, segmentación y capacidad de gestión y a cambio acepta complejidad y costo. Nuestra estrella es adecuada para cinco equipos domésticos y sería inaceptable para doscientos usuarios: sin VLANs no se podría separar el tráfico sensible, y con un solo router toda la operación dependería de un equipo.</p>
<hr>
<p><strong>Siguiente:</strong> <a href="https://claude.ai/chat/Direccionamiento-IP">Direccionamiento IP →</a></p></body></html><!--EndFragment-->
</body>
</html># Diseño de la solución

[[← Volver al inicio](https://claude.ai/chat/Home)](Home)

---

## 1. Topología elegida

![Diagrama lógico de la topología](imagenes/topologia-diagrama.png)
_Figura 2. Diagrama lógico con los tres segmentos identificados._

Escogimos una topología en **estrella extendida** con estructura jerárquica. Cada dispositivo final tiene su propio enlace hacia un concentrador (el switch o el punto de acceso), y esos concentradores se conectan a un router que da salida al exterior.

Por qué descartamos las otras opciones:

| Topología | Por qué no |
|---|---|
| Bus | Todos comparten un solo medio. Una falla en el troncal deja sin servicio a toda la casa y las colisiones aumentan con cada equipo que se conecta. Está en desuso [1]. |
| Anillo | Cada nodo tiene que retransmitir al siguiente, así que una desconexión rompe el anillo. No sirve con equipos que se apagan o se llevan, como el portátil y el celular. |
| Malla | Muy buena redundancia, pero la cantidad de enlaces crece de forma cuadrática con los nodos. No se justifica el costo para cinco equipos domésticos. |
| **Estrella extendida** | **La que usamos.** Una falla en un enlace solo afecta a ese equipo, la administración queda centralizada y agregar un dispositivo es conectar un puerto más [1], [2]. |

Además es la topología que se usa en la práctica en entornos SOHO, porque el equipo que entrega el proveedor (router, switch y AP integrados) ya viene con ese patrón.

Los tres segmentos de la solución son:

1. **Hogar (LAN + WLAN):** los cinco dispositivos de la familia, el switch, el punto de acceso y el router de la casa.
2. **Enlace WAN:** el cable módem y la nube, que llevan el tráfico hacia afuera.
3. **Centro de datos:** el router del proveedor de contenido y el servidor que aloja `netflix.com`.

## 2. Tipos de red presentes

| Tipo | Alcance en el proyecto | Dispositivos |
|---|---|---|
| **LAN** | Red cableada de la casa, subred `192.168.1.0/24` | PC0, PC1, PC2, Switch0, Router2 (Gi0/0) |
| **WLAN** | Extensión inalámbrica de esa misma LAN, SSID `casasmith` | Laptop0, Smartphone0, Access Point0 |
| **WAN** | Enlace punto a punto entre la casa y el centro de datos | Cable Modem0, Cloud1, Router2 (Gi0/1), Router3 (Gi0/0) |
| **LAN remota** | Red del centro de datos, subred `10.0.0.0/24` | Router3 (Gi0/1), Server0 |

La LAN y la WLAN comparten subred porque conectamos el punto de acceso al switch y no al router. Así quedan en el mismo dominio de broadcast, los equipos inalámbricos reciben dirección del mismo pool DHCP y pueden hablar con los cableados sin pasar por el router. Cuando lo teníamos conectado al router pasaba lo contrario, y eso fue justamente el [[Problema 3](https://claude.ai/chat/Desafios-Encontrados)](Desafios-Encontrados).

## 3. Elementos de red

| # | Dispositivo | Modelo en Packet Tracer | Nombre | Función |
|---|---|---|---|---|
| 1-3 | Computadores de escritorio | PC-PT | PC0, PC1, PC2 | Clientes cableados, generan las peticiones HTTP |
| 4 | Portátil | Laptop-PT | Laptop0 | Cliente inalámbrico (necesitó módulo WPC300N) |
| 5 | Celular | Smartphone-PT | Smartphone0 | Cliente inalámbrico con adaptador integrado |
| 6 | Switch | Cisco Catalyst 2960-24TT | Switch0 | Conmutación de capa 2, concentra la LAN y el AP |
| 7 | Punto de acceso | AccessPoint-PT | Access Point0 | Puente entre el medio inalámbrico (802.11) y el cableado |
| 8 | Router del hogar | Cisco ISR 1941 | Router2 | Gateway de la LAN, servidor DHCP y enrutamiento hacia la WAN |
| 9 | Cable módem | Cable-Modem-PT | Cable Modem0 | Convierte la señal Ethernet del router en señal coaxial |
| 10 | Nube | Cloud-PT | Cloud1 | Enlace WAN entre la casa y el centro de datos |
| 11 | Router del centro de datos | Cisco ISR 1941 | Router3 | Gateway del datacenter y enrutamiento de retorno |
| 12 | Servidor web/DNS | Server-PT | Server0 | Aloja `netflix.com` y resuelve el nombre de dominio |

Total: 12 dispositivos.

### Tabla de conexiones

| Origen | Puerto | Destino | Puerto | Medio |
|---|---|---|---|---|
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 | Cobre directo |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 | Cobre directo |
| PC2 | FastEthernet0 | Switch0 | FastEthernet0/3 | Cobre directo |
| Access Point0 | Port 0 | Switch0 | FastEthernet0/5 | Cobre directo |
| Switch0 | FastEthernet0/4 | Router2 | GigabitEthernet0/0 | Cobre directo |
| Router2 | GigabitEthernet0/1 | Cable Modem0 | Port 0 | Cobre directo |
| Cable Modem0 | Port 1 | Cloud1 | Coaxial7 | Coaxial |
| Cloud1 | Ethernet6 | Router3 | GigabitEthernet0/0 | Cobre directo |
| Router3 | GigabitEthernet0/1 | Server0 | FastEthernet0 | Cobre directo |
| Laptop0 | — | Access Point0 | — | Inalámbrico (802.11) |
| Smartphone0 | — | Access Point0 | — | Inalámbrico (802.11) |

## 4. Arquitectura

**Cliente-servidor.** Los cinco dispositivos de la familia son clientes: inician la conexión, piden un recurso y esperan la respuesta. Server0 es el servidor: se queda esperando en un puerto conocido (80 para HTTP, 53 para DNS) y responde a quien pregunte [2]. Como ningún cliente comparte recursos con otro, no aplica un modelo entre pares.

**Jerárquica de tres capas.** En una red doméstica los tres niveles se ven comprimidos, pero están:

| Capa | Dispositivo | Qué hace |
|---|---|---|
| Acceso | Switch0, Access Point0 | Conecta los equipos finales al medio |
| Distribución | Router2 | Agrupa el tráfico local y decide la ruta de salida |
| Núcleo / WAN | Cable Modem0, Cloud1, Router3 | Transporta el tráfico entre los dos sitios |

Pensar la red por niveles fue lo que nos permitió aislar los fallos durante las pruebas, porque cada prueba que fallaba apuntaba a un nivel concreto.

## 5. Comparación: diseño SOHO vs. empresarial

Lo de los Smith es una red **SOHO** (Small Office / Home Office). Vale la pena comparar cada decisión con lo que pediría una red empresarial, porque las diferencias no son de marca ni de precio sino de requisitos.

| Aspecto | Nuestra solución (SOHO) | Diseño empresarial |
|---|---|---|
| **Segmentación** | Un solo dominio de broadcast, LAN y WLAN en `192.168.1.0/24` | VLANs por función o departamento, con enrutamiento inter-VLAN en un switch de capa 3 |
| **Enrutamiento** | Dos rutas estáticas escritas a mano | Protocolos dinámicos (OSPF, EIGRP, BGP hacia el proveedor) que se adaptan solos a los cambios [1] |
| **Redundancia** | Ninguna. Un router, un enlace WAN, un switch: cinco puntos únicos de falla | Enlaces y equipos duplicados, STP/RSTP, agregación de enlaces, HSRP/VRRP, doble proveedor |
| **Jerarquía física** | Tres niveles comprimidos en dos equipos | Acceso, distribución y núcleo con equipos dedicados |
| **Direccionamiento** | Un `/24` plano para toda la casa | Plan jerárquico con VLSM por sede, piso y servicio, para poder resumir rutas |
| **Salida a Internet** | Rutas estáticas sin traducción | NAT/PAT en el borde y direcciones públicas asignadas por el proveedor |
| **Seguridad** | SSID sin autenticación en la configuración inicial, sin ACLs | WPA2/WPA3-Enterprise con RADIUS 802.1X, ACLs, firewall con inspección de estado, DMZ |
| **Direcciones de clientes** | DHCP en el router de la casa | Servidor DHCP dedicado y redundante, con relay agent y reservas por MAC |
| **Servicios** | DNS y HTTP en un solo servidor | Servicios distribuidos y replicados, balanceadores de carga, CDN |
| **Gestión** | Configuración manual por CLI, sin monitoreo | SNMP, syslog centralizado, NetFlow, administración centralizada |
| **Escalabilidad** | Limitada. El ISR 1941 ya usa sus dos únicos puertos Gigabit | Chasis modular y densidad de puertos planificada con margen |

La diferencia de fondo es que un diseño SOHO prioriza costo y simplicidad y a cambio acepta puntos únicos de falla, mientras que uno empresarial prioriza disponibilidad, segmentación y capacidad de gestión y a cambio acepta complejidad y costo. Nuestra estrella es adecuada para cinco equipos domésticos y sería inaceptable para doscientos usuarios: sin VLANs no se podría separar el tráfico sensible, y con un solo router toda la operación dependería de un equipo.

---

**Siguiente:** [[Direccionamiento IP →](https://claude.ai/chat/Direccionamiento-IP)](Direccionamiento-IP)

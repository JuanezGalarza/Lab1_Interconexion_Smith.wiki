<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab #1 — Reto de Navegación en Red: Familia Smith → Netflix</h1>
<p><strong>Asignatura:</strong> Redes de Comunicación de Datos
<strong>Actividad:</strong> Lab #1 — Red / Interconexión (Week #2)
<strong>Integrantes:</strong> Juan Andrés Galarza R. · Samuel Alejandro Gerena G. · Juan Felipe Mahecha P.</p>
<hr>
<h2>El problema</h2>
<p>La familia Smith quiere entrar a <code>netflix.com</code> desde los equipos de su casa: tres computadores de escritorio, un portátil y un celular. Unos se conectan por cable y otros solo por WiFi, y el servicio que quieren usar no está en la casa sino en un centro de datos remoto.</p>
<p>Entonces el reto no es solo conectar computadores entre sí. Hay que diseñar una red que integre equipos de distinto tipo, les dé salida hacia una red externa y permita comprobar que los datos efectivamente llegan y regresan.</p>
<h2>Pregunta guía</h2>
<blockquote>
<p>¿Cuál es la topología de red que permita integrar dispositivos con servicios en la nube, y cómo podemos demostrar técnicamente que la comunicación de datos entre ellos es exitosa utilizando Cisco Packet Tracer?</p>
</blockquote>
<h2>Nuestra respuesta</h2>
<p>Usamos una topología en estrella extendida con tres niveles (acceso, distribución y salida WAN), dividida en tres segmentos de red, y la validamos con pruebas de alcance creciente: primero dentro de la casa, después el enlace externo, después extremo a extremo, y al final la navegación real. Cada prueba deja un indicador medible (TTL, latencia, tasa de éxito) y no solo un "sí funcionó".</p>
<h2>Topología implementada</h2>
<img width="674" height="382" alt="image" src="https://github.com/user-attachments/assets/1adbed0a-90e9-4a7d-aad5-da9af7e3708e" />
<h2> <alt="Diagrama lógico de la topología">
<em>Figura 1. Diagrama lógico de la topología con los tres segmentos de red.</em></p>
<h2>Alcance y limitaciones</h2>
<p>Dejamos claro desde el inicio qué representa y qué no representa este montaje:</p>
<ul>
<li>El objeto <strong>Cloud-PT</strong> funciona aquí como un enlace WAN de acceso, o sea un medio de transporte entre dos routers. No simula Internet enrutado: Router2 y Router3 están en la misma subred punto a punto.</li>
<li><strong>No se implementó NAT/PAT.</strong> El tráfico privado de la casa llega al centro de datos por rutas estáticas, cosa que no pasaría en una red real. La explicación completa está en Direccionamiento IP.</li>
<li>Las direcciones del segmento WAN se usan para representar direccionamiento público, no son una asignación real de un proveedor.</li>
</ul>
<p>Son simplificaciones que decidimos aceptar porque el objetivo del laboratorio era demostrar el flujo de datos extremo a extremo. Están detalladas en la página de conclusiones.</p>
<hr>
<h2>Diseño de la solución</h2>
<h3>1. Topología elegida</h3>
<p>Escogimos una topología en <strong>estrella extendida</strong> con estructura jerárquica. Cada dispositivo final tiene su propio enlace hacia un concentrador (el switch o el punto de acceso), y esos concentradores se conectan a un router que da salida al exterior.</p>
<p>Por qué descartamos las otras opciones:</p>

Topología | Por qué no
-- | --
Bus | Todos comparten un solo medio. Una falla en el troncal deja sin servicio a toda la casa y las colisiones aumentan con cada equipo que se conecta. Está en desuso [1].
Anillo | Cada nodo tiene que retransmitir al siguiente, así que una desconexión rompe el anillo. No sirve con equipos que se apagan o se llevan, como el portátil y el celular.
Malla | Muy buena redundancia, pero la cantidad de enlaces crece de forma cuadrática con los nodos. No se justifica el costo para cinco equipos domésticos.
Estrella extendida | La que usamos. Una falla en un enlace solo afecta a ese equipo, la administración queda centralizada y agregar un dispositivo es conectar un puerto más [1], [2].


<h3>Declaración de uso de inteligencia artificial</h3>
<p><em>Sección obligatoria según el enunciado.</em></p>
<h3>1. Qué herramienta se consultó</h3>
<p>Consultamos <strong>Claude (Anthropic)</strong> desde su interfaz web, durante el diseño de la topología, la interpretación de mensajes de error de la CLI de Cisco y la organización de este documento.</p>
<h3>2. Transcripción de las preguntas formuladas</h3>
<p>En lugar del enlace a la conversación, transcribimos a continuación las preguntas exactas que le hicimos a la herramienta:</p>
<ul>
<li>"¿Cómo conecto dos routers a través del objeto Cloud-PT en Packet Tracer?"</li>
<li>"Tengo los dos routers conectados a la nube, los enlaces están en verde y las interfaces en up/up, pero el ping entre ellos falla con 0%. ¿Por qué?"</li>
<li>"¿Qué significa el error <code>% Invalid input detected at '^' marker</code> cuando intento ponerle una dirección IP a una interfaz del router?"</li>
<li>"El smartphone se conecta al SSID pero recibe la dirección 169.254.115.198 y dice DHCP request failed. ¿Qué está pasando?"</li>
<li>"¿Qué significa que el ping responda con TTL 126? ¿Tiene que ver con cuántos routers atravesó el paquete?"</li>
<li>"¿Por qué se usa una máscara /30 en un enlace punto a punto entre dos routers y no un /24?"</li>
<li>"¿Cómo puedo organizar el informe del laboratorio para que cubra todos los contenidos que pide el profesor?"</li>
</ul>
<h3>3. Cómo se validó la veracidad y cómo se aplicó a la topología</h3>
<p>Vale la pena ser honestos en este punto: varias indicaciones iniciales de la herramienta resultaron incorrectas para este entorno. Dos casos concretos:</p>
<ul>
<li>
<p>Nos dijo que el objeto Cloud-PT conmuta tráfico entre puertos Ethernet automáticamente. Es falso: la nube necesita mapeo explícito de puertos y solo acepta pares de tecnologías distintas. Lo descubrimos con la prueba de sustitución del Problema 2, reemplazando la nube por un cable directo entre routers, que demostró que los routers estaban bien configurados y que el bloqueo estaba en la nube. Fue esa evidencia, y no la respuesta de la herramienta, la que nos llevó a agregar el Cable Modem-PT.</p>
</li>
<li>
<p>Nos recomendó módulos de expansión que no existen para el ISR 1941 en la versión de Packet Tracer que usamos, y módulos de conmutación (HWIC-4ESW) para una función, las interfaces enrutadas, que por definición no pueden cumplir. Nos dimos cuenta al revisar el catálogo real de módulos del equipo en la pestaña Physical y al ver que la interfaz no mostraba campos de dirección IP.</p>
</li>
</ul>
<p>Lo que hicimos para validar todas las respuestas:</p>
<ol>
<li>Ninguna indicación se metió al montaje sin ejecutarla primero y ver el resultado en Packet Tracer.</li>
<li>Usamos <code>show ip interface brief</code>, <code>show ip route</code> y pruebas de ping segmentadas como criterio para saber el estado real del equipo.</li>
<li>Cuando una explicación no coincidía con lo que veíamos, cambiábamos un solo elemento a la vez para identificar la variable responsable.</li>
<li>Los conceptos de fondo (comportamiento del TTL, funcionamiento de ARP, dimensionamiento con VLSM) los contrastamos con la bibliografía y los RFC que aparecen referenciados en esta Wiki.</li>
</ol>
<p>Las conclusiones, la interpretación de los resultados y las decisiones de diseño de este informe salieron de nuestro análisis sobre datos obtenidos en el montaje.</p>
<h3>Referencias</h3>
<p>[1] A. S. Tanenbaum y D. J. Wetherall, <em>Computer Networks</em>, 5.ª ed. Boston, MA, EE. UU.: Pearson, 2011.</p>
<p>[2] J. F. Kurose y K. W. Ross, <em>Computer Networking: A Top-Down Approach</em>, 8.ª ed. Hoboken, NJ, EE. UU.: Pearson, 2021.</p>
<p>[3] R. Droms, "RFC 2131: Dynamic Host Configuration Protocol", IETF, 1997. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc2131</p>
<p>[4] P. Mockapetris, "RFC 1035: Domain Names — Implementation and Specification", IETF, 1987. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc1035</p>
<p>[5] J. Postel, Ed., "RFC 791: Internet Protocol", IETF, 1981. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc791</p>
<p>[6] D. C. Plummer, "RFC 826: An Ethernet Address Resolution Protocol", IETF, 1982. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc826</p>
<p>[7] IEEE, <em>IEEE Std 802.11-2020 — Standard for Information Technology: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications</em>. Piscataway, NJ, EE. UU.: IEEE, 2021.</p>
<p>[8] Cisco Systems, "Cisco Packet Tracer — Data Sheet". [En línea]. Disponible: https://www.netacad.com/courses/packet-tracer</p>
<p>[9] Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot y E. Lear, "RFC 1918: Address Allocation for Private Internets", IETF, 1996. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc1918</p>
<p>[10] P. Srisuresh y K. Egevang, "RFC 3022: Traditional IP Network Address Translator (Traditional NAT)", IETF, 2001. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc3022</p></body></html><!--EndFragment-->
</body>
</html>
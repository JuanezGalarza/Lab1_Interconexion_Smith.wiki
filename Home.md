Redes de Comunicación de Datos
Docente: Juan Manuel Aranda López King
Lab#1 - Red - Interconexión
Integrantes: Juan Andrés Galarza R, Samuel Alejandro Gerena G, Juan Felipe Mahecha P

La familia Smith quiere navegar a netflix.com desde los dispositivos de su casa —tres computadores de escritorio, un portátil y un teléfono celular— usando una única conexión a Internet. Los equipos son heterogéneos: unos se conectan por cable y otros solo por WiFi. El servicio que quieren consumir no está en su casa, sino en un centro de datos remoto.

El reto es diseñar una infraestructura que integre dispositivos de diferente naturaleza en una misma red local, que les dé salida hacia una red externa, y permita comprobar que los datos efectivamente van y vuelven.

Entonces, ¿Cuál es la topología de red que permita integrar dispositivos con servicios en la nube, y cómo podemos demostrar técnicamente que la comunicación de datos entre ellos es exitosa utilizando Cisco Packet Tracer?

Nosotros proponemos una topología en estrella extendida con tres niveles (acceso, distribución y salida WAN), dividida en tres segmentos de red, y la validamos con pruebas de alcance creciente: primero dentro de la casa, después el enlace externo, después extremo a extremo, y al final la navegación real. Cada prueba deja un indicador medible (TTL, latencia, tasa de éxito) y no solo un "sí funcionó".

<img width="672" height="365" alt="image" src="https://github.com/user-attachments/assets/80c77cfd-31c9-47dd-8f87-939f7d3d9da5" />

Dejamos claro desde el inicio qué representa y qué no representa este montaje:

El objeto Cloud-PT funciona aquí como un enlace WAN de acceso, o sea un medio de transporte entre dos routers. No simula Internet enrutado: Router2 y Router3 están en la misma subred punto a punto.
No se implementó NAT/PAT. El tráfico privado de la casa llega al centro de datos por rutas estáticas, cosa que no pasaría en una red real. La explicación completa está en [Direccionamiento IP](https://github.com/JuanezGalarza/Lab1_Interconexion_Smith/wiki/Home/Direccionamiento-IP).
Las direcciones del segmento WAN se usan para representar direccionamiento público, no son una asignación real de un proveedor.

Son simplificaciones que decidimos aceptar porque el objetivo del laboratorio era demostrar el flujo de datos extremo a extremo. Están detalladas en la [página de conclusiones](https://github.com/JuanezGalarza/Lab1_Interconexion_Smith/wiki/Home/Conclusiones-IA-y-Referencias).

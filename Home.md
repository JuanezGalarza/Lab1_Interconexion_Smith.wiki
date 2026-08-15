Redes de Comunicación de Datos
Docente: Juan Manuel Aranda López King
Lab#1 - Red - Interconexión
Integrantes: Juan Andrés Galarza R, Samuel Alejandro Gerena G, Juan Felipe Mahecha P

La familia Smith quiere navegar a netflix.com desde los dispositivos de su casa —tres computadores de escritorio, un portátil y un teléfono celular— usando una única conexión a Internet. Los equipos son heterogéneos: unos se conectan por cable y otros solo por WiFi. El servicio que quieren consumir no está en su casa, sino en un centro de datos remoto.

El reto es diseñar una infraestructura que integre dispositivos de diferente naturaleza en una misma red local, que les dé salida hacia una red externa, y permita comprobar que los datos efectivamente van y vuelven.

Entonces, ¿Cuál es la topología de red que permita integrar dispositivos con servicios en la nube, y cómo podemos demostrar técnicamente que la comunicación de datos entre ellos es exitosa utilizando Cisco Packet Tracer?

Nosotros proponemos una topología en estrella extendida con tres niveles (acceso, distribución y salida WAN), dividida en tres segmentos de red, y la validamos con pruebas de alcance creciente: primero dentro de la casa, después el enlace externo, después extremo a extremo, y al final la navegación real. Cada prueba deja un indicador medible (TTL, latencia, tasa de éxito) y no solo un "sí funcionó".

<img width="2800" height="1520" alt="image" src="https://github.com/user-attachments/assets/7d9800bf-ff70-4e06-b02d-45419664cc0b" />

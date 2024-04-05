![](https://github.com/santiagoSaMi/Lab-2Redes/blob/main/images/logo_sabana.png)
## Lab#2 - Laboratorio de Redes: Configuración de LAN con Cisco Packet Tracer
### Integrantes: 
* Santiago Sabogal Millan (0000288117)
* Nicolas Almonacid Muñoz (0000293190)
* Tomás Londoño Gutierrez (0000291511)

## Índice
1. Introducción
2. Metodología
3. Aspectos teóricos
4. Resultados y análisis
5. Conclusiones
6. Retos y recomendaciones
7. Referencias

## 1. Introducción
En este laboratorio, se abordará la configuración de una red de área local (LAN) utilizando Cisco Packet Tracer[1]. Se realizarán diversas tareas que incluyen la configuración básica de dispositivos de red, la creación y configuración de VLANs, la verificación de la conectividad entre dispositivos y la implementación del protocolo Spanning Tree (STP).

## 2. Metodología
Para llevar a cabo este laboratorio, se realizaron los siguientes pasos:
1. Montaje de todo el cableado estructurado en todo el salon y cada uno de los computadores
2. Configuración básica de switches y router.
3. Asignación de direcciones IP a interfaces de red.
4. Creación y configuración de VLANs.
5. Verificación de la conectividad entre PCs y entre VLANs.
6. Solución de problemas de conectividad, si es necesario.
7. Verificación de la configuración del protocolo STP.
8. Prueba de conectividad mediante Telnet.
9. Análisis del tráfico generado en la LAN.

## 3. Aspectos teóricos
Los siguientes conceptos son claves para la realización de este laboratorio. Comprender estos conceptos es fundamental para la configuración y el mantenimiento efectivos de redes de área local.

**Red de Área Local (LAN):** Una red de área local (LAN) es una red de computadoras que abarca un área pequeña, como una casa, un edificio de oficinas o un campus universitario. Las LAN permiten la comunicación entre dispositivos cercanos, como computadoras, impresoras y dispositivos de almacenamiento, utilizando tecnologías de red cableadas e inalámbricas.[11]

**Switch Cisco:** Un switch Cisco es un dispositivo de red utilizado para interconectar dispositivos en una LAN. Los switches operan en la capa de enlace de datos del modelo OSI y facilitan la comunicación entre dispositivos al aprender y enviar tráfico a través de puertos específicos.[10]

**Router Cisco:** Un router Cisco es un dispositivo de red utilizado para interconectar redes diferentes, como LANs y WANs. Los routers operan en la capa de red del modelo OSI y utilizan tablas de enrutamiento para determinar la mejor ruta para enviar datos entre redes.[9]

**Dirección IP:** Una dirección IP es un identificador único asignado a cada dispositivo en una red IP. Las direcciones IP se utilizan para direccionar y enrutar el tráfico de red en Internet y en redes privadas. Las direcciones IP pueden ser estáticas o dinámicas y se dividen en dos tipos principales: direcciones IPv4 (por ejemplo, 192.168.1.1) y direcciones IPv6 (por ejemplo, 2001:0db8:85a3:0000:0000:8a2e:0370:7334).[8]

**VLAN (Virtual LAN):** Una VLAN es una red lógica que agrupa dispositivos en una LAN, incluso si no están físicamente conectados al mismo switch. Las VLANs permiten segmentar una red física en múltiples redes lógicas, lo que mejora la seguridad, la gestión de tráfico y la escalabilidad de la red.[7]

**Protocolo Spanning Tree (STP, 802.1D):** El protocolo Spanning Tree (STP) es un protocolo de red utilizado para evitar bucles en topologías de red redundantes. STP opera a nivel de capa 2 del modelo OSI y selecciona automáticamente los caminos óptimos a través de la red, desactivando los puertos redundantes para evitar bucles de datos.[6]

**Telnet:** Telnet es un protocolo de red utilizado para acceder y gestionar dispositivos de forma remota a través de la red. Telnet permite a los usuarios iniciar sesiones de terminal en dispositivos remotos y ejecutar comandos como si estuvieran físicamente conectados al dispositivo.[5]

## 4. Resultados y Análisis
A continuación se presentan los resultados obtenidos y los análisis realizados durante el laboratorio:
![](https://github.com/santiagoSaMi/Lab-2Redes/blob/main/images/image_logical.png)
Figura 1: Parte lógica

![](https://github.com/santiagoSaMi/Lab-2Redes/blob/main/images/image_pc1_a_pc4.jpeg)
Figura 2: Conexión PC1 a PC4

![](https://github.com/santiagoSaMi/Lab-2Redes/blob/main/images/image_pc2_a_pc4.jpeg)
Figura 3: Conexión PC2 a PC4

**Configuración Básica de Dispositivos:** Se montó la topología lógica en Cisco Packet Tracer utilizando switches Cisco Serie 2960 y un router Cisco 2811. Se realizó la configuración básica de los dispositivos siguiendo los pasos proporcionados en las lecturas recomendadas.

**Asignación de Direcciones IP:** Se asignaron manualmente direcciones IP a cada una de las interfaces de red de acuerdo con la tabla proporcionada en el documento. Se utilizó el comando ip address en el modo de configuración de interfaz de los dispositivos Cisco.

**Configuración de VLANs:** Se crearon y configuraron las VLANs según la asignación especificada en la tabla proporcionada en el documento. Se utilizó el comando vlan en el modo de configuración global de los switches Cisco.

**Verificación de Conectividad:** Se verificó la conectividad entre las PCs pertenecientes a la misma VLAN utilizando comandos TCP/IP como ping. Se confirmó que los PCs tenían conectividad con su puerta de enlace y se analizó la conectividad entre PCs pertenecientes a VLANs distintas.

**Solución de Problemas de Conectividad:** En caso de encontrar problemas de conectividad, se propuso y configuró una solución adecuada. Se realizaron pruebas adicionales para verificar la efectividad de la solución.

**Configuración del Protocolo STP:** Se verificó la configuración del protocolo Spanning Tree (STP) utilizando el comando show spanning-tree. Se identificó el switch asignado como puente raíz y se analizaron las razones de esta asignación.

**Prueba de Conectividad mediante Telnet:** Se realizó Telnet desde un PC a los demás switches y al router R1 utilizando el comando telnet seguido de la dirección IP del dispositivo de destino.

**Análisis del Tráfico Generado:** Se analizó el tráfico generado en la LAN al verificar la conectividad entre PCs y entre VLANs. Se justificó el análisis utilizando capturas con el simulador de Cisco Packet Tracer.

## 5. Conclusiones
Durante el desarrollo de este laboratorio de configuración de LAN con Cisco Packet Tracer, se han alcanzado varios objetivos clave relacionados con la comprensión y aplicación de conceptos fundamentales de redes de área local (LAN) y la configuración de dispositivos de red Cisco. En resumen, este laboratorio proporcionó una valiosa experiencia práctica en la configuración y administración de redes de área local con dispositivos Cisco. Se fortalecieron habilidades técnicas, se mejoró la comprensión de conceptos clave y se subrayó la importancia de la documentación precisa y exhaustiva en entornos de red.

## 6. Retos y Recomendaciones
Durante el proceso tuvimos problemas con la conexión de uno de los computadores, específicamente del PC1 a PC4, por lo que nos vimos forzados a usar recursos externos como videos de YouTube y páginas Web especializadas[3][4] en el tema. Por fortuna, logramos solucionar el problema y el sistema cumplió con los requerimientos.

## 7. Referencias
[1]     Cisco Packet Tracer, versión 8.2.1, Cisco Systems, San Jose, CA, 2019.

[2]     "Redes y comunicación de datos", class notes for 4635, Departamento de ingeniería, Universidad de la Sabana, 2024.

​​[3]	“Encapsulación en Cisco Packet tracer”, DWORLD. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://devworlds.blogspot.com/2018/01/encapsulacion-en-cisco-packet-tracer.html 

​[4]	Viktor17gt, “Configure VLAN in Cisco Packet Tracer”, Autodesk Instructables. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.instructables.com/Configure-VLAN-in-Cisco-Packet-Tracer/ 

​[5]	J. A. Castillo, “Telnet qué es y para qué sirve”, Profesional Review, Málaga, el 20 de enero de 2019. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.profesionalreview.com/2019/01/20/telnet-que-es/ 

​[6]	M. Escalante, “Qué es el Spanning Tree Protocol (STP)”, Abcxperts. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://abcxperts.com/que-es-el-spanning-tree-protocol-stp/ 

​[7]	eClassVirtual, “¿Qué es una VLAN y para qué se utiliza?”, eClassVirtual. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://eclassvirtual.com/que-es-una-vlan-y-para-que-se-utiliza/ 

​[8]	C. Burdova, “¿Qué es una dirección IP y cómo funciona?”, AVG. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.avg.com/es/signal/what-is-an-ip-address 

​[9]	C. Burdova, “¿Qué es un router y cuál es su función?”, AVG. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.avg.com/es/signal/what-is-a-router 

​[10]	Cisco Systems Inc, “Lo que usted necesita saber sobre routers y switches.”, San José, 2012. [En línea]. Disponible en: https://www.cisco.com/c/dam/global/es_mx/assets/ofertas/desconectadosanonimos/routing/pdfs/brochure_redes.pdf

​[11]	Cloudfare, “¿Qué es una LAN (red de área local)?”, Cloudfare. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.cloudflare.com/es-es/learning/network-layer/what-is-a-lan/ 
# Gestión remota de equipos (ACS)

> Cómo un operador configura, actualiza y diagnostica a distancia los equipos que tiene en casa de sus clientes: TR-069 y TR-369 a fondo, el modelo de datos TR-181, el aprovisionamiento sin visita, los cambios masivos, el firmware, los diagnósticos, la seguridad y la escala de un ACS.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/gestion-remota-de-equipos/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/temario.html.

## Parte 1 · El mapa

Antes del protocolo: qué problema resuelve la gestión remota, quién la usa en el operador y dónde encaja el ACS entre los demás sistemas.

### 01. La visita que no se hizo: qué es la gestión remota de equipos

Por qué un operador necesita manejar a distancia el equipo que está en casa del cliente, y qué gana cada área cuando lo logra.

- El equipo del cliente (CPE): el router, la ONT, el decodificador y el teléfono, y por qué son del operador aunque estén en otra casa
- La analogía del mecánico a distancia: ajustar la radio y el GPS de un auto sin que vuelva al taller
- Lo que se puede hacer sin ir: configurar, cambiar la clave del Wi-Fi, reiniciar, actualizar y diagnosticar
- Lo que siempre exige visita: fibra rota, equipo quemado o mal ubicado
- Quién lo usa y para qué: atención, soporte, NOC, campo, ventas y finanzas
- Las cuentas que cambian: visitas evitadas, llamadas más cortas y clientes que no se van
- El operador FTTH ficticio que recorre todo el curso

**Laboratorios**

- ¿Remoto o visita?: clasifica veinte reclamos reales de clientes y mira cuántas visitas se ahorran con un ACS
- Calculadora de visitas evitadas: mueve el número de equipos, el porcentaje de casos remotos y el costo de una visita, y mira el ahorro de un año

**Lo que te llevas:** Todo lo que se puede resolver por la red se resuelve por la red; la visita queda para lo físico.

### 02. El ACS entre los demás sistemas: quién configura qué

La OLT, el ACS, el RADIUS, el NMS y los sistemas del negocio se reparten el trabajo; saber quién hace qué evita buscar el dato en el lugar equivocado.

- Los dos caminos al equipo de la casa: OMCI desde la OLT y TR-069 desde el ACS (presentados en el capítulo 28 de «Cómo funciona un telco»)
- Qué configura cada uno: la parte óptica y la VLAN, frente al Wi-Fi, la sesión, el firmware y los diagnósticos
- RADIUS autoriza la conexión; el ACS configura el equipo: por qué el corte y la reconexión no pasan por el ACS
- ACS, gestor de OLT y NMS: tres herramientas distintas que a veces se venden juntas
- Dónde se conecta el ACS con el negocio: CRM, facturación, inventario y mesa de ayuda
- El viaje de un dato: de un parámetro del equipo a la pantalla del agente de atención

**Laboratorios**

- ¿Quién lo hace?: arrastra doce tareas (cambiar la VLAN, cambiar el SSID, cortar por falta de pago, actualizar firmware…) al sistema que le toca
- Mapa del ecosistema: haz clic en cada sistema y mira qué datos le pasa a los demás y por qué camino

**Lo que te llevas:** Cada sistema tiene un dueño claro del dato; el ACS es el dueño de la configuración del equipo de la casa.

## Parte 2 · Cómo conversan el equipo y el ACS

TR-069 es una conversación con reglas fijas: el equipo llama, el servidor da órdenes y los dos saben cuándo terminar.

### 03. La sesión TR-069 paso a paso

El equipo siempre llama primero: se presenta con un Inform, recibe órdenes y cierra; y cuando el ACS lo necesita antes, lo despierta.

- TR-069 o CWMP (*CPE WAN Management Protocol*): la idea en una frase y quién la escribió (Broadband Forum)
- Por qué llama el equipo y no el servidor: casas detrás de NAT y miles de equipos
- El Inform: quién soy, qué pasó (los códigos de evento como `0 BOOTSTRAP`, `1 BOOT` o `2 PERIODIC`) y mis datos principales
- SOAP sobre HTTP: cómo se ve un mensaje por dentro, sin miedo al XML
- El turno de las órdenes y el mensaje vacío que cierra la sesión
- El Inform periódico: cada cuánto llama el equipo y qué cuesta llamar más seguido
- Despertar al equipo: el *Connection Request*, y STUN y XMPP cuando el equipo está detrás de un NAT
- Por qué a veces un cambio «tarda»: la orden espera a la próxima sesión

**Laboratorios**

- Sesión TR-069 en cámara lenta: el equipo envía el Inform, el ACS cambia el SSID y la sesión se cierra; avanza mensaje por mensaje y mira el XML de cada uno
- Reloj del Inform periódico: mueve el intervalo y el número de equipos, y mira la carga sobre el servidor y cuánto tarda en aplicarse un cambio
- Detrás del NAT: intenta despertar a un equipo con y sin STUN y mira qué *Connection Request* llega

**Prácticas**

- Instala GenieACS y su simulador de equipos en tu computadora, deja que un equipo simulado se conecte y captura la sesión con Wireshark. Qué observar: el Inform, los eventos que trae y el mensaje vacío que cierra la sesión

**Lo que te llevas:** El equipo inicia, el servidor ordena dentro de la sesión, y para adelantarse el servidor solo puede pedir que el equipo llame.

### 04. Las órdenes: leer, escribir, crear, descargar y reiniciar

El puñado de métodos (RPC) con los que el ACS hace todo lo que hace, y los avisos con los que el equipo cuenta lo que cambió.

- RPC (llamada a procedimiento remoto) en palabras simples: pedirle a otro que ejecute algo
- Leer: `GetParameterNames` y `GetParameterValues`
- Escribir: `SetParameterValues`, la clave del Wi-Fi como ejemplo y lo que pasa si un valor es inválido
- Crear y borrar: `AddObject` y `DeleteObject` para reglas de puertos o redes de invitados
- Descargar y subir: `Download` y `Upload` para firmware, configuración y registros
- Reiniciar y volver a fábrica: `Reboot` y `FactoryReset`, y cuándo no usarlos
- Notificaciones activas y pasivas: que el equipo avise cuando un parámetro cambia
- Fallas y códigos de error: qué responde el equipo cuando no puede

**Laboratorios**

- Consola del ACS: manda cada orden a un equipo simulado y mira la respuesta, incluida la falla cuando el valor no es válido
- Notificaciones: marca un parámetro como activo, cámbialo desde el equipo y mira cuándo se entera el ACS

**Prácticas**

- Con GenieACS en local, cambia el SSID de un equipo simulado desde la interfaz y luego desde la API. Qué observar: en qué momento se aplica el cambio y qué queda en el registro de tareas

**Lo que te llevas:** Seis o siete órdenes bien combinadas alcanzan para casi toda la gestión de un equipo.

## Parte 3 · El modelo de datos

Todo lo que el ACS puede ver o cambiar está en un árbol de parámetros; entenderlo es entender qué se puede gestionar.

### 05. TR-181: el árbol de parámetros del equipo

Un directorio de carpetas y archivos donde vive cada dato del equipo, desde la clave del Wi-Fi hasta la potencia de la señal.

- La analogía del archivero: objetos que son carpetas y parámetros que son fichas
- Nombres con puntos: `Device.WiFi.SSID.1.SSID` leído de izquierda a derecha
- Instancias numeradas: varias redes Wi-Fi, varios puertos, varios hosts conectados
- Tipos de dato, lectura o escritura, y unidades
- De TR-098 (`InternetGatewayDevice`) a TR-181 (`Device`): por qué conviven los dos
- Las extensiones del fabricante (`X_…`): lo que no está en la norma
- Los objetos que más usa un operador: interfaz WAN, Wi-Fi, LAN, hosts, óptica, voz y diagnósticos

**Laboratorios**

- Explorador del árbol: navega un TR-181 de ejemplo, busca dónde está la clave del Wi-Fi, la lista de equipos conectados y la potencia óptica
- El mismo dato en TR-098 y en TR-181: escribe el nombre en un modelo y mira su equivalente en el otro

**Prácticas**

- Abre la definición pública de TR-181 que publica el Broadband Forum y busca el objeto `Device.Hosts.Host`. Qué observar: qué parámetros trae, cuáles son de solo lectura y qué dicen de cada equipo conectado en la casa

**Lo que te llevas:** Si un dato no está en el árbol del equipo, el ACS no lo puede ver ni cambiar.

### 06. Varias marcas, un solo modelo: perfiles, plantillas y diferencias

Cada fabricante entiende la norma a su manera; el operador las iguala con perfiles por modelo y una capa que traduce.

- Por qué dos equipos «compatibles con TR-069» no se comportan igual
- Identificar el equipo: fabricante (OUI), clase de producto, número de serie y versión de firmware
- Perfiles por modelo y por firmware: qué parámetros usar y cuáles evitar
- Plantillas de servicio: el plan del cliente escrito una vez y traducido a cada marca
- La capa de normalización: una sola acción («cambiar clave del Wi-Fi») y muchas formas de hacerla
- Homologar un equipo nuevo antes de comprarlo: la lista de pruebas

**Laboratorios**

- Traductor de marcas: elige una acción y tres equipos distintos, y mira los parámetros que se envían a cada uno
- Homologación: corre la lista de pruebas sobre un equipo nuevo y decide si entra a la red

**Lo que te llevas:** El negocio habla de acciones; una capa de perfiles las traduce a los parámetros de cada marca y firmware.

## Parte 4 · El trabajo de todos los días

El ACS al servicio de los procesos del operador: instalar sin tocar, acompañar al equipo en toda su vida, diagnosticar en la llamada y cuidar el Wi-Fi.

### 07. Aprovisionamiento sin tocar (*zero-touch*)

El técnico conecta el equipo y se va; el equipo se presenta, el ACS lo reconoce, lo asocia al cliente y le carga su plan.

- Cómo encuentra el equipo a su ACS: valores de fábrica, DHCP y la URL del servidor
- El primer contacto: el evento `0 BOOTSTRAP` y lo que significa
- Reconocer al equipo y saber de qué cliente es: número de serie, inventario y la orden de instalación
- Cargar el plan: Wi-Fi, voz, puertos y valores por defecto del operador
- Qué pasa cuando el equipo no está en el inventario o el cliente no existe
- Medir la instalación: equipos que quedaron listos al primer intento

**Laboratorios**

- Primer contacto: conecta un equipo nuevo y mira cada paso, del `BOOTSTRAP` al servicio listo; luego quítalo del inventario y mira dónde se detiene
- Flujo de instalación: ordena las piezas (orden de servicio, inventario, OLT, RADIUS, ACS) y mira qué falla si cambias el orden

**Lo que te llevas:** El equipo llega en blanco y el sistema le pone el plan; el técnico solo conecta.

### 08. Del alta a la baja: el equipo en los procesos del negocio

Cambio de plan, reemplazo, mudanza, corte y baja: qué hace el ACS en cada momento y qué dato espera de los demás sistemas.

- El ciclo de vida: alta, operación, cambio, reemplazo y baja
- Cambio de plan: lo que cambia en la red, lo que cambia en el equipo y en qué orden
- Reemplazo de equipo: llevarse la configuración del cliente al equipo nuevo
- Mudanza y cambio de titular: el equipo se queda, el cliente cambia
- Corte y reconexión por falta de pago: lo hace RADIUS, y el ACS solo cuando hay aviso en el equipo
- Baja y recuperación del equipo: borrar los datos del cliente y devolverlo al inventario
- Respaldo de la configuración de cada equipo

**Laboratorios**

- Línea de vida de un equipo: recorre los eventos de tres años de un cliente y mira qué sistema actúa en cada uno
- Reemplazo: cambia un equipo dañado por uno de otra marca y mira qué configuración se traslada y cuál se pierde

**Lo que te llevas:** Cada evento del negocio dispara una acción en el equipo, y el respaldo de la configuración hace que cambiar de equipo no sea empezar de cero.

### 09. Diagnósticos remotos: el ACS en la llamada de soporte

Las pruebas que el equipo corre por orden del ACS y la pantalla que le permite al agente resolver sin enviar a nadie.

- La llamada típica: «el internet está lento» y las cuatro causas más comunes
- Lo que el equipo puede medir por sí mismo: estado de la conexión, señal óptica, tiempo encendido y reinicios
- Pruebas a pedido: ping, *traceroute* y pruebas de velocidad desde el equipo (TR-143)
- Por qué la prueba desde el equipo vale más que la del celular del cliente
- La pantalla del agente: pocos datos, en lenguaje de cliente y con semáforos
- Guiones de diagnóstico: del síntoma a la acción, y cuándo escalar a campo
- Lo que dicen los diagnósticos a escala: el problema no es de un cliente, es de una zona

**Laboratorios**

- Atiende la llamada: un cliente dice que el internet está lento; corre pruebas desde el equipo y decide si es el Wi-Fi, la línea o la red
- Prueba de velocidad en dos puntos: compara la medición desde el equipo y desde un celular lejos del router, y mira dónde se pierde la velocidad

**Lo que te llevas:** Medir desde el equipo antes de opinar, y mostrarle al agente solo lo que necesita para decidir.

### 10. El Wi-Fi de la casa, gestionado desde el operador

La mitad de los reclamos son del Wi-Fi y no de la red: canales, bandas, cobertura, mallas y lo que el operador puede ajustar a distancia.

- Por qué el Wi-Fi es el reclamo número uno: paredes, vecinos y equipos viejos
- Bandas de 2,4, 5 y 6 GHz, canales e interferencia, en palabras simples
- Lo que el ACS ve: equipos conectados, intensidad de la señal y redes vecinas
- Lo que el ACS ajusta: canal, ancho de banda, potencia y separación de bandas (*band steering*)
- Mallas y repetidores (Wi-Fi EasyMesh) gestionados por el operador
- El Wi-Fi como producto: redes de invitados, control parental y planes con cobertura garantizada

**Laboratorios**

- Plano de la casa: mueve el router y un repetidor, cambia el canal y mira la señal en cada habitación
- Vecinos ruidosos: mira las redes vecinas que reporta el equipo y elige el canal que menos interferencia tiene

**Lo que te llevas:** Antes de culpar a la red, mirar el Wi-Fi: la mayoría de los «internet lento» se resuelven en la casa.

### 11. El equipo como sensor: recolección de datos y cuidado proactivo

Cien mil equipos que reportan cada pocos minutos son un mapa vivo de la red y de la experiencia de cada cliente.

- Del dato a pedido al dato periódico: el Inform no alcanza
- Recolección masiva de datos (TR-232, *Bulk Data Collection*): qué se envía, cada cuánto y adónde
- Indicadores de experiencia: reinicios, caídas, calidad del Wi-Fi y velocidad real
- Del indicador a la acción: avisar, corregir a distancia o llamar al cliente antes de que llame él
- Cuánto dato es demasiado: costo de almacenamiento y privacidad del cliente
- Los modelos que predicen fallas o bajas son tema de Datos e IA; aquí, de dónde sale el dato

**Laboratorios**

- Tablero de la flota: filtra por zona, modelo y firmware, y encuentra el grupo de equipos que se reinicia demasiado
- Cuidado proactivo: fija los umbrales que disparan una acción y mira cuántos clientes se atienden antes de que llamen y cuántas falsas alarmas salen

**Lo que te llevas:** Cada equipo es un sensor de la experiencia del cliente; el dato vale cuando dispara una acción.

## Parte 5 · Cambiar miles de equipos

Un error en un equipo es un reclamo; el mismo error en cien mil es una crisis. Los cambios masivos y el firmware se hacen por lotes, con piloto y vuelta atrás.

### 12. Campañas y cambios masivos sin romper nada

Elegir a qué equipos, probar en un lote piloto, avanzar por tramos, reintentar a los que no respondieron y saber volver atrás.

- Ejemplos típicos: cambiar el servidor DNS, activar IPv6, abrir un puerto o cambiar el intervalo del Inform
- Segmentar: por modelo, firmware, zona, plan o lista de clientes
- Lote piloto, ventanas de mantenimiento y avance por tramos
- Tareas pendientes: los equipos apagados o que no responden, y cuántas veces se reintenta
- Verificar que el cambio quedó: leer después de escribir
- Volver atrás: la configuración anterior guardada y el botón de pausa
- La automatización de red en general está en el capítulo 30 de «Cómo funciona un telco»; aquí, lo propio del equipo del cliente

**Laboratorios**

- Campaña en vivo: segmenta la flota, lanza un cambio al 1 %, mira los errores, pausa, corrige y avanza al resto
- Equipos que no responden: mueve el porcentaje de equipos apagados y la política de reintentos, y mira cuántos días tarda la campaña en llegar al 99 %

**Lo que te llevas:** Ningún cambio llega a todos de una vez: piloto, verificación, tramos y una vuelta atrás probada.

### 13. Actualizar el firmware de la flota

El cambio más delicado: el software del propio equipo, con el riesgo de dejarlo inservible si algo sale mal a mitad de camino.

- Qué es el firmware y por qué hay que actualizarlo: fallas, seguridad y funciones nuevas
- El flujo: `Download`, el servidor de archivos, la instalación, el reinicio y el aviso `TransferComplete`
- Compatibilidad: qué firmware va con qué modelo y desde qué versión se puede saltar
- Los equipos «ladrillo» y las memorias dobles que permiten volver a la versión anterior
- Actualizar sin molestar: horarios, equipos en uso y avisos al cliente
- El ritmo de una actualización masiva: tramos, indicadores que la frenan y cuándo se declara terminada
- Cómo se construye un firmware por dentro está en Sistemas embebidos

**Laboratorios**

- Actualización por tramos: libera un firmware al 2 %, mira reinicios y reclamos, y decide si avanzar, pausar o revertir
- La versión correcta: elige el firmware para cinco modelos y versiones de partida, y mira cuáles quedarían inservibles con la elección equivocada

**Lo que te llevas:** El firmware se libera como un medicamento: dosis pequeñas, vigilancia y la posibilidad de retirarlo.

## Parte 6 · Seguro, a escala y lo que viene

Un servidor que puede cambiar cualquier equipo de la red es un blanco valioso y una pieza crítica: se protege, se dimensiona para el peor día y se prepara para TR-369.

### 14. Seguridad del ACS y del equipo del cliente

Quien controla el ACS controla todos los equipos: cifrado, certificados, credenciales por equipo, puertos cerrados y lo que enseñan los ataques públicos.

- El riesgo en una frase: un ACS comprometido es una red comprometida
- Cifrado con TLS y certificados: que el equipo sepa que habla con su ACS y no con otro
- Credenciales únicas por equipo, y no la misma clave en toda la flota
- Proteger el *Connection Request*: quién puede despertar a un equipo
- El ataque de 2016 por el puerto de gestión 7547: una variante de Mirai dejó sin servicio a cerca de un millón de clientes de un operador europeo
- Accesos al ACS: roles, registro de cada acción y doble control para los cambios masivos
- La privacidad del cliente: lo que el operador ve de su casa y lo que no debe guardar

**Laboratorios**

- Sesión con y sin TLS: intercepta el tráfico y mira qué ve un atacante en cada caso
- Superficie de ataque: abre o cierra puertos y servicios de un equipo y mira cuáles quedan expuestos a internet

**Lo que te llevas:** Cifrado, identidad por equipo y doble control: el ACS se protege como lo que es, la llave de toda la red de acceso.

### 15. La arquitectura de un ACS y el peor día del año

Cómo está hecho un ACS por dentro, cuántas sesiones aguanta y qué pasa cuando, después de un corte eléctrico, todos los equipos llaman al mismo tiempo.

- Las piezas: servidor de sesiones, base de datos, cola de tareas, servidor de archivos e interfaz
- La API hacia el norte: cómo le hablan al ACS el CRM, la mesa de ayuda y el NMS
- Dimensionar: equipos, intervalo del Inform y sesiones por segundo
- La tormenta de conexiones después de un corte eléctrico, y el retraso aleatorio que la suaviza
- Alta disponibilidad, réplicas y qué pasa si el ACS se cae: el internet del cliente sigue funcionando
- Código abierto, comercial o en la nube: GenieACS y las plataformas comerciales como ejemplos, con costos y riesgos

**Laboratorios**

- Simulador de tormenta: corta la luz en una ciudad, restablécela y mira las sesiones por segundo con y sin retraso aleatorio
- Dimensionamiento: mueve equipos, intervalo y tareas por sesión, y mira cuántos servidores hacen falta

**Lo que te llevas:** Un ACS se dimensiona para el peor día, no para el promedio, y su caída no debe tumbar el servicio del cliente.

### 16. TR-369 (USP): la siguiente generación

El sucesor de TR-069: mensajes más livianos, conexión permanente, varios controladores y el mismo árbol TR-181.

- Qué le faltaba a TR-069: sesiones pesadas, el equipo que hay que despertar y un solo dueño
- Agente y controlador: los nuevos nombres del equipo y del ACS
- Transportes de mensajes (MTP): MQTT, WebSocket y STOMP, y por qué la conexión queda abierta
- Los mensajes: `Get`, `Set`, `Add`, `Delete`, `Operate` y `Notify`
- Varios controladores: el operador, una app del cliente y un servicio de terceros, cada uno con sus permisos
- El mismo árbol TR-181: lo aprendido sigue sirviendo
- Convivir y migrar: equipos con TR-069, con USP o con los dos

**Laboratorios**

- TR-069 frente a USP: haz el mismo cambio de SSID con los dos y compara mensajes, tiempo y tamaño
- Permisos por controlador: dale a la app del cliente y al operador permisos distintos y mira qué puede hacer cada uno

**Prácticas**

- Corre un agente USP de código abierto (OB-USP-Agent) con un *broker* MQTT como Mosquitto en tu computadora, y pídele un valor con un controlador de prueba. Qué observar: el mensaje `Get`, su respuesta y que la conexión sigue abierta después

**Lo que te llevas:** USP mantiene el modelo de datos y cambia la conversación: conexión abierta, mensajes livianos y varios dueños con permisos.

---

# La visita que no se hizo: qué es la gestión remota de equipos

*El operador deja un equipo en cada casa y responde por él. Este capítulo muestra qué se puede arreglar por la red, qué exige ir y por qué esa frontera cambia las cuentas de todas las áreas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html.

Un martes a las nueve de la noche, una clienta llama a su operador de Internet. Dice que el Wi-Fi «no anda» en el cuarto de su hija. La historia puede terminar de dos maneras.

En la primera, el agente le pide que reinicie el equipo, espera, le pide que lo reinicie otra vez y, como nada cambia, agenda una visita técnica para el jueves. El jueves llega un técnico en camioneta, entra a la configuración del equipo, cambia el canal del Wi-Fi y se va. Fueron dos días sin buen servicio, una camioneta, un técnico y una hora de trabajo para mover un número.

En la segunda, el agente escribe el número de cliente, ve en su pantalla el equipo de esa casa, nota que el Wi-Fi está en un canal que comparten los doce vecinos del edificio y lo cambia a uno libre. Seis minutos después la clienta cuelga contenta. Nadie fue a ninguna casa.

La diferencia entre las dos historias no es el agente: es la **gestión remota de equipos** (*remote device management*), la capacidad del operador de configurar, actualizar y diagnosticar por la red los equipos que tiene en casa de sus clientes. De eso trata este curso, y este capítulo dibuja el mapa: qué equipos son, qué se puede hacer sin ir, qué no, quién lo usa y cuánto cambia las cuentas.

*Diagrama: **Dónde estamos.** Tres franjas: a la izquierda, la casa del cliente con sus equipos; en el medio, la red del operador; a la derecha, los sistemas del negocio. La línea naranja gruesa es la fibra, que llega de la OLT a la ONT. Las flechas rosadas son la gestión remota: cada equipo de la casa llama por la red al servidor de autoconfiguración (ACS), y el ACS le devuelve órdenes en esa misma llamada. A la derecha, las pantallas de atención, el CRM y el inventario le piden al ACS lo que necesitan. Este curso vive en las flechas rosadas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-1))

## El equipo del cliente: lo que el operador deja en cada casa

Todo lo que el operador instala dentro de la casa se llama **CPE** (*Customer Premises Equipment*, equipo en las instalaciones del cliente). En una red de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) suelen ser cuatro tipos de aparatos:

- **La ONT** (*Optical Network Terminal*, terminal de red óptica), la caja donde termina la fibra y la luz se convierte en datos. Muchas veces trae adentro el **router** (enrutador), que reparte la conexión entre los dispositivos de la casa, y el **Wi-Fi**, la red inalámbrica que sigue las normas IEEE 802.11. Otras veces la ONT y el router son dos cajas separadas.
- **Los puntos de Wi-Fi adicionales**: extensores o equipos **de malla** (*mesh*), varios puntos que trabajan como una sola red para cubrir una casa grande.
- **El decodificador** (*set-top box*, STB), la caja que recibe la televisión por la red y la muestra en el televisor.
- **El teléfono**: un puerto de voz en la propia ONT o un adaptador aparte, al que se conecta el teléfono fijo de siempre.

Esos aparatos están en la casa del cliente, pero en la mayoría de los operadores siguen siendo del operador. Se entregan en **comodato** (*loan for use*, préstamo de uso): el cliente los usa mientras tenga el servicio y los devuelve al darse de baja. Hay tres razones de fondo:

1. **El operador responde por el servicio hasta el Wi-Fi**, no solo hasta la puerta. Si el Wi-Fi anda mal, para el cliente «el Internet anda mal», y el reclamo llega al operador.
2. **Un equipo uniforme es un equipo gestionable.** Si cada cliente comprara el suyo, habría cientos de modelos y nadie podría configurarlos a todos de la misma manera.
3. **Un equipo vulnerable es un problema de toda la red.** Un router con una falla de seguridad puede terminar atacando a otros. El operador necesita poder actualizarlo.

Para el área de finanzas, el comodato tiene otra cara: decenas de miles de equipos que son **activos** (*assets*) del operador, repartidos en casas ajenas, que hay que inventariar y recuperar. Volveremos a eso.

### Práctica (en la terminal): Encuentra el CPE de tu casa

Vas a ver la dirección del equipo que te conecta a Internet y su dirección física, que dice quién lo fabricó. Solo se lee: no cambia nada.

```
# Windows (PowerShell)
ipconfig
arp -a

# macOS
route -n get default
arp -a

# Linux
ip route
ip neigh
```

1. Busca la **puerta de enlace** (*default gateway*): en Windows, la línea «Puerta de enlace predeterminada»; en macOS, `gateway`; en Linux, la dirección después de `default via`. Suele ser algo como `192.168.1.1` o `192.168.0.1`.
2. En la salida de `arp -a` o `ip neigh`, busca esa dirección y anota la **dirección MAC** (*Media Access Control address*, dirección de control de acceso al medio) que aparece al lado: seis pares de caracteres como `a4-91-b1-…` (Windows los separa con guiones; macOS y Linux, con dos puntos).
3. Copia los primeros seis caracteres y búscalos en [maclookup.app](https://maclookup.app/), un buscador público y gratuito de fabricantes.

**Qué observar:** la puerta de enlace es tu CPE, la frontera entre tu casa y la red del operador. Los primeros seis caracteres de la MAC identifican al fabricante: casi siempre es una marca de equipos para operadores, no una que se vende en tiendas. Si en tu casa hay un router propio detrás del equipo del operador, verás el tuyo, no el del operador. Algunos equipos muestran una MAC «aleatoria» que el buscador no reconoce.

## La analogía del mecánico a distancia

> **Imagínalo así.** Piensa en un auto moderno. El fabricante puede, sin que lo lleves al taller, actualizar el software del GPS, ajustar la radio, leer los códigos de falla del motor y avisarte que te toca un cambio de aceite. Lo hace porque el auto tiene su propia conexión y, cada tanto, se comunica con la computadora del taller. Pero si se pincha una llanta o se rompe un espejo, nadie lo arregla por Internet: alguien tiene que ir con las manos.

En la gestión remota, el auto es el equipo de la casa, el taller es el operador y la computadora del taller es el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración): un **servidor** (*server*), una computadora que da un servicio a otras, que conoce a cada equipo, guarda su configuración y le da órdenes.

El idioma entre los dos lo fija una norma del **Broadband Forum**, el consorcio de la industria de banda ancha: **TR-069** (*Technical Report 069*, informe técnico 069), cuyo nombre oficial es **CWMP** (*CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red del operador). Se publicó en 2004 y hoy lo habla la gran mayoría de los routers y ONT residenciales. Su sucesor es **TR-369**, llamado **USP** (*User Services Platform*, plataforma de servicios de usuario). Los dos hablan del mismo catálogo de datos, el **modelo de datos** (*data model*) **TR-181**, un árbol donde cada dato del equipo tiene un nombre fijo, como `Device.WiFi.SSID.1.SSID` para el nombre de la red.

La analogía tiene un detalle que conviene retener desde ya: **es el auto el que llama al taller**, no al revés. El equipo de la casa suele estar detrás de **NAT** (*Network Address Translation*, traducción de direcciones de red), que comparte una dirección pública entre varios aparatos, y desde afuera no se le puede hablar directamente. Por eso el equipo llama al ACS cuando arranca y cada cierto tiempo, y el ACS aprovecha esa llamada para darle sus órdenes. Si el ACS tiene apuro, solo puede tocarle el timbre para que llame antes. El capítulo 3 cuenta esa conversación mensaje por mensaje; el capítulo 28 de [Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) la presenta en una página.

## Lo que se puede hacer sin ir

Casi todo lo que el operador le hace a un equipo a distancia cabe en cinco verbos:

| Verbo | Ejemplos | Por dentro |
|---|---|---|
| **Configurar** | Cuenta de Internet, línea de voz, control parental, puertos para la consola | Escribe parámetros y crea objetos del árbol TR-181 (cap. 4, 7 y 8) |
| **Cambiar el Wi-Fi** | Nombre, clave, canal, banda, red de invitados | Escribe parámetros de `Device.WiFi` (cap. 10) |
| **Reiniciar** | Reiniciar o volver a valores de fábrica | Órdenes `Reboot` y `FactoryReset` (cap. 4) |
| **Actualizar** | Instalar una versión nueva del **firmware**, el software interno del equipo | Orden `Download` con la dirección del archivo (cap. 13) |
| **Diagnosticar** | Ver si está en línea, sus dispositivos conectados y la señal de la fibra; un **ping** (la prueba que mide si algo responde y cuánto tarda) o una prueba de velocidad | Lee parámetros y le pide al equipo que corra pruebas (cap. 9 y 11) |

Hay un sexto verbo que no se ve pero que sostiene a los otros: **saber**. El ACS sabe qué modelo hay en cada casa, qué firmware tiene, cuándo llamó por última vez y cómo estaba su Wi-Fi ayer. Con eso, el agente de atención deja de preguntar «¿qué luces tiene encendidas?» y empieza a mirar.

Así se ve una de las tareas más comunes, cambiar la clave del Wi-Fi, de punta a punta:

*Diagrama: **Cambiar la clave del Wi-Fi sin visita.** Cuatro participantes: la clienta, el agente de atención con su pantalla, el ACS y el equipo de la casa; el tiempo corre hacia abajo. En la fase de consulta (② y ③) el agente busca el equipo y ve su ficha. En la de orden (④ a ⑧) el ACS despierta al equipo con un *Connection Request*, el equipo llama y se presenta con un *Inform*, recibe la orden `SetParameterValues` con la clave nueva y confirma con estado 0, que quiere decir «aplicado». En la de aviso (⑨ y ⑩) la confirmación vuelve hasta la clienta. Las flechas rosadas son mensajes entre sistemas; las grises, la conversación telefónica. Todo cabe en menos de un minuto. En la sesión real hay un par de mensajes más entre ⑥ y ⑦, que el capítulo 3 muestra uno por uno.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-2))

Pruébalo tú: en este laboratorio eres el agente, y el equipo de la casa responde, o no, según el escenario.

> **Laboratorio interactivo: Consola del agente: el equipo de la casa 1203**
>
> Elige un escenario y aprieta una acción. Mira viajar los mensajes entre tu pantalla, el ACS y el equipo, y lee qué respondió. Con «Anterior» y «Siguiente» recorres el mismo flujo mensaje por mensaje, hacia adelante y hacia atrás; marca «Paso a paso» para que una acción empiece detenida en el primer paso. Prueba después con «Fibra cortada» o «Equipo desenchufado»: ¿qué ve el ACS cuando el equipo no llama?
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-3

### Práctica (en el navegador): Lo que ve el ACS, en pequeño: la página de tu router

Abre en el navegador la dirección de la puerta de enlace que encontraste en la práctica anterior (por ejemplo `http://192.168.1.1`). Si te pide usuario y clave, suelen estar en la etiqueta del equipo. **Solo mira: no cambies nada.** Si no tienes la clave o el operador bloqueó el acceso, salta al paso 3.

1. En la página de estado (*Status*), anota el modelo, la versión de firmware y el tiempo encendido (*uptime*).
2. Busca una sección llamada «TR-069», «Gestión remota», «ACS» o *Remote management*. Si existe, mira si tiene una dirección de ACS escrita y un intervalo de aviso periódico (*Periodic Inform Interval*).
3. Si no pudiste entrar, busca en la web «manual» y el modelo de tu equipo, y encuentra en el manual esa misma sección.

**Qué observar:** el modelo, el firmware y el tiempo encendido son de los primeros datos que el ACS lee de cada equipo. Si encuentras una dirección de ACS, tu operador gestiona tu equipo a distancia; muchas veces esa sección está oculta o bloqueada para el cliente, justamente para que nadie la cambie por error. El intervalo, si aparece, dice cada cuántos segundos tu equipo llama al operador «solo para reportarse».

## Lo que siempre exige visita

La gestión remota tiene un límite claro: **el ACS solo puede hablar con un equipo que lo llama**. Y para llamar, el equipo necesita estar encendido, tener luz en la fibra y una conexión que funcione. Todo lo que rompe esa cadena es físico, y lo físico exige ir:

- **La fibra rota o doblada.** Un poste caído, un cable pisado, un conector sucio. La luz no llega o llega muy débil, y el equipo queda mudo.
- **El equipo quemado o sin energía.** Una tormenta eléctrica, una gotera, una fuente de alimentación dañada. Si no enciende, no llama.
- **El equipo mal ubicado.** El ACS puede medir que el Wi-Fi no llega al tercer piso, pero no puede mover la caja ni tender un cable. Puede, eso sí, darle al técnico el diagnóstico antes de salir.
- **Las instalaciones y las mudanzas.** Alguien tiene que llevar la fibra hasta la casa nueva.

Cuando el equipo no llama, el ACS es ciego, y la pregunta pasa a otro sistema: la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona. La OLT sí sabe si a esa ONT le llega luz. Si dice **LOS** (*Loss of Signal*, pérdida de señal), el problema es la fibra. Si recibió un ***dying gasp*** («último suspiro»), el aviso que la ONT manda al quedarse sin energía, lo primero es preguntar si se fue la luz en la casa. El capítulo 2 reparte el trabajo entre la OLT, el ACS y los demás sistemas.

*Diagrama: **¿Remoto o visita?** El árbol que sigue un agente bien entrenado, de arriba hacia abajo. La primera pregunta es si el equipo llamó hace poco al ACS. Si llamó (rama izquierda), casi todo lo que no es físico se resuelve a distancia; lo físico, como la ubicación, sale en visita pero con el diagnóstico hecho. Si no llamó (rama derecha), se le pregunta a la OLT: sin luz, la visita es para la fibra; con un «último suspiro», basta con revisar la energía en la casa; con luz pero sin llamadas al ACS, el problema está en la gestión y lo resuelve soporte a distancia. En verde lo que se resuelve sin ir; en naranja, lo que exige visita; en violeta, lo que se resuelve hablando con el cliente.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-3))

Ahora clasifica tú. Los reclamos de este laboratorio son los típicos de cualquier operador FTTH.

> **Laboratorio interactivo: ¿Remoto o visita?**
>
> Lee cada reclamo y decide si se resuelve por la red o exige que alguien vaya. Después de cada respuesta verás por qué, y con qué sistema. Al final, compara cuántas visitas habría sin un ACS y cuántas con él.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-1

## Quién lo usa y para qué

Un ACS no es una herramienta del área técnica. En un operador mediano, la usan a diario personas de casi todas las áreas, cada una con su propia ventana y sus propios permisos:

- **Atención al cliente** (el primer nivel, quienes atienden la llamada): ve la ficha del equipo, cambia el nombre y la clave del Wi-Fi, reinicia. Su meta es resolver en la primera llamada.
- **Soporte técnico** (el segundo nivel): corre diagnósticos, lee parámetros avanzados, reaplica la configuración de un equipo que quedó mal.
- **El NOC** (*Network Operations Center*, centro de operaciones de red): mira la flota entera. Si cientos de equipos de un barrio dejan de llamar al mismo tiempo, hay una falla en la red, no en las casas.
- **Campo** (los técnicos que instalan y reparan): confirma desde el celular que el equipo recién instalado ya se presentó al ACS y recibió su configuración, antes de irse.
- **Ventas**: si el ACS muestra que el Wi-Fi no llega a toda la casa, hay una razón concreta para ofrecer un punto de malla, y si el cliente sube de plan, de 200 a 500 Mbps por ejemplo, el ACS ayuda a ver si su equipo puede con esa velocidad.
- **Finanzas**: sabe cuántos equipos hay en la calle, de qué modelo, cuáles están en casas de clientes dados de baja y cuántas visitas se evitaron.
- **Ingeniería**: prepara las configuraciones por modelo, las actualizaciones de firmware y los cambios masivos.

*Diagrama: **Quién usa el ACS.** En el centro, el ACS; alrededor, las siete áreas que lo usan, cada una con lo que hace. La etiqueta de abajo de cada recuadro es su permiso: **ver** (solo lee), **un equipo** (puede actuar sobre un equipo a la vez) o **la flota** (puede cambiar miles a la vez). Cuanto más alcance tiene un permiso, menos personas lo tienen: un error de atención afecta a una casa, uno de ingeniería, a cien mil.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-4))

El reparto de permisos no es burocracia. Un ACS es la herramienta más poderosa del operador sobre la casa del cliente: con un clic se cambia la configuración de un equipo, y con otro, la de todos. Por eso cada área ve solo lo que necesita, y todo queda registrado: quién cambió qué, cuándo y en qué equipo. Los capítulos 12 y 14 vuelven sobre esto.

> **En la práctica.** Antes de agendar una visita, un agente con ACS puede revisar en un minuto: ¿cuándo llamó el equipo por última vez?, ¿qué dice la OLT de la luz?, ¿cuántos dispositivos hay conectados y con qué señal?, ¿el firmware es el vigente? Si las cuatro respuestas están bien y el problema sigue, la visita sale con un diagnóstico en la orden de trabajo, y el técnico llega sabiendo qué buscar.

## Las cuentas que cambian

La gestión remota se justifica con tres cuentas que cualquier área de finanzas puede seguir.

**Visitas evitadas.** Una visita técnica, que en la industria se llama *truck roll* («hacer rodar el camión»), cuesta horas de técnico, vehículo, combustible, coordinación y, muchas veces, una segunda visita si el cliente no estaba. Cada reclamo que se resuelve por la red es una visita que no se paga. La cuenta es una multiplicación: equipos × reclamos que terminarían en visita × porcentaje que el ACS resuelve × costo de una visita.

**Llamadas más cortas y que no se repiten.** Con la ficha del equipo en pantalla, el agente no adivina. Baja el **tiempo medio de atención** (*Average Handle Time*, AHT) y sube la **resolución en el primer contacto** (*First Contact Resolution*, FCR), el porcentaje de casos que se cierran sin que el cliente tenga que volver a llamar.

**Clientes que no se van.** Esperar dos días por una visita para un problema que se arreglaba en seis minutos es una buena razón para cambiar de operador. Los operadores miden la **tasa de bajas** (*churn*), el porcentaje de clientes que se van cada mes, y la satisfacción con encuestas como el **NPS** (*Net Promoter Score*, índice de recomendación neta). Los reclamos mal resueltos se notan en los dos.

*Diagrama: **El mismo reclamo, dos caminos.** Arriba, con visita: la llamada, la espera de la agenda (que se cuenta en días y por eso la barra se corta), el viaje del técnico, el trabajo en la casa y el cierre de la orden. Abajo, a distancia: una sola llamada. A la derecha, cuántas personas y qué recursos intervienen en cada camino. Los tiempos son de ejemplo; en cada operador cambian, pero la proporción entre días y minutos se repite.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-5))

Las cuentas tienen también una columna de costos: el ACS se paga, sea en licencias de una plataforma comercial o en servidores y personas si se usa una de **código abierto** (*open source*), cuyo código es público, como GenieACS. Hay que integrarlo con los demás sistemas, preparar configuraciones por modelo y entrenar a las áreas. Mueve los números y mira cuándo se recupera.

> **Laboratorio interactivo: Calculadora de visitas evitadas**
>
> Mueve el número de equipos, cuántos reclamos terminan hoy en visita, el porcentaje que se resolvería a distancia, el costo de una visita y lo que cuesta el ACS: su puesta en marcha, que se paga una vez, y su operación de cada año. Las barras muestran el ahorro acumulado mes a mes durante dos años; la línea, lo gastado en el ACS. Donde las barras alcanzan a la línea, el ACS se pagó.
>
> Cifras de ejemplo, no de un operador real. La puesta en marcha incluye integrar el ACS con los demás sistemas y preparar las configuraciones; la operación, licencias o servidores y las personas que lo atienden.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-2

Hay un efecto que la calculadora no muestra y que a veces pesa más: la **cola de visitas**. Los técnicos son pocos y su agenda tiene un límite. Si llegan más reclamos que requieren visita de los que las cuadrillas pueden atender, la espera crece día tras día. Sacar de la cola los casos que se resuelven a distancia no solo ahorra esas visitas: acorta la espera de todos los demás, los que sí necesitan a alguien en la casa.

> **Laboratorio interactivo: La cola de visitas**
>
> Elige cuántos reclamos que piden visita llegan por día, cuántos técnicos hay y qué porcentaje resuelve el ACS a distancia. Aprieta «Reproducir el mes» y mira crecer, o vaciarse, la cola de visitas pendientes. La línea gris es el mismo mes sin ACS.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-4

> **Un caso real.** En un operador FTTH de la región, la gestión remota empezó como una herramienta del área técnica, usada por pocas personas. El cambio grande llegó cuando la abrieron a atención al cliente, con una pantalla simple y pocos botones: ver la ficha, cambiar el Wi-Fi, reiniciar, correr una prueba. Las visitas por problemas de Wi-Fi bajaron de forma notoria y la agenda de los técnicos quedó libre para instalaciones, que son las que traen ingresos. La lección que suelen repetir estos operadores es que el valor no está en tener el servidor, sino en ponerlo en manos de quien atiende la llamada, con permisos acotados y un registro de cada cambio.

## El operador que recorre este curso

Para que las ideas no queden en el aire, todo el curso sigue a un mismo operador, inventado: **Fibra Ejemplo**. Sus datos son ficticios, elegidos para que las cuentas sean fáciles:

- **Cien mil clientes** de fibra hasta el hogar, en tres ciudades.
- **Equipos de tres marcas**, que llamaremos A, B y C: ONT con router y Wi-Fi de la marca A en la mayoría de las casas, equipos de malla de la marca B para las casas grandes y un lote antiguo de la marca C que todavía habla un modelo de datos viejo.
- **Un ACS** en `acs.ejemplo.com`, conectado al CRM (*Customer Relationship Management*, gestión de la relación con el cliente), donde vive la ficha de cada cliente, al inventario de equipos y a la mesa de ayuda.
- **Planes de ejemplo** de 200 y 500 Mbps, y una línea de voz opcional.

*Diagrama: **Fibra Ejemplo a lo largo del curso.** Las seis paradas son las seis partes del curso, de izquierda a derecha. Debajo de cada una, lo que le pasa a Fibra Ejemplo en esa parte: entender el mapa, escuchar la conversación entre el equipo y el ACS, ordenar el árbol de datos de tres marcas, instalar y atender sin visitas, cambiar cien mil equipos sin romper ninguno y sobrevivir al día en que todos llaman a la vez.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-6))

En el capítulo 2, Fibra Ejemplo pone orden entre sus sistemas: quién configura qué. En los capítulos 3 y 4 escuchamos a sus equipos conversar con el ACS. En la parte 3, sus ingenieros pelean con tres marcas que entienden la norma cada una a su manera. En la parte 4, instala sin tocar, atiende llamadas y cuida el Wi-Fi de sus clientes. En la parte 5, actualiza el firmware de toda la flota. Y en la parte 6, después de un corte eléctrico, cien mil equipos llaman al ACS en el mismo minuto.

Si los términos de redes de este capítulo (dirección IP, NAT, puerta de enlace) te resultan nuevos, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) los explica desde cero, y [Cómo funciona un telco](https://aaramirez.github.io/telco/) muestra el viaje completo de la fibra a Internet.

La regla con la que Fibra Ejemplo trabaja, y con la que termina este capítulo, es simple: **todo lo que se puede resolver por la red se resuelve por la red; la visita queda para lo físico.**

### Pruébate

- **¿Qué es un CPE y qué aparatos lo forman en una casa con fibra?**
  Respuesta: Es el equipo en las instalaciones del cliente: la ONT (muchas veces con router y Wi-Fi), los puntos de Wi-Fi adicionales o de malla, el decodificador de TV y el puerto o adaptador de voz.
- **¿Por qué el equipo de la casa suele ser del operador y no del cliente?**
  Respuesta: Porque el operador responde por el servicio hasta el Wi-Fi, porque equipos uniformes se pueden gestionar en masa y porque necesita actualizar equipos vulnerables. Se entrega en comodato y se recupera en la baja.
- **¿Cuáles son los cinco verbos de la gestión remota?**
  Respuesta: Configurar, cambiar el Wi-Fi, reiniciar, actualizar el firmware y diagnosticar; detrás de todos está «saber» qué equipo hay en cada casa y cómo está.
- **Un equipo no llama al ACS desde hace dos días. ¿Qué sistema conviene mirar y qué puede decir?**
  Respuesta: La OLT. Si dice LOS (pérdida de señal), el problema es la fibra y hace falta visita; si registró un dying gasp, el equipo se quedó sin energía; si ve luz, el problema está en la gestión y se revisa a distancia.
- **¿Por qué no todas las áreas tienen los mismos permisos en el ACS?**
  Respuesta: Porque el alcance de un error crece con el permiso: un cambio sobre un equipo afecta a una casa, uno sobre la flota puede afectar a todas. Cada área ve y hace solo lo que necesita, y todo queda registrado.
- **Además de ahorrar las visitas que evita, ¿qué otro efecto tiene la gestión remota sobre las visitas?**
  Respuesta: Acorta la cola: los técnicos quedan libres para los casos que sí son físicos, y la espera de esos clientes baja.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién reparte los prefijos de fabricante de las direcciones MAC y cómo se obtiene uno?
   Pista: busca «IEEE Registration Authority OUI».
2. ¿Cómo se gestiona a distancia un cablemódem en una red de cable coaxial (DOCSIS), y en qué se parece y en qué no a un ACS?
   Pista: busca «DOCSIS configuration file CMTS».
3. ¿Por qué muchos decodificadores de TV se gestionan desde la plataforma de televisión (el *middleware*) y no siempre desde el ACS?
   Pista: busca «IPTV middleware set-top box management».
4. ¿Cómo se calcula el NPS y qué críticas se le hacen como medida de satisfacción?
5. ¿Qué dice el regulador de telecomunicaciones de tu país sobre el equipo que el operador entrega en comodato: quién paga si se daña y si el cliente puede usar el suyo?
   Pista: busca el reglamento de servicios o de protección al usuario de tu regulador.

### Para saber más

- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura
- [TR-069: CPE WAN Management Protocol (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [USP, TR-369 (Broadband Forum, inglés)](https://usp.technology/) · lectura
- [GenieACS, un ACS de código abierto: código y documentación (inglés)](https://github.com/genieacs/genieacs) · referencia

---

# El ACS entre los demás sistemas: quién configura qué

*La OLT, el ACS, el RADIUS, el NMS y los sistemas del negocio se reparten el trabajo sobre el mismo cliente. Este capítulo dibuja ese reparto para que cada pregunta vaya al sistema que tiene la respuesta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html.

Un lunes por la mañana, en Fibra Ejemplo, el operador ficticio que recorre este curso, llegan tres pedidos a la mesa de soporte. Ventas quiere saber por qué un cliente que pagó ayer sigue sin Internet. Atención pregunta por qué el ACS no muestra la potencia de la fibra de una casa. Y finanzas quiere la lista de equipos que siguen en casas de clientes dados de baja.

Los tres pedidos terminan en el ACS, y ninguno es del ACS. El primero es de RADIUS, el sistema que autoriza la conexión. El segundo es de la OLT, que es la que ve la luz de la fibra. El tercero es del inventario. El ACS puede ayudar en los tres, pero no es el **dueño del dato** (*data owner*), el sistema que lo crea, lo mantiene y responde por él.

En el capítulo 1 vimos qué hace el ACS. En este vemos lo que **no** hace: dónde termina su trabajo, dónde empieza el de los demás y por qué caminos se pasan los datos. Con ese mapa, cada pregunta va al lugar correcto la primera vez.

> **Imagínalo así.** Piensa en un edificio de apartamentos. La empresa de agua llega hasta el medidor y la llave de paso: decide si entra agua al apartamento y cuánta. La administración del edificio lleva la lista de quién está al día con el condominio y le da o le quita la tarjeta del portón. Y el plomero de confianza, que tiene copia de la llave, entra al apartamento a cambiar la ducha o arreglar el calentador. Los tres trabajan para el mismo inquilino, pero si el portón no abre, llamar al plomero no sirve de nada.

En la gestión de una red de fibra, la empresa de agua es la **OLT**, la administración es **RADIUS** y el plomero con la llave es el **ACS**. El resto del capítulo pone nombre a cada uno.

## Los dos caminos al equipo de la casa

El equipo que Fibra Ejemplo deja en casi todas las casas es una sola caja con dos personalidades. Por un lado es una **ONT** (*Optical Network Terminal*, terminal de red óptica): la parte que recibe la luz de la fibra y la convierte en datos. Por otro lado es un **router** (enrutador) con Wi-Fi: la parte que reparte la conexión entre los dispositivos de la casa. Cada personalidad tiene su propio jefe y su propio camino de órdenes.

**El camino de la fibra: OMCI desde la OLT.** La **OLT** (*Optical Line Terminal*, terminal de línea óptica) es el equipo de la central que atiende a todas las ONT de una zona. Le habla a cada ONT por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), un canal reservado dentro de la propia fibra que define la norma G.988 de la **UIT** (Unión Internacional de Telecomunicaciones). OMCI no usa direcciones IP: existe desde el instante en que la ONT se enciende y la OLT la reconoce, aunque nada más funcione todavía.

**El camino de la red: TR-069 desde el ACS.** El **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) le habla a la parte de router por **TR-069**, la norma del **Broadband Forum** cuyo nombre oficial es **CWMP** (*CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red del operador). TR-069 viaja sobre **IP** (*Internet Protocol*, protocolo de Internet), como cualquier página web, así que solo funciona cuando el equipo ya tiene una conexión de red armada.

Los dos caminos no compiten: se encadenan. Una norma del Broadband Forum, la **TR-142**, describe cómo: primero la OLT, por OMCI, le arma a la ONT una conexión de gestión y le dice la dirección del ACS; después la ONT llama al ACS por su cuenta. El capítulo 28 de [Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) cuenta ese arranque paso a paso; el capítulo 7 de este curso lo usa para instalar equipos sin visita.

*Diagrama: **Tres caminos hasta la misma casa.** Tres franjas: la casa del cliente a la izquierda, la red del operador en el medio y los sistemas del negocio a la derecha. El equipo de la casa está partido en dos: su parte óptica (ONT) y su parte de router y Wi-Fi. La línea naranja gruesa es la fibra, y por dentro de ella viaja OMCI, de la OLT a la parte óptica. La línea rosada es TR-069, del ACS a la parte de router, por una red de gestión separada. La línea azul es la sesión del cliente, que el BNG abre después de preguntarle a RADIUS. La flecha punteada marca el enlace entre los dos primeros caminos: por OMCI, la ONT recibe la dirección del ACS.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-diagrama-1))

Hay un tercer camino que no configura el equipo pero decide si el cliente navega: la **sesión** (*session*), la conexión abierta del cliente hacia Internet. La sesión la abre el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el router del operador que recibe a todos los clientes de una región, y antes de abrirla le pregunta a **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) si ese cliente existe, si está al día y qué velocidad le corresponde. Ni el BNG ni RADIUS le cambian un solo parámetro al equipo de la casa.

## Qué configura cada uno

La regla general es fácil de recordar: **lo óptico es de la OLT; lo que se parece a un router, del ACS; lo comercial, de RADIUS**. Bajada a tareas concretas, queda así:

| Tema | OLT por OMCI | ACS por TR-069 | RADIUS y BNG |
|---|---|---|---|
| Dejar entrar a la ONT a la fibra | Autoriza su **número de serie** (*serial number*) en un puerto PON | — | — |
| Turnos y canales dentro de la fibra | Crea sus contenedores de subida (**T-CONT**, *Transmission Container*) y sus puertos lógicos (**GEM**, *GPON Encapsulation Method*) | — | — |
| Separar servicios | Asigna la **VLAN** (*Virtual LAN*, red local virtual) de Internet, de voz y de gestión | Usa esas VLAN en la configuración del router | — |
| Luz y alarmas de la fibra | Lee la **potencia óptica** (*optical power*) y las alarmas | A veces la muestra, copiada del equipo | — |
| Conexión a Internet | — | Carga el usuario **PPPoE** (*Point-to-Point Protocol over Ethernet*) o el modo de conexión | Valida el usuario, da la IP y aplica la velocidad del plan |
| Wi-Fi | — | Nombre (**SSID**, *Service Set Identifier*), clave, canal, banda, red de invitados | — |
| Voz | — | Cuenta **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) y códecs | — |
| Software del equipo | A veces actualiza el de la parte óptica | Actualiza el **firmware**, el software interno del equipo | — |
| Diagnósticos | Estado de la ONT y de su enlace óptico | Ping, prueba de velocidad, equipos conectados | Si la sesión está abierta y desde cuándo |
| Corte por falta de pago | — | — | Suspende la sesión o la manda a un portal de aviso |

Las zonas grises existen, y conviene conocerlas para no sorprenderse. Algunos fabricantes permiten configurar el Wi-Fi por OMCI, cuando la ONT es «tonta» y el router es otra caja. Algunos operadores cargan el usuario de Internet desde la OLT. Y casi todos los ACS muestran la potencia óptica, porque el equipo la expone en su árbol de parámetros. Pero mostrar un dato no es ser su dueño: si el ACS y la OLT no coinciden en la potencia de una ONT, manda la OLT, que la mide de su lado.

> **En la práctica.** Cuando dos sistemas pueden configurar lo mismo, el operador tiene que elegir **uno** y escribirlo. Si la OLT y el ACS escriben los dos la VLAN de voz, el día que alguien la cambie en uno solo el equipo quedará con la del que habló último, y nadie sabrá por qué la voz funciona a ratos. La regla de un solo dueño por dato vale más que cualquier función extra.

Ahora ponte a prueba. Las doce tareas de este laboratorio son las que llegan a cualquier mesa de soporte de un operador FTTH.

> **Laboratorio interactivo: ¿Quién lo hace?**
>
> Elige una tarea (tócala o arrástrala) y suéltala en el sistema que le toca. Cada respuesta trae su porqué. Al terminar, mira cuántas tareas eran del ACS y cuántas parecían suyas pero no lo eran.
>
> Toca una tarea y luego el sistema que la hace (o arrástrala, si usas mouse). Quedan **12**.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-lab-1

## RADIUS autoriza la conexión; el ACS configura el equipo

El ejemplo que más confusiones causa es el **corte y la reconexión por falta de pago**. La intuición dice que el ACS, que puede cambiarlo todo en el equipo, es el que debería «apagar» el Internet del cliente. No es así, y las razones enseñan mucho sobre el reparto.

La decisión de cortar nace en el sistema de **facturación** (*billing*): la factura venció y no se pagó. Facturación avisa a RADIUS, directamente o a través de un sistema intermedio, y RADIUS cambia el estado del cliente. Desde ese momento pueden pasar dos cosas, según el diseño del operador:

1. **Corte duro.** RADIUS le pide al BNG que cierre la sesión con un mensaje **Disconnect-Request**, y cuando el equipo intenta reconectarse le contesta **Access-Reject** (acceso rechazado).
2. **Corte suave.** RADIUS le manda al BNG un **CoA** (*Change of Authorization*, cambio de autorización) para que la sesión siga abierta pero con un perfil restringido: el cliente solo puede llegar a un **portal cautivo** (*captive portal*), una página que le avisa de la deuda y le dice cómo pagar.

Los dos mensajes, Disconnect-Request y CoA, están en la norma **[RFC 5176](https://www.rfc-editor.org/rfc/rfc5176)** (*Request for Comments*, la serie de documentos donde se publican las normas de Internet). En los dos casos, el equipo de la casa no se entera de nada especial: su configuración queda intacta.

*Diagrama: **Corte y reconexión: el ACS mira desde afuera.** Cinco participantes: facturación, RADIUS, el BNG, el equipo de la casa y, apagado a la derecha, el ACS; el tiempo corre hacia abajo. En el corte (① a ④), facturación marca la deuda, RADIUS le pide al BNG que cambie la sesión y el equipo queda limitado al portal de pago. En la reconexión (⑤ a ⑧), el pago llega, RADIUS manda otro cambio y la navegación vuelve en segundos. Las flechas azules son mensajes de RADIUS; las grises, avisos entre sistemas. Ninguna flecha llega al ACS ni sale de él: la configuración del equipo nunca se tocó.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-diagrama-2))

¿Por qué se diseña así? Por cuatro razones:

- **Funciona aunque el equipo no colabore.** Si el corte dependiera de una orden del ACS, bastaría con desconectar el cable de gestión o volver el equipo a valores de fábrica para saltárselo. En el BNG, el cliente no tiene nada que tocar.
- **Es inmediato.** El BNG aplica un CoA en segundos. Una orden del ACS tiene que esperar a que el equipo llame, como veremos en el capítulo 3.
- **La reconexión es instantánea.** Como el equipo conserva su Wi-Fi, su voz y su conexión, al pagar no hay nada que reconfigurar: RADIUS levanta la restricción y listo.
- **Vale para cualquier equipo.** Si el cliente usa un router propio detrás de la ONT, o si el equipo es de una marca que el ACS todavía no gestiona bien, el corte sigue funcionando.

El ACS solo aparece en un caso: cuando el operador quiere mostrar el aviso **dentro de la casa**, por ejemplo cambiando una página del equipo o encendiendo una luz. Es un complemento del corte, nunca el corte. El capítulo 8 lo cuenta con el resto del ciclo de vida del equipo.

## ACS, gestor de OLT y NMS: tres herramientas distintas

En el mercado se venden plataformas que traen «todo en uno», y por eso es fácil confundir tres herramientas que hacen trabajos distintos:

- **El gestor de OLT** (*OLT manager*) administra las OLT y, a través de ellas, la parte óptica de cada ONT: autoriza equipos nuevos, asigna perfiles y VLAN, muestra la potencia de la fibra y las caídas. Ejemplos del mercado: SmartOLT y los sistemas de cada fabricante de OLT.
- **El ACS** administra la parte de router de cada equipo de la casa, uno por uno o por miles. Ejemplos del mercado: GenieACS, de **código abierto** (*open source*), y varias plataformas comerciales.
- **El NMS** (*Network Management System*, sistema de gestión de red) vigila la salud de la red entera: OLT, enlaces, routers del core, servidores. Pregunta por **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), recibe registros, guarda históricos y alarma. Ejemplos del mercado: Zabbix, LibreNMS o PRTG, con tableros en Grafana.

*Diagrama: **Tres herramientas, tres preguntas.** Una columna por herramienta y una fila por rasgo. Arriba, la pregunta que cada una contesta mejor; luego, qué mira, con qué protocolo habla, de qué tamaño es su unidad de trabajo (una casa, una OLT con sus ONT, la red entera), quién la usa más y qué pasa si se cae. La última fila es la más útil para no confundirlas: si el ACS se cae, los clientes siguen navegando; si se cae el NMS, la red sigue funcionando pero nadie se entera de las fallas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-diagrama-3))

Las tres se tocan en los bordes. El gestor de OLT también alarma; el NMS puede leer la potencia de una ONT por SNMP; el ACS puede mostrar alarmas del equipo. Lo que las separa es la **unidad de trabajo**: el ACS piensa en casas, el gestor de OLT en puertos de fibra y el NMS en la red. El capítulo 29 de [Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) las recorre con más detalle como herramientas de trabajo.

> **Un caso real.** En un operador FTTH de la región, el ACS y el gestor de OLT llegaron en años distintos y de proveedores distintos. Durante un tiempo, soporte miraba la potencia óptica en el ACS, que la copiaba del equipo cada hora, y el NOC la miraba en el gestor de OLT, que la medía en el momento. Cuando un barrio tuvo un problema de fibra, las dos pantallas decían cosas distintas y se perdió una mañana discutiendo cuál tenía razón. La solución no fue técnica sino de reglas: la potencia óptica es de la OLT, el ACS la muestra con su hora de lectura y un enlace al gestor de OLT, y nadie decide una visita con el dato copiado.

## Dónde se conecta el ACS con el negocio

Un ACS que solo usan los ingenieros es un ACS a medias. Su valor aparece cuando se conecta con los **sistemas del negocio**, los que usan ventas, atención y finanzas. Cada uno es dueño de un tipo de dato distinto:

| Sistema | Es dueño de | Le da al ACS | Recibe del ACS |
|---|---|---|---|
| **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) | El cliente, su plan y sus contactos | Qué plan tiene y qué servicios (voz, Wi-Fi extendido) | Estado del equipo para la ficha del cliente |
| **Facturación** | Lo que se cobra y lo que se debe | Nada directo: su camino es RADIUS | Nada directo |
| **Inventario** de equipos | Cada equipo: serie, MAC, modelo, dónde está | Qué serie está en qué casa | Equipos que llaman pero no figuran, firmware de cada uno |
| **Mesa de ayuda** (*help desk*) | Los tickets de reclamos | El número de cliente del ticket | Diagnóstico al abrir el ticket |
| **El propio ACS** | La configuración de cada equipo y su historial | — | — |

¿Cómo se hablan? Por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): un conjunto de direcciones web a las que un programa le pide datos o tareas a otro, sin pantallas de por medio. A la API que un ACS ofrece hacia los sistemas del negocio se le dice **API hacia el norte** (*northbound API*), porque en los dibujos de arquitectura el negocio va arriba y los equipos, abajo. Por esa API, el CRM puede preguntar «¿cómo está el equipo del cliente 1203?» y la mesa de ayuda puede pedir «corre un ping desde ese equipo». El capítulo 15 la mira por dentro.

La regla para integrar bien es la misma de la sección anterior: **cada dato se escribe en su dueño y se lee desde los demás**. Si atención cambia la clave del Wi-Fi, lo hace a través del ACS, aunque el botón esté en la pantalla del CRM. Si el cliente se muda, el cambio de dirección se hace en el CRM, y el inventario y el ACS se enteran de él, no al revés.

### Práctica (en el navegador): Lee la API de un ACS de código abierto

GenieACS publica la referencia de su API hacia el norte. Vas a leerla como lo haría quien integra el CRM o la mesa de ayuda. Solo se lee: no hace falta instalar nada.

1. Abre la [referencia de la API de GenieACS](https://docs.genieacs.com/en/latest/api-reference.html) (en inglés; el traductor del navegador ayuda).
2. Busca el pedido que **busca equipos** (`GET /devices/?query=…`) y mira el ejemplo que encuentra un equipo por su dirección MAC.
3. Busca el pedido que **encola tareas** (`POST /devices/<device_id>/tasks`) y el ejemplo que cambia el nombre y la clave del Wi-Fi.
4. Fíjate en la opción `connection_request` de ese pedido y en las dos respuestas posibles: `200` y `202`.

**Qué observar:** el identificador de cada equipo junta tres datos que el propio equipo informa (fabricante, clase de producto y número de serie), y por eso el inventario y el ACS pueden reconocerse sin que nadie copie números a mano. La diferencia entre `200` («hecho») y `202` («quedó en cola para la próxima llamada del equipo») es la misma idea del capítulo 3: el ACS no siempre puede hablarle al equipo en el momento.

## El viaje de un dato

Para cerrar, sigamos un dato concreto desde que nace en el equipo hasta que lo lee alguien que no sabe nada de TR-069: el número de dispositivos conectados al Wi-Fi de una casa.

1. **En el equipo.** El router lleva la cuenta de los dispositivos que tiene conectados. En el árbol de datos que estudiaremos en la parte 3, ese número vive en un parámetro con nombre fijo: `Device.Hosts.HostNumberOfEntries`.
2. **Del equipo al ACS.** El dato viaja dentro de una sesión TR-069: el equipo lo informa en su llamada periódica o el ACS lo lee a pedido con la orden `GetParameterValues`, que veremos en el capítulo 4.
3. **En el ACS.** El ACS lo guarda en su base de datos junto con la hora en que lo leyó. Ese «cuándo» es tan importante como el número: un dato de hace seis horas no sirve para atender una llamada de ahora.
4. **Del ACS al CRM o a la mesa de ayuda.** El CRM lo pide por la API hacia el norte cuando el agente abre la ficha del cliente.
5. **En la pantalla.** El agente no ve `HostNumberOfEntries = 14`: ve «14 dispositivos conectados» con un semáforo, y al lado un botón «actualizar ahora» que dispara una lectura nueva.

*Diagrama: **El viaje de un dato, del equipo a la pantalla.** Cinco participantes: el equipo de la casa, el ACS, su base de datos, el CRM y el agente; el tiempo corre hacia abajo. En la fase de recolección (① y ②) el dato sube del equipo al ACS dentro de una sesión TR-069 y se guarda con su hora. En la de consulta (③ a ⑤) el agente abre la ficha, el CRM le pregunta al ACS por su API y recibe el dato en JSON. En la de traducción (⑥) el CRM convierte el nombre técnico en una frase y un semáforo. A la derecha, cuánto tarda cada fase: la recolección depende de cuándo llamó el equipo; la consulta, de milisegundos.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-diagrama-4))

En ese viaje el dato cruza tres idiomas: TR-069 entre el equipo y el ACS, una API web con mensajes en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript) entre el ACS y el CRM, y el lenguaje del cliente en la pantalla. Cada traducción es un lugar donde el dato puede perderse, envejecer o malinterpretarse, y cada sistema del camino responde solo por su tramo.

Explora el mapa completo. Aquí están todos los sistemas del capítulo y los datos que se pasan.

> **Laboratorio interactivo: Mapa del ecosistema**
>
> En el modo «Por sistema», toca un sistema y mira qué datos le pasa a cada vecino y por qué camino. En el modo «Sigue un dato», elige un dato (la potencia de la fibra, el estado de pago, los equipos conectados…) y mira su recorrido paso a paso, con el dueño marcado.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html#02-lab-2

Con este mapa, los tres pedidos del lunes en Fibra Ejemplo tienen respuesta. El cliente que pagó y no navega es un asunto de RADIUS: hay que ver si el pago llegó y si se mandó el cambio al BNG. La potencia de la fibra se mira en el gestor de OLT. Y los equipos en casas de clientes dados de baja salen del inventario, cruzado con la última llamada de cada equipo al ACS. El ACS ayuda en los tres, pero cada respuesta tiene un dueño.

La idea con la que sigue el curso es esa: **cada sistema tiene un dueño claro del dato; el ACS es el dueño de la configuración del equipo de la casa.**

### Pruébate

- **¿Qué configura la OLT por OMCI y qué configura el ACS por TR-069 en una misma ONT con Wi-Fi?**
  Respuesta: La OLT, la parte óptica: la autorización del número de serie, los contenedores y puertos dentro de la fibra, las VLAN y la lectura de la potencia y las alarmas. El ACS, la parte de router: el Wi-Fi, el usuario de conexión, la voz, el firmware y los diagnósticos.
- **¿Por qué OMCI funciona aunque el equipo no tenga todavía una dirección IP?**
  Respuesta: Porque viaja por un canal reservado dentro de la propia fibra, entre la OLT y la ONT, y no usa IP. TR-069, en cambio, necesita una conexión IP armada.
- **¿Por qué el corte por falta de pago no lo hace el ACS?**
  Respuesta: Porque el BNG y RADIUS lo aplican en segundos, sin depender de que el equipo llame ni colabore, el cliente no puede saltárselo reiniciando el equipo, funciona con cualquier router y la reconexión es instantánea porque la configuración del equipo nunca se tocó.
- **El ACS dice que a una ONT le llega −22 dBm y el gestor de OLT dice −28 dBm. ¿Cuál vale para decidir una visita?**
  Respuesta: El del gestor de OLT, que es el dueño del dato óptico y lo mide en el momento. El del ACS es una copia que el equipo informó en su última llamada.
- **¿Qué distingue al ACS, al gestor de OLT y al NMS, si los tres muestran alarmas?**
  Respuesta: Su unidad de trabajo: el ACS piensa en el equipo de cada casa, el gestor de OLT en las OLT y sus puertos de fibra, y el NMS en la salud de la red entera.
- **¿Qué es la API hacia el norte de un ACS y quién la usa?**
  Respuesta: Es la interfaz por la que los sistemas del negocio (CRM, mesa de ayuda, inventario, NMS) le piden datos o tareas al ACS sin usar su pantalla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son un T-CONT y un puerto GEM, y por qué la OLT tiene que crearlos antes de que pase tráfico?
   Pista: busca «GPON T-CONT GEM port DBA».
2. ¿Qué diferencia hay entre una sesión PPPoE y una IPoE con DHCP, y cuál usan más los operadores de fibra hoy?
   Pista: busca «PPPoE vs IPoE BNG».
3. ¿Qué es un dBm y por qué la potencia de la fibra se escribe con números negativos?
   Pista: busca «dBm potencia óptica escala logarítmica».
4. ¿Qué es un orquestador de servicios y en qué se diferencia de una simple integración punto a punto entre dos sistemas?
   Pista: busca «service orchestration OSS BSS».
5. ¿Por qué existen dos protocolos de autorización parecidos, RADIUS y Diameter, y en qué redes se usa cada uno?

### Para saber más

- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura
- [Las plataformas de gestión en la práctica, capítulo 29 de Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) · lectura
- [RFC 5176: Dynamic Authorization Extensions to RADIUS (inglés)](https://www.rfc-editor.org/rfc/rfc5176) · norma
- [Referencia de la API de GenieACS (inglés)](https://docs.genieacs.com/en/latest/api-reference.html) · referencia

---

# La sesión TR-069 paso a paso

*En TR-069 el equipo siempre llama primero: se presenta, recibe órdenes y cuelga. Este capítulo abre esa llamada mensaje por mensaje, mira el XML sin miedo y explica por qué a veces un cambio «tarda».*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html.

Son las diez de la mañana en el centro de atención de Fibra Ejemplo. Un agente cambia el nombre del Wi-Fi de un cliente, de `Casa-1203` a `Familia-Rojas`, y aprieta «Guardar». La pantalla dice «Tarea creada». El cliente, que sigue en la línea, mira su celular: el nombre viejo sigue ahí. Pasan veinte segundos. Nada. «¿Seguro que lo cambió?», pregunta.

Lo que pasa en esos veinte segundos es una conversación con reglas fijas entre el ACS y el equipo de la casa. Si el agente la entiende, sabe qué decirle al cliente; si no, aprieta «Guardar» otra vez y empeora las cosas. Este capítulo cuenta esa conversación de punta a punta: quién la empieza, qué se dice, cómo se ve por dentro y por qué a veces hay que esperar.

## TR-069 en una frase

**TR-069** (*Technical Report 069*, informe técnico 069) es la norma que define cómo conversan el equipo de la casa y el servidor del operador. Su nombre oficial es **CWMP** (*CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red del operador). La publica el **Broadband Forum**, el consorcio de fabricantes y operadores de banda ancha, que la sacó en 2004 y la fue ampliando con enmiendas; la sexta, de 2018, es la base de los equipos actuales.

En una frase: **el equipo llama al servidor, se presenta, recibe las órdenes que haya pendientes, las cumple una por una y cuelga.** A cada una de esas llamadas se le dice **sesión** (*session*). Del lado del operador está el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración); del otro, el **CPE** (*Customer Premises Equipment*, equipo en las instalaciones del cliente), que en Fibra Ejemplo casi siempre es una ONT con router y Wi-Fi.

> **Imagínalo así.** Piensa en un vendedor que recorre pueblos sin teléfono fijo. Cada mañana llama él a la oficina: «Soy Pedro, estoy en San Martín, ayer vendí doce». La oficina aprovecha la llamada para darle los encargos del día, uno por uno, y él confirma cada uno. Cuando la oficina no tiene nada más, se despiden. Si un día surge algo urgente, la oficina no puede llamarlo, porque no sabe dónde está; lo que sí puede es mandarle un mensaje corto que diga «llámame». Y Pedro, al verlo, llama como siempre.

## Por qué llama el equipo y no el servidor

Lo natural sería que el servidor, cuando tiene algo que hacer, llamara al equipo. TR-069 lo hace al revés por dos razones.

**La primera es que desde afuera no se puede llegar a la casa.** Casi todos los equipos están detrás de **NAT** (*Network Address Translation*, traducción de direcciones de red), el mecanismo que permite que varios aparatos compartan una sola dirección pública, o de un **cortafuegos** (*firewall*), que deja salir las conexiones pero bloquea las que llegan sin haber sido pedidas. Desde adentro hacia afuera, en cambio, la puerta siempre está abierta: es el mismo camino por el que el navegador de la casa llega a cualquier página web.

**La segunda es la escala.** Fibra Ejemplo tiene cien mil equipos. Si el ACS tuviera que llamarlos, necesitaría saber en todo momento la dirección de cada uno, que cambia cuando el equipo se reinicia o renueva su conexión. Si cada equipo llama por su cuenta y se presenta, el ACS no tiene que buscar a nadie: los equipos se reparten solos a lo largo del día, y cada llamada trae la dirección vigente.

La consecuencia es la regla que gobierna todo el capítulo: **el ACS solo puede dar órdenes dentro de una sesión, y las sesiones las abre el equipo.**

## El Inform: quién soy, qué pasó y mis datos

Cada sesión empieza con el mismo mensaje del equipo al ACS: el **Inform** (aviso). Tiene tres partes que conviene reconocer.

**Quién soy** (`DeviceId`). Cuatro datos que identifican al equipo en todo el mundo: el fabricante, su **OUI** (*Organizationally Unique Identifier*, identificador único de organización), el mismo prefijo de fabricante que llevan las direcciones MAC, la **clase de producto** (*ProductClass*), que es el modelo, y el **número de serie** (*SerialNumber*). Con esos datos el ACS sabe a qué equipo de su base corresponde la llamada.

**Qué pasó** (`Event`). Uno o varios **códigos de evento** (*event codes*) que dicen por qué llama:

| Código | Qué significa | Qué suele hacer el ACS |
|---|---|---|
| `0 BOOTSTRAP` | Es la primera vez que este equipo habla con este ACS (o volvió a valores de fábrica, o le cambiaron la dirección del ACS) | Olvida lo que sabía y le carga la configuración completa (capítulo 7) |
| `1 BOOT` | El equipo se encendió o se reinició | Revisa que la configuración siga en su lugar |
| `2 PERIODIC` | Es la llamada de rutina | Entrega las tareas que haya pendientes |
| `3 SCHEDULED` | Es una llamada que el propio ACS agendó para una hora dada | Lo que tenía preparado para esa hora |
| `4 VALUE CHANGE` | Cambió un valor que el ACS pidió vigilar | Toma nota del cambio (capítulo 4) |
| `6 CONNECTION REQUEST` | El ACS le tocó el timbre (más abajo) | Entrega la tarea urgente |
| `7 TRANSFER COMPLETE` | Terminó una descarga, por ejemplo de firmware | Pide el resultado (capítulos 4 y 13) |
| `8 DIAGNOSTICS COMPLETE` | Terminó una prueba que se le pidió | Lee el resultado (capítulo 9) |

Los eventos se combinan. Un equipo que se reinició porque el ACS se lo ordenó llama con `1 BOOT` y `M Reboot`; los códigos que empiezan con `M` dicen «esto pasó por un método que me pediste».

**Mis datos** (`ParameterList`). Unos pocos parámetros que el equipo manda siempre, sin que nadie los pida: la versión de firmware, la versión de hardware, su dirección IP de gestión y la dirección donde escucha el timbre. Con eso el ACS tiene una foto mínima del equipo en cada llamada, aunque no le pregunte nada más.

## SOAP sobre HTTP: cómo se ve un mensaje por dentro

TR-069 no inventó una forma nueva de transmitir: usa la de la web. Cada mensaje viaja en **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el mismo que trae las páginas al navegador, normalmente cifrado como **HTTPS** (la versión segura, con **TLS**, *Transport Layer Security*, seguridad de la capa de transporte). Por dentro, el mensaje es un texto en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), etiquetas que abren y cierran como cajas una dentro de otra, con la forma que fija **SOAP** (*Simple Object Access Protocol*, protocolo simple de acceso a objetos): un **sobre** (*Envelope*) con una **cabecera** (*Header*) y un **cuerpo** (*Body*).

Así se ve, algo resumido, un Inform periódico de un equipo de Fibra Ejemplo. No hace falta leerlo todo: basta con reconocer las tres partes de la sección anterior.

```
<soap-env:Envelope xmlns:soap-env="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:cwmp="urn:dslforum-org:cwmp-1-4">
  <soap-env:Header>
    <cwmp:ID soap-env:mustUnderstand="1">4f2a91</cwmp:ID>
  </soap-env:Header>
  <soap-env:Body>
    <cwmp:Inform>
      <DeviceId>
        <Manufacturer>Marca A</Manufacturer>
        <OUI>0A1B2C</OUI>
        <ProductClass>ONT-AX3000</ProductClass>
        <SerialNumber>FEJ0001203</SerialNumber>
      </DeviceId>
      <Event>
        <EventStruct><EventCode>2 PERIODIC</EventCode><CommandKey></CommandKey></EventStruct>
      </Event>
      <MaxEnvelopes>1</MaxEnvelopes>
      <CurrentTime>2026-11-24T10:00:12-04:00</CurrentTime>
      <RetryCount>0</RetryCount>
      <ParameterList>
        <ParameterValueStruct><Name>Device.DeviceInfo.SoftwareVersion</Name><Value>5.2</Value></ParameterValueStruct>
        <ParameterValueStruct><Name>Device.ManagementServer.ConnectionRequestURL</Name><Value>http://10.20.3.23:7547/cr</Value></ParameterValueStruct>
      </ParameterList>
    </cwmp:Inform>
  </soap-env:Body>
</soap-env:Envelope>
```

*Diagrama: **Un Inform, caja por caja.** De afuera hacia adentro: la conexión cifrada (TLS) lleva un pedido HTTP `POST` con sus cabeceras; adentro va el sobre SOAP; el sobre tiene una cabecera con el número de mensaje (`cwmp:ID`) y un cuerpo con el Inform. El Inform tiene sus tres partes con el color de la pregunta que responde: quién soy (`DeviceId`), qué pasó (`Event`) y mis datos (`ParameterList`), más tres campos de control (`MaxEnvelopes`, `CurrentTime` y `RetryCount`, que cuenta los intentos fallidos). A la derecha, cuánto ocupa cada capa en un Inform típico: el XML pesa más que los datos que lleva.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-diagrama-2))

Dos detalles más del transporte. El equipo se identifica ante el ACS con un usuario y una clave, usando la **autenticación** (*authentication*) de HTTP, o con un **certificado** digital si el operador lo exige; el capítulo 14 lo trata a fondo. Y como la sesión son varios pedidos HTTP seguidos, el ACS le entrega al equipo una **cookie** (un pequeño dato que el equipo devuelve en cada pedido) para saber que todos pertenecen a la misma conversación.

## El turno de las órdenes y el mensaje vacío

Aquí está la parte ingeniosa de TR-069. En HTTP, el que pide es siempre el **cliente** (*client*) y el que responde es el **servidor**. En una sesión TR-069 el cliente HTTP es el equipo, porque es el que llama. Pero el que manda es el ACS. ¿Cómo da órdenes alguien que solo puede responder? **Las mete dentro de sus respuestas.**

La sesión completa queda así:

1. El equipo abre la conexión y manda el **Inform** en un `POST`.
2. El ACS contesta con un **InformResponse**: «te escuché».
3. Si el equipo tiene algo propio que avisar, por ejemplo que terminó una descarga (`TransferComplete`), lo manda ahora. Si no, manda un **`POST` vacío**, sin contenido. Ese vacío quiere decir: «no tengo nada más que contarte; ¿tienes algo para mí?».
4. El ACS contesta con la primera orden, por ejemplo **`SetParameterValues`** con el nombre nuevo del Wi-Fi.
5. El equipo la cumple y manda el resultado en el siguiente `POST`.
6. Se repiten 4 y 5 por cada orden pendiente.
7. Cuando el ACS no tiene más órdenes, contesta con una **respuesta vacía**: un HTTP `204` (*No Content*, sin contenido).
8. El equipo cierra la conexión. La sesión terminó.

*Diagrama: **Una sesión TR-069 completa.** Dos participantes: el equipo, que hace de cliente HTTP, y el ACS, que hace de servidor; el tiempo corre hacia abajo. En la apertura, el equipo arma la conexión TCP y la cifra con TLS. En la presentación (① y ②) va el Inform y vuelve su respuesta. En las órdenes (③ a ⑤) el equipo pide trabajo con un POST vacío y el ACS le devuelve el cambio de Wi-Fi dentro de una respuesta; el equipo contesta con el resultado en el siguiente POST. En el cierre (⑥ y ⑦) el ACS responde vacío con un 204 y el equipo cuelga. A la izquierda de cada flecha, el método HTTP; sobre ella, el mensaje TR-069. A la derecha, cuántas idas y vueltas cuesta cada fase.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-diagrama-1))

El ACS manda una orden por vez y espera el resultado antes de mandar la siguiente. Eso hace que una sesión con diez órdenes sean diez idas y vueltas por la red: unos pocos segundos que, multiplicados por cien mil equipos, importan. El capítulo 4 recorre todas las órdenes posibles; aquí basta con ver dónde encajan.

Ahora míralo de cerca, mensaje por mensaje.

> **Laboratorio interactivo: Sesión TR-069 en cámara lenta**
>
> Elige cómo empieza la sesión y escribe un nombre nuevo para el Wi-Fi. Avanza mensaje por mensaje y mira el XML de cada uno, quién lo manda y cuántos bytes lleva. Después prueba con un nombre de más de 32 caracteres y mira qué contesta el equipo.
>

>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-lab-1

### Práctica (en la terminal): Escucha una sesión TR-069 en tu computadora

Vas a instalar GenieACS, un ACS de código abierto, y su simulador de equipos, dejar que un equipo simulado se conecte y capturar la sesión con **Wireshark**, un analizador de tráfico gratuito. Todo corre en tu computadora y no toca ninguna red ajena. Necesitas **Node.js** (el entorno que ejecuta JavaScript fuera del navegador), Wireshark y **MongoDB Community 8.0**, la base de datos donde GenieACS guarda las fichas de los equipos, que se instala con el paquete oficial: el repositorio de MongoDB en Ubuntu y Homebrew en macOS. En Windows, abre los comandos en **WSL** (*Windows Subsystem for Linux*, el Linux integrado de Windows) con Ubuntu 24.04, y ahí instala también MongoDB, para que GenieACS lo encuentre en `127.0.0.1`. En otra distribución de Linux, cambia solo la instalación de MongoDB por la de su [guía oficial](https://www.mongodb.com/docs/v8.0/administration/install-community/). La base queda en la carpeta `~/mongo-acs`. Usa una terminal por cada servicio que queda corriendo: `mongod`, los tres de GenieACS y el simulador.

```
# Windows (en WSL, con Ubuntu 24.04)
sudo apt-get install -y gnupg curl
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
mkdir -p ~/mongo-acs
mongod --dbpath ~/mongo-acs
sudo npm install -g genieacs@1.2.16
genieacs-cwmp
genieacs-nbi
GENIEACS_UI_JWT_SECRET=prueba-local genieacs-ui
git clone https://github.com/genieacs/genieacs-sim.git
cd genieacs-sim && npm install
./genieacs-sim -u http://127.0.0.1:7547/

# macOS
brew tap mongodb/brew
brew trust mongodb/brew
brew install mongodb-community@8.0
mkdir -p ~/mongo-acs
mongod --dbpath ~/mongo-acs
sudo npm install -g genieacs@1.2.16
genieacs-cwmp
genieacs-nbi
GENIEACS_UI_JWT_SECRET=prueba-local genieacs-ui
git clone https://github.com/genieacs/genieacs-sim.git
cd genieacs-sim && npm install
./genieacs-sim -u http://127.0.0.1:7547/

# Linux (Ubuntu 24.04)
sudo apt-get install -y gnupg curl
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
mkdir -p ~/mongo-acs
mongod --dbpath ~/mongo-acs
sudo npm install -g genieacs@1.2.16
genieacs-cwmp
genieacs-nbi
GENIEACS_UI_JWT_SECRET=prueba-local genieacs-ui
git clone https://github.com/genieacs/genieacs-sim.git
cd genieacs-sim && npm install
./genieacs-sim -u http://127.0.0.1:7547/
```

1. Antes de lanzar el simulador, abre Wireshark, elige la interfaz de bucle local (*loopback*, la que se llama `lo`, `lo0` o *Adapter for loopback traffic capture*) y escribe el filtro `tcp.port == 7547`. En Windows con WSL, captura dentro de WSL con `sudo tcpdump -i lo -w sesion.pcap port 7547` y abre el archivo en Wireshark.
2. Lanza el simulador. En su terminal verás que se conecta y que queda escuchando el timbre en otro puerto.
3. En Wireshark, haz clic derecho sobre un paquete y elige *Seguir* → *Flujo HTTP* (*Follow HTTP Stream*): verás la sesión entera como texto.
4. Abre la interfaz de GenieACS en `http://localhost:3000`, crea el usuario administrador que te propone la primera vez y busca el equipo `202BC1-BM632w-000000` en la lista.

**Qué observar:** el primer `POST` lleva el Inform con su `DeviceId` y su evento; la respuesta trae el `InformResponse`; luego aparece un `POST` con `Content-Length: 0`, el mensaje vacío, y el ACS contesta con las órdenes que le dicten sus reglas: con un equipo nuevo suelen ser lecturas (`GetParameterNames`, `GetParameterValues`) para conocer su árbol; si no hay ninguna, contesta directo con un `204`, que cierra la sesión. El simulador es sencillo: se presenta con `2 PERIODIC` aun la primera vez, donde un equipo real diría `0 BOOTSTRAP`, y usa el modelo de datos antiguo (`InternetGatewayDevice`), que el capítulo 5 compara con el actual. Al terminar, detén todo con Ctrl+C en cada terminal y borra la base con `rm -rf ~/mongo-acs`.

## El Inform periódico: cada cuánto llama el equipo

Si nada pasa, el equipo llama igual: es el `2 PERIODIC`, la llamada de rutina. Lo controlan tres parámetros del propio equipo, en el objeto `Device.ManagementServer`:

- `PeriodicInformEnable`: si llama o no por rutina.
- `PeriodicInformInterval`: cada cuántos segundos. Valores típicos: entre 3.600 (una hora) y 86.400 (un día).
- `PeriodicInformTime`: una hora de referencia, para que las llamadas caigan en momentos elegidos y no al azar.

Elegir el intervalo es un equilibrio entre dos costos. **Llamar seguido** hace que el ACS tenga datos frescos y que los cambios sin timbre lleguen rápido, pero multiplica la carga: cien mil equipos que llaman cada cinco minutos son más de trescientas sesiones por segundo, todo el día. **Llamar poco** alivia al servidor, pero el dato que ve el agente puede tener horas, y una orden sin timbre puede esperar hasta el día siguiente.

La cuenta es sencilla: **sesiones por segundo = equipos ÷ intervalo en segundos**. Con cien mil equipos y un intervalo de una hora salen unas 28 sesiones por segundo; con quince minutos, unas 111. Mueve los números y mira qué pasa con la carga y con la espera.

> **Laboratorio interactivo: Reloj del Inform periódico**
>
> Mueve el número de equipos, el intervalo del Inform y cuánto dura cada sesión. Mira las sesiones por segundo que recibe el ACS y cuánto tarda en aplicarse un cambio, con y sin timbre. En la línea de tiempo, cada marca es una llamada del equipo y la estrella es el momento en que el agente pidió el cambio.
>
> La capacidad de 300 sesiones por segundo es un número de ejemplo para un servidor; el capítulo 15 muestra cómo se dimensiona de verdad.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-lab-2

> **Un caso real.** Un operador FTTH de la región bajó el intervalo del Inform de todos sus equipos a cinco minutos para que los cambios de atención «se vieran rápido». Funcionó una semana. Luego el ACS empezó a responder lento, las sesiones se cortaban a la mitad y los equipos reintentaban, lo que sumaba todavía más carga. La solución fue doble: volver a un intervalo de varias horas, repartido con una hora de referencia distinta por grupo de equipos, y hacer que funcionara el timbre, que es la herramienta pensada para la urgencia. La lección: el intervalo es para tener datos razonablemente frescos, no para dar órdenes rápido.

## Despertar al equipo: el Connection Request

Para la urgencia, TR-069 tiene el **Connection Request** (pedido de conexión): el timbre de la analogía. El ACS hace un pedido HTTP muy corto, un `GET`, a una dirección que el propio equipo informó en cada Inform (`ConnectionRequestURL`, por ejemplo `http://10.20.3.23:7547/cr`). El pedido lleva un usuario y una clave que solo conocen el ACS y ese equipo, para que nadie más pueda tocarle el timbre.

El equipo contesta «recibido» y, enseguida, **abre él una sesión normal** hacia el ACS, con el evento `6 CONNECTION REQUEST`. Por el timbre no viaja ninguna orden: solo un «llámame». Así se mantiene la regla de oro, y todo lo que el ACS le pide al equipo pasa siempre por una sesión que el equipo abrió.

El puerto `7547` que aparece en la dirección es el que la **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet) reservó para CWMP, y suele ser el del timbre.

### Cuando el equipo está detrás de un NAT

El timbre tiene un problema evidente: es un pedido que **llega** al equipo desde afuera, justo lo que NAT y los cortafuegos bloquean. Los operadores lo resuelven de tres maneras.

**Una red de gestión alcanzable.** La más común en fibra: el equipo tiene, además de la conexión del cliente, una conexión de gestión en una VLAN propia del operador, con una dirección a la que el ACS llega sin NAT de por medio. El timbre entra directo.

**STUN.** Cuando hay un NAT en el camino, la norma ofrece, en su anexo G, una salida con **STUN** (*Session Traversal Utilities for NAT*, utilidades para atravesar NAT), descrito en la [RFC 5389](https://www.rfc-editor.org/rfc/rfc5389). El equipo manda cada cierto tiempo un mensaje pequeño por **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario) a un servidor STUN. Eso hace dos cosas: le enseña al equipo con qué dirección y puerto lo ve el mundo exterior, que informa al ACS, y mantiene abierto el «agujero» en el NAT. Cuando el ACS quiere tocar el timbre, manda un mensaje UDP firmado a esa dirección y el NAT lo deja pasar, porque cree que es la respuesta a lo que el equipo mandó. Como UDP no garantiza la entrega, el ACS lo repite unas cuantas veces.

**XMPP.** Desde la enmienda 5, el anexo K permite otra salida con **XMPP** (*Extensible Messaging and Presence Protocol*, protocolo extensible de mensajería y presencia), el mismo tipo de protocolo de algunas aplicaciones de chat. El equipo abre una conexión permanente hacia un servidor XMPP del operador y la deja abierta; el ACS le manda el timbre como un mensaje de chat por esa conexión. Funciona a través de casi cualquier NAT, a cambio de mantener miles de conexiones abiertas.

*Diagrama: **Tres formas de tocar el timbre.** Tres filas, cada una con el ACS a la derecha, el equipo de la casa a la izquierda y, cuando lo hay, un NAT en el medio. Arriba, la red de gestión: el `GET` del timbre llega directo. En el medio, STUN: el equipo manda mensajes de mantenimiento al servidor STUN (flechas punteadas que salen) y eso deja abierto el paso por el que entra el timbre UDP. Abajo, XMPP: el equipo mantiene una conexión abierta con el servidor XMPP y el timbre viaja por ella. En las tres, la flecha final es la misma: el equipo abre una sesión TR-069 con el evento `6 CONNECTION REQUEST`.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-diagrama-3))

Pruébalo con un NAT de verdad en el medio. Fíjate en lo que pasa con STUN si el equipo tarda demasiado entre un mensaje de mantenimiento y el siguiente.

> **Laboratorio interactivo: Detrás del NAT**
>
> Elige cómo está conectado el equipo y aprieta «Tocar el timbre». Mira qué paquetes pasan el NAT y cuáles se quedan afuera. Con STUN, mueve cada cuánto el equipo manda su mensaje de mantenimiento y cuánto recuerda el NAT un paso abierto: si el NAT olvida antes, el timbre no entra.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html#03-lab-3

## Por qué a veces un cambio «tarda»

Volvamos al agente del principio. Cuando apretó «Guardar», el ACS no le cambió nada al equipo: **creó una tarea** y la dejó en la cola de ese equipo. La tarea se cumple en la próxima sesión, y la próxima sesión puede llegar por tres caminos:

1. **El timbre funcionó.** El equipo llamó en uno o dos segundos y el cambio quedó hecho. Es el caso normal.
2. **El timbre no entró.** Un NAT, un cortafuegos o un equipo ocupado. La tarea espera a la próxima llamada de rutina: en promedio, la mitad del intervalo del Inform; en el peor caso, el intervalo entero.
3. **El equipo no está.** Está apagado, sin luz o sin conexión. La tarea espera hasta que vuelva, que puede ser mañana.

Hay una cuarta causa, más sutil: **el equipo ya estaba en una sesión.** Una sesión no se interrumpe para meter un timbre; el equipo termina la que tiene y recién entonces abre otra para atender el timbre. Mientras tanto, la orden espera.

Muchos ACS muestran esa diferencia en la pantalla. La API de GenieACS, por ejemplo, contesta `200` cuando la tarea se cumplió en el momento y `202` cuando quedó en cola para la próxima llamada. El capítulo 4 muestra qué queda registrado en cada caso.

> **En la práctica.** Lo que el agente le dice al cliente depende de lo que ve. Si la tarea aparece cumplida, el cambio ya está y el celular solo tiene que volver a buscar redes. Si aparece pendiente, conviene decirlo con honestidad («su equipo recibirá el cambio en su próxima conexión con nosotros, normalmente en minutos») y **no repetir la orden**: repetirla solo agrega una segunda tarea a la cola. Si el equipo no llama desde hace horas, el problema no es el cambio sino el equipo, y la conversación cambia: luz, energía y fibra, como en el capítulo 1.

En Fibra Ejemplo, el cambio de `Casa-1203` a `Familia-Rojas` tardó veinte segundos porque el equipo estaba en medio de su llamada periódica cuando llegó el timbre: terminó esa sesión, abrió otra y recibió la orden. Con la pantalla adecuada, el agente lo habría visto en un segundo.

La idea con la que cierra este capítulo es la que ordena todo TR-069: **el equipo inicia, el servidor ordena dentro de la sesión, y para adelantarse el servidor solo puede pedir que el equipo llame.**

### Pruébate

- **¿Por qué en TR-069 es el equipo el que abre la sesión y no el ACS?**
  Respuesta: Porque el equipo suele estar detrás de NAT o de un cortafuegos que bloquean lo que llega desde afuera, mientras que salir siempre se puede; y porque así el ACS no necesita conocer la dirección de cada equipo: cada uno llama y se presenta.
- **¿Qué tres cosas dice un Inform?**
  Respuesta: Quién soy (fabricante, OUI, clase de producto y número de serie), qué pasó (los códigos de evento) y algunos datos clave (firmware, dirección de gestión, dirección del timbre).
- **¿Qué significa un POST vacío del equipo y qué significa un 204 del ACS?**
  Respuesta: El POST vacío es «no tengo más que contarte, ¿tienes algo para mí?»; el 204 es «no tengo más órdenes», y con él termina la sesión.
- **Un equipo llama con `0 BOOTSTRAP`. ¿Qué indica y qué debe hacer el ACS?**
  Respuesta: Que es la primera vez que habla con ese ACS, o que volvió a valores de fábrica o le cambiaron la dirección del ACS. El ACS debe tratarlo como nuevo y cargarle la configuración completa.
- **Con 100.000 equipos y un Inform cada 30 minutos, ¿cuántas sesiones por segundo recibe el ACS en promedio?**
  Respuesta: 100.000 ÷ 1.800 ≈ 56 sesiones por segundo.
- **¿Qué viaja por un Connection Request?**
  Respuesta: Solo un «llámame», con usuario y clave. Ninguna orden: el equipo abre después una sesión normal con el evento 6 CONNECTION REQUEST y ahí recibe lo pendiente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre la autenticación HTTP Basic y la Digest, y por qué Basic sin TLS es peligrosa?
   Pista: busca «HTTP Digest authentication [RFC 7616](https://www.rfc-editor.org/rfc/rfc7616)».
2. ¿Qué es el CGNAT, por qué los operadores lo usan con IPv4 y cómo afecta a los servicios que necesitan recibir conexiones?
   Pista: busca «Carrier-Grade NAT [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)».
3. ¿Qué es un HMAC y cómo permite que el equipo compruebe que un mensaje UDP lo mandó su ACS?
   Pista: busca «HMAC SHA-1 firma de mensajes».
4. ¿Por qué la web moderna prefiere APIs con JSON en lugar de SOAP y XML?
   Pista: busca «SOAP vs REST historia».
5. ¿Cuánto tiempo recuerda un NAT típico de un router doméstico una «conversación» UDP sin tráfico, y quién decide ese valor?
   Pista: busca «NAT UDP mapping timeout [RFC 4787](https://www.rfc-editor.org/rfc/rfc4787)».

### Para saber más

- [TR-069: CPE WAN Management Protocol, enmienda 6 (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura
- [Guía de instalación de GenieACS (inglés)](https://docs.genieacs.com/en/latest/installation-guide.html) · referencia
- [Simulador de equipos TR-069 de GenieACS (inglés)](https://github.com/genieacs/genieacs-sim) · herramienta
- [RFC 5389: Session Traversal Utilities for NAT (inglés)](https://www.rfc-editor.org/rfc/rfc5389) · norma

---

# Las órdenes: leer, escribir, crear, descargar y reiniciar

*Todo lo que un ACS le hace a un equipo cabe en un puñado de órdenes. Este capítulo las recorre una por una, con lo que el equipo contesta cuando puede, cuando no puede y cuando algo cambia por su cuenta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html.

En el capítulo 3 vimos la conversación: el equipo llama, se presenta, pide trabajo con un mensaje vacío y el ACS le manda órdenes dentro de sus respuestas. Ahora toca mirar las órdenes mismas.

Lo sorprendente es cuántas pocas son. Cuando el agente de Fibra Ejemplo cambia una clave, cuando ingeniería abre un puerto para una cámara de seguridad, cuando el NOC actualiza el firmware de cien mil equipos o cuando soporte reinicia uno que se colgó, por debajo el ACS usa siempre las mismas seis o siete órdenes, combinadas de distinta manera. Conocerlas es entender qué puede hacer un ACS y qué no.

## RPC: pedirle a otro que ejecute algo

Cada orden de TR-069 es una **RPC** (*Remote Procedure Call*, llamada a procedimiento remoto): un pedido para que otra computadora ejecute una acción con unos datos dados y devuelva el resultado. La palabra suena técnica, pero la idea es de todos los días.

> **Imagínalo así.** Piensa en la cocina de un restaurante con un menú cerrado. El mesero no puede pedir «algo rico»: tiene que elegir un plato del menú y llenar la comanda con lo que ese plato pide (término de la carne, acompañamiento, sin cebolla). La cocina contesta «listo» o «no se puede: se acabó el pescado». Y si el mesero pide algo que no está en el menú, la cocina ni lo intenta. En TR-069, el menú son los métodos de la norma, la comanda son sus argumentos y la respuesta de la cocina es la del equipo.

Cada RPC tiene un nombre fijo (`SetParameterValues`), unos **argumentos** (*arguments*) también fijos y una respuesta con el mismo nombre más `Response` (`SetParameterValuesResponse`). Si el equipo no puede, en lugar de la respuesta devuelve una **falla** (*fault*) con un código numérico. La mayoría las manda el ACS al equipo; unas pocas van al revés, del equipo al ACS, como el `Inform` y el aviso de descarga terminada.

*Diagrama: **El menú del ACS.** A la izquierda, las órdenes que el ACS le manda al equipo, agrupadas por verbo y con un color cada grupo: leer, escribir, crear y borrar, transferir archivos, reiniciar, y vigilar (los atributos de notificación). A la derecha, los pocos mensajes que van del equipo al ACS: el `Inform` que abre cada sesión, el `TransferComplete` que avisa que terminó una descarga y el `GetRPCMethods`, con el que cualquiera de los dos le pregunta al otro qué órdenes entiende. Debajo de cada orden, un ejemplo de uso en Fibra Ejemplo. Las marcadas con un asterisco son opcionales en la norma: no todos los equipos las tienen.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-diagrama-1))

## Leer: GetParameterNames y GetParameterValues

Antes de cambiar algo, el ACS necesita saber qué hay. Para eso tiene dos órdenes de lectura, que trabajan sobre el **árbol de parámetros** del equipo, el modelo de datos que la parte 3 estudia a fondo. Por ahora basta con saber que cada dato tiene un nombre con puntos, como `Device.WiFi.SSID.1.SSID`, y que los nombres que terminan en punto son carpetas (`Device.WiFi.`).

**`GetParameterNames`** pregunta qué hay en una carpeta. Recibe una ruta y un indicador, `NextLevel`: si vale `true`, el equipo devuelve solo lo que está justo adentro; si vale `false`, todo lo que cuelga de ahí, a cualquier profundidad. Para cada nombre, el equipo dice además si se puede escribir (`Writable`). Es la orden que usa un ACS para «conocer» a un equipo nuevo.

**`GetParameterValues`** pide valores. Recibe una lista de nombres y devuelve cada uno con su valor y su **tipo** (*type*): texto (`xsd:string`), número sin signo (`xsd:unsignedInt`), verdadero o falso (`xsd:boolean`), fecha (`xsd:dateTime`). Si en la lista va una carpeta, el equipo devuelve todos los valores que tiene adentro.

Leer parece gratis, pero no lo es. Un equipo con Wi-Fi, voz y diagnósticos tiene miles de parámetros. Pedir el árbol entero cuesta segundos de trabajo del equipo y decenas de kilobytes por la red; hacerlo en cada sesión con cien mil equipos es una mala idea. Los buenos ACS leen poco y seguido lo que se usa a diario, y el árbol completo solo cuando hace falta.

Hay un detalle que sorprende a todos la primera vez: **las claves no se pueden leer.** Si el ACS pide `Device.WiFi.AccessPoint.1.Security.KeyPassphrase`, la clave del Wi-Fi, el equipo devuelve un texto vacío. La norma lo exige así para que una clave no viaje de vuelta por la red ni quede guardada en el ACS sin necesidad. Por eso, cuando un cliente olvida su clave, el agente no la «mira»: le pone una nueva.

## Escribir: SetParameterValues

**`SetParameterValues`** cambia valores. Recibe una lista de pares nombre y valor, y una **ParameterKey**, una etiqueta libre que el equipo guarda en `Device.ManagementServer.ParameterKey` después de aplicar el cambio. Con esa etiqueta, el ACS puede saber en cualquier sesión futura cuál fue el último cambio que el equipo aplicó, aunque la respuesta se haya perdido en el camino.

Cambiar la clave del Wi-Fi de un cliente de Fibra Ejemplo se ve así, sin el sobre SOAP:

```
<cwmp:SetParameterValues>
  <ParameterList>
    <ParameterValueStruct>
      <Name>Device.WiFi.AccessPoint.1.Security.KeyPassphrase</Name>
      <Value xsi:type="xsd:string">Girasol-del-patio-24</Value>
    </ParameterValueStruct>
  </ParameterList>
  <ParameterKey>clave-20261124-agente17</ParameterKey>
</cwmp:SetParameterValues>
```

El equipo contesta con un **estado** (*status*): `0` quiere decir «aplicado»; `1`, «guardado, pero se aplicará cuando me reinicie». El segundo caso es más común de lo que parece: algunos cambios de la conexión o del sistema solo toman efecto después de un reinicio, y el ACS tiene que decidir si lo provoca o espera.

La regla más importante de esta orden es que **es todo o nada.** Si la lista trae diez parámetros y uno solo está mal, el equipo no aplica ninguno y devuelve una falla. Para el operador, eso es una garantía: nunca queda un equipo «a medio cambiar», con el nombre del Wi-Fi nuevo y la clave vieja. Pero también obliga a armar bien cada lista: un parámetro que un modelo no tiene arruina el cambio entero en ese modelo, un problema que el capítulo 6 resuelve con perfiles por marca.

*Diagrama: **Un cambio que falla, y por qué no se rompe nada.** Dos participantes, el ACS y el equipo; el tiempo corre hacia abajo. En ① el ACS manda en un solo `SetParameterValues` el nombre nuevo del Wi-Fi y una clave de cinco caracteres. En ② el equipo revisa cada valor antes de tocar nada: el nombre está bien; la clave, no, porque WPA2 exige entre 8 y 63. En ③ responde con la falla 9003 y, adentro, el detalle de cuál parámetro falló y por qué (9007, valor inválido). Los recuadros de la derecha muestran el estado del equipo: después de ③ es idéntico al de antes de ①. En ④ y ⑤ el ACS corrige la clave, vuelve a mandar los dos valores y recibe el estado 0.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-diagrama-2))

Ahora dale órdenes tú mismo a un equipo simulado. Prueba también las que fallan: son las que más enseñan.

> **Laboratorio interactivo: Consola del ACS**
>
> Elige una orden, completa sus argumentos y envíala al equipo simulado de la casa 1203. Mira el pedido, la respuesta y cómo cambia el árbol del equipo. Prueba a escribir un parámetro de solo lectura, un canal que no existe o una clave de cinco letras, y mira qué falla devuelve.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-lab-1

## Crear y borrar: AddObject y DeleteObject

Algunas carpetas del árbol pueden tener varias copias: varias reglas de puertos, varias redes Wi-Fi, varios teléfonos. Cada copia es una **instancia** (*instance*) y se identifica con un número: `Device.NAT.PortMapping.1.`, `Device.NAT.PortMapping.2.` y así. Para manejarlas hay dos órdenes.

**`AddObject`** crea una instancia nueva en una carpeta que lo permita. El ACS manda la ruta de la carpeta (`Device.NAT.PortMapping.`) y el equipo responde con el **número de instancia** (*InstanceNumber*) que le asignó, por ejemplo `3`. La instancia nace con valores por defecto, normalmente apagada; para usarla, el ACS la llena con un `SetParameterValues` en la misma sesión.

**`DeleteObject`** borra una instancia: el ACS manda su ruta completa (`Device.NAT.PortMapping.3.`) y el equipo la elimina con todo lo que tiene adentro.

Un ejemplo de Fibra Ejemplo: un cliente instala una cámara de seguridad y quiere verla desde el celular cuando está fuera de casa. Soporte crea una **regla de redirección de puertos** (*port forwarding*): «lo que llegue desde Internet al puerto 8443 llévalo a la cámara, en `192.168.1.50`». Son dos órdenes en la misma sesión: un `AddObject` que devuelve la instancia 3 y un `SetParameterValues` que llena `Device.NAT.PortMapping.3.ExternalPort`, `InternalClient`, `InternalPort` y `Enable`. Si mañana el cliente se arrepiente, un `DeleteObject` la borra.

La red de invitados es un caso distinto que confunde a muchos: en la mayoría de los equipos **no se crea**, porque el fabricante ya la trae creada y apagada. Para ofrecerla basta con un `SetParameterValues` que la encienda y le ponga nombre y clave. Saber qué se crea y qué se enciende en cada modelo es, otra vez, trabajo de los perfiles del capítulo 6.

## Descargar y subir: Download y Upload

Hay cosas que no caben en un parámetro: una versión nueva de firmware que pesa decenas de megabytes, un archivo de configuración completo, un registro de lo que pasó en el equipo. Para eso hay dos órdenes que no llevan el archivo, sino **una dirección** de dónde buscarlo o adónde dejarlo.

**`Download`** le dice al equipo: «baja este archivo de esta dirección y haz con él lo que corresponda a su tipo». Los argumentos principales son el **tipo de archivo** (`1 Firmware Upgrade Image` para firmware, `3 Vendor Configuration File` para una configuración del fabricante), la **URL** (*Uniform Resource Locator*, la dirección web del archivo), su tamaño, una espera opcional antes de empezar (`DelaySeconds`) y una **CommandKey**, una etiqueta para reconocer después a qué orden corresponde el resultado.

La descarga no ocurre durante la sesión. El equipo contesta enseguida con un estado `1` («lo haré»), la sesión termina, y recién entonces el equipo baja el archivo de un **servidor de archivos** (*file server*), lo verifica, lo instala y, si es firmware, se reinicia. Cuando vuelve, abre una sesión nueva con los eventos `1 BOOT`, `7 TRANSFER COMPLETE` y `M Download`, y manda un **`TransferComplete`** con la CommandKey, la hora de inicio y fin y, si algo salió mal, el código de la falla.

*Diagrama: **Una actualización de firmware, en dos sesiones.** Tres participantes: el equipo, el ACS y el servidor de archivos; el tiempo corre hacia abajo. En la primera sesión (① a ③) el ACS manda `Download` con la URL del firmware y el equipo acepta con estado 1. Fuera de toda sesión (④ a ⑥) el equipo baja el archivo por HTTPS, lo verifica, lo instala y se reinicia: durante uno o dos minutos la casa no tiene Internet. En la segunda sesión (⑦ a ⑨) el equipo vuelve con el Inform que trae `1 BOOT`, `7 TRANSFER COMPLETE` y `M Download`, informa el resultado con `TransferComplete` y el ACS le contesta. A la derecha, cuánto tarda cada fase en un caso típico.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-diagrama-3))

**`Upload`** es la orden inversa: «sube este archivo tuyo a esta dirección». Sirve para respaldar la configuración del equipo (`1 Vendor Configuration File`) o para llevarse sus registros (`2 Vendor Log File`) cuando soporte investiga una falla que no se reproduce. Sigue el mismo patrón: el equipo acepta, sube el archivo fuera de la sesión y avisa con un `TransferComplete`.

El capítulo 13 dedica todo su espacio al firmware, el cambio más delicado de todos; aquí importa la mecánica.

## Reiniciar y volver a fábrica: Reboot y FactoryReset

**`Reboot`** reinicia el equipo. Lleva una CommandKey y nada más. El equipo responde, espera a que la sesión termine y recién entonces se reinicia; al volver, llama con `1 BOOT` y `M Reboot`. Es la orden más usada por atención al cliente y la más abusada, por dos razones:

- **Corta el servicio.** Durante uno o dos minutos la casa no tiene Internet ni teléfono. Si alguien está en una videollamada, la pierde.
- **Esconde el problema.** Un reinicio suele «arreglar» una falla por unas horas y la falla vuelve. Si el equipo se reinicia solo cada pocos días, la causa probable es su firmware, como vimos en el capítulo 1, y reiniciarlo una vez más no ayuda.

**`FactoryReset`** devuelve el equipo a como salió de fábrica: borra el nombre y la clave del Wi-Fi que eligió el cliente, las reglas de puertos, la línea de voz, todo. Es una orden opcional en la norma, y por buenas razones conviene usarla muy poco:

- El cliente pierde todo lo que configuró, y todos sus dispositivos se desconectan.
- Si la dirección del ACS no estaba grabada en la configuración de fábrica del equipo, el equipo **pierde el camino al ACS** y queda fuera de gestión hasta que alguien vaya a la casa.
- Si estaba grabada, el equipo vuelve a llamar con `0 BOOTSTRAP` y el ACS tiene que reconstruir su configuración completa, lo que funciona solo si el operador tiene bien armado el aprovisionamiento automático del capítulo 7.

> **En la práctica.** Un buen guion de soporte pone el reinicio al final de una escalera, no al principio: primero leer el estado (¿llama al ACS?, ¿cuánto tiempo lleva encendido?, ¿cuántas veces se reinició esta semana?), después corregir lo que se vea mal con escrituras puntuales, y recién entonces reiniciar, avisándole al cliente que se cortará un par de minutos. La vuelta a fábrica queda reservada para soporte de segundo nivel y, en muchos operadores, exige confirmar que el equipo tiene la dirección del ACS en su configuración de fábrica.

## Notificaciones activas y pasivas

Hasta aquí, el ACS pregunta y el equipo contesta. Pero muchas cosas cambian en el equipo sin que el ACS lo pida: el cliente le cambia el nombre al Wi-Fi desde la página local del router, la conexión se cae y vuelve con otra dirección IP, alguien conecta un televisor nuevo. ¿Cómo se entera el ACS?

Con los **atributos de notificación** (*notification attributes*). Cada parámetro tiene un atributo que el ACS puede cambiar con **`SetParameterAttributes`** (y leer con `GetParameterAttributes`). Tiene tres valores:

| Valor | Nombre | Qué hace el equipo cuando el parámetro cambia |
|---|---|---|
| `0` | Apagada (*off*) | Nada. El ACS solo se entera si lo lee. |
| `1` | Pasiva (*passive*) | Lo anota y lo incluye en el **próximo** Inform, sea cuando sea, con el evento `4 VALUE CHANGE`. |
| `2` | Activa (*active*) | Abre una sesión **enseguida** con el evento `4 VALUE CHANGE` y el valor nuevo. |

La activa parece siempre mejor, pero cada aviso es una sesión. Un parámetro que cambia a cada rato, como el tiempo encendido o el contador de bytes, con notificación activa haría que el equipo llamara sin parar. Por eso el equipo puede **rechazar** el pedido con la falla `9009` (*Notification request rejected*), y por eso la norma marca algunos parámetros como no aptos para notificación activa.

También existe lo contrario: parámetros que el equipo avisa **siempre**, aunque nadie lo pida, porque sin ellos el ACS perdería el control. El más importante es la dirección del timbre (`ConnectionRequestURL`): si cambia y el ACS no se entera, no podrá volver a despertar al equipo.

*Diagrama: **Cuándo se entera el ACS, según la notificación.** Tres líneas de tiempo de un mismo día, una por valor de notificación. Las marcas rosadas son las llamadas de rutina del equipo, cada seis horas; el rayo naranja es el momento en que el cliente cambia el nombre del Wi-Fi desde la página local, a las 9:40. Con la notificación apagada, el ACS no se entera en todo el día. Con la pasiva, se entera en la llamada de las 12:00, más de dos horas después. Con la activa, el equipo abre una sesión extra a las 9:40 y el ACS se entera en segundos. A la derecha, cuántas sesiones costó cada opción.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-diagrama-4))

> **Laboratorio interactivo: Notificaciones: ¿cuándo se entera el ACS?**
>
> Elige la notificación de cuatro parámetros (el nombre del Wi-Fi, la dirección IP de la conexión, los equipos conectados y el tiempo encendido) y el intervalo del Inform. Aprieta «Simular un día» y mira, en cada línea, cuándo cambió el valor y cuándo se enteró el ACS. Abajo, cuántas sesiones costó tu elección en un equipo y en cien mil.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html#04-lab-2

## Fallas y códigos de error

Cuando el equipo no puede cumplir una orden, no la ignora: devuelve una **falla SOAP** (*SOAP fault*) con un código de cuatro cifras. Los que empiezan con `9` son del equipo; los que empiezan con `8`, del ACS cuando es él quien no puede atender un pedido del equipo. Los más frecuentes son estos:

| Código | Nombre en la norma | Qué suele significar en la práctica |
|---|---|---|
| `9000` | *Method not supported* | El equipo no tiene esa orden (por ejemplo, `FactoryReset`, que es opcional) |
| `9001` | *Request denied* | El equipo se niega sin dar más detalle |
| `9002` | *Internal error* | Algo falló adentro del equipo |
| `9003` | *Invalid arguments* | Algún argumento está mal; en `SetParameterValues` viene con el detalle por parámetro |
| `9004` | *Resources exceeded* | El equipo no tiene memoria o espacio para lo pedido |
| `9005` | *Invalid parameter name* | Ese nombre no existe en este equipo, típico de una marca que lo llama distinto |
| `9006` | *Invalid parameter type* | Se mandó texto donde iba un número, o al revés |
| `9007` | *Invalid parameter value* | El valor no está permitido: un canal que no existe, una clave muy corta |
| `9008` | *Attempt to set a non-writable parameter* | Se intentó escribir algo de solo lectura, como la versión de firmware |
| `9009` | *Notification request rejected* | El equipo no acepta notificación activa en ese parámetro |
| `9010` | *File transfer failure* | Falló una descarga o una subida (hay códigos más finos, del 9015 al 9019) |

Una falla no corta la sesión. El equipo la devuelve, el ACS la registra y puede mandar la orden siguiente. Lo que hace después depende del ACS: reintentar en la próxima sesión, avisar a una persona o marcar el equipo para revisión. En GenieACS, por ejemplo, una tarea que falló queda en una lista de fallas del equipo, con su código, y no se reintenta sola hasta que alguien la reactiva; las plataformas comerciales tienen políticas parecidas con otros nombres.

Para el negocio, los códigos de falla son una mina de información. Un `9005` repetido en un modelo dice que su perfil está mal. Una ola de `9010` en una campaña de firmware dice que el servidor de archivos no aguanta la carga. Leer las fallas por modelo y por día es una de las tareas más rentables del equipo que opera el ACS.

### Práctica (en la terminal): Cambia el nombre del Wi-Fi de un equipo simulado, desde la interfaz y desde la API

Usa el GenieACS y el simulador que instalaste en la práctica del capítulo 3, con sus servicios corriendo (`genieacs-cwmp`, `genieacs-nbi`, `genieacs-ui` y el simulador). El simulador usa el modelo de datos antiguo, así que el nombre del Wi-Fi está en `InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID`. En Windows, corre los comandos en WSL.

```
# Windows (en WSL, con Ubuntu)
curl -s 'http://127.0.0.1:7557/devices/?query=%7B%22_id%22%3A%22202BC1-BM632w-000000%22%7D&projection=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID'
curl -i 'http://127.0.0.1:7557/devices/202BC1-BM632w-000000/tasks?connection_request' -X POST --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID","Fibra-Ejemplo-API","xsd:string"]]}'
curl -s 'http://127.0.0.1:7557/tasks/'

# macOS y Linux
curl -s 'http://127.0.0.1:7557/devices/?query=%7B%22_id%22%3A%22202BC1-BM632w-000000%22%7D&projection=InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID'
curl -i 'http://127.0.0.1:7557/devices/202BC1-BM632w-000000/tasks?connection_request' -X POST --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.SSID","Fibra-Ejemplo-API","xsd:string"]]}'
curl -s 'http://127.0.0.1:7557/tasks/'
```

1. En la interfaz (`http://localhost:3000`), abre el equipo `202BC1-BM632w-000000`, busca el parámetro `SSID`, edítalo con el lápiz y ponle `Fibra-Ejemplo-UI`. Mira la terminal del simulador: debería decir que recibió un timbre.
2. Con el primer comando, lee el SSID por la API y confirma que es el nuevo.
3. Con el segundo, cámbialo por la API. Fíjate en el código de la primera línea de la respuesta.
4. Detén el simulador con Ctrl+C y repite el segundo comando con otro nombre. Mira el código de respuesta y, con el tercer comando, la lista de tareas.
5. Vuelve a lanzar el simulador y repite el tercer comando.

**Qué observar:** con el simulador encendido, la API contesta `200`: el timbre funcionó, el equipo abrió una sesión y la tarea se cumplió en el momento. Con el simulador apagado, contesta `202`: el timbre no tuvo respuesta y la tarea quedó pendiente en la lista. Al volver el simulador, abre una sesión por su cuenta, recibe la tarea pendiente y la lista de tareas queda vacía. Es la diferencia del capítulo 3 entre un cambio inmediato y uno que «tarda», vista desde el registro del ACS. El simulador es permisivo y acepta casi cualquier valor, así que aquí no verás fallas `9007`; para eso está el laboratorio de la consola.

## Las mismas órdenes, combinadas

Con estas piezas se arma todo lo demás del curso. La instalación sin visita del capítulo 7 es un `Inform` con `0 BOOTSTRAP` seguido de lecturas para reconocer el equipo y escrituras para cargar el plan. El diagnóstico del capítulo 9 es un `SetParameterValues` que arranca una prueba, un Inform con `8 DIAGNOSTICS COMPLETE` y un `GetParameterValues` que lee el resultado. Una campaña masiva del capítulo 12 es la misma escritura en miles de equipos, con lectura después para verificar. Y la actualización del capítulo 13 es un `Download` bien vigilado.

La idea que cierra este capítulo es esa: **seis o siete órdenes bien combinadas alcanzan para casi toda la gestión de un equipo.**

### Pruébate

- **¿Qué diferencia hay entre GetParameterNames y GetParameterValues?**
  Respuesta: GetParameterNames dice qué parámetros hay en una ruta y si se pueden escribir; GetParameterValues devuelve los valores y sus tipos.
- **¿Por qué un agente no puede «ver» la clave del Wi-Fi de un cliente en el ACS?**
  Respuesta: Porque la norma exige que los parámetros de claves devuelvan un texto vacío al leerlos, para que no viajen ni se guarden sin necesidad. Se puede poner una nueva, no leer la vieja.
- **Un SetParameterValues trae diez parámetros y uno tiene un valor inválido. ¿Qué pasa con los otros nueve?**
  Respuesta: Nada: la orden es todo o nada. El equipo no aplica ninguno y devuelve la falla 9003 con el detalle del parámetro que falló.
- **¿Por qué un Download no termina dentro de la misma sesión?**
  Respuesta: Porque bajar, verificar e instalar un archivo grande lleva tiempo y a veces exige reiniciar. El equipo acepta con estado 1, lo hace después y avisa el resultado con un TransferComplete en una sesión nueva, con el evento 7 TRANSFER COMPLETE.
- **¿Qué riesgo tiene un FactoryReset que no tiene un Reboot?**
  Respuesta: Borra todo lo que configuró el cliente y, si la dirección del ACS no está en la configuración de fábrica, el equipo queda fuera de gestión hasta que alguien vaya a la casa.
- **¿Qué diferencia hay entre una notificación activa y una pasiva?**
  Respuesta: Con la activa, el equipo abre una sesión enseguida para avisar el cambio; con la pasiva, lo guarda y lo incluye en el próximo Inform, cuando sea que llegue.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué tipos de dato define el estándar XML Schema (`xsd:string`, `xsd:unsignedInt`, `xsd:dateTime`…) y cómo se escribe una fecha en formato ISO 8601?
   Pista: busca «XML Schema datatypes ISO 8601».
2. ¿Qué diferencia hay entre WPA2 y WPA3, y por qué las dos piden claves de al menos 8 caracteres?
   Pista: busca «WPA3 SAE vs WPA2 PSK».
3. ¿Qué riesgos de seguridad tiene abrir un puerto hacia una cámara de la casa, y qué alternativas existen?
   Pista: busca «port forwarding riesgos cámaras IP».
4. ¿Cómo se comprueba que un archivo de firmware no fue alterado en el camino, con una suma de verificación o una firma digital?
   Pista: busca «firmware code signing hash SHA-256».
5. ¿Qué es una llamada a procedimiento remoto en otros sistemas, como gRPC o JSON-RPC, y en qué se parecen a TR-069?
   Pista: busca «gRPC vs JSON-RPC».

### Para saber más

- [TR-069: CPE WAN Management Protocol, enmienda 6 (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Modelos de datos de CWMP publicados por el Broadband Forum (inglés)](https://cwmp-data-models.broadband-forum.org/) · referencia
- [Referencia de la API de GenieACS: tareas (inglés)](https://docs.genieacs.com/en/latest/api-reference.html) · referencia
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

---

# TR-181: el árbol de parámetros del equipo

*Todo lo que el ACS puede leer o cambiar en un equipo tiene un nombre fijo dentro de un árbol. Este capítulo enseña a leer ese árbol: sus carpetas, sus fichas, sus números y sus dos versiones, la vieja y la nueva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html.

En la parte anterior escuchamos la conversación entre el equipo y el ACS: el equipo llama con un *Inform*, el ACS le da órdenes como `GetParameterValues` o `SetParameterValues`, y la sesión se cierra. Pero toda orden necesita decir **sobre qué** actúa. «Cambia la clave del Wi-Fi» no le sirve a una máquina: necesita la dirección exacta de ese dato dentro del equipo.

Una ingeniera de Fibra Ejemplo, el operador ficticio que recorre este curso, recibe un pedido del área de atención: «queremos ver en la pantalla del agente la potencia de la fibra de cada cliente». La pregunta que se hace no es de protocolo, es de geografía: **¿dónde vive ese dato?** La respuesta está en el **modelo de datos** (*data model*), el catálogo que dice cómo se llama cada dato del equipo, de qué tipo es y si se puede cambiar. El de hoy se llama **TR-181**, lo publica el **Broadband Forum** (el consorcio de la industria de banda ancha que también escribió TR-069) y este capítulo enseña a recorrerlo.

*Diagrama: **El árbol TR-181, visto desde arriba.** A la izquierda, la raíz `Device.`; de ella salen las ramas que más usa un operador, cada una con un color según la capa de red de la que habla: naranja para la fibra, verde para el enlace y la LAN, azul para la red IP, rosado para lo que es de aplicación o de gestión. Cada rama termina en algunas de sus hojas, los parámetros, en letra monoespaciada. Las marcas `{i}` indican que esa carpeta puede repetirse: una por banda de Wi-Fi, una por dispositivo conectado. A la derecha, el recuadro gris recuerda que las ramas `X_…` son del fabricante, no de la norma.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-1))

## La analogía del archivero

> **Imagínalo así.** Piensa en el archivero de una oficina antigua. Tiene cajones con etiquetas («Personal», «Proveedores»), dentro de cada cajón hay carpetas («Contratos», «Facturas») y dentro de cada carpeta hay fichas, cada una con un solo dato escrito. Para pedirle a alguien un dato, no le dices «búscame lo de aquel proveedor»: le dices «cajón Proveedores, carpeta Facturas, ficha 2025». Si todos los archiveros de la empresa están ordenados igual, cualquier persona encuentra cualquier dato en cualquier oficina.

El modelo de datos es ese archivero, y la norma garantiza que todos los equipos lo ordenen igual. Tiene dos tipos de piezas:

- Los **objetos** (*objects*) son los cajones y las carpetas. No guardan valores: agrupan. Su nombre termina en punto, como `Device.WiFi.` o `Device.DeviceInfo.`.
- Los **parámetros** (*parameters*) son las fichas. Cada uno guarda un solo valor: un texto, un número, un sí o un no. Su nombre no termina en punto, como `Device.DeviceInfo.SoftwareVersion`.

Todo cuelga de una sola **raíz** (*root*): `Device.` en TR-181. Por eso se habla de un **árbol** (*tree*): una raíz, ramas que se abren y hojas al final. Las hojas son los parámetros.

El árbol es la frontera de lo que se puede gestionar. Si un dato no tiene ficha en el archivero del equipo, el ACS no tiene cómo pedirlo ni cómo cambiarlo, por más que el equipo lo conozca por dentro.

## Nombres con puntos: leer una ruta de izquierda a derecha

La dirección completa de un dato se llama **ruta** (*path name*): los nombres de cada nivel, separados por puntos, desde la raíz hasta la hoja. Se lee de izquierda a derecha, de lo general a lo particular, como una dirección postal al revés (primero el país, al final el número de la casa).

| Pedazo | Qué es | En el archivero |
|---|---|---|
| `Device` | La raíz: el equipo completo | El archivero |
| `WiFi` | Todo lo que tiene que ver con el Wi-Fi | El cajón |
| `SSID` | La tabla de redes Wi-Fi que el equipo anuncia | La carpeta de redes |
| `1` | La primera red de esa tabla | La primera subcarpeta |
| `SSID` | El nombre de esa red, el **SSID** (*Service Set Identifier*, identificador del conjunto de servicios) | La ficha |

Así, `Device.WiFi.SSID.1.SSID` es «el nombre de la primera red Wi-Fi del equipo». Que la palabra `SSID` aparezca dos veces no es un error: la primera es la carpeta (la tabla de redes) y la segunda, la ficha (el nombre de una de ellas).

Las rutas que terminan en punto tienen un uso práctico que viste en el capítulo 4: una **ruta parcial** (*partial path*) como `Device.WiFi.` le pide al equipo **toda** la rama de una vez. Es cómodo, pero puede devolver cientos de parámetros, y en una flota de cien mil equipos eso se nota en el ACS. Pedir solo las hojas necesarias es una buena costumbre.

## Instancias numeradas: varias redes, varios puertos, varios dispositivos

Muchas carpetas del árbol pueden repetirse. Un equipo con Wi-Fi de dos bandas anuncia al menos dos redes; una casa tiene siete u ocho celulares y computadoras conectados; el router tiene cuatro puertos de red. Cada copia de una carpeta repetible es una **instancia** (*instance*), y se distingue por un número: `Device.WiFi.SSID.1.`, `Device.WiFi.SSID.2.`.

En la norma, esas carpetas se escriben con `{i}` en lugar del número, como `Device.Hosts.Host.{i}.`: «aquí va el número de instancia». Y cada tabla tiene a su lado un contador que dice cuántas filas hay, como `Device.Hosts.HostNumberOfEntries`.

Hay tres detalles que ahorran muchos errores:

1. **Los números los pone el equipo**, no el ACS. Cuando el ACS crea una instancia con `AddObject` (capítulo 4), el equipo responde con el número que le asignó.
2. **No siempre son consecutivos.** Si se borra la instancia 2, la tabla queda con 1 y 3, y la siguiente que se cree puede ser la 4. Contar «de 1 a N» falla.
3. **El número no dice qué es.** En un equipo, la red de 5 GHz es `SSID.2`; en otro, `SSID.5`. Para saber cuál es cuál hay que leer sus parámetros, por ejemplo la banda de la radio a la que está conectada.

Por eso los ACS permiten buscar instancias por su contenido en lugar de por su número. En GenieACS, un ACS de **código abierto** (*open source*, de código público), se puede escribir un comodín (`Host.*`) o un filtro como «la conexión cuya forma de obtener la dirección es DHCP» en lugar de un número fijo. El capítulo 6 muestra cómo se aprovecha esto para que una misma acción sirva en equipos de varias marcas.

### Las carpetas se apilan: la pila de interfaces

TR-181 tiene una idea que el modelo anterior no tenía: las interfaces del equipo se **apilan** como las capas de la red. Cada interfaz tiene un parámetro `LowerLayers` que apunta a la interfaz de abajo. Así, en lugar de una gran carpeta «la conexión a Internet», el árbol tiene piezas pequeñas encadenadas.

*Diagrama: **La pila de interfaces de una ONT con router.** Se lee de abajo hacia arriba, como las capas de una red. A la izquierda, el lado de la fibra (WAN): la interfaz óptica, el enlace Ethernet, la etiqueta de VLAN, la sesión PPP y, arriba, la interfaz IP con la dirección pública. A la derecha, el lado de la casa (LAN): las dos radios Wi-Fi, sus redes, el puente que las une a los puertos de cable y la interfaz IP de la red de la casa. Cada flecha punteada es un parámetro `LowerLayers` que dice «estoy encima de esta otra». Los colores son los de las capas: naranja la física, verde el enlace, azul la red.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-2))

Para el día a día alcanza con saber que la dirección pública del cliente no está en «la carpeta de la conexión», sino en `Device.IP.Interface.{i}.IPv4Address.{i}.IPAddress`, y que para saber cuál de las interfaces IP es la de Internet hay que seguir la cadena de `LowerLayers` hacia abajo. Un buen ACS hace ese recorrido por ti.

## Tipos de dato, lectura o escritura, y unidades

Cada parámetro tiene en la norma una ficha técnica con tres datos que importan para gestionarlo.

**El tipo** (*data type*) dice qué clase de valor guarda:

| Tipo | Qué guarda | Ejemplo en el árbol |
|---|---|---|
| `string(:32)` | Texto, aquí de hasta 32 caracteres | `Device.WiFi.SSID.{i}.SSID` |
| `string(8:63)` | Texto de entre 8 y 63 caracteres | `…AccessPoint.{i}.Security.KeyPassphrase` |
| `unsignedInt` | Número entero sin signo (cero o más) | `Device.DeviceInfo.UpTime` |
| `int` | Número entero que puede ser negativo | `Device.Optical.Interface.{i}.OpticalSignalLevel` |
| `boolean` | Sí o no (`true`/`false`, o `1`/`0`) | `Device.Hosts.Host.{i}.Active` |
| `dateTime` | Fecha y hora | `Device.Hosts.Host.{i}.ActiveLastChange` |
| `hexBinary` y `base64` | Datos binarios escritos como texto | Certificados, identificadores |

Muchos parámetros de texto son además una **enumeración** (*enumeration*): solo aceptan valores de una lista. `Device.WiFi.AccessPoint.{i}.Security.ModeEnabled`, por ejemplo, acepta `None`, `WPA2-Personal` o `WPA3-Personal`, entre otros, pero no «WPA2» a secas.

**El acceso** dice si el ACS puede cambiarlo: `R` (*read-only*, solo lectura) o `W` (*writable*, lectura y escritura). La versión del firmware, el tiempo encendido o la lista de dispositivos conectados son `R`: los produce el equipo y nadie puede escribirlos desde afuera. El nombre y la clave del Wi-Fi son `W`. Si el ACS intenta escribir un parámetro de solo lectura, el equipo responde con la falla 9008 que viste en el capítulo 4.

**La unidad** (*unit*) dice cómo leer el número, y es donde más se equivoca la gente. `UpTime` está en segundos: 86400 es un día. La potencia de la señal de la fibra, `OpticalSignalLevel`, está en **milésimas de dBm**: el equipo no dice −19,5, dice `-19500`. Una pantalla que muestra el valor crudo le hace creer al agente que el cliente tiene una señal absurda. Para comparar, el rango de trabajo de una ONT GPON de clase B+ va de −8 a −27 dBm (UIT-T G.984.2): −19,5 está bien; −28,4 ya está fuera.

Ahora recorre tú el árbol. Es un TR-181 de ejemplo, recortado, de una ONT con Wi-Fi de la marca A de Fibra Ejemplo.

> **Laboratorio interactivo: Explorador del árbol TR-181**
>
> Abre las carpetas y toca cualquier parámetro para ver su ruta completa, su tipo, si se puede escribir y su unidad. Cumple las tres misiones de arriba: encontrar la clave del Wi-Fi, la lista de equipos conectados y la potencia óptica. En los parámetros que se pueden escribir, prueba un valor nuevo y mira si el equipo lo aceptaría o qué falla devolvería.
>
> Misiones:
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-lab-1

## De TR-098 a TR-181: por qué conviven dos árboles

TR-181 no fue el primero. En 2005, cuando casi todo el acceso a Internet era por cobre, el Broadband Forum publicó **TR-098**, un modelo pensado para el **gateway** (puerta de enlace) residencial de DSL: una caja con una conexión hacia afuera y una red local hacia adentro. Su raíz es `InternetGatewayDevice.` y su forma refleja ese mundo: cajones `WANDevice` y `LANDevice`, y dentro de la LAN una carpeta `WLANConfiguration` que mezcla en un solo lugar la radio, el nombre de la red y la seguridad.

Con los años aparecieron equipos que no encajaban en ese molde: ONT de fibra, routers con varias conexiones, mallas Wi-Fi, decodificadores, equipos con IPv6. En 2010 el Broadband Forum publicó la versión 2 de TR-181, con raíz `Device.` y la pila de interfaces de la sección anterior: piezas pequeñas que se combinan para describir cualquier equipo. Por eso su nombre formal es *Device:2*. Desde entonces es el modelo que se actualiza; TR-098 quedó para los equipos que ya lo hablaban.

*Diagrama: **El mismo dato en los dos árboles.** Cada fila es un dato que un operador usa todos los días; a la izquierda, su ruta en TR-098 (`InternetGatewayDevice.`), a la derecha, en TR-181 (`Device.`). Para que las rutas quepan, «IGD» abrevia `InternetGatewayDevice`. Las flechas del medio unen los equivalentes. Fíjate en las tres filas del Wi-Fi: en TR-098 salen de la misma carpeta `WLANConfiguration.1`; en TR-181 se reparten entre `Radio`, `SSID` y `AccessPoint`. La última fila, la potencia de la fibra, no tiene equivalente en TR-098: los equipos que hablan el modelo viejo la ponen en una rama propia del fabricante.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-3))

¿Por qué no se migra todo de una vez? Porque el modelo de datos vive en el firmware del equipo, no en el ACS. Un equipo instalado en 2016 que habla TR-098 lo seguirá hablando mientras no reciba un firmware nuevo con TR-181, y muchos fabricantes nunca lo publicaron para sus modelos viejos. Un equipo en casa de un cliente dura fácilmente cinco a ocho años. El resultado es que casi todo operador con historia tiene una flota mixta, y su ACS tiene que entender los dos árboles. Fibra Ejemplo lo vive con su lote de la marca C, que solo habla TR-098.

Hay incluso un caso curioso: el simulador de equipos de GenieACS, el que usaste en la práctica del capítulo 3, simula un equipo con TR-098. Si miras su árbol, verás `InternetGatewayDevice.` en todas las rutas.

> **Laboratorio interactivo: El mismo dato en TR-098 y en TR-181**
>
> Elige un dato o escribe una ruta en cualquiera de los dos modelos y mira su equivalente en el otro, pedazo por pedazo. Busca los casos en que una carpeta del modelo viejo se reparte en varias del nuevo, y el dato que solo existe en una rama del fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-lab-2

## Las extensiones del fabricante: lo que no está en la norma

La norma no cubre todo. Un fabricante que agrega una función propia (un modo de ahorro de energía, un indicador de temperatura, una lista de bloqueo de su marca) necesita poner esos datos en algún lugar del árbol. Para eso TR-069 reserva un prefijo: todo nombre que no es de la norma empieza con `X_`, seguido de un identificador del fabricante y otro guion bajo. El identificador puede ser su **OUI** (*Organizationally Unique Identifier*, identificador único de organización), el código de seis caracteres que el IEEE le asigna a cada fabricante y que también abre las direcciones MAC, o su nombre de dominio con guiones en lugar de puntos.

Así, `Device.DeviceInfo.X_0A1B2C_Temperature` sería una ficha que agregó el fabricante con OUI `0A1B2C` (inventado para este ejemplo). Las extensiones pueden ser fichas sueltas dentro de una carpeta de la norma o carpetas completas, como `InternetGatewayDevice.X_0A1B2C_GponInterface.` en un equipo TR-098.

Las extensiones resuelven un problema y crean otro:

- **Resuelven**: el operador puede gestionar funciones que la norma todavía no describe. Antes de que TR-181 tuviera `Device.Optical.`, la única forma de leer la potencia de la fibra era una rama `X_`.
- **Complican**: cada marca la llama distinto, a veces en otra unidad, y puede cambiarla de lugar en el siguiente firmware. Lo que se construye sobre una extensión se construye sobre arena.

La regla de trabajo de Fibra Ejemplo es sencilla: si el dato está en la norma, se usa la norma, aunque el fabricante ofrezca también su versión; si solo existe como extensión, se anota en el perfil de ese modelo y de ese firmware, que es el tema del capítulo 6.

## Los objetos que más usa un operador

El TR-181 completo tiene miles de parámetros. Un operador usa a diario unas pocas decenas, concentradas en siete ramas:

| Rama | Qué guarda | Lo usa para |
|---|---|---|
| `Device.DeviceInfo.` | Fabricante, modelo, número de serie, firmware, tiempo encendido | Identificar el equipo y saber si se reinicia solo |
| `Device.ManagementServer.` | La dirección del ACS, el intervalo del Inform, la dirección para despertarlo | La propia gestión (capítulo 3) |
| `Device.PPP.` y `Device.IP.` | La conexión a Internet: usuario, estado, dirección pública | Saber si el cliente navega |
| `Device.Optical.` | La potencia de la fibra que recibe y que envía la ONT | Separar un problema de fibra de uno de configuración |
| `Device.WiFi.` | Radios, redes, seguridad, dispositivos conectados y su señal | El reclamo número uno (capítulo 10) |
| `Device.Hosts.` | Todos los dispositivos de la casa, por cable o Wi-Fi | La ficha del cliente: «tiene 9 equipos conectados» |
| `Device.Services.VoiceService.` | La línea de voz: cuenta, estado, llamadas | El teléfono fijo |

Y una más, especial: las ramas de **diagnóstico** (*diagnostics*), como `Device.IP.Diagnostics.`, donde el ACS escribe «haz un ping a tal dirección» y luego lee el resultado. Son parámetros que se usan como botones; el capítulo 9 las explica.

### Práctica (en el navegador): Lee en la norma qué sabe el equipo de cada dispositivo de tu casa

Vas a abrir la definición pública de TR-181 que publica el Broadband Forum y a leer la ficha de la tabla de dispositivos conectados. Abre el [modelo de datos TR-181 para TR-069](https://cwmp-data-models.broadband-forum.org/tr-181-2-22-0-cwmp.html) en la computadora. Es una página enorme: dale unos segundos para que cargue.

1. Con Ctrl+F (Cmd+F en macOS), busca `Device.Hosts.Host.{i}.` y baja por la tabla de parámetros que aparece debajo.
2. Para cada parámetro, anota su nombre, su tipo (*Type*) y su acceso (*Write*): `R` es solo lectura y `W`, escritura.
3. Busca en particular `PhysAddress`, `IPAddress`, `HostName`, `Active`, `ActiveLastChange` e `InterfaceType`, y lee la descripción de cada uno.
4. Sube hasta `Device.Hosts.` y busca el contador `HostNumberOfEntries`.

**Qué observar:** casi toda la tabla es `R`: la arma el propio equipo a medida que ve dispositivos en la casa, y el ACS solo puede leerla, nunca agregar un dispositivo. `PhysAddress` es la dirección MAC; `Active` dice si el dispositivo está presente ahora mismo y `ActiveLastChange`, desde cuándo; `InterfaceType` dice si está por cable o por Wi-Fi. Con esos pocos campos, el agente de atención puede decir «veo nueve dispositivos, dos se desconectaron hace diez minutos». Fíjate también en la columna *Version*: dice desde qué versión de la norma existe cada parámetro, y algunos aparecen marcados como obsoletos, una señal de que la norma también cambia.

> **En la práctica.** La ingeniera de Fibra Ejemplo terminó la pantalla de atención con apenas ocho parámetros: modelo y firmware (`DeviceInfo`), tiempo encendido, potencia de la fibra (convertida a dBm y con un semáforo según el rango de la ONT), estado de la conexión a Internet, nombre de las dos redes Wi-Fi y número de dispositivos activos. No necesitó más. La tentación es mostrar el árbol entero; el agente, con un cliente en la línea, necesita pocos datos en su idioma.

> **Un caso real.** Un operador FTTH de la región quiso mostrar la potencia de la fibra en su pantalla de atención para toda la flota. En los equipos nuevos funcionó al primer intento con el parámetro `OpticalSignalLevel` de `Device.Optical.Interface.1.` En un lote antiguo con TR-098, el dato existía solo como extensión del fabricante, en otra unidad (dBm con decimales, no milésimas) y, en una versión de firmware, con el signo invertido. La pantalla mostró durante una semana señales «perfectas» en equipos que en realidad tenían la fibra casi cortada. La lección que suelen sacar estos operadores: cada dato que llega a una pantalla se valida modelo por modelo y firmware por firmware, y nunca se asume la unidad.

Si te interesa cómo otros protocolos de gestión ordenan sus datos en árboles parecidos, el capítulo 27 de [Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) cuenta el de SNMP. Y para la idea de capas sobre la que se apila TR-181, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) la explica desde cero.

La idea con la que cierra este capítulo es la frontera de todo el curso: **si un dato no está en el árbol del equipo, el ACS no lo puede ver ni cambiar.**

### Pruébate

- **¿Qué diferencia hay entre un objeto y un parámetro en TR-181?**
  Respuesta: El objeto es una carpeta: agrupa y su nombre termina en punto (`Device.WiFi.`). El parámetro es una ficha: guarda un solo valor y no termina en punto (`Device.DeviceInfo.SoftwareVersion`).
- **En `Device.WiFi.SSID.2.SSID`, ¿qué significa el 2 y qué significa cada `SSID`?**
  Respuesta: El 2 es el número de instancia: la segunda red de la tabla de redes Wi-Fi. El primer `SSID` es la tabla (la carpeta) y el segundo, el parámetro con el nombre de esa red.
- **¿Por qué un ACS no debe suponer que la red de 5 GHz es siempre `SSID.2`?**
  Respuesta: Porque los números de instancia los asigna el equipo, no siempre son consecutivos y no dicen qué es cada instancia. Hay que leer sus parámetros (por ejemplo, la radio a la que está conectada) para saberlo.
- **Un equipo reporta `OpticalSignalLevel = -24100`. ¿Qué potencia es y está dentro del rango de una ONT GPON B+?**
  Respuesta: Son −24,1 dBm, porque el parámetro está en milésimas de dBm. Está dentro del rango de −8 a −27 dBm, aunque más cerca del límite bajo.
- **¿Por qué un operador tiene equipos con TR-098 y con TR-181 al mismo tiempo?**
  Respuesta: Porque el modelo de datos vive en el firmware de cada equipo; los equipos viejos siguen hablando TR-098 mientras no reciban un firmware con TR-181, y duran años en las casas.
- **¿Qué indica el prefijo `X_` en una ruta y qué riesgo tiene usarla?**
  Respuesta: Que es una extensión del fabricante, fuera de la norma. Su nombre, su unidad y su lugar pueden cambiar entre marcas y entre versiones de firmware.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un dBm y por qué −27 dBm es menos luz que −8 dBm?
   Pista: busca «dBm escala logarítmica milivatio».
2. ¿En qué se parece y en qué se diferencia el árbol de una MIB de SNMP, con sus números separados por puntos, del árbol de nombres de TR-181?
   Pista: busca «SNMP OID MIB tree» y compáralo con una ruta de TR-181.
3. ¿Qué formato de fecha y hora usan los parámetros de tipo `dateTime` y qué significa la fecha 0001-01-01T00:00:00Z en ellos?
   Pista: busca «TR-106 dateTime unknown time».
4. ¿Qué norma del Broadband Forum describe la rama de voz `Device.Services.VoiceService.` y qué cuenta guarda para la línea telefónica?
   Pista: busca «TR-104 VoiceService».
5. ¿Qué es un esquema XML y cómo publica el Broadband Forum sus modelos de datos en archivos que una máquina puede leer?
   Pista: busca «Broadband Forum data model XML schema cwmp-datamodel».

### Para saber más

- [Modelo de datos TR-181 para TR-069 (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-22-0-cwmp.html) · referencia
- [Modelo de datos TR-098, el anterior (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-098-1-8-0.html) · referencia
- [Índice de todos los modelos de datos de CWMP (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/) · referencia
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

---

# Varias marcas, un solo modelo: perfiles, plantillas y diferencias

*Todos los equipos dicen hablar TR-069 y casi ninguno lo habla igual. Este capítulo muestra cómo un operador convive con tres marcas sin que el agente de atención, el CRM ni el cliente se enteren: perfiles por modelo, plantillas de servicio y una capa que traduce.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html.

En el capítulo 5 aprendimos a leer el árbol de un equipo. Si Fibra Ejemplo, el operador ficticio de este curso, tuviera una sola marca, con eso bastaría: se aprende un árbol y se usa siempre. Pero tiene tres. La marca A, ONT con router y Wi-Fi, está en la mayoría de las casas. La marca B, equipos de malla Wi-Fi, va a las casas grandes. Y un lote antiguo de la marca C todavía habla el modelo viejo, TR-098.

Un martes, el área de atención pide algo sencillo: un botón «Cambiar clave del Wi-Fi» en la pantalla del agente. El primer intento lo programa alguien del equipo de sistemas con la ruta que conoce, la de la marca A. En las casas de la marca A funciona. En las de la marca B cambia la clave del nodo principal, pero no la de los demás nodos de la malla, y el cliente llama de nuevo porque «la mitad de la casa no se conecta». En las de la marca C el equipo responde con una falla: esa ruta no existe en su árbol.

Este capítulo trata de cómo evitar ese martes.

## Por qué dos equipos «compatibles con TR-069» no se comportan igual

> **Imagínalo así.** Piensa en un control remoto universal. Tiene un botón «subir volumen», uno solo, pero cada marca de televisor espera una señal distinta para hacer lo mismo. Por eso el control trae una tabla: para el televisor de esta marca, envía este código; para el de aquella, este otro. Tú aprietas el mismo botón y el control traduce. Si no tiene la marca en su tabla, el botón no hace nada, o peor, cambia el canal.

TR-069 garantiza la conversación (el Inform, las órdenes, las fallas) y TR-181 garantiza los nombres de la norma. Pero entre «la norma lo permite» y «este equipo lo hace así» queda mucho espacio. Las diferencias más comunes son siete:

1. **El modelo de datos.** Un equipo habla TR-181 (`Device.`) y otro TR-098 (`InternetGatewayDevice.`). Las rutas no se parecen.
2. **Los números de instancia.** La red de 5 GHz es `SSID.2` en una marca y `SSID.5` en otra. La norma no fija el número.
3. **Lo opcional.** La norma define miles de parámetros, pero la mayoría son opcionales. Un fabricante puede no tener `Device.Optical.` aunque sea una ONT.
4. **Las extensiones.** Lo que no está en la norma va en ramas `X_` del fabricante, con su nombre, su unidad y su lugar (capítulo 5).
5. **Los valores.** Un equipo acepta `WPA2-Personal`; otro, más viejo, espera dos fichas, `BeaconType` y un modo de cifrado.
6. **Cuándo se aplica el cambio.** Uno aplica la clave nueva en el acto; otro responde con `Status 1`, que en TR-069 significa «lo guardé, pero se aplicará cuando reinicie».
7. **Los errores del firmware.** Un parámetro que dice ser escribible y no guarda el valor, uno que se borra al reiniciar, una falla con el código equivocado.

Ninguna de estas diferencias viola la norma por sí sola (la última sí, pero existe). Por eso «compatible con TR-069» es una condición necesaria para comprar un equipo, nunca suficiente.

## Identificar el equipo: fabricante, clase, serie y firmware

Antes de traducir hay que saber con quién se habla. Cada Inform trae, en su encabezado, la **identificación del equipo** (`DeviceId`) con cuatro campos:

| Campo | Qué es | Ejemplo |
|---|---|---|
| `Manufacturer` | El nombre del fabricante, en texto libre | «Marca A» |
| `OUI` | El **OUI** (*Organizationally Unique Identifier*, identificador único de organización) del fabricante: seis caracteres hexadecimales que asigna el **IEEE** (*Institute of Electrical and Electronics Engineers*, instituto de ingenieros eléctricos y electrónicos) | `0A1B2C` |
| `ProductClass` | La **clase de producto** (*product class*): el modelo o la familia, como la nombra el fabricante | `ONT-AX3000` |
| `SerialNumber` | El número de serie de ese equipo, único dentro del fabricante | `MRCA00012345` |

Con los tres últimos, el ACS arma un nombre único para cada equipo. GenieACS, el ACS de **código abierto** (*open source*) que usamos en las prácticas, lo escribe así: `OUI-ProductClass-SerialNumber`, por ejemplo `0A1B2C-ONT-AX3000-MRCA00012345`.

Falta un dato que no viene en el `DeviceId` pero sí en los parámetros del Inform: la versión del **firmware** (el software que trae el equipo de fábrica y que se puede actualizar), en `DeviceInfo.SoftwareVersion`. Y conviene leer también `DeviceInfo.HardwareVersion`, porque el mismo modelo a veces cambia de placa a mitad de su vida.

El par que importa para gestionar es **modelo + firmware**. Dos equipos del mismo modelo con firmware distinto pueden comportarse como dos marcas diferentes: un parámetro que se agregó, una extensión que cambió de lugar, un error que se corrigió.

## Perfiles por modelo y por firmware

El **perfil** (*device profile*) es la tabla del control remoto universal: un documento, uno por cada combinación de modelo y rango de firmware, que dice cómo se hace cada cosa en ese equipo. El perfil de Fibra Ejemplo para la marca A con firmware 3.x tiene, entre otras, estas entradas:

- **Modelo de datos:** TR-181.
- **Wi-Fi:** la red de 2,4 GHz es `SSID.1` y la de 5 GHz, `SSID.2`; las dos usan la misma clave en `AccessPoint.1` y `AccessPoint.2`.
- **Óptica:** `Device.Optical.Interface.1.OpticalSignalLevel`, en milésimas de dBm.
- **Cambios que exigen reinicio:** ninguno en el Wi-Fi; el cambio de **VLAN** (*Virtual LAN*, red local virtual), sí.
- **Parámetros que no se tocan:** `ManagementServer.URL`, para no perder el equipo.
- **Errores conocidos:** en el firmware 3.1 el canal automático no se guarda; usar 3.2 o posterior.

El perfil de la marca C, que habla TR-098, dice otra cosa en casi cada línea: la red de 5 GHz es `WLANConfiguration.5`, la clave puede estar en dos lugares, la potencia de la fibra es una extensión en dBm con decimales.

Ahí entra la regla del capítulo 5: si el dato está en la norma, se usa la norma; si solo existe como extensión, se anota en el perfil, con su unidad, y se vuelve a comprobar en cada firmware nuevo.

### Práctica (en el navegador): Lee el árbol completo de un equipo real y cuenta sus extensiones

El simulador de GenieACS que instalaste en el capítulo 3 no inventa su árbol: lo lee de un archivo con el árbol de un equipo real de una marca del mercado. Ese archivo es público y GitHub lo muestra como tabla. Abre el [modelo de datos del simulador genieacs-sim](https://github.com/genieacs/genieacs-sim/blob/master/data_model_202BC1-BM632w-8KA8WA1151100043.csv) en la computadora; si es la primera vez, dale unos segundos.

1. Mira las primeras filas: empiezan con `DeviceID.` y traen `Manufacturer`, `OUI`, `ProductClass` y `SerialNumber`. Compáralos con el nombre del archivo.
2. Lee las columnas: `Parameter` es la ruta, `Object` dice si es carpeta, `Writable` si se puede escribir, `Value` el valor y `Value type` el tipo.
3. Con Ctrl+F (Cmd+F en macOS), busca `X_` y mira cuántas coincidencias marca el navegador. Compáralo con el total de filas, que GitHub muestra arriba de la tabla.
4. Busca `WLANConfiguration` y anota cuántas instancias tiene y qué número lleva cada una.

**Qué observar:** el nombre del archivo es el mismo identificador que arma GenieACS: OUI, clase de producto y número de serie, separados por guiones. Todas las rutas empiezan con `InternetGatewayDevice.`: es un equipo TR-098. Y la cuenta de `X_` sorprende: de unas mil filas, unas cuatrocientas son extensiones del fabricante. Casi la mitad del árbol de este equipo no está en la norma, y otra marca tendría otra mitad distinta. Ese es el trabajo que hace un perfil.

## Plantillas de servicio: el plan escrito una vez

El perfil dice **cómo** se hace algo en cada equipo. Falta decir **qué** hay que hacer para cada cliente. Eso es la **plantilla de servicio** (*service template*): el plan del cliente escrito en el idioma del negocio, sin una sola ruta.

La plantilla «Hogar 500» de Fibra Ejemplo dice, por ejemplo:

- Wi-Fi en dos bandas, con el mismo nombre y la misma clave en las dos.
- Seguridad **WPA2** y **WPA3** (*Wi-Fi Protected Access*, acceso protegido al Wi-Fi, versiones 2 y 3) a la vez, para que funcionen los dispositivos viejos y los nuevos.
- Red de invitados apagada.
- Línea de voz activa si el cliente la contrató.
- Inform periódico cada hora y hora local de la región.

Esta plantilla se escribe una sola vez y la leen todas las áreas: ventas sabe qué vende, atención sabe qué debería ver en el equipo, y el ACS la aplica en cada marca usando su perfil. El día que «Hogar 500» cambie (por ejemplo, para encender la red de invitados), se cambia la plantilla, no tres programas distintos.

La velocidad del plan, los 500 Mbps, no está en la plantilla del ACS: la aplican **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza la conexión del cliente) y la red del operador, como vimos en el capítulo 2.

## La capa de normalización: una acción, muchas formas

Con perfiles y plantillas aparece la pieza que resuelve el martes del botón: la **capa de normalización** (*normalization layer*). Es un programa que vive entre el negocio y los equipos y que solo entiende **acciones**: «cambiar la clave del Wi-Fi», «leer la potencia de la fibra», «contar los dispositivos conectados». Cuando recibe una, mira el modelo y el firmware del equipo, busca su perfil y traduce la acción a las órdenes de TR-069 que ese equipo entiende.

*Diagrama: **Las capas entre el negocio y el equipo.** Se lee de arriba hacia abajo. Arriba, quienes piden: el agente de atención, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y la aplicación del cliente, que solo hablan de acciones («cambiar clave del Wi-Fi»). Debajo, la plantilla de servicio, que dice qué debe tener cada cliente. En el medio, la capa de normalización, que recibe la acción y consulta el perfil del equipo. Debajo, los perfiles por modelo y firmware de las marcas A, B y C. Abajo de todo, las órdenes de TR-069 que salen hacia cada equipo, distintas para cada marca. La línea punteada marca la frontera: arriba de ella nadie escribe una ruta del árbol.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-diagrama-1))

La regla que hace funcionar todo esto es una sola: **ningún sistema del negocio escribe rutas del árbol.** El CRM no sabe qué es `AccessPoint.2`; sabe que el cliente pidió cambiar su clave. Si un sistema de arriba se salta la capa y manda rutas directas, el martes vuelve.

### La capa en un ACS real

En los ACS comerciales, la capa de normalización suele venir como «perfiles de equipo» o «acciones» que se configuran en pantallas. En GenieACS se arma con dos piezas que vale la pena conocer, porque muestran la idea al desnudo:

- Los **parámetros virtuales** (*virtual parameters*): un parámetro inventado por el operador, como `VirtualParameters.WiFiClave`, que no existe en ningún equipo. Detrás tiene un pequeño programa que, al escribirlo, busca la ruta real en el equipo que tenga delante. La propia documentación de GenieACS trae como ejemplo una clave del Wi-Fi que funciona igual en equipos TR-181 y TR-098.
- Las **provisiones** (*provisions*): programas cortos que describen el estado que debe tener un equipo («esta clave, este nombre de red»). Se activan con **preajustes** (*presets*), reglas que dicen a qué equipos y en qué eventos se aplica cada provisión.

El agente o el CRM escriben en el parámetro virtual, y el ACS se encarga del resto. Es el control remoto universal construido dentro del ACS.

> **Laboratorio interactivo: Traductor de marcas**
>
> Elige una acción del negocio y mira las órdenes que salen hacia tres equipos distintos de Fibra Ejemplo: la ONT de la marca A, la malla de la marca B y el equipo viejo de la marca C. Primero apaga la capa de normalización: el sistema manda a todos la ruta de la marca A. Luego enciéndela y compara cuántos equipos quedan bien.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-lab-1

> **En la práctica.** El equipo de sistemas de Fibra Ejemplo rehízo el botón «Cambiar clave del Wi-Fi» en una tarde, pero sobre la capa de normalización. El botón ahora manda una sola acción con la clave nueva. La capa resolvió, para la marca A, dos parámetros; para la marca B, tres (las dos bandas del nodo principal y una extensión de la marca que copia la clave a los demás nodos de la malla); para la marca C, dos rutas de TR-098 en instancias distintas. Lo que más tiempo tomó no fue programar: fue completar los perfiles y probarlos con un equipo de cada modelo en el laboratorio.

## Homologar un equipo nuevo antes de comprarlo

Cada marca nueva o cada firmware nuevo es un perfil nuevo, y un perfil nuevo puede romper algo que ya funcionaba. Por eso un operador ordenado **homologa** (*device qualification*, calificación de equipos): antes de comprar en volumen, pasa el equipo por una lista fija de pruebas en un laboratorio, con su ACS real y una copia de la red.

*Diagrama: **El camino de un equipo nuevo hasta la flota.** De izquierda a derecha: la muestra llega del fabricante; en el laboratorio corre la lista de pruebas; si pasa, se escribe su perfil y se prueba con un lote piloto de clientes reales que aceptaron participar; si el piloto sale bien, se compra en volumen y entra a la flota. Cada rombo es una decisión: una falla crítica en el laboratorio devuelve el equipo al fabricante con el informe; una falla menor se anota en el perfil como restricción. Debajo, una flecha de vuelta: cada firmware nuevo del mismo modelo repite el camino desde el laboratorio.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-diagrama-2))

La lista de Fibra Ejemplo tiene doce pruebas, agrupadas en cuatro bloques:

| Bloque | Qué se prueba | Por qué importa |
|---|---|---|
| Presentarse | El Inform trae OUI, clase y serie correctos; manda `0 BOOTSTRAP` al salir de fábrica; respeta el intervalo del Inform periódico | Si no se identifica bien, el ACS no sabe qué perfil usar |
| Obedecer | Lee y escribe las rutas de la plantilla; responde 9007 a un valor inválido; el cambio persiste después de un reinicio | Si dice «sí» y no guarda, el agente cree que resolvió |
| Volver | Responde al *Connection Request*; después de un reinicio de fábrica vuelve a llamar al ACS; acepta un firmware nuevo y vuelve al anterior si falla | Si no vuelve, es una visita |
| Cuidarse | Habla con el ACS por **HTTPS** (*HTTP Secure*, HTTP cifrado) y valida su certificado; trae una contraseña distinta en cada equipo; no deja abierta la gestión desde Internet | Un equipo inseguro es un problema de toda la red (capítulo 14) |

No todas las fallas pesan lo mismo. Que el equipo no vuelva al ACS después de un reinicio de fábrica es **crítico**: cada cliente que aprieta el botón de reinicio se convierte en una visita. Que el canal automático no se guarde es **menor**: se fija el canal desde la plantilla y se anota en el perfil. La decisión final tiene tres salidas: entra a la red, entra con restricciones anotadas en el perfil o vuelve al fabricante con el informe.

> **Laboratorio interactivo: Homologación de un equipo nuevo**
>
> Fibra Ejemplo evalúa dos candidatos para reemplazar al lote viejo de la marca C. Corre la lista de pruebas sobre cada uno, mira qué falla y cuánto pesa cada falla, y decide: entra a la red, entra con restricciones o vuelve al fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-lab-2

> **Un caso real.** Un operador FTTH de la región compró un lote grande de ONT de un modelo nuevo porque el precio era muy bueno y la hoja de datos decía «compatible con TR-069 y TR-181». No lo homologó con su ACS: lo probó con un solo equipo, en una oficina, durante una tarde. A los dos meses empezaron las llamadas: después de un reinicio de fábrica, el equipo volvía con la dirección de un ACS de pruebas del fabricante y quedaba fuera de gestión. Cada caso terminó en una visita. La solución llegó en un firmware nuevo, que hubo que instalar a mano en los equipos que ya no llamaban. La lección que suelen sacar estos operadores: la homologación cuesta semanas; saltársela cuesta visitas durante años.

Si quieres ver cómo el mismo problema aparece en las plataformas de gestión del resto de la red, el capítulo 29 de [Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) muestra cómo se gestionan equipos de varios fabricantes en la red del operador.

La idea con la que cierra este capítulo es la que sostiene toda la gestión de una flota mixta: **el negocio habla de acciones; una capa de perfiles las traduce a los parámetros de cada marca y firmware.**

### Pruébate

- **¿Por qué «compatible con TR-069» no basta para saber cómo se comportará un equipo?**
  Respuesta: Porque la norma deja muchas cosas abiertas: el modelo de datos (TR-098 o TR-181), los números de instancia, los parámetros opcionales, las extensiones `X_`, los valores aceptados y el momento en que se aplica un cambio. Además, el firmware puede tener errores.
- **¿Qué cuatro campos trae el `DeviceId` de un Inform y cuál falta para elegir el perfil?**
  Respuesta: Fabricante, OUI, clase de producto y número de serie. Para elegir el perfil falta la versión de firmware, que viene en `DeviceInfo.SoftwareVersion`.
- **¿Qué diferencia hay entre un perfil y una plantilla de servicio?**
  Respuesta: El perfil dice cómo se hace cada cosa en un modelo y firmware (rutas, instancias, unidades, errores). La plantilla dice qué debe tener el cliente según su plan, sin rutas.
- **Un equipo responde a un `SetParameterValues` con `Status 1`. ¿Qué significa?**
  Respuesta: Que guardó el valor, pero lo aplicará después de reiniciarse.
- **¿Por qué ningún sistema del negocio debería escribir rutas del árbol?**
  Respuesta: Porque las rutas cambian con la marca y el firmware. Si el CRM o la pantalla del agente las escriben directo, cada marca nueva rompe esos sistemas; la capa de normalización concentra ese conocimiento en un solo lugar.
- **¿Por qué no volver al ACS después de un reinicio de fábrica es una falla crítica en la homologación?**
  Respuesta: Porque cada cliente que reinicia el equipo de fábrica lo deja fuera de gestión, y la única forma de recuperarlo es una visita.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo asigna el IEEE un OUI a un fabricante y qué diferencia hay entre los bloques MA-L, MA-M y MA-S?
   Pista: busca «IEEE registration authority MA-L MA-M MA-S».
2. ¿Qué es el versionado semántico y cómo ayuda a escribir un perfil para «el firmware 3.x»?
   Pista: busca «semantic versioning MAJOR.MINOR.PATCH».
3. ¿Qué diferencia hay entre WPA2 y WPA3, y por qué existe un modo de transición que acepta los dos?
   Pista: busca «WPA3 transition mode SAE».
4. ¿Tiene el Broadband Forum un programa de certificación para equipos TR-069 y qué cubre?
   Pista: busca «Broadband Forum certification TR-069 test plan».
5. ¿Qué es un archivo CSV y por qué tantas herramientas lo usan para intercambiar tablas?
   Pista: busca «CSV comma-separated values [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)».

### Para saber más

- [Parámetros virtuales en GenieACS, con el ejemplo de la clave del Wi-Fi en TR-181 y TR-098 (inglés)](https://docs.genieacs.com/en/latest/virtual-parameters.html) · referencia
- [Provisiones en GenieACS (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [El árbol de un equipo real en el simulador genieacs-sim (GitHub)](https://github.com/genieacs/genieacs-sim/blob/master/data_model_202BC1-BM632w-8KA8WA1151100043.csv) · práctica
- [Las plataformas de gestión en la práctica, capítulo 29 de Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) · lectura

---

# Aprovisionamiento sin tocar (zero-touch)

*El técnico conecta la fibra, enchufa el equipo y se va. Lo demás lo hacen los sistemas: el equipo encuentra a su ACS, se presenta, el ACS sabe de qué cliente es y le carga su plan. Este capítulo sigue esa primera hora, paso a paso, y muestra dónde se rompe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html.

Son las diez de la mañana en la casa 1203. El técnico de Fibra Ejemplo, el operador ficticio de este curso, terminó de tender la fibra desde la caja de la calle hasta la sala. Saca de su caja un equipo de la marca A, nuevo, en blanco: no sabe quién es el cliente, qué plan tiene ni cómo debe llamarse su Wi-Fi. El técnico escanea el código de barras de la etiqueta con su teléfono, conecta la fibra, enchufa el equipo a la corriente y espera.

Cuatro minutos después, la aplicación de su teléfono dice «Servicio listo». El Wi-Fi se llama como la clienta pidió al contratar, el teléfono fijo tiene tono y la conexión navega a 500 Mbps. El técnico no abrió ninguna pantalla de configuración.

Eso es el **aprovisionamiento sin tocar** (*zero-touch provisioning*): el equipo sale del almacén igual para todos y los sistemas le ponen, a distancia, todo lo que lo hace de un cliente. Este capítulo recorre esos cuatro minutos.

> **Imagínalo así.** Piensa en un empleado nuevo que llega el primer día a una oficina grande. No trae nada configurado: ni credencial, ni escritorio, ni correo. En la recepción dice su nombre; la recepcionista lo busca en la lista de ingresos que mandó recursos humanos, confirma a qué área va y le entrega su credencial, su computadora y su clave. Si su nombre no está en la lista, no entra, por mucho que diga que lo contrataron. El equipo nuevo es el empleado, el ACS es la recepción, y la lista de ingresos es el inventario con la orden de instalación.

*Diagrama: **Los cuatro minutos de la casa 1203.** Seis carriles de izquierda a derecha: la aplicación del técnico, el inventario, la OLT, el equipo, el ACS y RADIUS. El tiempo corre hacia abajo. ① El técnico escanea la serie y el inventario la asocia a la orden de la casa 1203. ② La OLT autoriza la ONT por su serie y le arma la conexión de gestión. ③ El equipo obtiene su dirección y la URL del ACS. ④ El equipo llama con un Inform que trae `0 BOOTSTRAP` y `1 BOOT`. ⑤ El ACS pregunta al inventario de quién es esa serie y recibe el cliente y su plan. ⑥ El ACS revisa el firmware y escribe la plantilla del plan con el perfil de la marca A. ⑦ El equipo abre su sesión de Internet y RADIUS la autoriza. ⑧ El ACS lee de vuelta lo que escribió, ve la conexión arriba y avisa a la aplicación del técnico: «Servicio listo».* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-diagrama-1))

## Cómo encuentra el equipo a su ACS

Un equipo en blanco no sabe nada del operador, salvo una cosa: la dirección de su ACS, la **URL** (*Uniform Resource Locator*, la dirección web) a la que debe llamar. Hay cuatro maneras de que la tenga, y un operador suele usar más de una.

1. **Valores de fábrica.** El operador le pide al fabricante que grabe su URL en el firmware antes de enviar el lote. Es lo más simple y lo más rígido: si un día cambia la URL, los equipos que estén en el almacén llevan la vieja.
2. **DHCP**, el **protocolo de configuración dinámica de equipos** (*Dynamic Host Configuration Protocol*) que le da la dirección IP al equipo cuando se conecta. TR-069 define que el equipo se presente en la opción 60 con el texto `dslforum.org` y que el servidor DHCP le responda con la URL del ACS dentro de la opción 43, la de información del fabricante. En **IPv6** (*Internet Protocol version 6*, la versión 6 del protocolo de Internet), el equivalente viaja en la opción 17 de DHCPv6.
3. **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la terminal óptica), para las **ONT** (*Optical Network Terminal*, terminal de red óptica). La **OLT** (*Optical Line Terminal*, terminal de línea óptica), que ya habla con la ONT por la fibra, le entrega la URL del ACS junto con la conexión de gestión. Es el camino de TR-142 que contó el capítulo 2, y el más común en **FTTH** (*Fiber To The Home*, fibra hasta la casa).
4. **A mano.** Un técnico entra a la página del equipo y escribe la URL. Funciona, pero deja de ser «sin tocar».

Cuando hay varias fuentes, el equipo sigue un orden de preferencia que define cada fabricante; por eso el perfil del capítulo 6 lo anota. La URL, una vez aprendida, queda en `ManagementServer.URL`, el parámetro que el perfil marca como «no se toca».

*Diagrama: **Cuatro caminos para la misma URL.** En el centro, el equipo nuevo, con el parámetro `ManagementServer.URL` vacío. Llegan a él cuatro flechas: desde arriba, el firmware de fábrica con la URL grabada; desde la izquierda, el servidor DHCP con la opción 43 (y la opción 17 en IPv6); desde abajo, la OLT por OMCI, el camino de las ONT; abajo a la izquierda, un técnico que la escribe a mano, en gris y punteado porque rompe el «sin tocar». A la derecha, ya con la URL, la flecha que sale hacia el ACS: el primer Inform, con `0 BOOTSTRAP`.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-diagrama-2))

## El primer contacto: el evento `0 BOOTSTRAP`

Con la URL en la mano, el equipo llama. Su primer Inform es distinto a todos los que vendrán: trae el evento **`0 BOOTSTRAP`** (arranque inicial). TR-069 manda enviarlo en dos casos:

- La **primera vez** que el equipo habla con un ACS, al salir de fábrica o después de un reinicio de fábrica.
- Cada vez que **cambia la URL del ACS**. Para el ACS nuevo, ese equipo es un desconocido.

Casi siempre viaja junto con **`1 BOOT`** (el equipo se acaba de encender), porque las dos cosas pasan en el mismo momento.

`0 BOOTSTRAP` le dice al ACS: «olvida lo que sabías de mí; empiezo en blanco». Un buen ACS lo toma al pie de la letra. Si ya tenía datos guardados de ese número de serie (por ejemplo, porque el equipo estuvo en otra casa y volvió reacondicionado), los descarta y vuelve a leer el árbol desde cero. Y lo trata como la señal para arrancar el aprovisionamiento.

En GenieACS, el ACS de código abierto de las prácticas, esto se arma con un **preajuste** (*preset*) que se activa con el evento `0 BOOTSTRAP` y llama a una **provisión** (*provision*), el pequeño programa que dice qué debe tener el equipo. Los ACS comerciales tienen lo mismo con otros nombres: reglas, flujos o políticas de arranque.

## Reconocer al equipo y saber de qué cliente es

El Inform trae el número de serie del equipo, pero el número de serie no dice nada del cliente. Para unirlos, el ACS necesita una pieza que no es suya: el **inventario**, el sistema que sabe qué equipo salió del almacén y a qué casa fue.

Hay dos formas de hacer esa unión:

- **Antes de salir.** El almacén asigna un equipo a cada orden de instalación y el técnico se lo lleva ya asociado. Es ordenado, pero frágil: si el técnico cambia el equipo en la casa (porque el primero no encendía), la asociación queda mal.
- **En la casa.** El técnico escanea la serie del equipo que realmente instaló y la aplicación la asocia a la orden. Es lo que hizo el técnico de la casa 1203, y es lo que usan la mayoría de los operadores con aplicación de campo.

Con la serie asociada a la orden, el ACS puede preguntar y recibir: esta serie es de la clienta de la casa 1203, plan «Hogar 500», con línea de voz, Wi-Fi llamado «Casa-1203». Si es una ONT, la OLT necesita la misma serie para autorizarla, y por eso el escaneo del técnico alimenta a los dos.

## Cargar el plan

Con el cliente identificado, el ACS aplica la plantilla de servicio del capítulo 6, traducida por el perfil del modelo. El orden importa, y el de Fibra Ejemplo es este:

1. **Firmware.** Si el equipo trae un firmware que no está aprobado, primero se actualiza con un `Download`. El equipo se reinicia y vuelve a llamar con `1 BOOT` y `7 TRANSFER COMPLETE`. Configurar antes sería trabajo perdido, porque un firmware nuevo puede cambiar el árbol.
2. **Valores por defecto del operador.** Lo que es igual para todos: el intervalo del Inform periódico, el servidor de hora, la zona horaria, una contraseña de administrador única para ese equipo, la gestión cerrada desde Internet.
3. **El plan del cliente.** El Wi-Fi (nombre y clave elegidos al contratar, o los de la etiqueta), la cuenta de voz, los puertos que el plan incluye.
4. **Verificación.** El ACS vuelve a leer lo que escribió y revisa que la conexión a Internet esté arriba. Solo entonces avisa «Servicio listo».

La velocidad no está en esa lista: como vimos en el capítulo 2, los 500 Mbps los aplican **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza la conexión del cliente) y la red. El ACS solo comprueba, al final, que la sesión se abrió.

> **Laboratorio interactivo: Primer contacto**
>
> Conecta un equipo nuevo y mira cada paso, del `0 BOOTSTRAP` al servicio listo, con el reloj corriendo. Después apaga una pieza (el equipo no está en el inventario, la orden no tiene cliente, falta el perfil del modelo, el firmware es viejo) y mira dónde se detiene y qué ve el técnico en su aplicación.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-lab-1

### Práctica (en la terminal): Mira llegar a un equipo que el ACS nunca vio

Vas a usar el GenieACS y el simulador que instalaste en la práctica del capítulo 3 para ver qué hace el ACS con un equipo nuevo. Todo corre en tu computadora. Con la base de datos y los tres servicios de GenieACS corriendo (`genieacs-cwmp`, `genieacs-nbi` y `genieacs-ui`), abre otra terminal en la carpeta `genieacs-sim` (en Windows, dentro de WSL) y lanza un equipo con un número de serie distinto al del capítulo 3:

```
./genieacs-sim -u http://127.0.0.1:7547/ --serial 7
```

1. En la terminal del simulador verás `Simulator 000007 started`: es un equipo que el ACS no conoce.
2. Abre `http://localhost:3000`, entra a *Devices* y busca el equipo `202BC1-BM632w-000007`. Fíjate en su columna de última llamada (*Last inform*).
3. Entra al equipo y mira su árbol: ¿cuántos parámetros conoce ya el ACS? Vuelve a mirar al cabo de un minuto.
4. Entra a *Admin* → *Presets*. Si al crear tu usuario aceptaste la configuración inicial, verás algunos preajustes. Mira su columna *Events* y busca si alguno se activa con `0 BOOTSTRAP`.

**Qué observar:** el ACS crea la ficha del equipo en su primera llamada, armando el nombre con OUI, clase de producto y serie, sin que nadie lo haya cargado antes. Al principio conoce apenas los parámetros del Inform; después lee el resto del árbol. El simulador se presenta con `2 PERIODIC` aun la primera vez, como viste en el capítulo 3; un equipo real diría `0 BOOTSTRAP`, y ese es el evento que activaría el preajuste de arranque. Fíjate también en lo que **no** pasa: el ACS no sabe de qué cliente es este equipo, porque tu GenieACS no tiene inventario. Al terminar, detén el simulador con Ctrl+C.

## Qué pasa cuando algo falta

La casa 1203 salió bien al primer intento. No siempre es así, y lo que distingue a un buen aprovisionamiento es qué hace cuando una pieza falta. La regla de Fibra Ejemplo es que **el ACS nunca adivina**: si no sabe de quién es un equipo, no le pone el plan de nadie.

| Lo que falta | Qué hace el ACS | Qué ve el técnico |
|---|---|---|
| La serie no está en el inventario | Lo pone en **cuarentena** (*quarantine*): solo los valores por defecto, sin Wi-Fi de cliente, y una alerta al almacén | «Equipo no registrado: escanea de nuevo o llama al almacén» |
| La serie está, pero la orden no tiene cliente o el cliente está dado de baja | Lo mismo que arriba, con una alerta a ventas | «Orden incompleta» |
| No hay perfil para ese modelo o ese firmware | No escribe nada: sin perfil no sabe cómo. Alerta a ingeniería | «Modelo no homologado» |
| El firmware es viejo | Lo actualiza primero; tarda unos minutos más | «Actualizando, no desconectes» |
| La OLT no autorizó la ONT | Nada: el equipo no puede llamar | «Sin señal de gestión» |

La cuarentena es la pieza más importante de esta tabla. Un equipo que llama sin estar en el inventario puede ser un error de escaneo, un equipo robado o un equipo de otro operador conectado por error. En los tres casos, ponerle el plan de alguien sería peor que no ponerle nada.

> **Laboratorio interactivo: El orden de la instalación**
>
> Cinco sistemas participan en una instalación: la orden de servicio en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el inventario, la OLT, RADIUS y el ACS. Ordénalos con las flechas y pulsa «Instalar». Mira qué falla cuando una pieza llega antes que la que necesita, y cuánto se alarga la instalación.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-lab-2

## Medir la instalación

Una instalación sin tocar que funciona a medias no ahorra visitas: las cambia de día. Por eso Fibra Ejemplo mide cada una con tres números:

- **Listos al primer intento** (*first-time right*): el porcentaje de equipos que llegaron a «Servicio listo» sin que nadie tocara nada más. Es el número que manda.
- **Tiempo hasta el servicio listo**: los minutos desde el `0 BOOTSTRAP` hasta la verificación. Si crece, algo se atascó (un firmware pesado, un inventario lento).
- **Causas de falla**: cuántos fueron a cuarentena, cuántos sin perfil, cuántos sin autorizar en la OLT. Cada causa tiene un dueño distinto: almacén, ventas, ingeniería, red.

> **En la práctica.** Durante un mes, el «listos al primer intento» de Fibra Ejemplo bajó de un día para otro. La causa no estaba en el ACS: el almacén había recibido un lote de equipos de la marca A con un firmware nuevo, que no tenía perfil. El ACS hizo lo correcto (no escribió nada y avisó), pero el aviso iba a un buzón que nadie leía. Desde entonces, la alerta «modelo no homologado» abre un ticket en la mesa de ayuda, y el almacén no recibe lotes con firmware sin homologar.

> **Un caso real.** Un operador FTTH de la región quiso acelerar sus instalaciones y le pidió a su ACS que, si un equipo llamaba sin estar en el inventario, le pusiera «el plan más común» para no hacer esperar al técnico. Funcionó durante semanas. Hasta que un equipo de reemplazo, mal escaneado, recibió ese plan en la casa de un cliente que tenía otro más caro: el cliente quedó con menos velocidad, menos servicios y una línea de voz que no era la suya. Hubo que revisar a mano todos los equipos que habían entrado por esa puerta. La lección que suelen sacar estos operadores: un equipo desconocido va a cuarentena, nunca a un plan por defecto.

Si quieres ver la misma instalación desde el lado de la red y del negocio, el capítulo 40 de [Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) la cuenta de punta a punta.

La idea con la que cierra este capítulo es la que hace posible instalar miles de equipos por mes: **el equipo llega en blanco y el sistema le pone el plan; el técnico solo conecta.**

### Pruébate

- **¿Cuáles son las cuatro maneras en que un equipo puede conocer la URL de su ACS?**
  Respuesta: Grabada de fábrica en el firmware, por DHCP (opción 43, u opción 17 en DHCPv6), por OMCI desde la OLT en el caso de las ONT, y escrita a mano por un técnico.
- **¿En qué dos casos manda un equipo el evento `0 BOOTSTRAP`?**
  Respuesta: La primera vez que habla con un ACS (al salir de fábrica o después de un reinicio de fábrica) y cada vez que cambia la URL del ACS.
- **¿Por qué el número de serie no alcanza para saber qué plan cargar?**
  Respuesta: Porque la serie solo identifica al equipo. Para saber de qué cliente es, el ACS necesita que el inventario la haya asociado a una orden de instalación.
- **¿Por qué se actualiza el firmware antes de cargar el plan, y no después?**
  Respuesta: Porque un firmware nuevo puede cambiar el árbol de parámetros; lo configurado antes podría perderse o quedar en rutas que ya no existen.
- **¿Qué hace un buen ACS con un equipo que llama y no está en el inventario?**
  Respuesta: Lo pone en cuarentena: valores por defecto, ningún plan de cliente y una alerta. Nunca le pone un plan por defecto.
- **¿Qué mide «listos al primer intento» y por qué es el número que manda?**
  Respuesta: El porcentaje de equipos que llegan a «Servicio listo» sin intervención extra. Si baja, las visitas que el aprovisionamiento debía ahorrar vuelven.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la opción 60 de DHCP (*vendor class identifier*) y por qué TR-069 usa el texto «dslforum.org», si el consorcio hoy se llama Broadband Forum?
   Pista: busca «DSL Forum Broadband Forum rename 2008».
2. ¿Qué diferencia hay entre DHCPv6 con estado y sin estado, y en cuál de los dos puede viajar la URL del ACS?
   Pista: busca «DHCPv6 stateless stateful [RFC 8415](https://www.rfc-editor.org/rfc/rfc8415)».
3. ¿Qué es una dirección MAC y por qué la etiqueta de un equipo con Wi-Fi suele traer más de una?
   Pista: busca «MAC address WAN LAN WLAN label router».
4. ¿Qué significa el número de serie GPON de una ONT (cuatro letras y ocho caracteres hexadecimales) y quién asigna las letras?
   Pista: busca «GPON serial number vendor ID format».
5. ¿Qué es el *zero-touch provisioning* en los equipos de red de una empresa (switches y routers), y en qué se parece al de los equipos de la casa?
   Pista: busca «ZTP zero touch provisioning switch DHCP option 67».

### Para saber más

- [TR-069, la norma del protocolo, con los eventos y el descubrimiento por DHCP (Broadband Forum, inglés, PDF)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · referencia
- [Provisiones en GenieACS (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

---

# Del alta a la baja: el equipo en los procesos del negocio

*Un equipo pasa años en una casa: cambia de plan, se daña, se muda, se corta, se reconecta y un día vuelve al almacén. Este capítulo sigue esa vida y muestra qué hace el ACS en cada momento y qué espera de los demás sistemas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html.

En el capítulo 7 vimos cómo un equipo de Fibra Ejemplo llega en blanco a una casa, se presenta al ACS con un `0 BOOTSTRAP` y recibe su plan sin que el técnico toque una pantalla. Esa es la primera hora de su vida. Le quedan, con suerte, cinco o seis años más. En este capítulo seguimos a uno de ellos, el de la casa 1207, que empezó con el plan de 200 Mbps.

En ese tiempo, la clienta va a subir de plan, un rayo va a quemar la fuente del equipo, su hija va a tomar el servicio a su nombre, la familia se va a mudar dos calles más allá, un mes se le va a olvidar pagar y, algún día, va a darse de baja. Cada uno de esos momentos nace en un sistema del negocio (el CRM, la facturación, el inventario) y termina, o no, en el equipo de la casa.

Este capítulo sigue esa vida completa. La pregunta en cada parada es la misma: **¿qué tiene que pasar en el equipo, quién lo ordena y qué dato necesita el ACS de los demás para hacerlo bien?** El capítulo 2 repartió el trabajo entre sistemas; aquí lo vemos moverse en el tiempo.

## El ciclo de vida: alta, operación, cambio, reemplazo y baja

> **Imagínalo así.** Piensa en un auto de una empresa de alquiler a largo plazo. Sale del concesionario, se entrega a un cliente, recibe sus revisiones, a veces cambia de conductor o de ciudad, a veces se avería y se reemplaza por otro igual mientras lo reparan, y al final del contrato vuelve, se limpia por dentro, se revisa y se alquila de nuevo. La empresa lleva una ficha de cada auto y una de cada cliente, y lo importante es que las dos fichas siempre digan lo mismo.

El equipo de la casa vive el mismo recorrido. En la industria se le dice **ciclo de vida** (*lifecycle*) y tiene cinco etapas grandes:

1. **Alta** (*activation*): el equipo sale del almacén, se instala y se asocia a un cliente. Es el aprovisionamiento del capítulo 7.
2. **Operación** (*in service*): el día a día. El equipo llama al ACS cada tanto, atención le cambia la clave del Wi-Fi, soporte corre un diagnóstico.
3. **Cambio** (*modify*): algo del contrato se mueve: el plan, el titular, la dirección o los servicios contratados.
4. **Reemplazo** (*swap*): el equipo se daña o queda viejo y otro toma su lugar, con la misma configuración del cliente.
5. **Baja** (*deactivation*): el cliente se va, el equipo se recupera, se borra y vuelve al almacén para empezar otra vida.

Hay además un estado que no es una etapa sino una pausa: la **suspensión** por falta de pago, que va y vuelve dentro de la operación.

*Diagrama: **El ciclo de vida del equipo.** Las cajas son los estados por los que pasa un equipo; las flechas, los eventos del negocio que lo hacen pasar de uno a otro. El ciclo empieza arriba a la izquierda, en el almacén, y se cierra cuando el equipo reacondicionado vuelve a él. Debajo del nombre de cada caja está el sistema que manda en ese estado: el inventario en el almacén, el ACS en el alta y la operación, RADIUS en la suspensión. La caja punteada de abajo a la derecha es el reemplazo: el equipo dañado sale del ciclo hacia reparación y otro entra en su lugar sin que el cliente pierda su configuración.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-1))

Detrás del dibujo hay una regla de oro: **el equipo tiene dos dueños de datos y los dos tienen que estar de acuerdo**. El inventario sabe qué número de serie está en qué casa; el CRM sabe qué contrató cada cliente. El ACS no inventa ninguna de las dos cosas: las recibe y actúa. Si el inventario dice que la serie ZYX123 está en la casa 1207 pero en realidad está en la 1204, el ACS le cargará a un vecino el Wi-Fi de otro. Por eso cada evento del ciclo empieza por corregir esas fichas, y solo después llega al equipo.

Recorre tú la vida de un equipo durante tres años y mira quién trabaja en cada momento.

> **Laboratorio interactivo: Línea de vida de un equipo**
>
> Avanza por los diez eventos de tres años de la casa 1207, con los botones o tocando cada punto de la línea. En cada evento se encienden los sistemas que actúan y se atenúan los que solo se enteran. Lleva la cuenta: ¿en cuántos eventos trabaja el ACS y en cuántos no lo necesitan?
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-lab-1

## Cambio de plan: lo que cambia en la red y lo que cambia en el equipo

La clienta de la casa 1207 pasa de 200 a 500 Mbps. Para ventas es un clic en el CRM. Para la red son varias piezas que se mueven, y el orden importa.

**Lo que cambia en la red.** La velocidad del plan no la pone el equipo de la casa, la pone la red. RADIUS guarda el perfil del cliente y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que atiende las sesiones de los clientes, aplica el límite. Para que el cambio valga sin cortar la conexión, RADIUS le manda al BNG un **CoA** (*Change of Authorization*, cambio de autorización), el mismo mensaje del corte suave del capítulo 2, ahora para subir la velocidad. En algunas redes también cambia el perfil de ancho de banda que la OLT reserva para esa ONT en la fibra compartida. Todo eso ocurre en segundos y sin el ACS.

**Lo que cambia en el equipo.** A veces nada. Pero muchas veces hay ajustes que sí son del ACS:

- **Revisar que el equipo pueda.** Un equipo viejo con Wi-Fi de una sola banda o puertos de 100 Mbps nunca entregará 500 Mbps. El ACS sabe qué modelo y qué firmware hay en la casa, y por eso el CRM le pregunta antes de vender el plan.
- **Ajustar el Wi-Fi.** Para que 500 Mbps lleguen al celular hace falta la banda de 5 GHz con canales anchos. Si el plan anterior dejaba el equipo con ajustes conservadores, el ACS los cambia (el capítulo 10 los explica).
- **Cambiar límites locales.** Algunos operadores aplican parte de la **calidad de servicio** (*Quality of Service*, QoS), las reglas que priorizan unos tráficos sobre otros, dentro del propio equipo. Si es así, el ACS las actualiza.
- **Verificar.** Al final, el ACS le pide al equipo una prueba de velocidad hacia un servidor del operador. Si mide 480 Mbps, el cambio quedó; si mide 190, algo no se aplicó. El capítulo 9 muestra cómo se hace esa prueba.

**El orden.** Primero la red, después el equipo, al final la verificación. Si el ACS verifica antes de que el BNG suba el límite, la prueba de velocidad dará el plan viejo y el sistema creerá que falló. Y si el equipo no puede con el plan nuevo, se descubre antes de vender, no después.

*Diagrama: **Cambio de plan de 200 a 500 Mbps.** Cinco participantes: el CRM, RADIUS con el BNG, la OLT, el ACS y el equipo de la casa; el tiempo corre hacia abajo. En la fase de revisión (① y ②) el CRM le pregunta al ACS si el modelo de la casa puede con 500 Mbps. En la de red (③ a ⑤) el CRM pide el cambio, RADIUS sube el límite con un CoA al BNG y la OLT, si hace falta, amplía lo que le reserva a esa ONT. En la de equipo (⑥ y ⑦) el ACS ajusta el Wi-Fi en la próxima sesión. En la de verificación (⑧ a ⑩) el equipo mide la velocidad y el ACS le confirma al CRM que el plan quedó. Las flechas azules son de la red; las rosadas, del ACS; las grises, avisos entre sistemas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-2))

> **En la práctica.** El error más común en un cambio de plan es venderlo antes de mirar el equipo. El cliente paga 500 Mbps, la red se los entrega hasta la ONT, y su Wi-Fi de una sola banda de 2,4 GHz le muestra 90 Mbps en el celular. El reclamo llega al día siguiente. Los operadores que lo evitan hacen que el CRM consulte al ACS antes de ofrecer el plan: si el modelo no alcanza, el cambio de plan viene con un cambio de equipo. El capítulo 43 de [Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) cuenta el mismo proceso visto desde el negocio.

## Reemplazo de equipo: llevarse la configuración al equipo nuevo

Una tormenta quema la fuente del equipo de la casa 1207. El técnico llega con un equipo nuevo, y Fibra Ejemplo ya no compra la marca A para ese tipo de casa: el que trae es de la marca B. El cliente solo quiere una cosa: que su Wi-Fi se llame igual, tenga la misma clave y que la consola de su hijo siga funcionando. Si el equipo nuevo arranca con la red `MarcaB-4F2A` y la clave impresa en la etiqueta, cada dispositivo de la casa (celulares, televisores, cámaras, la impresora) habrá que conectarlo de nuevo. Para el cliente, eso es empezar de cero.

El reemplazo bien hecho tiene tres pasos que se encadenan:

1. **Las fichas primero.** El técnico escanea con su aplicación el número de serie del equipo que se lleva y el del que deja. El inventario cambia la asociación: la serie nueva queda en la casa 1207 y la vieja pasa a «en reparación». El gestor de OLT autoriza la ONT nueva en el puerto de la fibra.
2. **El equipo nuevo se presenta.** Arranca, llama al ACS con un `0 BOOTSTRAP` y el ACS, al ver una serie que el inventario ya asoció al cliente 1207, sabe de quién es.
3. **El ACS le pone la vida del anterior.** Aplica el plan del cliente y además todo lo que se fue cambiando en estos años: el nombre y la clave del Wi-Fi, la red de invitados, el puerto abierto para la consola. Si el equipo nuevo es de otra marca, la capa de perfiles del capítulo 6 traduce cada cosa a los parámetros de esa marca.

*Diagrama: **Reemplazo de un equipo dañado por uno de otra marca.** Cinco participantes: la aplicación del técnico, el inventario, el gestor de OLT, el ACS y el equipo nuevo. En la fase de fichas (① a ③) el técnico escanea las dos series, el inventario cambia la asociación y avisa al gestor de OLT, que autoriza la ONT nueva. En la de presentación (④ y ⑤) el equipo nuevo llama con un `0 BOOTSTRAP` y el ACS, después de consultar el inventario, lo reconoce como el de la casa 1207. En la de restauración (⑥ a ⑧) el ACS traduce la configuración guardada del cliente al perfil de la marca B, la escribe y la vuelve a leer para comprobarla. En ⑨ la aplicación del técnico muestra «listo» antes de que se vaya de la casa.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-3))

La pregunta clave es: **¿qué guardó el ACS del equipo anterior?** No todo se traslada igual. Lo que el operador configuró a través del ACS se puede llevar a cualquier marca. Lo que el cliente cambió por su cuenta en la página del equipo, si el ACS nunca se enteró, se pierde con la fuente quemada. Y algunas cosas no conviene copiarlas: el canal del Wi-Fi que era el mejor con el equipo viejo, con otra antena y otra potencia, puede no serlo con el nuevo.

> **Laboratorio interactivo: Reemplazo: qué se traslada y qué se pierde**
>
> El equipo de la casa 1207 era de la marca A. Elige la marca del equipo nuevo y cómo guardaba Fibra Ejemplo la configuración del cliente. La tabla muestra, para cada ajuste de esa casa, si pasa solo al equipo nuevo, si alguien tiene que rehacerlo o si se pierde. Prueba la marca C, que todavía habla el modelo de datos viejo TR-098.
>
> Las marcas, los modelos y las extensiones son de ejemplo. Los nombres de parámetros de la norma son reales; los que empiezan con `X_` son extensiones inventadas de cada fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-lab-2

## Mudanza y cambio de titular: el equipo se queda, el cliente cambia

Hay eventos en los que el equipo no cambia pero lo que lo rodea sí. Son los que más errores de datos producen, porque cada sistema se entera por un camino distinto.

**Mudanza** (*relocation*). La familia se va a otra casa y se lleva el equipo. Para el ACS es el mismo equipo, con el mismo número de serie, la misma configuración y la misma clave del Wi-Fi: la familia llega, lo enchufa y su celular se conecta solo. Lo que cambia está fuera del ACS: la fibra llega a otra caja, la ONT queda en otro puerto de otra OLT, el inventario cambia la dirección y la zona. Hay dos cosas que el ACS sí debe hacer: actualizar sus **etiquetas** (*tags*), las marcas con que agrupa a los equipos por zona, porque de ellas dependen los cambios masivos y los diagnósticos por zona; y revisar el Wi-Fi, porque los vecinos de la casa nueva usan otros canales.

**Cambio de titular** (*change of ownership*). La clienta le pasa el servicio a su hija, que vive en la misma casa. El equipo no se mueve, la fibra tampoco, pero el contrato es nuevo: otra persona, otra cuenta de facturación, a veces otro plan. Aquí aparece la privacidad. Si el titular nuevo es otra familia (por ejemplo, alguien que compró la casa con el servicio instalado), el equipo guarda cosas de los anteriores: el nombre y la clave del Wi-Fi, la lista de dispositivos conocidos, el historial de diagnósticos. Lo correcto es que el ACS le aplique una configuración limpia, con el plan del titular nuevo y una clave nueva, y que el historial del titular anterior quede separado del nuevo.

En los dos casos, la regla del capítulo 2 se cumple al pie de la letra: el cambio nace en el CRM; el inventario y el ACS se enteran después. Nunca al revés.

## Corte y reconexión por falta de pago

El capítulo 2 lo dejó claro: **el corte lo hace RADIUS, no el ACS**. Facturación marca la deuda, RADIUS le pide al BNG que cierre la sesión o la limite al portal de pago, y el equipo de la casa conserva su configuración intacta. Al pagar, RADIUS levanta la restricción y el servicio vuelve en segundos, sin nada que reconfigurar. El capítulo 44 de [Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) cuenta el proceso desde el negocio.

Entonces, ¿qué hace el ACS mientras el cliente está suspendido? Tres cosas, ninguna de ellas el corte:

- **Avisar dentro de la casa, si el operador lo decidió.** Algunos equipos permiten mostrar un aviso en su página o cambiar el comportamiento de una luz, casi siempre con parámetros propios del fabricante (las extensiones `X_…` del capítulo 5). Es un complemento: si el equipo no lo soporta, el corte funciona igual.
- **Marcar al equipo como suspendido.** Una etiqueta en el ACS evita que una campaña masiva o una actualización de firmware se ensañe con equipos que, por estar limitados, quizás no llegan al servidor de archivos. Y evita que un agente de soporte pierda tiempo diagnosticando un «no tengo Internet» que en realidad es una factura impaga.
- **No tocar nada más.** Nada de volver el equipo a fábrica ni de borrar el Wi-Fi como castigo. Si el cliente paga a las tres horas, tiene que volver a navegar como estaba.

> **Un caso real.** Un operador FTTH de la región probó, en sus inicios, a cortar el servicio desde el ACS: una orden que desactivaba la conexión de Internet del equipo. Funcionó hasta que los clientes descubrieron que, al volver el equipo a fábrica con el botón de atrás, el equipo se presentaba de nuevo, recibía su plan completo y navegaba. Además, la reconexión dependía de que el equipo llamara al ACS, y algunos clientes que ya habían pagado esperaban hasta la próxima sesión. Pasaron el corte a RADIUS y dejaron al ACS solo para el aviso en la casa. La lección es la del capítulo 2: lo que se controla en la red no se puede saltar desde la casa.

## Baja y recuperación del equipo

La clienta se va. En el CRM es una orden de baja; en el resto de los sistemas, una cadena de tareas que conviene hacer en orden:

1. **Facturación y RADIUS** cierran la cuenta: se emite la última factura y la cuenta de acceso deja de autorizar.
2. **El gestor de OLT** desautoriza la ONT en su puerto, para que ese lugar quede libre para otro cliente.
3. **El ACS** hace un último respaldo de la configuración (por si el cliente se arrepiente en una semana) y marca el equipo como «por recuperar».
4. **El inventario** abre la tarea de recuperación: el equipo es un **activo** (*asset*) del operador y está en una casa ajena.

La recuperación tiene un costo y el ACS ayuda a decidir si vale la pena. Sabe qué modelo es (un equipo de cinco años quizás no justifica una visita), cuándo llamó por última vez y en qué estado estaba. Muchos operadores piden al cliente que lo devuelva en una tienda y mandan a recogerlo solo los modelos que valen.

Cuando el equipo vuelve, se **reacondiciona** (*refurbish*):

- **Se borra.** Un `FactoryReset` elimina el Wi-Fi, la clave, los dispositivos conocidos y cualquier dato del cliente anterior. Se hace en el taller y no a distancia antes de recuperarlo: un equipo borrado en la casa pierde la configuración con la que llamaba al ACS, y con ella la única pista de si sigue encendido.
- **Se actualiza.** Se le instala el firmware vigente antes de que salga, para que no empiece su segunda vida con una falla ya corregida.
- **Se limpia su ficha.** En el ACS, el historial del cliente anterior se separa del equipo. En el inventario, vuelve a estar «disponible» con el estado «reacondicionado».

Y el ciclo se cierra: ese equipo será, quizás, el próximo `0 BOOTSTRAP` de otra casa.

## Respaldo de la configuración de cada equipo

Todo el capítulo descansa en una pieza silenciosa: el ACS sabe qué configuración tiene cada casa. Hay dos formas de saberlo, y la diferencia importa.

**Copia del archivo del fabricante.** TR-069 tiene una orden `Upload` que le pide al equipo que suba un archivo a un servidor, y uno de los tipos de archivo que define es `1 Vendor Configuration File`: el archivo de configuración completo, en el formato propio del fabricante. Para devolverlo existe la orden `Download` con el tipo `3 Vendor Configuration File`. Es rápido y lo guarda todo, incluso lo que el ACS no conoce. Pero tiene dos límites: solo sirve para el mismo modelo, y a veces para el mismo firmware; y es una caja cerrada, porque nadie puede leerla para saber qué clave tenía el Wi-Fi.

**Configuración deseada** (*desired state*). En vez de guardar el archivo, el ACS guarda una lista de lo que esa casa debe tener, escrita en el idioma del negocio: «plan 500 Mbps, Wi-Fi `Casa-1207` con tal clave, red de invitados activa, puerto 3074 abierto hacia la consola». Cada vez que un agente cambia algo a través del ACS, esa lista se actualiza. Cuando llega un equipo nuevo, de cualquier marca, la capa de perfiles traduce la lista a sus parámetros. Lo que no está en la lista, como un cambio que el cliente hizo en la página del equipo, se pierde, a menos que el ACS se haya enterado gracias a una notificación activa (capítulo 4).

*Diagrama: **Dos formas de respaldar un equipo.** En la columna de la izquierda, la copia del archivo del fabricante: una caja cerrada que se sube con `Upload` y se devuelve con `Download`, completa pero atada a una marca y un firmware. En la de la derecha, la configuración deseada: una lista legible, en el idioma del negocio, que el ACS traduce a cualquier marca. Las filas comparan qué guarda cada una, si sirve para otra marca, si se puede leer y qué se pierde; el verde marca la ventaja y el naranja, el límite. Muchos operadores usan las dos: la lista como fuente de verdad y el archivo como seguro adicional para el mismo modelo.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-4))

GenieACS, el ACS de código abierto que usamos como ejemplo del mercado, está construido sobre la segunda idea. Míralo por dentro.

### Práctica (en el navegador): Cómo declara un ACS la configuración deseada

Vas a leer cómo GenieACS describe lo que un equipo debe tener, en lugar de dar órdenes sueltas. Solo se lee: no hace falta instalar nada.

1. Abre la página de [Provisions de GenieACS](https://docs.genieacs.com/en/latest/provisions.html) (en inglés; el traductor del navegador ayuda).
2. Lee la descripción de la función `declare()` y su ejemplo, que pone como nombre del Wi-Fi el número de serie del equipo.
3. Busca la nota que dice que las operaciones que cambian el modelo de datos son **idempotentes** (*idempotent*) y que el guion se repite hasta llegar a un estado estable.
4. Mira el ejemplo de la función `clear()` y en qué evento recomienda aplicarlo.

**Qué observar:** `declare()` no dice «escribe este valor ahora», dice «este parámetro debe valer esto». El ACS compara con lo que el equipo informó y solo escribe si hay diferencia; por eso se puede aplicar mil veces sin daño, que es lo que significa idempotente. Es la configuración deseada de este capítulo. El ejemplo de `clear()` se aplica en el evento `0 BOOTSTRAP`: cuando un equipo vuelve a fábrica, lo que el ACS creía saber de él ya no vale y hay que leerlo de nuevo, justo lo que pasa en un reemplazo o un reacondicionamiento.

Con la configuración deseada, el reemplazo deja de ser una visita de una hora reconectando dispositivos y se vuelve un trámite de cinco minutos. Por eso el capítulo termina con su idea central: **cada evento del negocio dispara una acción en el equipo, y el respaldo de la configuración hace que cambiar de equipo no sea empezar de cero.**

### Pruébate

- **¿Cuáles son las cinco etapas del ciclo de vida de un equipo y qué estado aparece como pausa dentro de la operación?**
  Respuesta: Alta, operación, cambio, reemplazo y baja. La suspensión por falta de pago es una pausa que va y vuelve dentro de la operación.
- **En un cambio de plan de 200 a 500 Mbps, ¿por qué se ajusta primero la red y se verifica al final?**
  Respuesta: Porque la velocidad la limita el BNG, no el equipo. Si el ACS verifica antes de que RADIUS mande el CoA, la prueba de velocidad mide el plan viejo y el cambio parece fallido.
- **¿Por qué el ACS debe opinar antes de vender un plan más rápido?**
  Respuesta: Porque conoce el modelo y el firmware de la casa. Si el equipo no puede entregar la velocidad nueva (Wi-Fi de una banda, puertos lentos), el cambio de plan tiene que incluir un cambio de equipo.
- **En un reemplazo por un equipo de otra marca, ¿qué ajustes se pierden aunque el operador use configuración deseada?**
  Respuesta: Los que el cliente hizo por su cuenta en la página del equipo sin que el ACS se enterara, y las funciones que el modelo nuevo no tiene. El canal del Wi-Fi conviene recalcularlo en lugar de copiarlo.
- **¿Por qué el borrado de un equipo dado de baja se hace en el taller y no a distancia antes de recuperarlo?**
  Respuesta: Porque un equipo vuelto a fábrica en la casa pierde la configuración con la que llamaba al ACS, y con ella la única pista de si sigue encendido y dónde.
- **¿Qué hace el ACS durante una suspensión por falta de pago?**
  Respuesta: No corta: eso lo hace RADIUS. Puede mostrar un aviso en la casa si el equipo lo soporta, etiqueta al equipo como suspendido para excluirlo de campañas y no toca nada más, para que la reconexión sea inmediata.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se registra y se deprecia contablemente un equipo entregado en comodato?
   Pista: busca «depreciación de equipos en comodato» y «CPE capitalization telecom».
2. ¿Qué norma internacional se usa para borrar de forma segura los datos de un dispositivo antes de reutilizarlo?
   Pista: busca «NIST SP 800-88 media sanitization».
3. ¿Qué es la portabilidad numérica y qué pasa con la línea de voz del equipo cuando el cliente se lleva su número a otro operador?
4. ¿Cómo calcula un operador si le conviene recuperar un equipo de una baja o darlo por perdido?
   Pista: busca «CPE recovery cost reverse logistics telecom».
5. ¿Qué ley de protección de datos personales rige en tu país y qué dice sobre los datos que un operador guarda de un cliente que se dio de baja?
   Pista: busca la ley de tu país y el «derecho de supresión».

### Para saber más

- [Cambio de plan, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) · lectura
- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [GenieACS: Provisions (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [TR-069: CPE WAN Management Protocol, con las órdenes Upload y Download (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma

---

# Diagnósticos remotos: el ACS en la llamada de soporte

*«El internet está lento» es la frase que más se oye en un operador. Este capítulo muestra qué mide el equipo de la casa por sí mismo, qué pruebas corre por orden del ACS y cómo se convierte todo eso en una pantalla que le permite al agente decidir sin enviar a nadie.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html.

Son las ocho de la noche de un jueves en la mesa de ayuda de Fibra Ejemplo. Entra una llamada y el agente ya sabe lo que va a oír antes de que el cliente hable: «el internet está lento». Lo dicen el estudiante que no puede entrar a su clase en línea, la señora cuya serie se queda cargando y el señor que pagó 500 Mbps y ve 40 en su celular.

Detrás de esa misma frase hay problemas muy distintos. Algunos están en la casa y se arreglan en dos minutos; otros están en la fibra y piden un técnico; otros están en la red y le tocan al centro de operaciones, no al cliente. El agente tiene unos pocos minutos para saber cuál es. Sin datos, adivina: pide reiniciar, pide desconectar cables, agenda una visita «por las dudas». Con un ACS, mide.

Este capítulo trata de esa medición: qué sabe el equipo de la casa sobre sí mismo, qué pruebas puede correr cuando el ACS se lo pide, por qué esas pruebas valen más que la del celular del cliente y cómo se resume todo en una pantalla que cualquier agente entiende.

## La llamada típica: «el internet está lento» y sus cuatro causas

> **Imagínalo así.** Piensa en un médico de cabecera que recibe a un paciente que dice «me siento mal». Antes de opinar, toma la temperatura, la presión y escucha el pecho. Esas mediciones no le dicen todo, pero le dicen dónde buscar y, sobre todo, dónde no. Y si tuviera un termómetro dentro de la casa del paciente, que le mandara los datos cuando él lo pide, podría hacer buena parte de la consulta por teléfono.

El equipo de la casa es ese termómetro. Y lo primero que el agente tiene que aprender es que «lento» casi siempre cae en una de cuatro causas, cada una en un tramo distinto del camino:

1. **El Wi-Fi.** Es la causa más común. El celular está lejos del equipo, detrás de dos paredes, en la banda de 2,4 GHz que comparte con los doce vecinos del edificio. La conexión de la casa está bien; el último tramo, por el aire, no.
2. **El dispositivo del cliente.** Un celular de hace siete años, una computadora llena de programas o un televisor viejo no pueden recibir más de cierta velocidad, aunque la red se la entregue.
3. **La línea.** La fibra llega con poca luz por un conector sucio o un cable doblado, o el equipo se reinicia solo por una falla. Aquí sí puede hacer falta un técnico.
4. **La red o el destino.** La red del operador está congestionada en esa zona a esa hora, o el sitio que el cliente quiere ver está lento. No es de la casa, y mandar un técnico no sirve de nada.

La primera tarea del diagnóstico es partir el camino en tramos y medir cada uno.

*Diagrama: **Dónde mide cada prueba.** Arriba, el camino de los datos en tres franjas: la casa (el celular, el Wi-Fi y el equipo), la red del operador (la fibra, la OLT, la red y un servidor de pruebas propio) e Internet (el sitio que el cliente quiere ver). Debajo, una barra por prueba muestra qué tramo cubre. La prueba desde el celular cubre todo y por eso no sabe dónde está el problema. La prueba desde el equipo empieza en el equipo y termina en el servidor del operador: deja fuera el Wi-Fi y el dispositivo. La lectura de la potencia óptica cubre solo la fibra. La lista de dispositivos conectados y su señal cubre solo el Wi-Fi. Combinadas, señalan el tramo culpable.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-diagrama-1))

## Lo que el equipo puede medir por sí mismo

Antes de pedirle ninguna prueba, el equipo ya sabe mucho sobre su propio estado. Todo eso vive en el árbol TR-181 del capítulo 5, y el ACS lo lee con un `GetParameterValues` del capítulo 4. Estos son los datos que más usa un diagnóstico:

| Qué se quiere saber | Dónde está en TR-181 | Cómo se lee |
|---|---|---|
| ¿Tiene conexión a Internet? | `Device.IP.Interface.1.Status` | `Up` es conectado; cualquier otra cosa, no |
| ¿Cuánta luz le llega por la fibra? | `Device.Optical.Interface.1.OpticalSignalLevel` | En milésimas de dBm: `-21500` es −21,5 dBm |
| ¿Cuánto lleva encendido? | `Device.DeviceInfo.UpTime` | En segundos: `420` es que se reinició hace 7 minutos |
| ¿Está sobrecargado? | `Device.DeviceInfo.ProcessStatus.CPUUsage` | Porcentaje de uso del procesador |
| ¿Quién está conectado y con qué señal? | `Device.WiFi.AccessPoint.{i}.AssociatedDevice.{i}.SignalStrength` | En dBm: más cerca de cero es mejor; −50 es excelente, −80 es muy débil |

La potencia óptica merece un comentario. La ONT de una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabit) de clase B+ funciona con una luz recibida entre −8 y −27 dBm. Por debajo de −27 empieza a perder datos y a caerse; muy cerca de ese límite, cualquier curva del cable la empuja afuera. Es el número que más rápido separa «problema de la casa» de «problema de la fibra». También se puede leer desde la OLT, como vimos en el capítulo 2; leerla desde el ACS le ahorra al agente cambiar de herramienta.

Hay datos que el equipo no guarda como parámetro pero que el ACS reconstruye. Los **reinicios** son el mejor ejemplo: cada vez que el equipo arranca, su `Inform` trae el evento `1 BOOT`, y el ACS los cuenta. Un equipo con seis `1 BOOT` en un día tiene un problema: una fuente que falla, un firmware con un error o un corte de luz en la casa. El tiempo encendido de ese momento no lo muestra; la historia, sí.

## Pruebas a pedido: ping, traceroute y velocidad desde el equipo (TR-143)

Leer el estado es mirar. A veces hace falta más: pedirle al equipo que haga algo y cuente qué pasó. TR-181 define varias pruebas que el equipo sabe correr:

- **Ping** (`Device.IP.Diagnostics.IPPing`): el equipo manda unos cuantos mensajes cortos a una dirección y mide cuántos vuelven y cuánto tardan. Responde «¿llego?» y «¿con cuánta demora?», la **latencia** (*latency*).
- ***Traceroute*** (`Device.IP.Diagnostics.TraceRoute`, trazado de ruta): el equipo descubre por qué routers pasan sus datos hasta un destino y cuánto tarda cada salto. Sirve para ver dónde empieza la demora.
- **Prueba de velocidad de bajada y de subida** (`Device.IP.Diagnostics.DownloadDiagnostics` y `UploadDiagnostics`): el equipo descarga o sube un archivo a un servidor y mide cuántos bytes pasaron y en cuánto tiempo. Estas pruebas las define la norma **TR-143** del Broadband Forum, dedicada a medir el rendimiento del servicio desde el propio equipo.

Todas siguen el mismo baile, y conviene verlo porque explica por qué una prueba «tarda»:

*Diagrama: **Una prueba de velocidad pedida por el ACS (TR-143).** Cuatro participantes: el agente, el ACS, el equipo de la casa y el servidor de pruebas del operador; el tiempo corre hacia abajo. En la primera sesión (① a ④) el agente pide la prueba, el ACS despierta al equipo como en el capítulo 3, le escribe la dirección del archivo y pone `DiagnosticsState` en `Requested`, y la sesión se cierra. En la medición (⑤ y ⑥) el equipo, ya solo, descarga el archivo del servidor y anota los tiempos. En la segunda sesión (⑦ a ⑩) el equipo llama con el evento `8 DIAGNOSTICS COMPLETE`, el ACS lee los resultados y le muestra al agente la velocidad. Las flechas rosadas son TR-069; las naranjas, el tráfico de la prueba, que no pasa por el ACS.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-diagrama-2))

El detalle importante está en el medio: **el equipo no corre la prueba mientras habla con el ACS**. Primero recibe la orden, la sesión termina, el equipo mide con la línea libre y, cuando acaba, abre una sesión nueva para avisar con el evento `8 DIAGNOSTICS COMPLETE`. Por eso una prueba de velocidad tarda entre veinte segundos y un minuto desde que el agente aprieta el botón.

Los resultados de una prueba de bajada son tiempos y bytes, y la velocidad sale de una cuenta. El equipo informa, entre otros:

- `BOMTime` (*Beginning of Measurement*, comienzo de la medición) y `EOMTime` (*End of Measurement*, fin de la medición), con precisión de microsegundos;
- `TestBytesReceived`, los bytes de la prueba que recibió entre esos dos momentos;
- `TotalBytesReceived`, todos los bytes que pasaron por la interfaz en ese lapso, de la prueba y de cualquier otra cosa.

Si `TestBytesReceived` es 600.000.000 bytes y entre `BOMTime` y `EOMTime` pasaron 10 segundos, la velocidad es 600.000.000 × 8 / 10 = 480.000.000 bits por segundo: 480 Mbps. Y si `TotalBytesReceived` es mucho mayor que `TestBytesReceived`, alguien en la casa estaba usando la conexión al mismo tiempo, una película o una descarga, y la prueba salió más baja por eso, no por la red. Las versiones nuevas de la norma permiten además usar varias conexiones a la vez con `NumberOfConnections`, porque en planes rápidos una sola conexión no alcanza a llenar la línea.

En TR-369 (USP), el sucesor de TR-069 que verás en el capítulo 16, estas mismas pruebas se piden como comandos, por ejemplo `Device.IP.Diagnostics.IPPing()`, y el resultado llega en un solo mensaje sin esperar una sesión nueva. Los parámetros son los mismos.

## Por qué la prueba desde el equipo vale más que la del celular del cliente

Cuando el cliente dice «hice una prueba de velocidad y me dio 40», mide algo real: lo que él vive. Pero esa cifra mezcla cuatro tramos (su dispositivo, el Wi-Fi, la red del operador e Internet hasta un servidor que puede estar en otro país) y no dice cuál de ellos frena. La prueba desde el equipo corta el camino en un punto fijo:

- **Deja fuera el Wi-Fi y el dispositivo.** Si desde el equipo se miden 480 Mbps y en el celular 40, los 440 que faltan se pierden dentro de la casa.
- **Usa un servidor del operador.** El servidor de pruebas está dentro de la red de Fibra Ejemplo. La prueba mide lo que el operador vende, de la casa a su red, y no la congestión de un cable submarino.
- **Es repetible.** El mismo equipo, el mismo servidor, la misma prueba, a cualquier hora. Se puede comparar el lunes con el jueves y esta casa con la del vecino.

Tiene también sus límites, y conviene conocerlos para no engañarse. Un equipo barato puede no tener procesador suficiente para medir 1 Gbps y dar menos de lo que la línea entrega. Y la prueba compite con el tráfico de la casa, que por eso se mira con `TotalBytesReceived`.

Compara tú las dos mediciones y mira dónde se pierde la velocidad.

> **Laboratorio interactivo: Prueba de velocidad en dos puntos**
>
> Elige el plan, la banda del Wi-Fi, el celular del cliente, a cuántas paredes está del equipo y cuánta congestión tiene la red de la zona. Las barras comparan el plan, lo que mide el equipo (TR-143) y lo que mide el celular. La lectura dice cuánto se pierde en la red y cuánto dentro de la casa.
>
> Modelo simplificado: la señal baja con la distancia y unos 4 dB por pared en 2,4 GHz y 7 dB en 5 GHz; la velocidad útil del Wi-Fi es cerca del 60 % de la velocidad del enlace. Sirve para ver la forma del problema, no para predecir una casa real.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-lab-2

Haz tú la misma comparación en tu casa: tu celular o tu computadora hacen de «prueba del cliente», en dos lugares distintos.

### Práctica (en el navegador): Tu propia prueba en dos puntos

Vas a medir la velocidad cerca y lejos de tu router con una prueba pública y gratuita. Solo se mide: no cambies nada en el router.

1. Con el celular o la computadora a un metro del router, abre [speed.cloudflare.com](https://speed.cloudflare.com/) y espera a que termine. Anota la velocidad de bajada, la de subida y la latencia.
2. Vete a la habitación más lejana de la casa, detrás de dos o tres paredes, y repite la prueba.
3. Si tu red tiene dos nombres (uno con «5G» o «5GHz» al final), repite las dos mediciones conectado a cada uno.

**Qué observar:** la diferencia entre la prueba cerca y la prueba lejos se pierde en el Wi-Fi, porque la línea es la misma. Es la misma cuenta que hace el agente cuando compara la prueba del equipo con la del celular del cliente. En la banda de 5 GHz la velocidad cerca del router suele ser mayor, y lejos suele caer más rápido. Los números cambian con el plan, el equipo y la hora.

Y con un comando, puedes partir el camino en dos tramos tú mismo:

### Práctica (en la terminal): Ping a tu router y ping a Internet

Vas a medir la latencia hasta tu equipo, que es el tramo de tu casa, y hasta un servidor en Internet, que suma la red del operador. Antes, busca la dirección de tu puerta de enlace como en la primera práctica del capítulo 1 (suele ser `192.168.1.1` o `192.168.0.1`) y cámbiala en el comando si es otra.

```
# Windows
ping -n 10 192.168.1.1
ping -n 10 1.1.1.1

# macOS y Linux
ping -c 10 192.168.1.1
ping -c 10 1.1.1.1
```

1. Anota el tiempo promedio de cada uno (en Windows, «Media»; en macOS y Linux, el segundo número de la línea `min/avg/max`).
2. Repite los dos comandos conectado por Wi-Fi lejos del router y, si puedes, con un cable.
3. Fíjate si alguna respuesta se pierde («tiempo de espera agotado» o *timeout*).

**Qué observar:** por cable, el ping al router suele dar 1 ms o menos; por Wi-Fi, unos pocos milisegundos, y bastante más si estás lejos. El ping a `1.1.1.1` suma el tramo del operador y de Internet. Si el ping al router ya es alto o pierde respuestas, el problema está en tu casa y no en la red: es la primera pregunta de cualquier guion de diagnóstico.

## La pantalla del agente: pocos datos, en lenguaje de cliente

El ACS sabe cientos de cosas de cada equipo. Mostrarlas todas sería un error: el agente de primer nivel no es ingeniero, tiene a un cliente impaciente al teléfono y necesita decidir en minutos. La pantalla que funciona tiene tres rasgos:

- **Pocos datos.** Seis u ocho indicadores, no ochenta: en línea o no, la luz de la fibra, reinicios recientes, dispositivos conectados y cuántos con señal débil, la última prueba de velocidad, el firmware.
- **Semáforos.** Cada indicador en verde, amarillo o rojo, con el umbral ya decidido por ingeniería. El agente no tiene que saber que −27,5 dBm es malo: lo ve en rojo.
- **Lenguaje de cliente.** No «`SignalStrength` −79 dBm», sino «el televisor del cuarto tiene señal débil». Así el agente puede leerle la frase al cliente tal cual.

Detrás del semáforo están los números del árbol TR-181, para el soporte de segundo nivel que los necesite. Pero la primera pantalla no los muestra.

## Guiones de diagnóstico: del síntoma a la acción

Un **guion de diagnóstico** (*troubleshooting script*) es el camino que sigue el agente para pasar del síntoma a la acción sin saltarse pasos. Se escribe una vez, con ingeniería y con los agentes más experimentados, y se mejora con cada caso que sale mal. El orden importa: primero lo barato y lo que descarta más causas.

*Diagrama: **El guion de «el internet está lento».** Se lee de arriba hacia abajo; cada óvalo rosado es una pregunta que se responde con un dato del ACS, sin pedirle nada al cliente. La primera es si el equipo está en línea; la segunda, si la luz de la fibra está en rango; la tercera, si la prueba de velocidad desde el equipo da el plan. Si da el plan, el problema está dentro de la casa y el guion sigue por la izquierda: señal de los dispositivos y canal del Wi-Fi. Si no lo da, sigue por la derecha: ¿le pasa a los vecinos? En verde, lo que se resuelve en la llamada; en naranja, lo que pide un técnico; en azul, lo que pasa al centro de operaciones.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-diagrama-3))

La pregunta más cara del guion es **cuándo escalar a campo**. Una visita cuesta mucho, como vimos en el capítulo 1, y una visita inútil cuesta el doble porque el cliente queda igual y enojado. Las razones buenas para mandar un técnico son pocas y medibles: la fibra fuera de rango o sin luz, un equipo que se reinicia solo aun con el firmware vigente, un equipo dañado, o un Wi-Fi que no llega aunque el equipo esté bien ubicado y configurado. En todos los casos, el técnico sale con el diagnóstico escrito en la orden de trabajo.

Ahora atiende tú la llamada.

> **Laboratorio interactivo: Atiende la llamada: «el internet está lento»**
>
> Elige un cliente (o uno al azar) y usa las herramientas del ACS: cada una tarda unos segundos y suma un renglón a tu pantalla, con su semáforo. Cuando creas saber la causa, decide: ¿es el Wi-Fi, el dispositivo, la línea o la red? Intenta acertar en menos de dos minutos y sin mandar técnicos de más.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-lab-1

## Lo que dicen los diagnósticos a escala: el problema es de una zona

Un diagnóstico mirado solo habla de una casa. Mil diagnósticos mirados juntos hablan de la red. Si en una tarde llegan seis llamadas de «lento» y las seis casas cuelgan del mismo puerto de la misma OLT, y además sus equipos marcan una luz de la fibra que bajó 4 dB desde ayer, el problema no está en ninguna de las seis casas: está en el tramo de fibra o en el **splitter** (divisor óptico) que comparten. Mandar seis técnicos a seis casas sería perder seis visitas.

*Diagrama: **Una zona, no una casa.** Un puerto de la OLT reparte la fibra con un splitter 1:2 en dos ramas, A y B, de ocho casas cada una. Cada círculo es un equipo, con la luz que le llega según el ACS: verde dentro de rango, naranja cerca del límite, rojo por debajo de −27 dBm. Arriba, ayer: todos en verde. Abajo, hoy: las ocho casas de la rama B bajaron juntas, y solo ellas; el teléfono marca las que llamaron. Que bajen juntas las del mismo tramo apunta al tramo compartido, no a las casas. Seis de ellas llamaron; las otras dos todavía no lo notan.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html#09-diagrama-4))

Por eso el ACS no es solo una herramienta de la llamada: es una fuente de datos para el **NOC** (*Network Operations Center*, centro de operaciones de red). Cuando el guion llega a «¿le pasa a los vecinos?», la respuesta sale de agrupar los equipos por OLT, puerto y zona, con las etiquetas que el inventario y el ACS mantienen al día (capítulo 8). Si le pasa a muchos, el agente no agenda visitas: abre o se suma a un **incidente masivo** (*major incident*) y le da al cliente un mensaje honesto, «estamos trabajando en una falla de tu zona».

> **Un caso real.** En un operador FTTH de la región, la mesa de ayuda empezó a cruzar cada llamada con el puerto de la OLT del cliente. En la primera semana encontraron algo que nadie había buscado: buena parte de las visitas por «internet lento» de un barrio salían a casas de la misma rama de fibra, donde un empalme se degradaba con la humedad. Una sola reparación en la calle resolvió reclamos que se venían atendiendo uno por uno, con técnicos que cambiaban equipos sanos. La lección: el patrón aparece cuando se miran los diagnósticos juntos, y el ACS tiene los datos para verlo. El capítulo 11 lleva esa idea más lejos, con equipos que reportan solos cada pocos minutos.

El capítulo 42 de [Cómo funciona un telco](https://aaramirez.github.io/telco/42-no-tengo-internet.html) recorre el reclamo de «no tengo Internet» de punta a punta, con todos los sistemas del operador. Aquí nos quedamos con la regla de este capítulo: **medir desde el equipo antes de opinar, y mostrarle al agente solo lo que necesita para decidir.**

### Pruébate

- **¿Cuáles son las cuatro causas más comunes de «el internet está lento»?**
  Respuesta: El Wi-Fi, el dispositivo del cliente, la línea (fibra o equipo) y la red del operador o el sitio de destino.
- **Un equipo GPON de clase B+ informa `OpticalSignalLevel` = −28400. ¿Qué significa y qué se hace?**
  Respuesta: −28,4 dBm, por debajo del límite de −27 dBm: llega poca luz por la fibra. Es un problema de la línea; si no le pasa a los vecinos del mismo puerto, se manda un técnico con ese dato en la orden.
- **¿Por qué una prueba de velocidad pedida por el ACS tarda casi un minuto?**
  Respuesta: Porque el equipo no mide durante la sesión: recibe la orden, la sesión termina, mide con la línea libre y abre una sesión nueva con el evento `8 DIAGNOSTICS COMPLETE` para que el ACS lea los resultados.
- **Una prueba TR-143 recibió 300.000.000 bytes de prueba en 5 segundos. ¿Qué velocidad midió?**
  Respuesta: 300.000.000 × 8 / 5 = 480.000.000 bits por segundo, es decir, 480 Mbps.
- **El equipo mide 480 Mbps y el celular del cliente, 45. ¿Dónde está el problema?**
  Respuesta: Dentro de la casa: en el Wi-Fi o en el dispositivo. La red entrega el plan hasta el equipo.
- **Seis clientes del mismo puerto de la OLT llaman por lentitud y sus equipos muestran una caída de luz igual. ¿Qué hace el agente?**
  Respuesta: No agenda seis visitas: escala al NOC un incidente de zona, porque el problema está en el tramo de fibra o el splitter que comparten.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el protocolo ICMP y por qué algunos servidores y routers no responden al ping?
   Pista: busca «ICMP echo request» y «ICMP rate limiting».
2. ¿Por qué una sola conexión TCP a veces no alcanza a llenar una línea rápida, y qué tiene que ver la ventana de TCP?
   Pista: busca «TCP window size bandwidth-delay product».
3. ¿Qué es el *bufferbloat* y por qué una prueba de velocidad puede dar bien mientras las videollamadas se cortan?
   Pista: busca «bufferbloat latency under load».
4. ¿Qué es un dBm y por qué la luz de la fibra y la señal del Wi-Fi se miden en una escala logarítmica?
   Pista: busca «dBm decibel milliwatt».
5. ¿Cómo funciona la prueba `UDPEchoConfig` de TR-143 y para qué sirve medir con UDP en lugar de descargar un archivo?
   Pista: busca «TR-143 UDP echo».

### Para saber más

- [TR-143: Enabling Network Throughput Performance Tests and Statistical Monitoring (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-143-1-1-0.pdf) · norma
- [Modelo de datos TR-181 en línea (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) · referencia
- [No tengo Internet, capítulo 42 de Cómo funciona un telco](https://aaramirez.github.io/telco/42-no-tengo-internet.html) · lectura

---

# El Wi-Fi de la casa, gestionado desde el operador

*La mayoría de los «internet lento» no están en la red sino en el aire de la casa. Este capítulo explica bandas, canales e interferencia en palabras simples, muestra qué ve y qué ajusta el ACS del Wi-Fi de cada cliente y cómo el Wi-Fi se vuelve un producto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html.

En el capítulo 9, el agente de Fibra Ejemplo aprendió a medir desde el equipo antes de opinar. Si llevara la cuenta de sus llamadas durante un mes, vería algo que se repite en casi todos los operadores: en una buena parte de los «internet lento», la prueba desde el equipo da el plan completo. La fibra está bien, la red está bien, el equipo está bien. Lo que anda mal está en los últimos diez metros: el aire de la casa.

Para el cliente no hay diferencia. Él no contrató «fibra hasta la ONT», contrató «internet en mi casa», y su casa incluye el cuarto del fondo, el patio y el televisor del segundo piso. Por eso los operadores dejaron de ver el Wi-Fi como «problema del cliente» y empezaron a gestionarlo como parte del servicio: medirlo, ajustarlo a distancia y, cada vez más, venderlo.

Este capítulo explica lo justo de radio para entender el problema, y después muestra qué parte del Wi-Fi ve el ACS, qué parte puede cambiar y hasta dónde llega.

## Por qué el Wi-Fi es el reclamo número uno

> **Imagínalo así.** Piensa en una conversación en una fiesta. Si estás cerca de la otra persona, la oyes bien. Si te alejas, cuesta. Si hay una puerta cerrada en el medio, cuesta más. Y si en la misma sala hay otros cinco grupos hablando, aunque estés cerca, tienes que repetir cada frase. Puedes hablar más fuerte, acercarte o irte a otra sala más tranquila. El Wi-Fi tiene exactamente esos problemas y esas soluciones.

El **Wi-Fi** es el nombre comercial de las redes inalámbricas que siguen la familia de normas IEEE 802.11. Su señal es radio, y la radio sufre tres enemigos dentro de una casa:

- **Las paredes y la distancia.** Cada metro y cada pared le quitan fuerza a la señal. Una pared de ladrillo o de concreto se come mucho más que una de yeso, y un piso de losa, más todavía. Un equipo en una esquina de la casa deja sin servicio la esquina opuesta.
- **Los vecinos.** En un edificio, el Wi-Fi de cada departamento se oye en los de al lado. Si dos redes usan el mismo pedazo del aire, se turnan para hablar y las dos andan más lentas.
- **Los equipos viejos.** Un celular o una computadora con una tarjeta de Wi-Fi antigua habla más despacio y, mientras habla, ocupa el aire que podrían usar los demás.

A eso se suma que el equipo del operador muchas veces queda donde llegó la fibra, que casi nunca es el centro de la casa, sino la pared del frente, junto a la puerta o detrás del televisor.

## Bandas de 2,4, 5 y 6 GHz, canales e interferencia

El Wi-Fi usa tres porciones del espectro de radio, llamadas **bandas** (*bands*). Cada una se nombra por su frecuencia, medida en gigahercios (GHz):

- **2,4 GHz**: llega más lejos y atraviesa mejor las paredes, pero es angosta y está muy llena. Además del Wi-Fi de todos los vecinos, la usan el Bluetooth y los hornos de microondas.
- **5 GHz**: mucho más ancha, con más espacio y más velocidad, pero llega menos lejos y sufre más con las paredes. Algunos de sus canales tienen que cederle el lugar a los radares, y el equipo los abandona si detecta uno.
- **6 GHz**: la más nueva, muy ancha y casi vacía, para equipos Wi-Fi 6E y Wi-Fi 7. Llega todavía menos lejos, y cada país decide si la permite y cuánto de ella.

Dentro de cada banda, el aire se reparte en **canales** (*channels*), como carriles de una autopista. Un canal normal ocupa 20 MHz (megahercios). En 2,4 GHz los canales están numerados del 1 al 13, pero están tan juntos que se pisan unos con otros: solo el 1, el 6 y el 11 no se tocan entre sí. En 5 GHz hay muchos más canales y no se pisan, y además se pueden juntar de a dos, cuatro u ocho para formar un **canal ancho** (*wide channel*) de 40, 80 o 160 MHz: más ancho es más rápido, pero ocupa más aire y choca más fácil con los vecinos.

*Diagrama: **Las bandas y sus canales.** Arriba, la banda de 2,4 GHz: cada arco es un canal de 20 MHz, numerado del 1 al 13. Los arcos se pisan entre sí, y solo el 1, el 6 y el 11 (en color) no se tocan. Al medio, la banda de 5 GHz, dibujada a otra escala: los canales de 20 MHz son rectángulos que no se pisan, y debajo se ve cómo se agrupan de a cuatro en canales de 80 MHz; los rayados son los que deben ceder ante un radar. Abajo, las tres bandas a la misma escala, para que se vea cuánto aire tiene cada una: la de 6 GHz es más ancha que las otras dos juntas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html#10-diagrama-1))

La **interferencia** (*interference*) es la otra conversación de la fiesta. El Wi-Fi tiene una regla de cortesía: antes de hablar, escucha, y si alguien más está usando el canal, espera. Si tu red y la del vecino comparten canal, se turnan, y cada una tiene la mitad del tiempo. Si están en canales que se pisan parcialmente, es peor: no se reconocen como red, solo como ruido, y los paquetes se dañan y hay que repetirlos. Por eso, en 2,4 GHz, un vecino en el canal 3 molesta a la vez a los que están en el 1 y en el 6.

La fuerza de la señal que recibe un dispositivo se mide en **dBm** (decibelios referidos a un milivatio), una escala en números negativos donde más cerca de cero es mejor. Como regla práctica: −50 dBm es excelente, −67 alcanza para video, −75 es débil y por debajo de −80 la conexión se corta.

Mueve tú el equipo dentro de una casa y mira lo que pasa.

> **Laboratorio interactivo: Plano de la casa**
>
> Arrastra el router (o elige su lugar en la lista), cambia de banda y de canal, y agrega un punto de malla. El color de cada lugar de la casa es la velocidad que tendría un celular ahí; la tabla dice la señal y la velocidad de cada habitación. El vecino del departamento de al lado usa el canal 6 en 2,4 GHz y el 36 en 5 GHz: prueba a ponerte en su canal.
>
> Modelo simplificado: la señal cae con la distancia y unos 7 dB por pared de ladrillo en 2,4 GHz y 14 dB en 5 GHz; el vecino está detrás de la pared izquierda. El punto de malla se une al router por Wi-Fi y entrega como mucho lo que recibe. Sirve para ver la forma del problema, no para planificar una casa real.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html#10-lab-1

## Lo que el ACS ve: equipos conectados, señal y redes vecinas

Todo el Wi-Fi del equipo vive bajo `Device.WiFi` en el árbol TR-181 (capítulo 5), organizado en tres capas que conviene distinguir:

- **`Device.WiFi.Radio.{i}`**: cada radio física del equipo, una por banda. Ahí están la banda (`OperatingFrequencyBand`), el canal (`Channel`), el ancho de canal (`OperatingChannelBandwidth`) y la potencia (`TransmitPower`).
- **`Device.WiFi.SSID.{i}`**: cada red con nombre. El **SSID** (*Service Set Identifier*, identificador del conjunto de servicio) es el nombre de la red que ves en el celular, como `Casa-1203`. Una misma radio puede tener varios: la red principal y la de invitados.
- **`Device.WiFi.AccessPoint.{i}`**: el **punto de acceso** (*access point*) de cada SSID, con su seguridad y su clave, y debajo de él la tabla `AssociatedDevice.{i}`, una fila por dispositivo conectado.

*Diagrama: **El Wi-Fi en el árbol TR-181: lo que el ACS ve y lo que ajusta.** De izquierda a derecha, las tres capas de `Device.WiFi`: dos radios (2,4 y 5 GHz), los SSID que cuelgan de cada radio (la red principal en las dos bandas y la de invitados) y el punto de acceso de cada SSID, con sus dispositivos conectados. Abajo, el diagnóstico de redes vecinas. Los parámetros en rosado son los que el ACS escribe (canal, ancho, potencia, nombre y clave); los grises son los que solo lee (señal, ruido, reintentos, velocidad de cada dispositivo y lo que encontró el escaneo de vecinos).* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html#10-diagrama-2))

Por cada dispositivo conectado, el equipo informa datos que valen oro para soporte:

- `MACAddress`: la dirección física del dispositivo, que permite reconocerlo de una llamada a otra.
- `SignalStrength`: con cuánta fuerza llega su señal al equipo, en dBm.
- `Noise`: el ruido de fondo en ese canal, también en dBm. La distancia entre señal y ruido es lo que de verdad decide la velocidad.
- `Retransmissions`: de los últimos 100 paquetes enviados a ese dispositivo, cuántos hubo que repetir. Muchos reintentos con buena señal son la huella de la interferencia.
- `LastDataDownlinkRate`: a qué velocidad le habló el equipo la última vez, en kbps.

Y para ver a los vecinos, el equipo sabe hacer un escaneo: `Device.WiFi.NeighboringWiFiDiagnostic`. Funciona con el mismo baile de las pruebas del capítulo 9: el ACS pone `DiagnosticsState` en `Requested`, el equipo escucha el aire durante unos segundos y avisa con `8 DIAGNOSTICS COMPLETE`, y el ACS lee la tabla `Result.{i}`, con el SSID, el canal, la banda, el ancho y la señal de cada red que el equipo oyó. Es la foto del vecindario desde el lugar exacto donde está el equipo.

Tu propia computadora puede tomar esa misma foto.

### Práctica (en la terminal): Lo que tu dispositivo ve del Wi-Fi

Vas a ver la banda, el canal y la señal de tu conexión, y las redes de tus vecinos, desde la computadora. Solo se lee: no cambia nada.

```
# Windows
netsh wlan show interfaces
netsh wlan show networks mode=bssid

# macOS
system_profiler SPAirPortDataType

# Linux
nmcli -f IN-USE,SSID,CHAN,FREQ,SIGNAL dev wifi list
```

1. En tu conexión, anota la banda, el canal y la señal. Windows da la señal en porcentaje y además el `Rssi` en dBm; macOS da «Signal / Noise» en dBm; `nmcli` da un porcentaje.
2. En la lista de redes vecinas, cuenta cuántas están en tu mismo canal y cuántas en canales cercanos (en 2,4 GHz, a menos de cinco números del tuyo).
3. Repite el primer comando desde la habitación más lejana del router y compara la señal.

**Qué observar:** es la misma información que el ACS lee del equipo en `AssociatedDevice` y en `NeighboringWiFiDiagnostic`, pero vista desde tu dispositivo y no desde el router. Si muchas redes comparten tu canal en 2,4 GHz, ahí está la fiesta ruidosa de la analogía. En Windows 11, la lista de redes vecinas puede pedir que actives el permiso de ubicación; en macOS recientes, los nombres de las redes pueden aparecer ocultos por la misma razón.

## Lo que el ACS ajusta: canal, ancho, potencia y separación de bandas

Con lo que ve, el ACS puede cambiar cuatro cosas, todas con un `SetParameterValues`:

- **El canal.** `Channel` fija un canal; `AutoChannelEnable` en `true` le pide al equipo que elija solo. La elección automática del equipo a veces es buena y a veces se queda pegada en un canal que fue bueno a las tres de la mañana. Muchos operadores combinan las dos: dejan el automático, y cuando un cliente llama, soporte mira la foto de los vecinos y fija un canal.
- **El ancho de canal.** `OperatingChannelBandwidth` en `20MHz`, `40MHz`, `80MHz` o `160MHz`. En un edificio lleno, bajar de 80 a 40 MHz en 5 GHz puede dar más velocidad real, porque el canal choca con menos vecinos.
- **La potencia.** `TransmitPower`, en porcentaje de la potencia máxima (`-1` es automática). Más potencia no siempre es mejor: un equipo que grita llega lejos, pero el celular le contesta con su potencia, que es menor, y la conversación sigue siendo de un solo lado.
- **La separación de bandas** (*band steering*). Si la red se llama igual en 2,4 y 5 GHz, el equipo puede empujar a cada dispositivo hacia la banda que más le conviene: los cercanos y modernos a 5 GHz, los lejanos o viejos a 2,4. La norma no tiene un parámetro único para esto: suele ser una extensión `X_…` del fabricante (capítulo 6) o parte de una red de malla.

Hay una precaución que todo agente aprende rápido: **cambiar el canal desconecta a todos los dispositivos por unos segundos**. Mientras el cliente está al teléfono y de acuerdo, no hay problema. Hacerlo a ciegas a mitad de una videollamada genera otro reclamo. Los cambios que no son urgentes se programan para la madrugada.

> **Laboratorio interactivo: Vecinos ruidosos**
>
> Estas son las redes vecinas que informó el escaneo del equipo de la casa 1203 (`NeighboringWiFiDiagnostic`). Elige la banda, el canal y el ancho de tu red, y mira en el espectro con quién se pisa. La lectura dice cuánta interferencia hay y cuánta velocidad se gana o se pierde. Al final, aprieta «Que elija el ACS» y compara con tu elección.
>
> Las redes vecinas son inventadas. El cálculo suma la señal de cada vecina que comparte parte de tu canal, pesada por cuánto se pisan; es una simplificación de lo que hacen los equipos al elegir canal.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html#10-lab-2

> **En la práctica.** El cambio de canal a distancia es de las acciones más comunes de un agente de primer nivel, y también de las más fáciles de hacer mal. La receta que usan muchos operadores es corta: mirar la foto de vecinos, elegir en 2,4 GHz solo entre el 1, el 6 y el 11, preferir en 5 GHz un canal sin vecinos fuertes aunque haya que bajar a 40 MHz, avisar al cliente de que el Wi-Fi se cortará unos segundos y, al final, volver a leer la señal y los reintentos del dispositivo que tenía el problema.

## Mallas y repetidores (Wi-Fi EasyMesh) gestionados por el operador

Cuando la casa es grande o tiene losas y paredes gruesas, no hay canal que alcance: hace falta otro punto de Wi-Fi. Hay dos maneras de agregarlo:

- **El repetidor** (*repeater* o *extender*): un aparato que escucha la red del router y la vuelve a transmitir. Es barato, pero tiene dos defectos: suele crear una segunda red con otro nombre, y al usar la misma radio para escuchar y para repetir, entrega como mucho la mitad de lo que recibe.
- **La red de malla** (*mesh*): varios puntos que trabajan como una sola red, con un solo nombre, que se coordinan entre sí para decidir a qué punto se conecta cada dispositivo y por dónde viajan los datos. El tramo que une los puntos entre sí se llama **retorno** (*backhaul*) y puede ir por un cable, que es lo mejor, o por Wi-Fi.

Por años, cada fabricante hizo su malla a su manera, y los puntos de una marca no hablaban con los de otra. La **Wi-Fi Alliance**, la asociación que certifica los productos Wi-Fi, publicó **Wi-Fi EasyMesh**, una norma para que puntos de distintas marcas formen una misma malla. En EasyMesh hay un **controlador** (*controller*), casi siempre dentro del router principal, que manda, y varios **agentes** (*agents*), los demás puntos, que obedecen. Entre ellos hablan con mensajes de la norma IEEE 1905.1.

Para el operador, lo importante es que el ACS no necesita hablar con cada punto: habla con el controlador. TR-181 incluye el objeto `Device.WiFi.DataElements`, que toma los **Data Elements** definidos por la Wi-Fi Alliance y describe la red entera: cada punto de la malla, cada radio, cada dispositivo conectado y la calidad del retorno entre puntos. Con eso, el agente de soporte ve en una pantalla que el televisor del segundo piso está conectado al punto de la escalera, que ese punto llega al router con una señal débil, y que conviene moverlo un metro.

*Diagrama: **Una malla EasyMesh gestionada por el operador.** A la derecha, en la red del operador, el ACS. A la izquierda, la casa de dos pisos. En la planta baja, el router principal hace de controlador de la malla y es el único que habla con el ACS, por TR-069 o por USP. Arriba, un agente unido al controlador por Wi-Fi (línea punteada) y, en el garaje, otro agente unido por cable (línea continua). Las flechas finas entre los puntos son los mensajes de la malla, que deciden a qué punto se conecta cada dispositivo. El ACS ve la malla entera a través de `Device.WiFi.DataElements` en el controlador.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html#10-diagrama-3))

> **Un caso real.** Un operador FTTH de la región empezó a ofrecer puntos de malla a los clientes que llamaban más de dos veces al mes por el Wi-Fi. Al principio los vendía como un accesorio, y los clientes los instalaban donde quedaba lindo: detrás del televisor, dentro de un mueble, a tres paredes del router. Las llamadas no bajaron. El cambio llegó cuando el ACS empezó a leer la calidad del retorno de cada punto: si un punto llegaba al router con señal débil, soporte llamaba al cliente para guiarlo a moverlo. La lección es que el punto de malla no resuelve nada por estar; resuelve si está bien ubicado, y el operador puede saberlo a distancia.

## El Wi-Fi como producto

Cuando el operador puede ver y ajustar el Wi-Fi de cada casa, el Wi-Fi deja de ser solo un costo de soporte y pasa a ser algo que se vende. Tres ejemplos comunes en el mercado:

- **La red de invitados.** Un segundo SSID, con su propia clave, que el cliente activa desde una aplicación cuando llegan visitas. Por dentro es un `AddObject` o la activación de un SSID ya creado, con su punto de acceso configurado para que los invitados naveguen pero no vean los dispositivos de la casa. Fibra Ejemplo la tiene en todos sus planes.
- **El control parental.** Horarios en que ciertos dispositivos no navegan, o sitios bloqueados para los de los niños. En TR-069 casi siempre es una extensión del fabricante, y por eso cuesta ofrecerlo igual en todas las marcas (capítulo 6). Con USP, el capítulo 16 muestra cómo una aplicación del cliente puede manejarlo con sus propios permisos.
- **Los planes con cobertura garantizada.** «Wi-Fi en toda tu casa»: el plan incluye los puntos de malla necesarios, su instalación y el compromiso de una señal mínima en cada habitación. El ACS es el que lo hace cumplible: mide la señal de los dispositivos en cada punto y avisa cuando alguno queda por debajo.

Hay un límite que el operador no debe cruzar. El ACS ve el nombre de cada dispositivo de la casa, a qué hora se conecta y cuánto tráfico mueve. Eso alcanza para saber cuándo hay alguien en casa, cuántas personas viven allí y qué aparatos tienen. Es información que sirve para dar soporte y no para otra cosa; el capítulo 14 trata la privacidad del cliente con más detalle.

El Wi-Fi de la casa visto desde el cliente y desde el negocio está también en los capítulos 25 y 41 de [Cómo funciona un telco](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html). Y si quieres entender a fondo cómo viaja la radio, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) tiene su parte inalámbrica.

La regla con la que Fibra Ejemplo atiende cada «internet lento» resume este capítulo: **antes de culpar a la red, mirar el Wi-Fi; la mayoría de los «internet lento» se resuelven en la casa.**

### Pruébate

- **¿Qué ventajas y qué desventajas tiene la banda de 2,4 GHz frente a la de 5 GHz?**
  Respuesta: La de 2,4 GHz llega más lejos y atraviesa mejor las paredes, pero es angosta, tiene pocos canales que no se pisan y está muy llena. La de 5 GHz tiene muchos más canales y más velocidad, pero llega menos lejos.
- **¿Por qué en 2,4 GHz se recomienda usar solo los canales 1, 6 y 11?**
  Respuesta: Porque los canales de 2,4 GHz se pisan entre sí, y esos tres son los únicos que no se tocan. Un vecino en un canal intermedio, como el 3, molesta a dos canales a la vez.
- **Un dispositivo tiene buena señal (−55 dBm) pero 45 de cada 100 paquetes se repiten. ¿Qué sugiere y qué hace el ACS?**
  Respuesta: Sugiere interferencia: otra red ocupa el mismo canal. El ACS pide el escaneo de vecinos (`NeighboringWiFiDiagnostic`) y cambia el canal a uno más limpio.
- **¿Por qué bajar el ancho de canal de 80 a 40 MHz puede aumentar la velocidad real en un edificio?**
  Respuesta: Porque un canal más angosto choca con menos redes vecinas; se pierde velocidad teórica, pero se gana tiempo de aire libre y menos paquetes repetidos.
- **¿Qué diferencia hay entre un repetidor y una red de malla?**
  Respuesta: El repetidor vuelve a transmitir la red, a menudo con otro nombre y con la mitad de la velocidad. La malla son varios puntos coordinados como una sola red, con un solo nombre, que deciden a qué punto se conecta cada dispositivo y pueden usar un retorno por cable.
- **¿Con qué parte de una malla EasyMesh habla el ACS y cómo ve los demás puntos?**
  Respuesta: Con el controlador, que suele estar en el router principal. Ve la malla entera a través del objeto `Device.WiFi.DataElements` que publica el controlador.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué las bandas de 2,4 y 5 GHz se pueden usar sin licencia y qué son las bandas ISM?
   Pista: busca «bandas ISM uso libre».
2. ¿Cómo detecta un router un radar en la banda de 5 GHz y cuánto tiempo tiene que dejar libre el canal?
   Pista: busca «DFS dynamic frequency selection».
3. ¿Qué es OFDMA y por qué Wi-Fi 6 atiende mejor que Wi-Fi 5 a muchos dispositivos a la vez?
   Pista: busca «OFDMA Wi-Fi 6».
4. ¿Qué decidió el regulador de tu país sobre la banda de 6 GHz para Wi-Fi?
   Pista: busca «6 GHz Wi-Fi» junto con el nombre de tu regulador.
5. ¿Qué es la norma IEEE 1905.1 y qué otros usos tiene además de las mallas Wi-Fi?
   Pista: busca «IEEE 1905.1 convergent digital home network».

### Para saber más

- [El Wi-Fi de la casa, capítulo 25 de Cómo funciona un telco](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html) · lectura
- [Autogestión del Wi-Fi y actualizaciones de firmware, capítulo 41 de Cómo funciona un telco](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html) · lectura
- [Wi-Fi EasyMesh (Wi-Fi Alliance, inglés)](https://www.wi-fi.org/discover-wi-fi/wi-fi-easymesh) · lectura
- [Modelo de datos TR-181 en línea (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) · referencia

---

# El equipo como sensor: recolección de datos y cuidado proactivo

*Cien mil equipos que reportan cada pocos minutos forman un mapa vivo de la red y de la experiencia de cada cliente. Este capítulo muestra cómo se recolecta ese dato con TR-232, qué indicadores salen de él y cómo se convierten en una acción antes de que el cliente llame.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html.

Un lunes a las siete de la mañana, el equipo de la casa 1203 de Fibra Ejemplo lleva cuatro reinicios desde la medianoche. La clienta no se enteró: dormía. Se va a enterar el jueves, cuando la videollamada de su hija se corte por quinta vez en la semana, y entonces llamará enojada a decir que «el internet se cae todo el tiempo».

En el capítulo 9, el agente medía cuando el cliente llamaba. Este capítulo da vuelta la situación: ¿y si el operador lo supiera el lunes? Cada equipo de la casa mide cosas todo el tiempo: la luz que le llega por la fibra, la señal de cada celular conectado, los bytes que pasan, las veces que arranca. Si esos números viajan solos, cada pocos minutos, a un lugar donde alguien los mira, cien mil equipos se vuelven cien mil **sensores** (*sensors*) repartidos por la ciudad.

El capítulo recorre ese camino completo: por qué el Inform no alcanza, cómo se recolectan los datos con la norma TR-232, qué indicadores salen de ellos, cómo un indicador dispara una acción y cuánto dato es demasiado.

## Del dato a pedido al dato periódico: el Inform no alcanza

> **Imagínalo así.** Piensa en el medidor de luz de tu casa. El de antes lo leía una persona una vez al mes: sabías cuánto gastaste, pero no cuándo. El medidor inteligente manda una lectura cada quince minutos: ahora la empresa ve que el consumo sube todas las noches a las nueve, que hubo un corte el martes a las tres y que un barrio entero gasta raro desde ayer. El medidor es el mismo; lo que cambió es que el dato viaja solo y seguido.

Hasta aquí, el ACS se enteraba de lo que pasa en un equipo por dos caminos:

- **El Inform** (capítulo 3): el equipo llama cada tantas horas y trae unos pocos parámetros, los que el fabricante y el ACS marcaron para que viajen siempre. Es una foto, y de baja frecuencia.
- **La lectura a pedido** (capítulo 4): el ACS abre una sesión y hace un `GetParameterValues`. Sirve para un equipo en una llamada de soporte, pero no para toda la flota.

El problema es de cuentas. Si Fibra Ejemplo quisiera leer cincuenta parámetros de sus cien mil equipos cada cinco minutos con sesiones TR-069, necesitaría 100.000 ÷ 300 segundos, unas 333 sesiones por segundo, todo el día, solo para mirar. Con la fórmula del capítulo 3, eso es varias veces la carga normal del ACS, que además tiene que seguir configurando, actualizando y atendiendo llamadas.

Hay un segundo problema, más sutil: la foto llega a la hora equivocada. Un equipo que pierde luz entre las dos y las cuatro de la mañana, cuando baja la temperatura y la humedad se mete en un empalme, puede llamar a las doce y a las seis con todo en orden.

*Diagrama: **La foto y la película.** Un día de la casa 1203, de medianoche a medianoche. La curva es la luz que le llega por la fibra, en dBm; la franja naranja de abajo es la zona de riesgo, cerca del límite de −27 dBm. Arriba, los cuatro puntos rosados son lo que ve el ACS con un Inform cada seis horas: todo en orden. Abajo, los puntos verdes son un reporte cada quince minutos: la caída de la madrugada aparece entera. El equipo es el mismo; cambia cada cuánto viaja el dato.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html#11-diagrama-1))

Por eso el **monitoreo** (*monitoring*) de la flota necesita un tercer camino: que el equipo junte sus propios números y los mande solo, a intervalos fijos, a un servidor preparado para recibirlos. Ese camino tiene norma.

## Recolección masiva de datos (TR-232): qué se envía, cada cuánto y adónde

En 2012, el Broadband Forum publicó **TR-232** (*Bulk Data Collection*, recolección masiva de datos). Su punto de partida es una frase que conviene recordar: TR-069 es un protocolo para **gestionar** equipos, no para **recolectar** datos, y usarlo para lo segundo ensucia lo primero. La solución separa los papeles:

- El **ACS** configura, una sola vez, qué datos quiere y adónde van.
- El **equipo** junta esos datos y los manda solo, cada cierto tiempo.
- Un **colector** (*collector*), un servidor distinto del ACS, los recibe y los guarda.

La primera versión de TR-232 usaba **IPDR** (*Internet Protocol Detail Record*, registro detallado de IP), un formato de la industria para registros de uso. Con los años, el modelo de datos TR-181 sumó el envío por **HTTP**, el mismo protocolo de la web, con los datos en formato **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript) o **CSV** (*Comma-Separated Values*, valores separados por comas), y más tarde por **MQTT** (*Message Queuing Telemetry Transport*), un protocolo liviano de mensajes muy usado en sensores. Hoy, HTTP con JSON es lo más común.

Todo se configura bajo `Device.BulkData`, en el árbol del capítulo 5. La pieza central es el **perfil** (*profile*), `Device.BulkData.Profile.{i}`. Funciona como una suscripción a una revista: dice qué secciones quieres, cada cuánto te llega, a qué dirección y en qué idioma.

| Pregunta | Parámetro del perfil | Ejemplo en Fibra Ejemplo |
|---|---|---|
| ¿Qué datos? | `Parameter.{i}.Reference`, uno por dato | `Device.Optical.Interface.1.OpticalSignalLevel` |
| ¿Cada cuánto? | `ReportingInterval`, en segundos | `900` (quince minutos) |
| ¿A qué hora de referencia? | `TimeReference` | `2026-01-01T00:03:17Z`: cada equipo, con su propio desfase |
| ¿Adónde? | `Protocol` y `HTTP.URL` | `HTTP` a `https://datos.ejemplo.com/bulk` |
| ¿En qué formato? | `EncodingType` y `JSONEncoding.ReportFormat` | `JSON`, con pares nombre y valor |
| ¿Y si el colector no contesta? | `HTTP.RetryEnable` y `NumberOfRetainedFailedReports` | reintentar y guardar hasta 4 reportes |

`Parameter.{i}.Reference` acepta **comodines** (*wildcards*), un asterisco en lugar del número de instancia. `Device.WiFi.AccessPoint.*.AssociatedDevice.*.SignalStrength` quiere decir «la señal de todos los dispositivos conectados a todos los puntos de acceso», sin saber de antemano cuántos hay. Y el desfase de `TimeReference` no es un detalle: si los cien mil equipos mandaran su reporte en el mismo segundo, el colector recibiría una avalancha cada quince minutos. El capítulo 15 vuelve sobre ese problema.

Así se ve el camino completo:

*Diagrama: **El ACS configura una vez y el equipo reporta solo.** Cuatro participantes: el ACS, el equipo de la casa, el colector de datos y la base de series de tiempo; el tiempo corre hacia abajo. En la configuración (① a ④), en una sesión TR-069 normal, el ACS crea el perfil con `AddObject`, le escribe los parámetros con `SetParameterValues` y lo activa. Desde ahí el ACS sale de escena. En los reportes (⑤ a ⑦), cada quince minutos, el equipo manda un `POST` con el JSON al colector, que contesta 200 y guarda los valores. En la falla (⑧ a ⑩), el colector no contesta, el equipo guarda el reporte y lo reintenta junto con el siguiente. Las flechas rosadas son TR-069; las azules, los reportes por HTTP.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html#11-diagrama-2))

Cada reporte es un texto corto. Con el formato de pares nombre y valor, el que manda la casa 1203 se parece a esto (abreviado):

```
{
  "Report": [{
    "CollectionTime": 1795496400,
    "Device.DeviceInfo.SerialNumber": "A1B2C3001203",
    "Device.DeviceInfo.UpTime": 412,
    "Device.Optical.Interface.1.OpticalSignalLevel": -24800,
    "Device.IP.Interface.1.Stats.BytesReceived": 918273645512,
    "Device.WiFi.AccessPoint.1.AssociatedDevice.1.SignalStrength": -58,
    "Device.WiFi.AccessPoint.1.AssociatedDevice.2.SignalStrength": -79
  }]
}
```

Fíjate en dos tipos de número. `OpticalSignalLevel` y `SignalStrength` son **medidas instantáneas** (*gauges*): valen lo que valen en ese momento. `BytesReceived` es un **contador** (*counter*): suma desde que el equipo arrancó y solo sube. Para saber cuánto tráfico hubo en los últimos quince minutos, el colector resta el valor anterior al actual. Y si el contador bajó, el equipo se reinició: `UpTime` de 412 segundos lo confirma. Ese detalle, que parece de contabilidad, es justamente cómo se cuentan los reinicios de la casa 1203.

En TR-369 (USP), que verás en el capítulo 16, el mismo objeto `Device.BulkData` sigue existiendo, y el reporte también puede viajar como un mensaje del propio protocolo.

### Práctica (en el navegador): El perfil de recolección en la norma

Vas a buscar en la definición pública de TR-181 el objeto que configura la recolección masiva. No hace falta registrarse.

1. Abre el [modelo de datos TR-181 en línea](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) del Broadband Forum. Es una página larga: usa la búsqueda del navegador (Ctrl+F o Cmd+F) con `Device.BulkData.Profile.{i}`.
2. Lee la fila de `ReportingInterval` y la de `TimeReference`. Busca después `Device.BulkData.MinReportingInterval`.
3. Busca `Device.BulkData.Protocols` y `Device.BulkData.EncodingTypes`, y anota qué valores admiten.
4. Busca `Device.BulkData.Profile.{i}.Parameter.{i}` y lee qué dice de `Reference` y de los comodines.

**Qué observar:** el perfil no lleva datos, lleva instrucciones: qué parámetros, cada cuánto, a qué dirección y en qué formato. `MinReportingInterval` es el piso que pone el fabricante: el equipo no acepta reportar más seguido que eso, porque cada reporte le cuesta procesador. Los protocolos y formatos de la lista son los que la norma permite; cada equipo dice cuáles soporta de verdad en esos mismos parámetros, y no todos soportan todos.

El cálculo que hace el colector con los contadores lo puedes hacer tú con tu computadora.

### Práctica (en la terminal): Un contador que solo sube

Vas a leer dos veces, con un minuto de diferencia, cuántos bytes recibió tu computadora, y calcular la velocidad promedio como lo hace un colector. Solo se lee: no cambia nada.

```
# Windows (PowerShell)
Get-NetAdapterStatistics | Select-Object Name, ReceivedBytes, SentBytes

# macOS
netstat -ib

# Linux
ip -s link show
```

1. Corre el comando y anota los bytes recibidos de tu interfaz principal (en Windows, la columna `ReceivedBytes` de tu adaptador Wi-Fi o Ethernet; en macOS, la columna `Ibytes` de `en0`; en Linux, el número debajo de `RX: bytes` de tu interfaz, como `wlan0` o `eth0`).
2. Pon un video en el navegador y espera exactamente 60 segundos.
3. Corre el comando de nuevo, resta el primer valor del segundo y multiplica por 8 para pasar a bits. Divide por 60.

**Qué observar:** el resultado es tu velocidad promedio de bajada en ese minuto, en bits por segundo. El número que lee el comando no es una velocidad: es un contador que sube desde que encendiste la computadora, y por eso se lee dos veces y se resta. Si la reinicias, vuelve a empezar de cero; un colector que ve un contador que bajó sabe que hubo un reinicio. Los equipos de la casa hacen exactamente lo mismo con `Device.IP.Interface.{i}.Stats.BytesReceived`.

## Indicadores de experiencia: reinicios, caídas, Wi-Fi y velocidad real

Un dato suelto no dice mucho. Que un celular tenga −79 dBm a las 21:15 puede ser un mal momento o un problema de todos los días. Lo que sirve es el **indicador** (*Key Performance Indicator*, KPI, indicador clave de desempeño): un número calculado a partir de muchos datos, con una regla clara para decir si está bien o mal. Cuando el indicador habla de lo que vive el cliente, y no de la red, se le dice indicador de **calidad de experiencia** (*Quality of Experience*, QoE).

Fibra Ejemplo calcula cinco por cada casa, todos los días:

| Indicador | De dónde sale | Cuándo preocupa (ejemplo) |
|---|---|---|
| **Reinicios** | Los `1 BOOT` del Inform y los contadores que bajan | Más de 2 por semana |
| **Caídas de la conexión** | Los cambios de `Device.IP.Interface.1.Status` | Más de 3 por día |
| **Calidad del Wi-Fi** | Porcentaje de muestras con `SignalStrength` peor que −75 dBm, y los `Retransmissions` | Más del 30 % de las muestras |
| **Velocidad real** | Una prueba TR-143 programada de madrugada (capítulo 9) | Menos del 80 % del plan, tres noches seguidas |
| **Luz de la fibra** | La tendencia de `OpticalSignalLevel` | Caída de más de 3 dB en una semana, aunque siga en rango |

El último indicador muestra por qué la película vale más que la foto: un equipo puede estar en −24 dBm, dentro de rango, y aun así preocupar si hace una semana estaba en −20. Algo se está degradando, y fallará antes de que nadie llame.

Mirados casa por casa, los indicadores sirven a soporte. Mirados juntos, agrupados por zona, por modelo o por versión de firmware, sirven a ingeniería y al NOC (*Network Operations Center*, centro de operaciones de red): si un grupo entero se porta peor que los demás, el problema no está en las casas, está en lo que comparten. Ese es el trabajo del tablero de la flota.

> **Laboratorio interactivo: Tablero de la flota**
>
> Estos son los 6.000 equipos de una de las ciudades de Fibra Ejemplo, con sus reinicios de la última semana. Agrupa por zona, por modelo o por firmware, y filtra con los selectores. La línea naranja es el umbral de 2 reinicios por semana. Encuentra el grupo que se reinicia demasiado y di qué tiene en común: ¿es una zona, un modelo o una versión?
>
> Datos inventados para 6.000 equipos, con reinicios contados por los `1 BOOT` del Inform y los contadores que vuelven a cero. Un reinicio por un corte de luz en la casa también cuenta.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html#11-lab-1

> **Un caso real.** Un operador FTTH de la región empezó a recolectar el tiempo encendido de todos sus equipos cada quince minutos y, al armar el primer tablero, encontró algo que ningún reclamo había mostrado: un modelo de ONT con una versión de firmware concreta se reiniciaba casi todas las madrugadas, siempre a la misma hora. Los clientes no llamaban porque dormían, pero las encuestas de esas casas eran peores que las del resto. La causa era una tarea interna del firmware que agotaba la memoria del equipo. El fabricante corrigió la versión y el operador la distribuyó con el método del capítulo 13. La lección: hay fallas que los clientes sufren sin reportar, y solo las ve quien mira la flota completa.

## Del indicador a la acción: avisar, corregir o llamar antes

Un tablero que nadie convierte en acciones es decoración. El valor está en la **regla** (*rule*): «si este indicador cruza este umbral durante este tiempo, se hace esto, y lo hace este sistema». Las acciones posibles van de la más barata a la más cara:

1. **Corregir a distancia, sin molestar.** Si el Wi-Fi de una casa está en un canal saturado tres noches seguidas, el ACS lo cambia a las cuatro de la mañana (capítulo 10). Si un equipo perdió parte de su configuración, el ACS la vuelve a aplicar. El cliente no se entera, y no tiene por qué.
2. **Avisar al cliente.** Un mensaje en la aplicación o por SMS: «el televisor del cuarto tiene señal débil; acercar el equipo o sumar un punto de malla puede ayudar». O, después de una falla de zona: «hubo un corte en tu barrio entre las 2 y las 3; ya está resuelto».
3. **Llamar antes de que llame él.** Si la luz de la fibra cae semana tras semana, alguien de soporte llama, explica y agenda la visita con el diagnóstico hecho. A esto se le llama **atención proactiva** (*proactive care*).
4. **Escalar.** Si el mismo indicador empeora en todas las casas de un puerto de la OLT, no se llama a nadie: se abre un incidente para el NOC, como en el capítulo 9.

*Diagrama: **Del dato a la acción.** De izquierda a derecha, en tres franjas: la casa, la red del operador y los sistemas del negocio. Los equipos de las casas mandan sus reportes al colector; el colector los guarda en la base de series de tiempo; el motor de reglas calcula los indicadores y decide. Cada regla termina en un sistema distinto: el ACS para corregir a distancia, la aplicación o los mensajes para avisar al cliente, la mesa de ayuda para llamar, y el NOC para un incidente de zona. La flecha punteada que vuelve del ACS a los equipos cierra el círculo: el dato terminó en un cambio en la casa.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html#11-diagrama-3))

Elegir el umbral es la parte difícil. Si es muy estricto, se escapan casos y los clientes llaman igual. Si es muy suelto, aparecen **falsas alarmas** (*false positives*): llamadas a clientes que estaban bien, cambios de canal que no hacían falta, visitas inútiles. Cada falsa alarma cuesta, y algunas molestan. Mueve tú los umbrales.

> **Laboratorio interactivo: Cuidado proactivo**
>
> Hay 1.000 casas; 80 de ellas van a llamar esta semana por un problema real. Fija el umbral de reinicios, el de señal débil del Wi-Fi y el de caída de luz. Cada punto de la cuadrícula es una casa, y su color dice si el problema se atiende antes de que el cliente llame, si se escapa o si es una falsa alarma. Busca el punto en que la mesa de ayuda puede con la carga.
>
> Población inventada: 30 casas con un equipo que falla, 30 con mal Wi-Fi y 20 con la fibra degradándose, entre 920 sanas, que también tienen reinicios por cortes de luz, rincones sin señal y luz que varía un poco. La mesa de ayuda puede hacer 100 contactos proactivos por semana.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html#11-lab-2

> **En la práctica.** Tres hábitos separan una regla útil de una que molesta. Primero, **duración**: no actuar por una muestra mala, sino por varias seguidas («tres noches», «dos horas»). Segundo, **descanso**: después de actuar sobre una casa, no volver a tocarla por unos días, aunque el indicador siga mal; si no mejoró, la regla siguiente es otra. Tercero, **comprobar**: comparar las casas donde se actuó con otras parecidas donde no, para saber si la acción sirvió o solo pareció servir.

## Cuánto dato es demasiado: almacenamiento y privacidad

Los datos no son gratis. La cuenta del volumen es una multiplicación: equipos × parámetros × reportes por día. Para Fibra Ejemplo, con cien mil equipos y cuarenta parámetros:

| Cada cuánto reporta | Reportes por equipo al día | Valores por día | Almacenamiento aproximado por mes |
|---|---|---|---|
| 1 hora | 24 | 96 millones | 30 GB |
| 15 minutos | 96 | 384 millones | 120 GB |
| 5 minutos | 288 | 1.152 millones | 350 GB |

Las cifras suponen unos 10 bytes por valor ya comprimido, que es lo normal en una **base de datos de series de tiempo** (*time-series database*), un tipo de base pensada para guardar números con su fecha y hora. Para el equipo, en cambio, el costo es poco: un reporte de 4 KB cada quince minutos son menos de 400 KB al día, nada frente a lo que mueve una casa.

La decisión que importa es qué guardar y por cuánto tiempo. Una regla común es guardar el detalle de cada reporte por unas semanas, para soporte, y solo promedios por hora o por día durante uno o dos años, para ver tendencias. Y no todo dato merece viajar: un parámetro que nadie usa en un indicador cuesta lo mismo que uno que sí.

Hay un costo que no se mide en gigabytes. Entre los datos que el equipo sabe dar está la tabla `Device.Hosts.Host.{i}`: cada dispositivo de la casa, con su nombre («iPhone de Laura»), su dirección física y a qué hora se conecta y se desconecta. Con eso se puede saber cuándo hay alguien en casa, cuántas personas viven allí y a qué hora se acuesta cada una. Es información del cliente, no del operador. Las prácticas sanas son cuatro:

- **Minimizar**: recolectar solo lo que alimenta un indicador. Para la calidad del Wi-Fi basta la señal; no hace falta el nombre del dispositivo.
- **Agregar**: guardar «3 dispositivos con señal débil», no la lista de cuáles.
- **Seudonimizar**: reemplazar la dirección física por un código que no identifica a nadie fuera del sistema.
- **Retener poco y dar acceso por rol**: borrar el detalle a las pocas semanas, y que cada área vea solo lo que necesita.

Las reglas concretas dependen de la ley de protección de datos de cada país y del contrato con el cliente. El capítulo 14 trata la privacidad junto con la seguridad del ACS.

## Los modelos que predicen: de dónde sale el dato

El siguiente paso natural es predecir: qué equipo va a fallar la semana que viene, qué cliente está por darse de baja. Eso es trabajo de un **modelo de aprendizaje automático** (*machine learning model*), y se explica en el curso de [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html). Lo que le toca a la gestión remota es darle buena materia prima: datos de los equipos que llegan completos y a tiempo, cruzados con lo que pasó después, que no está en el equipo sino en el CRM (los reclamos, las visitas, las bajas). Ese cruce solo funciona si cada reporte trae algo que lo una al cliente, como el número de serie, y si el inventario dice la verdad sobre qué serie está en qué casa (capítulo 8).

La regla con la que Fibra Ejemplo mira sus cien mil sensores cierra el capítulo: **cada equipo es un sensor de la experiencia del cliente; el dato vale cuando dispara una acción.**

### Pruébate

- **¿Por qué no conviene usar sesiones TR-069 para leer muchos datos de toda la flota cada pocos minutos?**
  Respuesta: Porque cada lectura es una sesión: con cien mil equipos cada cinco minutos serían más de 300 sesiones por segundo solo para mirar, y el ACS tiene que seguir configurando. TR-069 es para gestionar, no para recolectar.
- **¿Qué papel cumple cada uno en la recolección masiva: el ACS, el equipo y el colector?**
  Respuesta: El ACS configura una vez el perfil (qué datos, cada cuánto, adónde, en qué formato); el equipo junta los datos y los manda solo; el colector los recibe y los guarda.
- **¿Para qué sirve que cada equipo tenga un `TimeReference` distinto?**
  Respuesta: Para repartir los reportes en el tiempo y que los cien mil equipos no le manden su reporte al colector en el mismo segundo.
- **El contador de bytes de un equipo pasó de 918.000.000.000 a 2.400.000 entre dos reportes. ¿Qué pasó?**
  Respuesta: El equipo se reinició: los contadores vuelven a cero al arrancar. El colector lo cuenta como un reinicio y no como tráfico negativo.
- **Un equipo tiene la luz en −24 dBm, dentro del rango de −8 a −27. ¿Por qué podría preocupar?**
  Respuesta: Porque lo que importa también es la tendencia: si hace una semana estaba en −20 dBm, algo se está degradando y fallará antes de que el cliente llame.
- **¿Qué se pierde si el umbral de una regla proactiva es demasiado suelto?**
  Respuesta: Aparecen muchas falsas alarmas: llamadas, cambios o visitas a casas que estaban bien, con su costo y la molestia del cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es IPDR y por qué la industria del cable lo usó para medir el consumo de sus clientes?
   Pista: busca «IPDR DOCSIS subscriber usage».
2. ¿Qué significan los niveles de calidad de servicio 0, 1 y 2 de MQTT y cuál conviene para un reporte que no se puede perder?
   Pista: busca «MQTT QoS levels».
3. ¿Cómo comprime una base de datos de series de tiempo los valores que cambian poco de una muestra a otra?
   Pista: busca «time series compression delta-of-delta Gorilla».
4. ¿En qué se diferencia la seudonimización de la anonimización según el Reglamento General de Protección de Datos europeo?
   Pista: busca «RGPD seudonimización anonimización diferencia».
5. ¿Qué dice la ley de protección de datos de tu país sobre los datos de uso de un servicio de internet y cuánto tiempo puede guardarlos el operador?

### Para saber más

- [TR-232: Bulk Data Collection (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-232-1-0-0.pdf) · norma
- [Modelo de datos TR-181 en línea, con el objeto Device.BulkData (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) · referencia
- [El NOC, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura

---

# Campañas y cambios masivos sin romper nada

*Un error en un equipo es un reclamo; el mismo error en cien mil es una crisis. Este capítulo muestra cómo se cambia algo en toda la flota: a quién, en qué orden, cómo se sabe que quedó, qué pasa con los equipos apagados y cómo se vuelve atrás.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html.

Fibra Ejemplo estrena dos servidores **DNS** (*Domain Name System*, sistema de nombres de dominio), los que traducen `www.ejemplo.com` a una dirección IP, en `198.51.100.53` y `198.51.100.54`. Son más rápidos y están más cerca de los clientes. Para que se usen, hay que cambiar un parámetro en cada uno de los cien mil equipos: la dirección DNS que el equipo les entrega a los celulares y computadoras de la casa.

Con lo visto en el capítulo 4, el cambio es un `SetParameterValues` de una línea. Hacerlo en un equipo toma segundos. Hacerlo en cien mil a la vez es apostar la red entera a que no hay ningún error: ni en el valor, ni en la ruta del parámetro, ni en ningún modelo que entienda la norma a su manera. Si lo hay, cien mil casas se quedan sin poder abrir una página, en el mismo minuto, y la mesa de ayuda recibe miles de llamadas.

Un **cambio masivo** (*bulk change*) organizado se llama **campaña** (*campaign*). Este capítulo muestra cómo se arma una: a quién, en qué orden, qué hacer con los equipos que no contestan, cómo saber que el cambio quedó y cómo deshacerlo.

## Ejemplos típicos de cambios masivos

> **Imagínalo así.** Piensa en una cadena de cien panaderías que cambia la receta del pan. Nadie sensato manda la receta nueva a las cien el mismo lunes. Primero la prueba una panadería, con clientes de verdad. Después, las de un barrio. Si los clientes siguen comprando y nadie se queja, el resto. Y mientras tanto, cada panadería guarda la receta vieja en un cajón, por si hay que volver a ella.

Casi todos los cambios masivos de un operador son de cuatro clases. Todos se hacen con las órdenes del capítulo 4 sobre los parámetros del árbol TR-181 del capítulo 5:

| Cambio | Qué se toca (TR-181) | Qué puede salir mal |
|---|---|---|
| Cambiar el servidor DNS | `Device.DHCPv4.Server.Pool.1.DNSServers` | Un valor mal escrito deja la casa sin nombres: «hay internet pero no abre nada» |
| Activar IPv6 | `Device.IP.IPv6Enable` y la interfaz IPv6 de la conexión | Algún dispositivo viejo de la casa se confunde y navega peor |
| Abrir un puerto o crear una regla | `AddObject` en `Device.NAT.PortMapping.` | Abrir de más expone dispositivos de la casa a internet |
| Cambiar el intervalo del Inform | `Device.ManagementServer.PeriodicInformInterval` | Un intervalo muy corto multiplica la carga del ACS (capítulo 3) |

**IPv6** (*Internet Protocol version 6*) es la versión nueva del protocolo de internet, con direcciones mucho más largas; aquí basta saber que se enciende con un parámetro. Lo que importa es la última columna: cada cambio tiene su forma de fallar, y conviene escribirla antes de empezar, porque dice qué hay que vigilar.

## Segmentar: a quién le toca

Antes del «cuándo» va el «a quién». **Segmentar** (*segmenting*) es elegir el conjunto de equipos al que va la campaña, con criterios que el ACS conoce:

- **Modelo y fabricante**: lo que el equipo informa en `Device.DeviceInfo` (capítulo 6). Si el cambio solo tiene sentido en los equipos con Wi-Fi 6, va solo a ellos.
- **Versión de firmware**: `Device.DeviceInfo.SoftwareVersion`. Una función puede existir desde la 4.1 y no antes.
- **Zona**: la ciudad, el nodo o el puerto de la OLT, que el ACS sabe por el inventario (capítulo 8).
- **Plan**: lo que el CRM dice que contrató el cliente.
- **Una lista**: los clientes que pidieron algo, o los que salieron del tablero del capítulo 11.

En un ACS, la segmentación se escribe como una **consulta** (*query*). En GenieACS, un ACS de código abierto, se guarda además como **etiqueta** (*tag*): una marca que se le pone a cada equipo, como `piloto-dns` o `zona-sur`. Una regla que dice «a los equipos con la etiqueta `piloto-dns`, aplícales este valor» es una campaña en miniatura; GenieACS llama a esas reglas **presets**.

Y tan importante como a quién le toca es **a quién no**. Casi todos los operadores excluyen de las campañas, salvo que sea urgente, a los clientes empresariales con contrato especial, a los equipos con un reclamo abierto (para no mezclar un problema con otro) y a los que el propio cliente configuró a mano y pidió que nadie toque.

## Lote piloto, ventanas y avance por tramos

Una vez elegido el conjunto, la campaña no va a todos a la vez. Avanza por **tramos** (*waves*), cada uno más grande que el anterior, y entre tramo y tramo hay una **compuerta** (*gate*): una revisión de los números que decide si se sigue.

*Diagrama: **Del piloto al 100 %.** De izquierda a derecha, los tramos de la campaña del DNS de Fibra Ejemplo: los equipos de los empleados, el piloto del 1 %, el 10 %, el 50 % y el resto. Cada bloque dice cuántos equipos tiene; la barra de abajo, qué parte de la flota acumulada lleva el cambio al terminar ese tramo, y debajo, cuánto se espera antes del siguiente. Entre tramo y tramo, el rombo naranja es una compuerta. El recuadro de abajo abre una de ellas: siempre hace las mismas tres preguntas (¿cuántos fallaron?, ¿quedó el valor?, ¿subieron las llamadas?) y tiene tres salidas: seguir, pausar para entender o volver atrás.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html#12-diagrama-1))

Tres ideas sostienen el método:

- **El piloto tiene que parecerse a la flota.** Un 1 % elegido al azar puede no tener ningún equipo de la marca C, el lote viejo que todavía habla el modelo de datos antiguo (`InternetGatewayDevice`, capítulo 5). Si el piloto no tiene ninguno, el problema aparece recién en el 50 %. Por eso el **lote piloto** (*pilot batch*) se arma a propósito: unos cuantos equipos de cada modelo, de cada firmware y de cada zona. Muchos operadores empiezan antes, con los equipos de las casas de sus propios empleados.
- **La ventana de mantenimiento** (*maintenance window*): los tramos se lanzan de madrugada, entre la una y las cinco, cuando casi nadie usa la conexión. Así, si algo sale mal, lo sufren pocos y hay tiempo de arreglarlo antes de la mañana.
- **La regla de parada**: antes de empezar se escribe qué número detiene la campaña sola, por ejemplo «más del 2 % de fallas en un tramo» o «llamadas de los clientes del tramo por encima de lo normal». Se escribe antes porque, a las tres de la mañana y con la campaña a medias, todo el mundo quiere seguir.

Lanza tú la campaña del DNS en una flota de prueba.

> **Laboratorio interactivo: Campaña en vivo**
>
> La cuadrícula es una flota de 1.000 equipos de las marcas A, B y C. Elige el segmento, lanza el cambio de DNS al 1 % y mira qué pasa con cada equipo. Si aparecen fallas, pausa, lee el código de error, corrige la campaña y avanza al resto. Si quieres ver el desastre, lanza directo al 100 %.
>
> Flota de ejemplo: 70 % marca A, 18 % marca B y 12 % marca C, que habla el modelo de datos antiguo (`InternetGatewayDevice`). Cerca de 6 de cada 100 equipos están apagados y reciben la tarea en su próxima sesión. Las letras A, B y C de la cuadrícula aparecen en los equipos con falla.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html#12-lab-1

## Tareas pendientes: los equipos que no responden

Cuando la campaña llega a un equipo, el ACS intenta despertarlo con el *Connection Request* del capítulo 3. Muchos no contestan: están apagados, sin luz, desenchufados porque la familia salió de viaje, o detrás de un NAT que no deja pasar el timbre. Para esos, la orden queda como **tarea pendiente** (*pending task*) en el ACS y se entrega en la próxima sesión que el equipo abra, sea por su Inform periódico o porque volvió a encenderse.

Eso tiene dos consecuencias. La primera es que una campaña nunca llega al 100 % el primer día: llega rápido al 90 % y después avanza cada vez más lento, porque los que faltan son los que menos se conectan. A esa parte final se le dice la **cola larga** (*long tail*). La segunda es que hay que decidir cuánto vive una tarea: cuántas veces se reintenta, cada cuánto y cuándo **vence** (*expires*). Una tarea que nunca vence puede aplicarse meses después, cuando ese equipo vuelva de un depósito, con un valor que ya no tiene sentido.

*Diagrama: **La vida de una tarea de la campaña.** Cada caja es un estado de la tarea de un equipo; las flechas, lo que la mueve. Empieza en «pendiente». Si el equipo abre una sesión, pasa a «enviada» y de ahí a «aplicada» si el equipo contesta estado 0, o a «falla» si contesta un código de error. Una aplicada pasa a «verificada» cuando la lectura posterior confirma el valor. Una falla puede reintentarse o, si es una falla que no cambia con reintentar (un nombre de parámetro que no existe), quedar para revisión. Si el equipo no aparece en el plazo, la tarea vence y el equipo pasa a una lista de seguimiento. A la derecha, el camino de la vuelta atrás: «revertida».* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html#12-diagrama-2))

La política de reintentos se ajusta con números. Mueve tú los de Fibra Ejemplo.

> **Laboratorio interactivo: Equipos que no responden**
>
> Mueve qué porcentaje de equipos pasa días apagado, cada cuánto llaman los demás y la política de la campaña: si solo se entrega la tarea en la ventana nocturna o en cualquier sesión, y a los cuántos días vence. La curva muestra qué porcentaje de la flota tiene el cambio día tras día, y la lectura, cuándo se llega al 99 %.
>
> Modelo simplificado para 100.000 equipos. Los equipos normales están encendidos 97 de cada 100 días, y 1 de cada 10 se apaga de noche. Los que pasan días apagados (segundas viviendas, viajes, desenchufados) aparecen, en promedio, uno de cada doce días.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html#12-lab-2

## Verificar que el cambio quedó: leer después de escribir

Que el equipo conteste «aplicado» no es lo mismo que «quedó bien». Hay tres niveles de comprobación, y una campaña seria hace los tres:

1. **La respuesta de la orden.** `SetParameterValuesResponse` trae un estado: `0` quiere decir «aplicado»; `1`, «aceptado, pero se aplica después», casi siempre tras un reinicio. Un `1` no es un éxito todavía.
2. **Leer después de escribir.** En la misma sesión o en la siguiente, el ACS hace un `GetParameterValues` del parámetro y compara. Hay equipos que aceptan un valor y lo guardan recortado, o que lo pierden al reiniciarse.
3. **Mirar el efecto.** El valor puede estar bien escrito y el servicio, mal. En la campaña del DNS, el efecto es que los servidores nuevos reciben consultas desde las casas del tramo y que las llamadas de «hay internet pero no abre nada» no suben. Ese dato no está en el ACS: está en los servidores DNS y en la mesa de ayuda.

*Diagrama: **Un equipo dentro de la campaña.** Cuatro participantes: el motor de campañas, el ACS, el equipo de la casa y el registro de la campaña; el tiempo corre hacia abajo. En la preparación (① y ②) el motor le pasa al ACS la tarea del equipo y el ACS lo despierta. En la sesión (③ a ⑦) el equipo llama con su Inform, el ACS primero lee el valor actual y lo guarda como respaldo (④), después escribe el nuevo (⑤), recibe el estado 0 y vuelve a leer (⑦). En el cierre (⑧ y ⑨) el ACS compara y anota el equipo como verificado en el registro, con el valor anterior al lado, listo por si hay que volver atrás.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html#12-diagrama-3))

Hay un enfoque que hace la verificación casi automática: la **configuración deseada** (*desired state*), que ya apareció en el capítulo 8. En lugar de mandar una orden («escribe este valor»), se declara cómo debe estar el equipo («el DNS de este grupo es 198.51.100.53»). En cada sesión, el ACS compara lo declarado con lo que el equipo reporta y corrige la diferencia. GenieACS trabaja así: sus presets y sus **provisiones** (*provisions*), pequeños programas que declaran valores, se vuelven a evaluar en cada sesión. La ventaja es que un equipo que vuelve a valores de fábrica, o que alguien cambió a mano, regresa solo a lo declarado. El riesgo es el mismo: una declaración equivocada también se aplica sola, en cada sesión, a todos los del grupo.

Puedes armar una campaña en miniatura con GenieACS en tu computadora.

### Práctica (en la terminal): Una campaña en miniatura con GenieACS

Usa el GenieACS que instalaste en la práctica del capítulo 3, con `genieacs-cwmp`, `genieacs-nbi` y `genieacs-ui` corriendo, pero lanza esta vez cinco equipos simulados en lugar de uno. Vas a marcar dos como piloto, cambiar el DNS solo en ellos y leer después de escribir. Todo es local: no toca ninguna red ajena. En Windows, corre los comandos en WSL. El simulador usa el modelo de datos antiguo, así que el DNS que reparte la casa está en `InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers`.

```
# Windows (en WSL, con Ubuntu)
cd genieacs-sim && ./genieacs-sim -u http://127.0.0.1:7547/ -p 5
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000001/tags/piloto'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000003/tags/piloto'
curl -s 'http://127.0.0.1:7557/devices/?query=%7B%22_tags%22%3A%22piloto%22%7D&projection=_id'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000001/tasks?connection_request' --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers","198.51.100.53,198.51.100.54","xsd:string"]]}'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000003/tasks?connection_request' --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers","198.51.100.53,198.51.100.54","xsd:string"]]}'
curl -s 'http://127.0.0.1:7557/devices/?projection=_id,_tags,InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers'

# macOS y Linux
cd genieacs-sim && ./genieacs-sim -u http://127.0.0.1:7547/ -p 5
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000001/tags/piloto'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000003/tags/piloto'
curl -s 'http://127.0.0.1:7557/devices/?query=%7B%22_tags%22%3A%22piloto%22%7D&projection=_id'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000001/tasks?connection_request' --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers","198.51.100.53,198.51.100.54","xsd:string"]]}'
curl -i -X POST 'http://127.0.0.1:7557/devices/202BC1-BM632w-000003/tasks?connection_request' --data '{"name":"setParameterValues","parameterValues":[["InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers","198.51.100.53,198.51.100.54","xsd:string"]]}'
curl -s 'http://127.0.0.1:7557/devices/?projection=_id,_tags,InternetGatewayDevice.LANDevice.1.LANHostConfigManagement.DNSServers'
```

1. El primer comando deja corriendo los cinco simuladores, con números de serie del `000000` al `000004`; abre otra terminal para el resto. Espera a que los cinco aparezcan en la interfaz (`http://localhost:3000`).
2. Los dos comandos siguientes ponen la etiqueta `piloto` a dos equipos; el cuarto es la segmentación: pide solo los que la tienen.
3. Los dos `POST` con `tasks` son el tramo piloto: el cambio de DNS solo en esos dos. Fíjate en el código de la primera línea de cada respuesta.
4. El último comando lee los cinco: es la verificación, leer después de escribir.

**Qué observar:** la consulta por etiqueta devuelve solo los dos equipos del piloto, igual que una campaña elige su segmento. En la lectura final, los dos del piloto tienen los DNS nuevos y los otros tres siguen como estaban: el resto de la flota no se enteró. Si un `POST` contesta `202` en lugar de `200`, el timbre no llegó y la tarea quedó pendiente, como en el capítulo 4. Si el valor no aparece en la lectura, puede que GenieACS todavía no lo haya leído del equipo: pide un refresco del parámetro desde la interfaz y vuelve a leer. Al terminar, detén los simuladores con Ctrl+C.

## Volver atrás: el valor anterior y el botón de pausa

La **vuelta atrás** (*rollback*) se prepara antes de empezar, no durante la emergencia. Tiene tres piezas:

- **El valor anterior de cada equipo.** Por eso el paso ④ del diagrama del equipo dentro de la campaña lee antes de escribir. Volver atrás no es «poner el valor de fábrica», sino devolverle a cada equipo lo que tenía, que puede ser distinto en cada casa.
- **El botón de pausa.** Detiene la entrega de tareas nuevas sin tocar lo ya hecho. Es lo primero que se aprieta cuando algo se ve raro; se piensa después.
- **La vuelta atrás como otra campaña.** Devolver el valor anterior es, a su vez, un cambio masivo, con sus tareas pendientes, sus equipos apagados y su verificación. Por eso se prueba en el piloto, igual que el cambio.

Hay cambios que no tienen vuelta atrás por la red, y conviene reconocerlos antes de lanzarlos: los que cortan la rama donde está sentado el ACS. Cambiar la dirección del ACS en `Device.ManagementServer.URL`, la contraseña con la que el equipo se presenta o la conexión por la que llama: si el valor nuevo está mal, el equipo ya no vuelve a llamar, y no hay orden que llegue para arreglarlo. Esos cambios se hacen con un piloto aún más chico, con equipos de laboratorio primero, y con **doble control** (*four-eyes principle*): una persona prepara la campaña y otra distinta la aprueba. El capítulo 14 trata los permisos y el registro de cada acción en el ACS.

> **Un caso real.** Un operador FTTH de la región quiso ver más seguido el estado de sus equipos y lanzó una campaña para bajar el intervalo del Inform periódico de un día a quince minutos. El cambio era correcto, el piloto salió bien y la campaña avanzó por tramos sin una sola falla. El problema apareció al final, y no en los equipos: el ACS pasó a recibir decenas de veces más sesiones que antes, se puso lento para todo, y los agentes de atención empezaron a esperar minutos por cada cambio de clave del Wi-Fi. La lección es que una campaña también puede romper algo que no es el equipo, y que la compuerta entre tramos tiene que mirar la salud del ACS y de los sistemas que dependen del cambio, no solo los equipos. Para mirar más seguido, la herramienta era la recolección masiva del capítulo 11, no el Inform.

La automatización de los cambios en toda la red, con sus herramientas, respaldos y recetas, está en el capítulo 30 de [Cómo funciona un telco](https://aaramirez.github.io/telco/30-automatizacion-de-red.html); aquí quedó lo propio del equipo del cliente.

La regla de Fibra Ejemplo para cualquier campaña cierra el capítulo: **ningún cambio llega a todos de una vez: piloto, verificación, tramos y una vuelta atrás probada.**

### Pruébate

- **¿Por qué un lote piloto elegido al azar puede no servir?**
  Respuesta: Porque puede no incluir algún modelo, firmware o zona minoritaria, como los equipos viejos de la marca C, y entonces la falla aparece recién en un tramo grande. El piloto se arma a propósito, con equipos de cada grupo.
- **¿Qué es una tarea pendiente y cuándo se entrega?**
  Respuesta: Es la orden de un equipo que no respondió al timbre. Queda guardada en el ACS y se entrega en la próxima sesión que abra el equipo, sea por su Inform periódico o al volver a encenderse.
- **¿Por qué conviene que las tareas de una campaña venzan?**
  Respuesta: Porque una tarea eterna puede aplicarse meses después, en un equipo que volvió de un depósito, con un valor que ya no tiene sentido. Los equipos que no aparecen en el plazo pasan a una lista de seguimiento.
- **Un equipo contestó un `SetParameterValues` con estado 1. ¿Ya está el cambio?**
  Respuesta: No del todo: el equipo lo aceptó, pero lo aplica después, casi siempre al reiniciarse. Hay que leer el valor más tarde para confirmarlo.
- **¿Por qué el ACS lee el valor antes de escribir el nuevo?**
  Respuesta: Para guardar el valor anterior de cada equipo y poder volver atrás devolviéndole exactamente lo que tenía.
- **¿Qué tienen de especial los cambios de la dirección del ACS o de la contraseña del equipo?**
  Respuesta: Que no tienen vuelta atrás por la red: si el valor nuevo está mal, el equipo ya no llama y ninguna orden lo alcanza. Se hacen con equipos de laboratorio, un piloto muy chico y doble control.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un despliegue «canario» en el software de internet y de dónde viene el nombre?
   Pista: busca «canary release origen del nombre».
2. ¿Qué guarda un resolvedor de DNS en su caché y qué es el TTL de un registro?
   Pista: busca «DNS caché TTL resolvedor».
3. ¿Qué problemas aparecieron en los operadores al activar IPv6 en los hogares, y qué es el mecanismo «Happy Eyeballs»?
   Pista: busca «Happy Eyeballs [RFC 8305](https://www.rfc-editor.org/rfc/rfc8305)».
4. ¿Qué es la idempotencia y por qué importa que repetir una orden no cambie el resultado?
   Pista: busca «idempotencia automatización».
5. ¿Qué es un cambio estándar, normal o de emergencia en la gestión de cambios de ITIL?
   Pista: busca «ITIL change enablement tipos de cambio».

### Para saber más

- [Automatización de red, capítulo 30 de Cómo funciona un telco](https://aaramirez.github.io/telco/30-automatizacion-de-red.html) · lectura
- [GenieACS: referencia de la API, con etiquetas, tareas y presets (inglés)](https://docs.genieacs.com/en/latest/api-reference.html) · referencia
- [GenieACS: provisiones y configuración declarativa (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [Simulador de equipos de GenieACS (inglés)](https://github.com/genieacs/genieacs-sim) · referencia

---

# Actualizar el firmware de la flota

*Cambiar un parámetro es mover una perilla; cambiar el firmware es cambiarle el cerebro al equipo mientras está en la casa del cliente. Este capítulo muestra cómo se hace con TR-069, cómo se elige la versión correcta para cada modelo, qué protege al equipo de quedar inservible y a qué ritmo se libera una versión en cien mil casas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html.

El fabricante de la marca A le escribe a Fibra Ejemplo: hay una versión nueva, la 5.1, para las ONT con Wi-Fi 6. Corrige una **vulnerabilidad** (*vulnerability*), una falla de seguridad que permite a un atacante entrar al equipo desde internet, arregla los reinicios de madrugada que el tablero del capítulo 11 encontró en la versión 4.2 y suma soporte para USP. Son cuarenta mil equipos.

En el capítulo 12, Fibra Ejemplo aprendió a cambiar un parámetro en toda la flota. El firmware es otra cosa. Un parámetro mal escrito se corrige con otro parámetro. Un firmware que deja al equipo sin arrancar no se corrige con nada que viaje por la red, porque el equipo ya no llama. Por eso el firmware es el cambio más delicado de todos, y tiene su propio método.

El capítulo 4 mostró la mecánica de la orden `Download`. Aquí vamos más adentro: qué pasa dentro del equipo, cómo se elige la versión correcta para cada modelo, qué lo salva de quedar convertido en un ladrillo y a qué ritmo se libera una versión.

## Qué es el firmware y por qué hay que actualizarlo

> **Imagínalo así.** Piensa en un medicamento nuevo. Antes de venderse a millones, se prueba en pocas personas, después en algunos miles, y solo entonces se libera. Aun así, se vigila: si aparecen efectos raros, se frena la venta o se retira del mercado. Y la dosis se elige según el paciente: lo que le sirve a un adulto puede dañar a un niño. El firmware se libera igual: en dosis pequeñas, vigilado, con la versión justa para cada modelo y con la posibilidad de retirarlo.

El **firmware** (*firmware*) es el software que viene dentro del equipo y lo hace funcionar. En una ONT o un router moderno es un sistema completo, casi siempre basado en Linux, con varias capas:

- **El cargador de arranque** (*bootloader*): el primer programa que corre al encender. Decide qué versión del sistema arrancar.
- **El núcleo** (*kernel*) y los **controladores** (*drivers*): el corazón del sistema operativo y los programas que manejan el chip óptico, las radios Wi-Fi y los puertos.
- **Las aplicaciones**: el router, el Wi-Fi, la voz, la página de administración y el **agente** de TR-069 o de USP, el programa que habla con el ACS.

Todo eso viaja en un solo archivo, la **imagen** (*image*) de firmware, de entre 20 y 100 MB según el equipo. Hay tres razones para cambiarla:

1. **Seguridad.** Las vulnerabilidades públicas se registran con un código **CVE** (*Common Vulnerabilities and Exposures*, vulnerabilidades y exposiciones comunes). Un equipo con una CVE conocida y sin parche es una puerta abierta en la casa del cliente, y a veces un soldado de un ataque contra otros (capítulo 14).
2. **Fallas.** El Wi-Fi que se cae cada tantos días, la llamada de voz que se corta, los reinicios de madrugada.
3. **Funciones.** Una banda nueva, WPA3, soporte para USP o para una malla EasyMesh.

## El flujo completo: del archivo al aviso `TransferComplete`

La orden es la del capítulo 4: `Download`, con el tipo de archivo `1 Firmware Upgrade Image`. Lo nuevo aquí es lo que pasa entre que el equipo acepta y el momento en que el ACS puede decir «actualizado».

*Diagrama: **Una actualización de firmware, por dentro.** Cuatro participantes, de izquierda a derecha: el ACS, el equipo con su agente TR-069, la memoria del equipo con sus dos bancos (los dos dentro del recuadro punteado de la casa) y el servidor de archivos. En la orden (① y ②) el ACS manda `Download` con la URL de la imagen, su tamaño y una etiqueta, y el equipo acepta con estado 1. En la transferencia (③ y ④) el equipo pide el archivo por HTTPS y lo recibe. Dentro del equipo (⑤ a ⑦) verifica la firma, graba la imagen en el banco que no está usando, cambia la marca de arranque y se reinicia. En el aviso (⑧ a ⑩) vuelve con un Inform que trae `1 BOOT`, `7 TRANSFER COMPLETE` y `M Download`, manda `TransferComplete` y el ACS lee la versión para confirmar. Debajo de cada paso que puede fallar, en naranja, el código de falla que el equipo devolvería.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-1))

Tres detalles del diagrama valen oro:

- **El servidor de archivos** (*file server*) no es el ACS. Cuarenta mil equipos bajando 60 MB son 2,4 TB de tráfico: van a un servidor preparado para eso, con la imagen publicada en una dirección como `https://fw.ejemplo.com/a6/5.1/imagen.bin`, por HTTPS y con usuario y clave, para que nadie más la baje ni la cambie.
- **La verificación antes de grabar.** El equipo calcula un **resumen criptográfico** (*hash*), una huella del archivo como el SHA-256: si un solo bit cambió en el camino, la huella no coincide. Los equipos modernos además comprueban la **firma digital** (*digital signature*) del fabricante: una huella cifrada con una clave que solo el fabricante tiene. Una imagen alterada o de otro fabricante se rechaza con la falla `9019` (*file authentication failure*).
- **Confirmar con una lectura.** `TransferComplete` sin falla dice que la transferencia terminó. Que el equipo esté corriendo la versión nueva lo dice `Device.DeviceInfo.SoftwareVersion`, leído después del reinicio. Es el «leer después de escribir» del capítulo 12, aplicado al firmware.

Las fallas tienen códigos propios en TR-069, y conviene conocer los más comunes, porque dicen dónde mirar: `9015` (no pudo contactar al servidor de archivos), `9017` (no pudo terminar la descarga), `9018` (archivo dañado), `9019` (falló la autenticación del archivo) y `9010` (falla genérica de la transferencia).

TR-069 tiene además una variante, `ScheduleDownload`, que le da al equipo **ventanas de tiempo** (*time windows*) en lugar de una orden inmediata: «descarga e instala entre la 1 y las 5 de la mañana». Cada ventana tiene un **modo** (*window mode*), y uno de ellos, `3 When Idle`, le pide al equipo que espere a estar sin uso. No todos los equipos la soportan; los que sí, resuelven solos parte del problema de no molestar.

El modelo TR-181 describe el estado de cada imagen en `Device.DeviceInfo.FirmwareImage.{i}`: su versión (`Version`), si está lista (`Available`) y su estado (`Status`), con valores como `Downloading`, `Validating`, `Available`, `ValidationFailed` o `ActivationFailed`. `Device.DeviceInfo.ActiveFirmwareImage` dice cuál está corriendo y `BootFirmwareImage`, cuál arrancará la próxima vez. En USP (capítulo 16), la descarga y la activación son dos comandos separados, `Download()` y `Activate()`: el equipo puede bajar la imagen de día y activarla de noche.

Puedes comprobar tú la huella de una imagen de firmware real.

### Práctica (en la terminal): La huella de una imagen de firmware

Vas a bajar una imagen pública de OpenWrt, un firmware libre para routers, y comparar su huella SHA-256 con la que publica el proyecto. Necesitas unos 7 MB de descarga. No se instala nada: el archivo solo se lee.

```
# Windows (PowerShell)
curl.exe -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl.exe -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
certutil -hashfile openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin SHA256
Select-String -Path sha256sums.txt -Pattern "mi-router-4a-gigabit-squashfs-sysupgrade"

# macOS
curl -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
shasum -a 256 openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
grep mi-router-4a-gigabit-squashfs-sysupgrade sha256sums.txt

# Linux
curl -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
sha256sum openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
grep mi-router-4a-gigabit-squashfs-sysupgrade sha256sums.txt
```

1. Los dos primeros comandos bajan la imagen de un router doméstico y la lista de huellas que publica el proyecto.
2. El tercero calcula la huella del archivo que bajaste; el cuarto busca la huella publicada para ese mismo archivo.
3. Compara las dos cadenas de 64 caracteres.
4. Abre `sha256sums.txt` con cualquier editor y busca la línea de `mi-router-4a-gigabit-v2-squashfs-sysupgrade`: es el mismo router, en su segunda revisión de hardware.

**Qué observar:** si las dos huellas coinciden, el archivo llegó entero e igual al publicado. Si un solo bit del archivo cambiara, la huella sería otra por completo: así detecta un equipo una imagen dañada (`9018`). La revisión `v2` del mismo router tiene su propia imagen, con otra huella: es la compatibilidad de la sección siguiente, vista en un archivo. Fíjate en el nombre del archivo: lleva el modelo exacto del router y la palabra `sysupgrade`, el tipo de imagen para actualizar un equipo que ya tiene OpenWrt; cada modelo tiene la suya. Una huella publicada en el mismo sitio que el archivo protege contra errores, no contra un atacante que cambie los dos: para eso está la firma digital. Al terminar, borra los dos archivos.

## Compatibilidad: qué versión va con qué equipo

Una imagen de firmware se compila para un hardware concreto: su chip, su memoria, sus radios. Darle a un equipo la imagen de otro es como darle a un niño la dosis de un adulto. Por eso, antes de cada campaña, ingeniería arma una **matriz de compatibilidad** (*compatibility matrix*) con tres preguntas:

- **¿Para qué modelo y qué revisión de hardware?** Dos equipos con el mismo nombre comercial pueden tener por dentro chips distintos, y el fabricante los distingue con la **revisión de hardware** (*hardware revision*), en `Device.DeviceInfo.HardwareVersion`. La «A6 rev. 1» y la «A6 rev. 2» pueden necesitar imágenes distintas.
- **¿Desde qué versión se puede saltar?** Algunas versiones cambian cómo se reparte la memoria o el formato de la configuración guardada. El fabricante dice, por ejemplo, que a la 5.1 solo se llega desde la 4.x; un equipo en la 3.8 tiene que pasar primero por la 4.2. Esa versión intermedia se llama **escalón** (*stepping stone*), y la campaña se arma en dos saltos.
- **¿Qué cambia en el árbol de datos?** Un firmware nuevo puede renombrar parámetros, sumar objetos o, como en el lote C de Fibra Ejemplo, pasar del modelo antiguo `InternetGatewayDevice` al nuevo `Device`. Si el ACS no se entera, sus perfiles (capítulo 6) dejan de funcionar el día después. Por eso, después de actualizar, el ACS vuelve a descubrir el árbol del equipo y le reaplica su configuración deseada.

*Diagrama: **La matriz de compatibilidad de Fibra Ejemplo.** Cada fila es un modelo con su revisión de hardware y su versión actual; cada columna, una imagen disponible. Las celdas verdes son saltos permitidos; la naranja con flecha, un salto que exige pasar primero por un escalón; las rosadas con una cruz, imágenes que dejarían al equipo inservible por ser de otro hardware. Debajo, el camino de un equipo A6 rev. 1 en la versión 3.8: primero a la 4.2, después a la 5.1, con una verificación en el medio.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-2))

Elige tú las imágenes.

> **Laboratorio interactivo: La versión correcta**
>
> Hay cinco grupos de equipos de Fibra Ejemplo, cada uno con su modelo, revisión y versión de partida. Para cada uno, elige qué imagen mandar en esta campaña. Aprieta «Revisar» y mira cuántos equipos quedarían actualizados, cuántos esperarían un escalón y cuántos quedarían inservibles.
>
> Notas del fabricante y grupos inventados. Una imagen de otro hardware o un salto que el fabricante no permite pueden dejar el equipo sin arrancar; los dos bancos de memoria salvan a algunos, pero no conviene contar con eso.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-lab-2

En la práctica, la matriz no la escribe una persona en cada campaña: se guarda en el ACS como regla. En GenieACS, por ejemplo, una provisión puede decir «si el modelo es este, la revisión es esta y la versión es menor que esta, descarga esta imagen», y el ACS lo evalúa en cada sesión. El navegador sirve para ver cómo publica un proyecto real una imagen distinta por modelo.

### Práctica (en el navegador): Una imagen por modelo

Vas a usar el selector de firmware público de OpenWrt para ver cómo una misma versión se publica en imágenes distintas para cada equipo. No hace falta registrarse ni bajar nada.

1. Abre el [selector de firmware de OpenWrt](https://firmware-selector.openwrt.org/).
2. Escribe en el buscador una marca de router conocida, por ejemplo `TP-Link Archer`, y mira cuántos modelos aparecen con nombres casi iguales y la revisión al final («v1», «v2», «v5»).
3. Elige dos revisiones del mismo modelo y compara las imágenes que ofrece para cada una: el nombre del archivo y su huella SHA-256.
4. Fíjate si alguna revisión no aparece o si el sitio dice que ya no tiene versión nueva.

**Qué observar:** el mismo nombre comercial con distinta revisión lleva imágenes distintas, porque por dentro son equipos distintos. Es la primera columna de una matriz de compatibilidad. Que un modelo antiguo deje de recibir versiones nuevas es el **fin de soporte** (*end of support*): llegado ese punto, sus vulnerabilidades ya no se corrigen, y el operador tiene que decidir si lo reemplaza. Los nombres exactos de los modelos cambian con el tiempo.

## Los equipos «ladrillo» y las memorias dobles

Un equipo que queda sin poder arrancar se llama, en la jerga, **ladrillo** (*brick*): sirve para sostener una puerta, no para dar internet. Hay dos maneras clásicas de fabricar uno a distancia: cortar la luz mientras el equipo graba la imagen, o mandar una imagen que no arranca en ese hardware.

La defensa está en el diseño del equipo: **dos bancos de memoria** (*dual bank*), A y B, cada uno con una versión completa del firmware. El equipo corre con uno, el activo, y la actualización se graba en el otro. El cargador de arranque decide cuál arrancar, y lleva la cuenta.

*Diagrama: **Dos bancos y un contador de arranques.** Arriba, tres momentos de izquierda a derecha. En el primero, el equipo corre la 4.2 desde el banco A; el B guarda la 4.1. En el segundo, la 5.1 se graba en el banco B mientras A sigue funcionando: si se corta la luz aquí, el equipo vuelve a arrancar desde A como si nada. En el tercero, el cargador de arranque prueba el banco B y cuenta los intentos. Después, los dos finales posibles: a la derecha, si la 5.1 arranca y el agente logra llamar al ACS, B queda como activo; abajo, si falla tres veces seguidas, el cargador vuelve solo a A y el equipo llama con la 4.2 y un registro de la falla. El recuadro de abajo recuerda lo que los bancos no ven.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-3))

El contador de intentos es la pieza fina. Un firmware que arranca a medias, que levanta el sistema pero no logra conectarse, es tan malo como uno que no arranca. Por eso muchos equipos solo dan por buena la versión nueva cuando el agente TR-069 logró hablar con el ACS. Si no lo logra en unos minutos, el equipo se reinicia y el contador sube; al tercer fracaso, el cargador vuelve al banco anterior. TR-181 deja la huella en `Device.DeviceInfo.FirmwareImage.{i}.BootFailureLog`.

Los dos bancos tienen un límite que no hay que olvidar: protegen contra la versión que **no arranca**, no contra la que **arranca y anda mal**. Una 5.1 que arranca, llama al ACS y corta el Wi-Fi de 5 GHz cada dos días pasa todas las pruebas del cargador. Eso solo lo detectan los indicadores del capítulo 11, y lo frena el ritmo de la campaña.

## Actualizar sin molestar

Una actualización deja la casa sin internet entre uno y cuatro minutos: el tiempo de reiniciar y volver a conectarse. En una película es una molestia; en una videollamada de trabajo o en una llamada de voz, un reclamo. Las reglas que usan muchos operadores son pocas:

- **De madrugada**, dentro de la ventana de mantenimiento del capítulo 12.
- **Sin uso**: antes de mandar la orden, el ACS lee el tráfico del equipo o si tiene una llamada de voz activa, y si lo está, espera a la próxima sesión. Con `ScheduleDownload` y el modo `3 When Idle`, el equipo lo decide solo.
- **Con aviso**, cuando la actualización es grande o cambia algo visible: un mensaje en la aplicación o un SMS el día antes.
- **Sin insistir a la hora de la cena**: si el equipo estuvo apagado toda la noche y aparece a las ocho de la noche, la tarea espera a la ventana siguiente, salvo que sea un parche de seguridad urgente.

La urgencia cambia las reglas. Un parche para una vulnerabilidad que ya se está explotando en internet no espera a la ventana de la semana que viene: se acorta el piloto y se acepta molestar un poco más. Esa decisión no es técnica: la toman juntos ingeniería, seguridad y atención al cliente.

## El ritmo de una actualización masiva

El firmware sigue los tramos del capítulo 12, pero más despacio, porque los problemas de un firmware tardan más en verse. Un parámetro mal puesto falla en minutos; un firmware con una pérdida de memoria puede tardar tres días en reiniciar el equipo. Un ritmo típico para la 5.1 de Fibra Ejemplo:

| Tramo | Equipos | Se mira durante | Qué lo frena |
|---|---|---|---|
| Laboratorio | 10 equipos propios | 1 semana | Cualquier falla |
| Empleados | 100 | 1 semana | Cualquier queja |
| Piloto | 2 % (800) | 1 semana | Más del 1 % de fallas de instalación, o más reinicios que la versión anterior |
| Tramo 2 | 10 % | 4 días | Llamadas por cada mil equipos por encima del grupo de control |
| Tramo 3 | 50 % | 4 días | Lo mismo |
| Resto | 100 % | hasta el 98 % | Lo mismo |

El **grupo de control** (*control group*) es la idea clave: equipos del mismo modelo y la misma zona que todavía no se actualizaron. Comparar los actualizados con ellos, y no con «la semana pasada», separa el efecto del firmware del de un feriado, una lluvia o una falla de red. Si los actualizados se reinician o llaman más que su grupo de control, el firmware tiene algo.

La campaña se declara terminada cuando la versión vieja queda por debajo de un umbral, por ejemplo el 2 % de la flota, y los que faltan están en una lista con su motivo. Para esos, hay un seguro adicional: el aprovisionamiento del capítulo 7 revisa el firmware de todo equipo que vuelve a presentarse, así que un equipo que estuvo meses en un cajón se actualiza al volver.

> **Laboratorio interactivo: Actualización por tramos**
>
> Elige qué tan buena es la versión que mandó el fabricante (sin saberlo, como en la vida real, o eligiéndolo) y libérala al 2 %. Cada tramo dura unos días: mira los reinicios y las llamadas de los equipos actualizados frente a su grupo de control, y decide si avanzar, esperar unos días más o revertir. La lectura final cuenta cuántos clientes sufrieron la versión.
>
> Flota de 40.000 equipos A6. Modelo simplificado: los números observados tienen el ruido natural de contar pocos casos, que baja cuando hay más equipos o más días de observación. Un tramo se observa 4 días; «Esperar» suma 3.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-lab-1

> **Un caso real.** Un operador FTTH de la región liberó una versión de firmware que había pasado sin problemas el laboratorio, los empleados y un piloto del 2 %. En el tramo del 10 %, la tasa de llamadas de los equipos actualizados subió apenas por encima de la de su grupo de control: una diferencia que, mirada sola, parecía ruido. El equipo de ingeniería pausó igual, porque esa era la regla escrita. Al cruzar los datos encontraron que el problema solo aparecía en una revisión de hardware de ese modelo, que en el piloto casi no estaba: su radio de 5 GHz se colgaba con ciertos celulares. La versión se revirtió en esa revisión y siguió en las demás. La lección: el piloto pequeño no ve lo raro, la regla de parada sí, y la matriz de compatibilidad necesita la revisión de hardware, no solo el modelo.

Cómo se construye un firmware por dentro, con su cargador de arranque, su sistema de archivos y sus particiones, está en el curso de [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html). El lado del cliente y del negocio de las campañas de firmware está en el capítulo 41 de [Cómo funciona un telco](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html).

La regla con la que Fibra Ejemplo libera cada versión cierra el capítulo: **el firmware se libera como un medicamento: dosis pequeñas, vigilancia y la posibilidad de retirarlo.**

### Pruébate

- **¿Por qué el firmware es más delicado que un cambio de parámetro?**
  Respuesta: Porque un parámetro mal puesto se corrige con otro, pero un firmware que deja al equipo sin arrancar impide que el equipo vuelva a llamar al ACS, y ninguna orden por la red lo alcanza.
- **¿Por qué `TransferComplete` sin falla no alcanza para decir que el equipo quedó actualizado?**
  Respuesta: Porque dice que la transferencia terminó, no qué versión está corriendo. Hay que leer `Device.DeviceInfo.SoftwareVersion` después del reinicio.
- **Un equipo devuelve la falla 9019. ¿Qué pasó?**
  Respuesta: Falló la autenticación del archivo: la firma o la huella de la imagen no coinciden, y el equipo se negó a instalarla. Puede ser una imagen dañada, de otro fabricante o alterada.
- **¿Qué es un escalón en una actualización?**
  Respuesta: Una versión intermedia por la que hay que pasar porque el fabricante no permite saltar directo desde la versión de partida a la de destino.
- **¿De qué protegen los dos bancos de memoria y de qué no?**
  Respuesta: Protegen de un corte de luz durante la grabación y de una versión que no arranca o no logra llamar al ACS, porque el equipo vuelve al banco anterior. No protegen de una versión que arranca y anda mal: eso lo detectan los indicadores y lo frena el ritmo de la campaña.
- **¿Para qué sirve el grupo de control en una campaña de firmware?**
  Respuesta: Para comparar los equipos actualizados con otros iguales que todavía no se actualizaron, y así separar el efecto del firmware del de un feriado, el clima o una falla de red.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la memoria flash NAND y por qué se desgasta con cada escritura?
   Pista: busca «NAND flash wear leveling».
2. ¿Cómo funciona el arranque seguro (*secure boot*) y qué impide que se instale un firmware no firmado?
   Pista: busca «secure boot chain of trust router».
3. ¿Qué es el CVSS y cómo se decide si una vulnerabilidad es crítica?
   Pista: busca «CVSS puntuación severidad».
4. ¿Qué es una lista de materiales de software (SBOM) y por qué los operadores empiezan a pedírsela a los fabricantes de equipos?
   Pista: busca «SBOM firmware».
5. ¿Cómo se usa la multidifusión (*multicast*) para enviar una misma imagen a muchos equipos a la vez, y por qué es poco común en las redes de los hogares?
   Pista: busca «multicast firmware download TR-069».

### Para saber más

- [TR-069: CPE WAN Management Protocol, con Download, ScheduleDownload y los códigos de falla (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Modelo de datos TR-181 en línea, con Device.DeviceInfo.FirmwareImage (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) · referencia
- [Autogestión del Wi-Fi y actualizaciones de firmware, capítulo 41 de Cómo funciona un telco](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html) · lectura
- [Selector de firmware de OpenWrt (inglés)](https://firmware-selector.openwrt.org/) · herramienta

---

# Seguridad del ACS y del equipo del cliente

*Un servidor que puede cambiar cualquier equipo de la red es la llave maestra del operador. Este capítulo muestra por dónde se puede atacar, cómo se cierra cada puerta y qué enseñó el ataque de 2016 contra el puerto 7547.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html.

En los trece capítulos anteriores, Fibra Ejemplo aprendió a hacer con su ACS cosas que antes exigían una camioneta: cambiar la clave del Wi-Fi de una casa, cargarle el plan a un equipo recién instalado, actualizar el firmware de cien mil equipos en dos semanas. Ahora conviene mirar esa misma lista con otros ojos. Si una persona ajena lograra sentarse frente al ACS, podría hacer exactamente lo mismo: cambiar el servidor de nombres de toda la flota para mandar a los clientes a páginas falsas, instalar un firmware con una puerta trasera o reiniciar todos los equipos de una ciudad a la vez.

Este capítulo recorre las puertas por las que se puede atacar la gestión remota y cómo se cierra cada una: el cifrado de la conversación, la identidad de cada equipo, el timbre, los servicios que el equipo deja abiertos, las personas que usan el ACS y los datos que el operador guarda de cada casa.

## El riesgo en una frase

> **Imagínalo así.** Piensa en el administrador de un edificio de cien departamentos que guarda en su oficina una copia de todas las llaves. Es muy práctico: si alguien se queda afuera, le abren en un minuto. Pero esa oficina vale más que cualquier departamento. Un ladrón no necesita forzar cien puertas: le basta con entrar a una, la del administrador. Por eso esa oficina tiene la mejor cerradura del edificio, solo entran unos pocos, y cada vez que alguien saca una llave queda anotado quién, cuándo y para qué.

El ACS es esa oficina. La regla que resume el capítulo es corta: **un ACS comprometido es una red comprometida.** Con él, un atacante no ataca a un cliente: ataca a todos a la vez, y con la confianza del operador, porque los equipos obedecen al ACS sin preguntar.

El ataque puede venir por varios lados, y conviene tenerlos todos a la vista antes de cerrar ninguno:

*Diagrama: **Las seis puertas de la gestión remota.** Tres franjas: la casa del cliente a la izquierda, la red del operador en el medio y los sistemas del negocio a la derecha, con Internet arriba. Cada círculo rojo numerado es un lugar por donde se puede atacar, y las flechas punteadas salen del atacante: ① escuchar o cambiar la sesión entre el equipo y el ACS; ② hacerse pasar por el ACS; ③ hacerse pasar por un equipo con sus credenciales; ④ tocar el timbre o entrar a un servicio que el equipo deja abierto hacia Internet; ⑤ entrar a la consola del ACS con la cuenta de una persona; ⑥ usar la API hacia el norte desde un sistema que no debería. Abajo, la defensa que cierra cada puerta, en el orden en que la recorre el capítulo.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html#14-diagrama-1))

## Cifrado con TLS y certificados

La sesión TR-069 del capítulo 3 viaja en HTTP. Si viaja **en claro**, cualquiera que pueda mirar el camino entre la casa y el ACS lee cada mensaje: el número de serie del equipo, su usuario y su clave de gestión y, en un cambio de Wi-Fi, la clave nueva que el agente le dictó al cliente. Peor todavía: puede **cambiar** los mensajes en vuelo. A esa posición se le dice **ataque de intermediario** (*man-in-the-middle*, MITM): alguien se mete en medio de la conversación y cada lado cree que habla directo con el otro.

La defensa es **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), el mismo cifrado que protege la banca en línea, que convierte HTTP en **HTTPS**. TLS hace dos cosas distintas y las dos importan:

1. **Cifra.** Lo que viaja se vuelve ilegible para quien mira el camino, y cualquier cambio en vuelo se detecta.
2. **Identifica.** Antes de mandar nada, el ACS le muestra al equipo su **certificado digital** (*digital certificate*): un documento electrónico que dice «soy `acs.ejemplo.com`», firmado por una **autoridad de certificación** (*Certificate Authority*, CA) en la que el equipo confía.

> **Imagínalo así.** El cifrado es el sobre cerrado; el certificado es el carné con foto. Un sobre cerrado entregado a un desconocido no sirve de nada: el mensaje llega secreto, pero a la persona equivocada. Por eso el equipo, antes de entregar el sobre, mira el carné del que lo recibe y comprueba dos cosas: que el nombre sea el de su ACS y que el carné lo haya emitido alguien en quien confía.

La segunda parte es la que más se descuida. Un equipo que cifra pero **no valida el certificado** acepta cualquier carné, también uno falso que el atacante fabricó en un minuto. Cifra perfectamente su conversación… con el atacante. La norma TR-069 pide que el equipo compruebe la firma del certificado y que el nombre del certificado coincida con el de la dirección del ACS (`Device.ManagementServer.URL`). Para eso el equipo trae de fábrica, o recibe del operador, la lista de autoridades en las que confía.

TLS puede ir un paso más allá: que **también el equipo** muestre un certificado. Se le dice **TLS mutuo** (*mutual TLS*, mTLS). El fabricante graba en cada equipo, en la línea de producción, un certificado propio con su número de serie, firmado por la autoridad del fabricante o del operador. Así el ACS no tiene que creerle al equipo lo que dice en el Inform: lo comprueba antes de leerlo.

*Diagrama: **Una sesión TR-069 con TLS mutuo.** Dos participantes: el equipo y el ACS; el tiempo corre hacia abajo. En el saludo (① a ③) el equipo propone cifrar, el ACS le muestra su certificado y el equipo lo valida: firma de una autoridad conocida, nombre `acs.ejemplo.com`, fecha vigente. Si algo falla, el equipo corta ahí y no manda nada. En la presentación del equipo (④ y ⑤) el ACS le pide su certificado y comprueba que el número de serie coincida con el del inventario. Recién en la sesión (⑥ y ⑦) viaja el Inform, ya cifrado. A la derecha, qué protege cada fase: la primera, que el equipo no le hable a un impostor; la segunda, que el ACS no le crea a uno.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html#14-diagrama-2))

Mira tú la diferencia desde la silla del atacante. En este laboratorio te sientas en medio del camino y lees lo que pasa.

> **Laboratorio interactivo: Sesión con y sin TLS**
>
> Elige cómo habla el equipo con el ACS (en claro, con TLS que no valida el certificado, con TLS que sí lo valida, con TLS mutuo) qué hace el atacante (solo mirar, hacerse pasar por el ACS o hacerse pasar por el equipo) y si la clave de gestión es única o la misma en toda la flota. Aprieta «Enviar el cambio de Wi-Fi» y mira, mensaje por mensaje, qué ve y qué logra quien está en el medio. Busca la combinación en la que hay candado y aun así el atacante gana.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html#14-lab-1

### Práctica (en la terminal): Mira el carné de un servidor y lo que hace un equipo bien configurado con uno falso

Vas a pedirle su certificado a un servidor real y después a dos servidores de prueba con certificados defectuosos, publicados justamente para eso en badssl.com. Solo se conecta y se lee: no se envía nada. Necesitas **OpenSSL**, la herramienta de cifrado de línea de comandos. En macOS y Linux ya viene instalada; en Windows úsala desde **Git Bash** (viene con Git para Windows) o desde WSL.

```
openssl s_client -connect usp.technology:443 -servername usp.technology -brief </dev/null
openssl s_client -connect usp.technology:443 -servername usp.technology </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
openssl s_client -connect expired.badssl.com:443 -servername expired.badssl.com -brief </dev/null
openssl s_client -connect self-signed.badssl.com:443 -servername self-signed.badssl.com -brief </dev/null
openssl s_client -connect self-signed.badssl.com:443 -servername self-signed.badssl.com -verify_return_error -brief </dev/null
```

1. Con el primer comando, busca la línea `Peer certificate` (de quién es el carné) y la línea `Verification` (si OpenSSL lo dio por bueno).
2. Con el segundo, anota quién lo emitió (`issuer`) y entre qué fechas vale (`notBefore` y `notAfter`).
3. Con el tercero y el cuarto, lee la línea `verify error`: un certificado vencido y uno firmado por sí mismo. Fíjate en que, aun así, OpenSSL dice `CONNECTION ESTABLISHED`.
4. Con el quinto, que repite el cuarto pero exige que la validación salga bien, mira cómo la conexión se corta antes de empezar.

**Qué observar:** el certificado dice a quién pertenece, quién lo firmó y hasta cuándo vale, y el cliente decide si lo acepta. Por defecto, OpenSSL avisa del problema pero sigue: es el comportamiento del equipo que «cifra pero no valida» del laboratorio, y el que aprovecha un intermediario. Con `-verify_return_error`, OpenSSL se porta como debe portarse un equipo bien configurado frente a un ACS falso: no manda ni un byte. Las fechas te dirán además que los certificados vencen, a veces en tres meses: un ACS con su certificado vencido deja de hablar con toda la flota a la vez, y por eso renovarlos es una tarea con calendario y alarma.

## Credenciales únicas por equipo

El cifrado protege el camino. Falta saber **quién** está en cada punta. En TR-069 hay dos pares de usuario y clave en cada equipo, los dos en el objeto `Device.ManagementServer`:

- `Username` y `Password`: con ellos **el equipo se presenta ante el ACS** en cada sesión.
- `ConnectionRequestUsername` y `ConnectionRequestPassword`: con ellos **el ACS se presenta ante el equipo** cuando le toca el timbre.

El error clásico es que todos los equipos de un modelo salgan de fábrica con la misma clave, o con una clave que se calcula a partir del número de serie con una regla fácil de adivinar. Es cómodo y es grave: basta con abrir un solo equipo, o leer un manual publicado en Internet, para conocer la clave de cien mil. Con ella, un atacante puede presentarse ante el ACS como si fuera cualquier equipo y recibir su configuración, con la clave del Wi-Fi y la cuenta de voz incluidas, o tocarle el timbre a cualquier equipo cuyo puerto encuentre abierto.

La regla de Fibra Ejemplo es la del edificio: **cada puerta, su llave.** Hay tres formas de lograrlo, de menos a más robusta:

| Forma | Cómo funciona | Lo que hay que cuidar |
|---|---|---|
| **Clave por equipo de fábrica** | El fabricante graba una clave aleatoria distinta en cada equipo y le entrega al operador la lista | Que esa lista viaje y se guarde con el mismo cuidado que las claves del banco |
| **Clave que el ACS cambia en la primera sesión** | Después del `0 BOOTSTRAP`, el ACS escribe en el equipo un usuario y una clave nuevos, generados al azar, y los guarda | Que la primera sesión vaya cifrada y validada; si no, el atacante se lleva la clave nueva |
| **Certificado por equipo** | El TLS mutuo de la sección anterior: el equipo prueba quién es con un certificado que no se puede copiar sin abrir el equipo | Una autoridad de certificación propia o del fabricante, y un plan para equipos con certificados vencidos o revocados |

Ninguna clave debe quedar guardada en texto legible en el ACS ni aparecer en la pantalla del agente de atención, y la de gestión no tiene nada que ver con la del Wi-Fi que el cliente conoce. Ojo con el capítulo 12: cambiar las credenciales de gestión de la flota es uno de esos cambios que «cortan la rama donde está sentado el ACS», y se lanza con el piloto más chico y doble control.

### Práctica (en la terminal): La clave del simulador, al descubierto

Usa el GenieACS y el simulador que instalaste en la práctica del capítulo 3, y la captura de Wireshark que hiciste allí. Es tu propia computadora: nada sale a la red. En Windows, corre los comandos en WSL.

1. En Wireshark, abre la captura del capítulo 3 (o haz una nueva con el filtro `tcp.port == 7547`) y sigue el flujo HTTP del primer `POST`. Busca la cabecera `Authorization: Basic` y copia lo que viene después.
2. Decodifícala. Si copiaste `OEtBOFdBMTE1MTEwMDA0Mzo=`, que es lo que manda el simulador sin cambios, usa:

```
# Windows (PowerShell)
[Text.Encoding]::ASCII.GetString([Convert]::FromBase64String('OEtBOFdBMTE1MTEwMDA0Mzo='))

# macOS y Linux
echo OEtBOFdBMTE1MTEwMDA0Mzo= | base64 -d
```

3. Lanza el simulador y anota la dirección que imprime en la línea `listening for connection requests on http://…`. Es su timbre. En otra terminal, tócalo tú con `curl` y esa dirección, por ejemplo `curl -i http://127.0.0.1:40123/`, sin usuario ni clave.

**Qué observar:** lo que parecía un código es solo el usuario y la clave escritos en **Base64**, una forma de pasar texto a caracteres seguros que cualquiera revierte en un segundo: aparece el usuario `8KA8WA1151100043` seguido de dos puntos y una clave vacía. Sin TLS, eso viaja a la vista de cualquiera en el camino. Y el timbre del simulador te obedece sin pedirte nada: en su terminal verás `got connection request` y, enseguida, una sesión nueva con el evento `6 CONNECTION REQUEST`. El simulador es una herramienta de laboratorio y no se protege; un equipo real debe exigir usuario y clave en cada timbre, como cuenta la sección siguiente.

## Proteger el timbre

El *Connection Request* del capítulo 3 es la única puerta por la que algo **entra** al equipo sin que el equipo lo haya pedido. Es pequeña, pero es una puerta, y se protege en capas:

1. **Con usuario y clave.** El equipo solo atiende el timbre si trae las credenciales de `ConnectionRequestUsername` y `ConnectionRequestPassword`, usando la autenticación **Digest** de HTTP, que prueba que se conoce la clave sin mandarla.
2. **Solo desde el ACS.** El equipo, o la red del operador, deja pasar el timbre únicamente si viene de las direcciones de los servidores del ACS, con una **lista de control de acceso** (*Access Control List*, ACL).
3. **Por la red de gestión, no por Internet.** En fibra, lo habitual es que el timbre llegue por la VLAN de gestión del operador, con una dirección privada que desde Internet no existe. La conexión del cliente hacia Internet no debe tener ese puerto abierto.
4. **Sin aceptar avalanchas.** El equipo ignora timbres que lleguen demasiado seguidos, y el timbre UDP de STUN va firmado para que nadie lo imite.

Hay que recordar algo que ya sabes del capítulo 3: **por el timbre no viaja ninguna orden.** Aun si alguien lograra tocarlo, solo conseguiría que el equipo llame a su ACS de siempre. El daño de un timbre abierto no está en el timbre: está en todo lo demás que suele venir con un puerto de gestión abierto hacia Internet, como enseñó noviembre de 2016.

## El ataque de 2016 por el puerto 7547

**Mirai** es un programa malicioso que, desde septiembre de 2016, recorría Internet buscando cámaras y routers con claves de fábrica para convertirlos en una **botnet** (red de robots), miles de equipos infectados que obedecen a un solo dueño y que se usan, entre otras cosas, para tumbar sitios web con tráfico. Su código se publicó, y aparecieron variantes.

A fines de noviembre de 2016, una de esas variantes empezó a buscar el puerto **7547** abierto hacia Internet. En algunos modelos de router, ese puerto no solo atendía el timbre de TR-069: también respondía a **TR-064**, una norma hermana pensada para configurar el router **desde dentro de la casa**, por ejemplo desde un programa en la computadora del cliente. Esos equipos la dejaban expuesta hacia afuera, y uno de sus comandos, el que fija el servidor de hora, tenía una falla de **inyección de comandos** (*command injection*): si en lugar de un nombre de servidor se le mandaba una orden del sistema, el router la ejecutaba. La orden descargaba el programa malicioso y el router pasaba a buscar a otros.

*Diagrama: **Cómo se propagó la variante de Mirai en 2016.** Cuatro participantes: un router ya infectado, un router vulnerable en otra casa, el servidor del atacante y el router siguiente. En la búsqueda (①) el infectado prueba direcciones de Internet al azar en el puerto 7547. En la entrada (② y ③) encuentra uno abierto y le manda un comando TR-064 legítimo, el del servidor de hora, con una orden escondida en el valor. En la infección (④ y ⑤) el router vulnerable ejecuta la orden, descarga el programa del servidor del atacante y lo corre. En el contagio (⑥) el recién infectado empieza a buscar a otros. A la derecha, la defensa que habría cortado cada fase: puerto cerrado hacia Internet, TR-064 solo en la red de la casa, firmware sin la falla.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html#14-diagrama-3))

En un operador europeo, cerca de **novecientos mil** routers quedaron sin servicio. La paradoja es que allí el ataque **fracasó**: el programa no logró instalarse en esos equipos, pero los intentos en masa los hicieron colgarse una y otra vez. El operador, que no podía corregir la falla sin una versión nueva, publicó en uno o dos días un firmware que cerraba el puerto y lo distribuyó **por su propia gestión remota**, mientras pedía a los clientes que reiniciaran el equipo. Otros operadores, en otros países, tuvieron equipos afectados en los mismos días.

Las lecciones de 2016 son tres, y las tres son del curso:

- **Lo que es de la casa no se publica hacia Internet.** Ni TR-064 ni la página de administración del router deberían responder desde afuera. La pregunta «¿qué puertos tiene abiertos mi flota hacia Internet?» se responde con datos, no con suposiciones.
- **El firmware es seguridad.** El problema se resolvió con una actualización, y se pudo distribuir rápido porque existía la gestión remota. La disciplina del capítulo 13 (tramos, vigilancia y vuelta atrás) se comprime en horas cuando hay un ataque en curso, y por eso conviene tenerla ensayada.
- **El problema de uno es el de todos.** Un router vulnerable no solo deja expuesta su casa: se vuelve un soldado contra los demás.

Ahora revisa un equipo como lo haría un atacante: desde Internet.

> **Laboratorio interactivo: Superficie de ataque**
>
> Tienes un equipo de la casa con seis servicios: la página de administración, el timbre TR-069, TR-064, SSH, Telnet y UPnP. Para cada uno, elige si responde solo en la casa, también desde Internet o si está apagado, y si la clave es única o de fábrica. Mira qué ve un escáner desde Internet, cuánto riesgo suma cada servicio y cuál de los ataques públicos te habría alcanzado.
>
> Los pesos del riesgo son de ejemplo, para comparar configuraciones; no son una medida estándar.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html#14-lab-2

### Práctica (en el navegador): Mira quién sigue tocando el puerto 7547

El **Internet Storm Center** de SANS, un centro público que reúne los registros de miles de cortafuegos voluntarios, publica cuánto se escanea cada puerto. Vas a ver si el puerto de 2016 sigue en la mira. Es una página pública y de solo lectura.

1. Abre la página del [puerto 7547 en el Internet Storm Center](https://isc.sans.edu/port.html?port=7547).
2. Mira el gráfico de actividad: cuántos **registros** (*reports*), **objetivos** (*targets*) y **orígenes** (*sources*) aparecen en los últimos días.
3. Cambia el número del puerto en la dirección por `23` (Telnet) y por `443` (HTTPS) y compara.

**Qué observar:** años después del ataque, miles de direcciones siguen probando el 7547 cada día, buscando el equipo que nadie actualizó. Para un operador eso significa que cualquier equipo que deje ese puerto abierto hacia Internet será encontrado en horas, no en meses. Los números cambian de un día a otro y dependen de quiénes reportan; lo que se repite es que el escaneo nunca se detiene.

## Accesos al ACS: roles, registro y doble control

Hasta aquí, las puertas técnicas. La más usada por los atacantes, sin embargo, es la más simple: **la cuenta de una persona.** Una clave robada con un correo falso, una sesión abierta en una computadora compartida o un exempleado con su acceso todavía activo valen más que cualquier falla de TLS. En el capítulo 1 viste que cada área usa el ACS con un permiso distinto. Ahora toca ver cómo se sostiene eso:

- **Roles** (*role-based access control*, RBAC, control de acceso basado en roles). Cada persona tiene un rol, y el rol dice qué puede hacer: atención ve la ficha y cambia el Wi-Fi de un equipo; soporte corre diagnósticos; ingeniería prepara campañas; solo unos pocos aprueban un cambio a la flota. Nadie tiene más de lo que su trabajo necesita: es el **principio de mínimo privilegio** (*least privilege*).
- **Doble factor** (*multi-factor authentication*, MFA). Para entrar al ACS no basta la clave: hace falta algo más, como un código del celular. Una clave robada sola ya no abre.
- **Registro de cada acción** (*audit log*). Quién cambió qué parámetro, en qué equipo, cuándo, desde dónde y con qué resultado. El registro se guarda fuera del alcance de quien lo genera, para que nadie borre sus propias huellas.
- **Doble control** (*four-eyes principle*). Lo vimos en el capítulo 12: una persona prepara la campaña masiva y otra distinta la aprueba. Lo mismo vale para subir un firmware o cambiar la dirección del ACS en la flota.
- **Sistemas con su propia llave.** La API hacia el norte del capítulo 2 también es una puerta: el CRM, la mesa de ayuda y el NMS entran con una credencial propia cada uno, limitada a lo que necesitan. La mesa de ayuda puede pedir un diagnóstico; no tiene por qué poder lanzar un firmware.
- **La consola, solo desde adentro.** La pantalla del ACS y su API no se publican hacia Internet; se llega a ellas desde la red interna o por una conexión privada cifrada (*VPN*).

> **Un caso real.** En un operador FTTH de la región, la revisión anual de accesos encontró que una cuenta genérica del ACS, creada años atrás para un proveedor que hizo una integración, seguía activa y con permiso para cambios masivos. Nadie recordaba quién tenía la clave. No hubo un incidente, pero la revisión dejó tres reglas que ese operador sigue desde entonces: ninguna cuenta compartida, cada cuenta de un tercero con fecha de vencimiento, y una alerta en el NOC cada vez que alguien lanza una acción sobre más de cien equipos. La lección: los permisos se ensucian solos con el tiempo, y solo una revisión periódica los limpia.

## La privacidad del cliente

El ACS no solo guarda la configuración del equipo. Como viste en los capítulos 10 y 11, también ve cuántos dispositivos hay en la casa y cómo se llaman, a qué hora se conectan, cuánto tráfico mueven y qué redes Wi-Fi tienen los vecinos. Junto, eso dice a qué hora sale la familia, cuántas personas viven allí, si hay niños y qué aparatos compraron. Es información del cliente, no del operador, y el operador la tiene **solo para darle servicio**.

Las reglas que suelen seguir los operadores cuidadosos son pocas y claras:

- **Recoger lo necesario** (*data minimization*, minimización de datos). Si para dar soporte basta con saber cuántos dispositivos hay y con qué señal, no se guarda el historial de nombres de cada uno.
- **Guardar por un tiempo.** El detalle de la última semana sirve al soporte; el de hace dos años, casi nunca. Lo viejo se resume o se borra.
- **Separar al cliente del dato.** Para estudiar la flota (capítulo 11) no hace falta saber quién es quién: se reemplaza el número de cliente por un código, lo que se llama **seudonimizar** (*pseudonymization*).
- **Mostrar a cada uno lo suyo.** El agente de atención ve los dispositivos de la casa que está atendiendo, no puede buscar casas al azar, y su consulta queda en el registro.
- **Cumplir la ley y el contrato.** Cada país tiene su ley de protección de datos personales, y el contrato con el cliente dice qué se recoge y para qué.

> **En la práctica.** Cuando un cliente llama y pregunta «¿ustedes ven lo que hago en Internet?», el agente puede responder con precisión: el operador ve qué equipos hay conectados a su Wi-Fi, con qué señal y cuánto tráfico mueven, para darle soporte; no ve qué páginas visita ni qué escribe, porque el tráfico de la web va cifrado de punta a punta. Decirlo con claridad, y que sea verdad, genera más confianza que cualquier promesa genérica.

Fibra Ejemplo cierra la parte de seguridad con una lista corta que revisa cada trimestre: sesiones con TLS y certificado validado, credenciales distintas en cada equipo, timbre solo desde el ACS, ningún servicio de gestión abierto hacia Internet, cuentas personales con doble factor, doble control para lo masivo y datos de clientes recogidos con medida. Si quieres ir más hondo, el curso de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html) trata los ataques y las defensas en general, el de [Criptografía](https://aaramirez.github.io/criptografia/temario.html) explica cómo funcionan por dentro el cifrado y los certificados, y el de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) cubre las leyes y las prácticas de privacidad.

La idea con la que termina el capítulo: **cifrado, identidad por equipo y doble control: el ACS se protege como lo que es, la llave de toda la red de acceso.**

### Pruébate

- **¿Por qué un equipo que cifra con TLS pero no valida el certificado del ACS sigue expuesto?**
  Respuesta: Porque acepta cualquier certificado, también uno falso de un intermediario: la conversación va cifrada, pero con el atacante, que la lee y la puede cambiar antes de pasarla al ACS verdadero.
- **¿Qué agrega el TLS mutuo al TLS común?**
  Respuesta: Que también el equipo prueba quién es con un certificado propio grabado en fábrica, de modo que el ACS no tiene que creer lo que el equipo dice en el Inform y un atacante no puede hacerse pasar por un equipo con solo conocer su número de serie.
- **¿Qué problema tiene que todos los equipos de un modelo tengan la misma clave de gestión?**
  Respuesta: Que basta con descubrirla en un equipo o en un manual para poder presentarse ante el ACS como cualquier equipo de la flota o tocarle el timbre a cualquiera que tenga el puerto abierto.
- **Si alguien logra tocar el timbre de un equipo sin autorización, ¿puede darle órdenes por esa vía?**
  Respuesta: No: por el timbre no viaja ninguna orden, solo un «llámame»; el equipo llama a su ACS de siempre. El riesgo de un puerto de gestión abierto está en los otros servicios que suelen responder en él, como TR-064 en 2016.
- **¿Por qué el ataque de 2016 alcanzó a equipos de casas a través del puerto 7547?**
  Respuesta: Porque algunos routers dejaban abierto ese puerto hacia Internet y respondían en él a TR-064, una norma pensada para configurar el equipo desde la casa, con un comando que tenía una falla de inyección de órdenes.
- **¿Qué es el doble control y en qué acciones del ACS se aplica?**
  Respuesta: Que una persona prepara una acción y otra distinta la aprueba; se usa en campañas masivas, en la liberación de firmware y en cambios que podrían dejar a la flota sin gestión, como la dirección del ACS o las credenciales.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una lista de revocación de certificados (CRL) y qué es OCSP, y por qué a un router de casa le cuesta consultarlas?
   Pista: busca «certificate revocation CRL OCSP embedded devices».
2. ¿Qué es un módulo de seguridad de hardware (HSM) y por qué las autoridades de certificación guardan allí sus claves?
3. ¿Qué cambió en la ley de algunos países sobre las claves de fábrica en los aparatos conectados, como la ley de California de 2018 o la ley británica de seguridad de productos de 2022?
   Pista: busca «SB-327 default passwords» y «PSTI Act».
4. ¿Qué hace un equipo nacional de respuesta a incidentes (CSIRT o CERT) cuando aparece un ataque masivo contra routers, y cómo se coordina con los operadores?
   Pista: busca «CSIRT nacional» y el nombre de tu país.
5. ¿Cómo se coordina la publicación de una vulnerabilidad entre quien la descubre, el fabricante y los operadores (divulgación coordinada)?
   Pista: busca «coordinated vulnerability disclosure».

### Para saber más

- [TR-069: CPE WAN Management Protocol, con sus requisitos de seguridad (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Actividad de escaneo del puerto 7547 en el Internet Storm Center (inglés)](https://isc.sans.edu/port.html?port=7547) · datos
- [badssl.com: servidores de prueba con certificados defectuosos (inglés)](https://badssl.com/) · herramienta
- [Registro de puertos de la IANA: el 7547 de CWMP (inglés)](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml?search=7547) · referencia

---

# La arquitectura de un ACS y el peor día del año

*Por dentro, un ACS es un puñado de piezas que se reparten el trabajo. Este capítulo las abre, hace las cuentas para dimensionarlas y provoca a propósito el peor día: el regreso de la luz después de un corte, cuando todos los equipos llaman a la vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html.

Es un jueves de febrero, a las 18:40. Una tormenta tumba una línea de alta tensión y una de las tres ciudades de Fibra Ejemplo se queda a oscuras. Cuarenta mil equipos se apagan en el mismo segundo. En el NOC, el tablero del ACS muestra una caída en picada: los equipos dejan de llamar. Nadie se alarma; es la luz, no la red.

A las 19:25 vuelve la energía. Los cuarenta mil equipos arrancan casi juntos, tardan un minuto en levantar la fibra y, como acaban de encenderse, **todos llaman al ACS para avisar que arrancaron**. En un día normal el ACS recibe unas treinta sesiones por segundo; en los siguientes dos minutos le llegan más de trescientas. Lo que pase a continuación depende de decisiones que alguien tomó meses antes: cuántos servidores hay, cómo están conectados entre sí y cómo se comportan los equipos cuando el ACS no les contesta.

Este capítulo abre el ACS por dentro, hace las cuentas para dimensionarlo y repite ese jueves en un simulador hasta que el regreso de la luz deje de ser una crisis.

## Las piezas de un ACS

> **Imagínalo así.** Piensa en una pizzería con reparto. En el mostrador se atiende a cada repartidor que llega (los equipos que llaman). Detrás, un tablero de comandas guarda lo que hay que entregarle a cada uno la próxima vez que pase. Hay un archivo con la ficha de cada cliente y lo que pidió siempre. En la bodega están las cajas grandes que no caben en el mostrador. Una ventana da a la oficina, donde los encargados miran todo en pantallas. Y un teléfono recibe los pedidos que hacen otros negocios. Si el mostrador se llena, se abre un segundo mostrador; lo que no puede pasar es que haya dos archivos con fichas distintas del mismo cliente.

Un ACS tiene esas mismas piezas, aunque cada producto les ponga otro nombre:

- **El servidor de sesiones** (el mostrador). Atiende las sesiones TR-069 del capítulo 3: recibe el Inform, decide qué órdenes darle al equipo y registra las respuestas. Es la pieza que más trabaja y la que primero se satura.
- **La base de datos** (el archivo). Guarda la ficha de cada equipo: su árbol de parámetros con la hora de cada dato, sus etiquetas, su historial y la configuración que debería tener.
- **La cola de tareas** (el tablero de comandas). Las órdenes pendientes de cada equipo, esperando su próxima sesión. Es lo que hace que un cambio «tarde» sin perderse.
- **El servidor de archivos** (la bodega). Entrega los archivos grandes que el equipo descarga por su cuenta: el firmware del capítulo 13 o una configuración completa. Va aparte porque una descarga de 40 MB no debe ocupar el mostrador.
- **La interfaz** (la oficina). Las pantallas de las personas: buscar un equipo, ver su ficha, lanzar una campaña.
- **La API hacia el norte** (el teléfono). Por donde el CRM, la mesa de ayuda y el NMS le piden cosas al ACS sin pantallas, como viste en el capítulo 2.
- **Las reglas** (el recetario). Lo que el ACS hace solo cuando se cumple una condición: «a todo equipo nuevo de este modelo, cárgale este perfil». En GenieACS se llaman *presets* y *provisions*; en otras plataformas, políticas o perfiles.

*Diagrama: **Las piezas de un ACS y quién habla con cada una.** A la izquierda, en la franja de la casa, los equipos, que solo hablan con dos piezas: el servidor de sesiones, por TR-069, y el servidor de archivos, para las descargas. En el centro, en la red del operador, el ACS por dentro: el balanceador reparte las sesiones entre varios servidores de sesiones iguales, que comparten la base de datos, la cola de tareas y las reglas. A la derecha, en la franja de los sistemas del negocio, las personas entran por la interfaz y los sistemas por la API; las dos escriben tareas en la cola y leen de la base. Dentro de cada pieza, su nombre y su puerto en GenieACS, un ACS de código abierto, como ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html#15-diagrama-1))

GenieACS, el ACS de código abierto de las prácticas, es un buen ejemplo porque cada pieza es un programa aparte que puedes ver correr: `genieacs-cwmp` es el servidor de sesiones y escucha en el puerto 7547; `genieacs-nbi`, la API hacia el norte, en el 7557; `genieacs-fs`, el servidor de archivos, en el 7567; `genieacs-ui`, la interfaz, en el 3000; y **MongoDB**, una base de datos de documentos, guarda las fichas, la cola de tareas y las reglas. Las plataformas comerciales juntan o reparten estas piezas de otra manera, pero las funciones son las mismas.

### Práctica (en la terminal): Cuenta las piezas de tu ACS

Usa el GenieACS de la práctica del capítulo 3, con sus tres servicios corriendo (`genieacs-cwmp`, `genieacs-nbi` y `genieacs-ui`) y `mongod` con la base en `~/mongo-acs`. Abre una terminal más para el servidor de archivos, que en el capítulo 3 no hizo falta. En Windows, todo dentro de WSL.

```
# Windows (en WSL, con Ubuntu)
genieacs-fs
ss -ltn
curl -s 'http://127.0.0.1:7557/devices/?projection=_lastInform,_registered'

# macOS
genieacs-fs
lsof -iTCP -sTCP:LISTEN -n -P
curl -s 'http://127.0.0.1:7557/devices/?projection=_lastInform,_registered'

# Linux
genieacs-fs
ss -ltn
curl -s 'http://127.0.0.1:7557/devices/?projection=_lastInform,_registered'
```

1. Lanza `genieacs-fs` en su propia terminal y déjalo corriendo.
2. En otra terminal, lista los puertos que están escuchando y busca 7547, 7557, 7567, 3000 y 27017.
3. Con el `curl`, pídele a la API la lista de equipos, pero solo dos datos de cada uno: cuándo llamó por última vez y cuándo se registró.

**Qué observar:** cada puerto es una pieza del diagrama: 7547 el mostrador, 7557 el teléfono, 7567 la bodega, 3000 la oficina y 27017 el archivo (MongoDB). Si apagas una, solo se pierde lo suyo: sin `genieacs-ui` no hay pantallas, pero los equipos siguen llamando. La respuesta del `curl` llega en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), y el parámetro `projection` pide solo los campos que necesitas: un CRM bien integrado hace eso mismo para no traerse el árbol entero de cada equipo.

## La API hacia el norte, por dentro

Para la mayoría de las áreas del operador, el ACS no es una pantalla: es un botón dentro del CRM o de la mesa de ayuda. Detrás de ese botón está la API hacia el norte, y cómo se use decide buena parte de la carga.

La forma más común es una **API REST** (*Representational State Transfer*, transferencia de estado representacional), un estilo de API web en el que cada cosa tiene una dirección (`/devices`, `/tasks`, `/presets`) y se pide con los verbos de HTTP: `GET` para leer, `POST` para crear, `DELETE` para borrar. Lo que se manda y se recibe va en JSON. Cuando el agente aprieta «Reiniciar» en el CRM, pasa esto:

*Diagrama: **Un reinicio pedido desde el CRM.** Cinco participantes: el CRM, la API del ACS, la cola de tareas con la base, el servidor de sesiones y el equipo; el tiempo corre hacia abajo. En la fase de pedido (① y ②) el CRM manda un `POST` con la tarea y la API la guarda en la cola. En la de timbre (③ y ④) la API toca el timbre y el equipo abre una sesión con el evento `6 CONNECTION REQUEST`. En la de ejecución (⑤ a ⑦) el servidor de sesiones saca la tarea de la cola, se la da al equipo y guarda el resultado. En la respuesta (⑧) la API contesta `200` si todo pasó a tiempo o `202` si la tarea quedó esperando. A la derecha, cuánto tarda cada fase: milisegundos dentro del ACS, segundos con el equipo.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html#15-diagrama-2))

Tres reglas separan una integración sana de una que tumba al ACS:

1. **No preguntar a cada rato.** Si el CRM, para mostrar el estado de cada equipo, le pregunta al ACS por los cien mil cada minuto (lo que se llama sondeo, *polling*), genera más carga que todos los equipos juntos. Lo sano es preguntar cuando el agente abre la ficha o recibir avisos cuando algo cambia.
2. **Pedir solo lo necesario.** Una ficha de equipo puede tener miles de parámetros. La pantalla de atención necesita veinte. La API permite pedir solo esos, como hiciste con `projection` en la práctica.
3. **Una credencial y un límite por sistema.** Como viste en el capítulo 14, cada sistema entra con su propia llave. Además, cada uno tiene un tope de pedidos por segundo (*rate limit*), para que un error en el CRM no se convierta en un ataque contra el ACS.

## Dimensionar: equipos, intervalo y sesiones por segundo

Dimensionar es responder una pregunta concreta: **¿cuántos servidores de cada pieza hacen falta para que el ACS aguante, con margen, su carga más alta?** La cuenta base ya la hiciste en el capítulo 3:

**sesiones por segundo = equipos ÷ intervalo del Inform en segundos**

Fibra Ejemplo tiene cien mil equipos que llaman cada hora: 100.000 ÷ 3.600 ≈ **28 sesiones por segundo**. A eso se suman las sesiones extra: timbres de atención, diagnósticos, reinicios y campañas. Si en un día normal hay unas 20.000 tareas con timbre, son menos de una sesión por segundo más; si hay una campaña de firmware en curso, bastantes más.

La segunda cuenta es cuántas sesiones hay **abiertas al mismo tiempo**, que es lo que de verdad ocupa memoria y conexiones. La da una regla sencilla que se usa en cualquier fila, la **ley de Little** (*Little's law*):

**sesiones simultáneas = sesiones por segundo × duración de cada sesión**

Una sesión de rutina dura uno o dos segundos; una con diez órdenes, como la de un equipo recién instalado, puede durar diez o veinte, porque cada orden es una ida y vuelta por la red. Con 28 sesiones por segundo de dos segundos cada una, hay unas 56 abiertas a la vez. Si un cambio en las reglas hace que cada sesión dure ocho segundos, en lugar de dos, son 224: la misma cantidad de equipos, el cuádruple de carga. **La duración de la sesión pesa tanto como el número de equipos.**

La tercera cuenta es la de la base de datos: cada sesión lee la ficha del equipo y escribe lo que cambió. Por eso, cuando un ACS se pone lento, muchas veces el cuello de botella no es el servidor de sesiones sino la base. Y una cuarta, aparte: la recolección masiva de datos del capítulo 11 no pasa por el servidor de sesiones sino por su propio colector, con sus propias cuentas.

Con eso, el número de servidores sale de dividir la carga más alta por lo que aguanta cada uno, y sumarle margen: lo habitual es que en el día normal ningún servidor pase de la mitad de su capacidad, y que si uno se cae, los demás puedan con su parte.

> **Laboratorio interactivo: Dimensionamiento**
>
> Mueve el número de equipos, el intervalo del Inform, las tareas por sesión y las sesiones que aguanta cada servidor. Mira las sesiones por segundo, las simultáneas y cuántos servidores de sesiones hacen falta, con un margen para que la caída de uno no tumbe a los demás. Después prueba qué pasa si las reglas alargan cada sesión, y qué cuesta pasar de un Inform por hora a uno cada quince minutos.
>
> Cada sesión dura 4 idas y vueltas fijas (conexión, cifrado, Inform y cierre) más 2 por cada orden: la de pedirla y la de responderla. La regla de diseño es no pasar del 50 % en la hora pico y tener un servidor de reserva. Los números de capacidad son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html#15-lab-2

## La tormenta de conexiones

Vuelve al jueves de la tormenta. Cuarenta mil equipos arrancan casi a la vez y cada uno llama al ACS con el evento `1 BOOT`. Si todos llegan en dos minutos, son 40.000 ÷ 120 ≈ **333 sesiones por segundo**, doce veces lo normal, y todas sesiones largas: después de un arranque, el ACS revisa que la configuración siga en su lugar. A esto se le llama **tormenta de conexiones** (*connection storm*, o también *thundering herd*, «manada en estampida»).

Si el ACS no da abasto, empieza a contestar tarde o a rechazar sesiones. Muchos ACS, cuando están saturados, responden con un HTTP `503` (*Service Unavailable*, servicio no disponible) para que el equipo vuelva más tarde. Y aquí aparece lo peligroso: **un equipo rechazado vuelve a llamar**. Si todos vuelven a llamar al mismo tiempo, la segunda ola es tan grande como la primera, el ACS vuelve a rechazar, y la tormenta se alimenta sola.

TR-069 previó este problema. Su **política de reintentos** (*session retry policy*) dice cuánto espera un equipo antes de reintentar una sesión fallida, con dos parámetros de `Device.ManagementServer`: una espera mínima (`CWMPRetryMinimumWaitInterval`, 5 segundos por defecto) y un multiplicador (`CWMPRetryIntervalMultiplier`, 2000 por defecto, que quiere decir 2,0). En cada reintento la espera **se duplica**, y además se elige **al azar** dentro de una ventana:

*Diagrama: **Las ventanas de reintento de TR-069.** Cada fila es un reintento, del primero al décimo; la barra muestra la ventana dentro de la cual el equipo elige al azar cuándo volver a llamar, con los valores por defecto (5 segundos y multiplicador 2,0). El primer reintento cae entre 5 y 10 segundos; el segundo, entre 10 y 20; el quinto, entre 80 y 160; desde el décimo, entre 2.560 y 5.120 segundos, y ahí se queda. La escala es logarítmica: cada fila ocupa el doble que la anterior. A la derecha, el efecto sobre cuarenta mil equipos: la misma cantidad de llamadas, repartida en ventanas cada vez más anchas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html#15-diagrama-3))

Las dos ideas juntas, **esperar cada vez más** (*exponential backoff*, retroceso exponencial) y **esperar al azar** (*jitter*, fluctuación), son las que desarman la tormenta: los equipos rechazados no vuelven en manada, sino desparramados. La misma idea se usa en el arranque. Muchos equipos, o el propio operador con su configuración, agregan un **retraso aleatorio** antes del primer Inform después de encender: si cada equipo espera un número al azar entre cero y diez minutos, los cuarenta mil se reparten en seiscientos segundos, unos 67 por segundo, en lugar de 333.

Hay otras defensas del lado del ACS: atender primero las sesiones cortas, posponer las tareas que no son urgentes después de un `1 BOOT` (la campaña de firmware puede esperar a mañana) y tener capacidad de reserva que se active en el peor día.

Pruébalo con la ciudad de Fibra Ejemplo.

> **Laboratorio interactivo: Simulador de tormenta**
>
> Elige cuántos equipos tiene la ciudad, cuánto aguanta el ACS y si los equipos esperan un tiempo al azar antes de llamar. Aprieta «Cortar la luz» y después «Volver la luz». Mira las sesiones por segundo que llegan, cuántas se rechazan y cuánto tarda la ciudad en quedar al día. Prueba sin retraso aleatorio y sin reintentos crecientes: ¿la tormenta termina sola?
>
> Modelo simplificado: cada rechazo le cuesta al ACS una décima parte de una sesión; si le llegan muchas más llamadas de las que aguanta, gasta su tiempo en rechazar. Los equipos tardan entre 60 y 90 segundos en levantar la fibra después de volver la luz.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html#15-lab-1

Puedes ver una tormenta en miniatura en tu computadora.

### Práctica (en la terminal): Una tormenta en miniatura con el simulador

Usa el GenieACS y la carpeta `genieacs-sim` del capítulo 3. El simulador puede lanzar varios equipos a la vez (`-p`, cuántos) con una espera entre uno y otro (`-w`, en milisegundos). Vas a lanzar diez equipos de golpe y luego diez escalonados. Con diez basta: cada equipo simulado es un programa aparte y consume memoria. En Windows, dentro de WSL.

```
./genieacs-sim -u http://127.0.0.1:7547/ -p 10 -w 0 --serial 100
./genieacs-sim -u http://127.0.0.1:7547/ -p 10 -w 3000 --serial 200
```

1. Deja a la vista la terminal de `genieacs-cwmp`: escribe una línea por cada pedido que recibe.
2. Lanza el primer comando. Mira cuántas líneas aparecen en el primer segundo en la terminal de `genieacs-cwmp`. Detenlo con Ctrl+C.
3. Lanza el segundo. Mira cómo llegan ahora los equipos: uno cada tres segundos.
4. Abre `http://localhost:3000`, entra a *Devices* y compara la columna de última llamada de los equipos `…000100` a `…000109` con la de `…000200` a `…000209`.

**Qué observar:** con `-w 0`, los diez equipos llegan en el mismo instante y el servidor de sesiones los atiende en paralelo: es la tormenta, en chico. Con `-w 3000`, la misma cantidad llega repartida en treinta segundos: es el efecto del retraso aleatorio, aunque aquí el reparto es parejo y no al azar. Fíjate en el evento de cada Inform: el simulador siempre se presenta con `2 PERIODIC`, nunca con `0 BOOTSTRAP` ni `1 BOOT`; en una tormenta real, los equipos llamarían con `1 BOOT`. Los equipos simulados siguen llamando cada cinco minutos, que es su intervalo de fábrica; detén el simulador con Ctrl+C cuando termines.

> **Un caso real.** Un operador FTTH de la región dimensionó su ACS para el promedio y, durante meses, funcionó sin problemas. El primer apagón grande de una ciudad lo dejó sin gestión por casi tres horas: los equipos rechazados reintentaban todos a la vez, porque su firmware usaba una espera fija y no la política creciente de la norma. Las conexiones a Internet de los clientes funcionaban, pero ninguna instalación nueva se pudo completar esa noche. La corrección tuvo tres partes: un firmware que respetaba la política de reintentos y agregaba un retraso aleatorio al arrancar, una regla en el ACS que dejaba para después cualquier tarea no urgente en las sesiones de arranque, y un ensayo anual del peor día con un simulador. La lección: el peor día se prueba antes de que llegue.

## Alta disponibilidad: qué pasa si el ACS se cae

Antes de diseñar la disponibilidad conviene responder una pregunta que tranquiliza a todos: **si el ACS se cae, ¿se queda el cliente sin Internet?** No. El equipo de la casa guarda su configuración en su propia memoria, y la conexión del cliente depende de la OLT, el BNG y RADIUS, no del ACS. Un ACS caído no corta el servicio de nadie.

Lo que sí se pierde mientras está caído es todo lo que depende de él:

| Se detiene | Quién lo nota |
|---|---|
| Cambios de Wi-Fi, reinicios y diagnósticos desde atención | El agente y el cliente que llama |
| La instalación sin tocar del capítulo 7: el equipo nuevo no recibe su plan | El técnico, que no puede irse |
| Campañas y firmware | Ingeniería; se pausan solas |
| Datos frescos para la pantalla del agente y los tableros | Soporte y NOC |

Y hay un efecto diferido: cuando el ACS vuelve, todos los equipos que no pudieron llamar intentan ponerse al día. **Volver de una caída es otra tormenta**, y por eso las defensas de la sección anterior sirven también aquí.

Para que el ACS no se caiga, o se caiga poco, se aplican las ideas de **alta disponibilidad** (*high availability*, HA):

- **Varios servidores de sesiones iguales** detrás de un **balanceador de carga** (*load balancer*), que reparte cada sesión al que esté libre. Si uno se cae, el balanceador deja de mandarle trabajo. Como una sesión son varios pedidos HTTP seguidos, todos deben llegar al mismo servidor, o los servidores deben compartir el estado de la sesión en la base.
- **Una base de datos con réplicas** (*replicas*): copias que se mantienen al día y toman el lugar de la principal si esta falla.
- **Dos sitios** (*sites*), en dos centros de datos distintos, para que un incendio o un corte en uno no apague el ACS.
- **Respaldos probados** de la base: la configuración de cien mil equipos es un activo, y un respaldo que nunca se probó restaurar no es un respaldo.

El curso de [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html) explica a fondo cómo se replican los datos y qué se pierde cuando falla una red entre sitios.

## Código abierto, comercial o en la nube

El capítulo 29 de [Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) presenta los tres caminos para cualquier plataforma de gestión. Para un ACS, las diferencias concretas son estas:

| Camino | Ejemplos del mercado | Lo que da | Lo que cuesta y lo que arriesga |
|---|---|---|---|
| **Código abierto** | GenieACS para TR-069; Oktopus para TR-069 y TR-369 | Sin licencias por equipo, se adapta a todo, se puede leer el código | Personas que lo instalen, lo escalen, lo aseguren y lo actualicen; el soporte es propio o contratado aparte. Hay que leer su licencia: la de GenieACS, por ejemplo, es la AGPL, que pide compartir el código modificado con quienes usan el programa a través de la red |
| **Plataforma comercial** propia | Las de varios proveedores especializados y las de algunos fabricantes de equipos | Soporte, perfiles de muchos modelos listos, módulos de Wi-Fi y de aplicación para el cliente | Licencia por equipo gestionado; dependencia del proveedor; los perfiles de otras marcas pueden ser más pobres |
| **Servicio en la nube** (*SaaS*) | Las mismas plataformas comerciales, operadas por el proveedor | Rápido de empezar, sin servidores propios, escala el proveedor | Pago mensual por equipo; los datos de las casas viven fuera; depende de Internet y del contrato |

No hay un camino correcto para todos. Un operador pequeño suele empezar en la nube o con código abierto bien acompañado; uno grande tiende a una plataforma comercial o a código abierto con un equipo propio. Antes de decidir, Fibra Ejemplo pregunta lo mismo a cualquier candidato: ¿soporta las tres marcas de su flota y su modelo de datos viejo?, ¿tiene una API completa?, ¿puede sacar todos sus datos si un día cambia?, ¿habla TR-369, el protocolo del capítulo 16?, y ¿cómo se comporta en el peor día?, con una prueba de tormenta en sus propios laboratorios.

> **En la práctica.** Para el área de finanzas, el costo de un ACS no es solo la licencia o los servidores. Hay que sumar la integración con el CRM y el inventario, las personas que lo operan, los perfiles de cada modelo nuevo y el ensayo anual del peor día. Del otro lado van las visitas evitadas del capítulo 1. Comparar caminos con la cuenta completa, a tres o cinco años, evita la sorpresa de una licencia barata con una operación cara, o al revés.

La idea con la que termina el capítulo es la del jueves de la tormenta: **un ACS se dimensiona para el peor día, no para el promedio, y su caída no debe tumbar el servicio del cliente.**

### Pruébate

- **¿Por qué el servidor de archivos de un ACS suele ir separado del servidor de sesiones?**
  Respuesta: Porque las descargas de firmware o de configuraciones son archivos grandes que tardan; si las atendiera el servidor de sesiones, ocuparían las conexiones que necesitan las sesiones TR-069, que son muchas y cortas.
- **Fibra Ejemplo tiene 100.000 equipos con un Inform cada hora y sesiones de 2 segundos. ¿Cuántas sesiones por segundo y cuántas simultáneas tiene en promedio?**
  Respuesta: Unas 28 por segundo (100.000 ÷ 3.600) y unas 56 simultáneas (28 × 2), por la ley de Little.
- **¿Por qué una tormenta de conexiones puede alimentarse sola?**
  Respuesta: Porque el ACS saturado rechaza sesiones, y si los equipos rechazados reintentan todos al mismo tiempo, la segunda ola es tan grande como la primera y vuelve a saturarlo.
- **¿Qué dos ideas tiene la política de reintentos de TR-069 para evitarlo?**
  Respuesta: Que la espera entre reintentos crece (se duplica con los valores por defecto) y que el momento exacto se elige al azar dentro de una ventana, de modo que los equipos vuelven desparramados.
- **Si el ACS se cae una hora, ¿qué les pasa a los clientes y qué se detiene?**
  Respuesta: Los clientes siguen con Internet, porque la configuración está en el equipo y la conexión depende de la OLT, el BNG y RADIUS. Se detienen los cambios desde atención, los diagnósticos, las instalaciones nuevas y las campañas; y al volver, el ACS recibe una ola de equipos que se ponen al día.
- **¿Por qué una integración que consulta a cada rato el estado de todos los equipos es un problema?**
  Respuesta: Porque esa consulta constante (polling) puede generar más carga que los propios equipos; lo sano es consultar cuando hace falta, pedir solo los campos necesarios y poner un límite de pedidos a cada sistema.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre escalar «hacia arriba» (un servidor más grande) y «hacia los lados» (más servidores), y cuál conviene para cada pieza del ACS?
   Pista: busca «vertical vs horizontal scaling».
2. ¿Qué dice el teorema CAP sobre una base de datos repartida en dos sitios cuando se corta la red entre ellos?
   Pista: busca «teorema CAP particiones de red».
3. ¿Qué son los indicadores RPO y RTO y cómo se usan para decidir cuántos respaldos y réplicas necesita un sistema?
   Pista: busca «RPO RTO recuperación ante desastres».
4. ¿Cómo hacen los balanceadores de carga para que todos los pedidos de una misma sesión lleguen al mismo servidor (afinidad de sesión)?
   Pista: busca «sticky sessions load balancer».
5. ¿Qué es un generador de carga y cómo se diseña una prueba de estrés para un servidor web?
   Pista: busca «load testing k6 Locust».

### Para saber más

- [Documentación de GenieACS: instalación, piezas y variables de configuración (inglés)](https://docs.genieacs.com/en/latest/) · referencia
- [TR-069: CPE WAN Management Protocol, con la política de reintentos de sesión (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Las plataformas de gestión en la práctica, capítulo 29 de Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) · lectura
- [Ley de Little (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Little%27s_law) · lectura

---

# TR-369 (USP): la siguiente generación

*TR-069 lleva más de veinte años gestionando routers con una conversación que el equipo abre y cierra. Su sucesor deja la línea abierta, habla con mensajes livianos y admite varios dueños con permisos distintos, sobre el mismo árbol TR-181.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html.

En el capítulo 3, un agente de Fibra Ejemplo cambió el nombre del Wi-Fi de un cliente y esperó veinte segundos frente a un «¿Seguro que lo cambió?». Veinte segundos no son mucho para una llamada de soporte. Pero hoy Fibra Ejemplo quiere otras cosas: una aplicación en el celular con la que el cliente vea quién está conectado a su Wi-Fi y pause la tableta de su hijo a la hora de la cena, **al instante**; un tablero que muestre la calidad del Wi-Fi de cada casa minuto a minuto; un servicio de seguridad de otra empresa que avise cuando aparece un aparato desconocido en la red. Con TR-069, cada una de esas cosas es un timbre, una sesión de varias idas y vueltas y un solo dueño que lo decide todo.

Para eso el Broadband Forum publicó en 2018 **TR-369**, cuyo nombre es **USP** (*User Services Platform*, plataforma de servicios de usuario). El capítulo 28 de [Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) lo presenta en una página. Este, el último del curso, lo abre por dentro: qué cambia en la conversación, qué se mantiene y cómo se pasa de un protocolo al otro sin apagar la flota.

## Qué le faltaba a TR-069

TR-069 se diseñó en 2004 para configurar un módem de vez en cuando. Con lo que ya sabes del curso, sus tres límites se ven solos:

1. **Sesiones pesadas.** Para cambiar un solo valor hay que abrir una conexión, cifrarla, mandar el Inform, recibir la respuesta, pedir trabajo, recibir la orden, responder y cerrar (capítulo 3). Todo en XML, que pesa más que los datos que lleva.
2. **El equipo que hay que despertar.** El ACS no puede hablarle al equipo cuando quiere: tiene que tocarle el timbre y esperar a que llame, con NAT, STUN y XMPP de por medio. Y el equipo, para avisar algo, tiene que abrir una sesión entera.
3. **Un solo dueño.** El equipo tiene una sola dirección de ACS en `Device.ManagementServer.URL`. No hay forma de que la aplicación del cliente o un servicio de terceros le hablen directo, cada uno con lo suyo.

> **Imagínalo así.** Vuelve al vendedor del capítulo 3, el que recorría pueblos sin teléfono y llamaba él a la oficina cada mañana. Ahora tiene un celular con un chat siempre abierto. La oficina le escribe cuando quiere y él contesta en segundos; él avisa apenas cierra una venta, sin esperar a la llamada del día siguiente. Y en el chat hay más gente: su jefe, que puede pedirle cualquier cosa, un cliente grande, que puede consultarle precios pero no cambiar pedidos ajenos, y el contador, que solo ve las facturas. El vendedor es el mismo y vende los mismos productos; lo que cambió es cómo se conversa y con quién.

## Agente y controlador

USP cambia los nombres de las dos puntas, y el cambio de nombre dice algo:

- El equipo de la casa, o el programa que corre dentro de él, es el **agente** (*agent*): expone su árbol de datos y obedece.
- Quien lo gestiona es un **controlador** (*controller*). El ACS del operador es un controlador, pero también puede serlo la aplicación del cliente o una plataforma de terceros. Un agente puede tener **varios controladores a la vez**.

Cada punta tiene un **identificador de extremo** (*Endpoint ID*), un nombre único que no depende de su dirección IP. Para un agente, lo habitual es armarlo con el fabricante y el número de serie, por ejemplo `os::012345-FEJ0001203` (`os` quiere decir «OUI y serie»). Como el nombre no cambia cuando cambia la dirección, no hace falta perseguir al equipo por la red.

Lo que viaja entre agente y controlador son **mensajes** (*messages*), y cada mensaje va dentro de un **registro** (*record*), un sobre con el remitente, el destinatario y, si hace falta, su propia capa de seguridad. Mensajes y registros no se escriben en XML sino en **Protocol Buffers** (*protobuf*), un formato binario creado por Google: en lugar de etiquetas que abren y cierran, cada dato va con un número de campo corto. Un pedido que en TR-069 ocupaba un kilobyte cabe aquí en menos de cien bytes.

*Diagrama: **Los actores de USP.** A la izquierda, en la casa, el equipo con su agente USP y su árbol TR-181. En el centro, en la red del operador, un intermediario de mensajes (*broker* MQTT) al que todos se conectan y que reparte los mensajes por temas. A la derecha, tres controladores: el del operador, con todos los permisos; la aplicación del cliente, que maneja el Wi-Fi y el control parental; y un servicio de terceros, que solo lee qué aparatos hay. Las flechas verdes son conexiones que quedan abiertas, y todas apuntan al intermediario: cada participante abre la suya hacia él, también el equipo desde la casa, y por eso el NAT no estorba. Dentro de cada controlador, su rol y sus permisos.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html#16-diagrama-1))

## Los transportes: por qué la conexión queda abierta

USP no viaja solo: se apoya en un **protocolo de transporte de mensajes** (*Message Transfer Protocol*, MTP), un protocolo existente que lleva los registros de un lado al otro. La norma define varios:

- **MQTT** (*Message Queuing Telemetry Transport*, transporte de telemetría por colas de mensajes), muy usado en Internet de las cosas. Todos los participantes se conectan a un **intermediario** (*broker*), como Mosquitto, y se **suscriben** a **temas** (*topics*), direcciones con forma de ruta como `/usp/agent`. Quien quiere hablarle a alguien **publica** en su tema, y el intermediario se lo entrega.
- **WebSocket**, una conexión web que, una vez abierta, permite mandar mensajes en las dos direcciones. El agente se conecta directo al controlador, sin intermediario.
- **STOMP** (*Simple Text Oriented Messaging Protocol*, protocolo simple de mensajería orientado a texto), otro protocolo de intermediarios de mensajes, más antiguo.

La norma tuvo también un transporte sobre CoAP, que luego declaró obsoleto, y tiene uno para que los programas dentro de un mismo equipo se hablen entre sí.

En los tres principales, **el agente abre la conexión hacia afuera y la deja abierta**. Es la misma salida que usaba TR-069: desde la casa hacia afuera, la puerta siempre está abierta. La diferencia es que ahora no se cierra. Para que el NAT y los cortafuegos no la olviden, cada cierto tiempo pasa por ella un mensajito de mantenimiento (*keep-alive*), por ejemplo cada sesenta segundos. Y como la conexión está abierta, el controlador puede mandar un mensaje en cualquier momento: **el timbre ya no hace falta.**

*Diagrama: **Cambiar el nombre del Wi-Fi con USP sobre MQTT.** Tres participantes: el agente en el equipo, el intermediario MQTT y el controlador del operador; el tiempo corre hacia abajo. En la conexión (① a ③), que ocurre una sola vez al arrancar, el agente se conecta al intermediario, cifrado con TLS, y se suscribe a su tema; el controlador ya está conectado. En el cambio (④ a ⑦) el controlador publica un `Set` en el tema del agente, el intermediario se lo entrega, el agente lo aplica y publica un `SetResp` en el tema del controlador. En el aviso (⑧ y ⑨), minutos después, el agente avisa por su cuenta con un `Notify` que un parámetro vigilado cambió. A la derecha, el costo de cada fase: la conexión se paga una vez; cada cambio cuesta una ida y vuelta.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html#16-diagrama-2))

## Los mensajes: Get, Set, Add, Delete, Operate y Notify

Las órdenes de USP se parecen a las del capítulo 4, con nombres más cortos y algunas mejoras:

| USP | Qué hace | Su pariente en TR-069 |
|---|---|---|
| `Get` | Lee uno o varios parámetros, o una rama entera | `GetParameterValues` |
| `Set` | Escribe parámetros; puede aceptar algunos cambios y rechazar otros, o todo o nada | `SetParameterValues` |
| `Add` y `Delete` | Crean y borran instancias, como una red de invitados | `AddObject` y `DeleteObject` |
| `Operate` | Ejecuta un **comando** del árbol: reiniciar, descargar firmware, correr un ping | `Reboot`, `Download`, diagnósticos |
| `Notify` | El agente avisa algo por su cuenta: un valor que cambió, un evento, un comando que terminó | El `Inform` con `4 VALUE CHANGE`, `7 TRANSFER COMPLETE` o `8 DIAGNOSTICS COMPLETE` |
| `GetSupportedDM` y `GetInstances` | Preguntan qué parte del árbol soporta el agente y qué instancias existen | `GetParameterNames` |

Cada pedido tiene su respuesta (`GetResp`, `SetResp`…) o un mensaje de error con un código, como el `7006` de «permiso denegado» que verás en el laboratorio de permisos.

Dos novedades cambian el trabajo diario. La primera son los **comandos** y **eventos** dentro del propio árbol. Un comando es un nombre que termina en paréntesis, como `Device.Reboot()`, `Device.IP.Diagnostics.IPPing()` o `Device.DeviceInfo.FirmwareImage.2.Download()`, y se ejecuta con `Operate`; un evento termina en signo de exclamación, como `Device.Boot!`. Las pruebas del capítulo 9 y el firmware del capítulo 13 ya no son trucos de escribir parámetros y esperar un Inform: son comandos cuyo resultado llega en un `Notify`.

La segunda son las **rutas de búsqueda** (*search paths*). En TR-069, para saber el nombre de todas las redes Wi-Fi encendidas, había que leerlas todas y filtrar en el ACS. En USP se pide directamente:

```
Device.WiFi.SSID.[Enable==true].SSID
Device.Hosts.Host.*.HostName
Device.Hosts.Host.[Active==true].IPAddress
```

El asterisco quiere decir «todas las instancias» y lo que va entre corchetes, «solo las que cumplan esta condición». Menos idas y vueltas, menos datos de más.

Y los avisos se piden con **suscripciones** (*subscriptions*): el controlador crea una instancia en `Device.LocalAgent.Subscription` que dice qué vigilar, como «cuando aparezca un aparato nuevo en `Device.Hosts.Host`», y el agente avisa con un `Notify` apenas pasa, sin esperar a ninguna sesión. Es lo que permite que la aplicación del cliente muestre «se conectó un dispositivo nuevo» en el momento.

Compara tú las dos conversaciones con el mismo cambio.

> **Laboratorio interactivo: TR-069 frente a USP**
>
> Haz el mismo cambio, el nombre del Wi-Fi, con los dos protocolos. Mueve el tiempo de ida y vuelta por la red y cuántos parámetros cambias, y elige si el timbre de TR-069 entra o no. Aprieta «Hacer el cambio» y compara los mensajes de cada protocolo, sus bytes y el tiempo hasta que el cambio queda confirmado.
>
> Tamaños aproximados de mensajes típicos, con cifrado TLS en los dos casos. En USP, la conexión del agente con el intermediario se abrió al arrancar y no se cuenta aquí.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html#16-lab-1

## Varios controladores, cada uno con sus permisos

El cambio más importante de USP no es técnico sino de negocio: **el equipo puede tener varios dueños a la vez**, cada uno con lo suyo. El operador sigue siendo el que manda, pero puede darle a su propia aplicación móvil, o a un socio, un pedazo del equipo y nada más.

Los permisos viven en el propio árbol, en `Device.LocalAgent.ControllerTrust`. Cada controlador tiene un **rol** (*role*), y cada rol, una lista de **permisos** (*permissions*). Un permiso dice a qué parte del árbol se aplica (`Targets`, por ejemplo `Device.WiFi.`) y qué se puede hacer allí con cuatro letras, al estilo de los permisos de archivos: `r` leer, `w` escribir, `x` ejecutar comandos y `n` recibir avisos; un guion donde no se puede. `rw-n` quiere decir «leer, escribir y recibir avisos, pero no ejecutar».

En Fibra Ejemplo, los roles quedan así:

| Controlador | Lo que puede | Lo que no |
|---|---|---|
| ACS del operador | Todo el árbol | — |
| Aplicación del cliente | Leer y cambiar el Wi-Fi, ver los aparatos conectados, pausar uno, reiniciar el equipo | Tocar el firmware, la conexión a Internet o los permisos de los demás |
| Servicio de seguridad de un socio | Ver los aparatos conectados y recibir un aviso cuando aparece uno nuevo | Cambiar cualquier cosa |

Si la aplicación pide algo fuera de su rol, el agente lo rechaza él mismo, sin consultar al operador. La seguridad del capítulo 14 se mantiene: cada controlador se identifica con su certificado, y nadie se otorga permisos solo.

> **Laboratorio interactivo: Permisos por controlador**
>
> Tres controladores y seis partes del árbol. Marca para cada uno qué puede leer, escribir, ejecutar o vigilar, y mira cómo se arma su cadena de cuatro letras. Después elige un controlador y una acción, aprieta «Pedir» y mira si el agente la cumple o contesta con el error 7006.
>

>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html#16-lab-2

> **En la práctica.** Para el negocio, los varios controladores abren productos que con TR-069 eran difíciles: el Wi-Fi que el cliente maneja desde su celular, el control parental, servicios de seguridad o de hogar inteligente de terceros sobre el mismo equipo. También abren preguntas nuevas, que conviene responder antes de firmar con un socio: qué parte del árbol ve, qué datos de la casa recibe y cómo se le corta el acceso si el contrato termina. La respuesta técnica es un rol; la respuesta de negocio, un contrato que diga lo mismo.

## El mismo árbol TR-181

La buena noticia para quien recorrió todo el curso: **lo aprendido sigue sirviendo.** USP usa el mismo modelo de datos TR-181 de la parte 3. `Device.WiFi.SSID.1.SSID` se llama igual, los perfiles por marca del capítulo 6 siguen siendo necesarios, y las extensiones del fabricante (`X_…`) siguen existiendo.

Lo que cambia es poco y está a la vista:

- **Aparecen objetos nuevos** para el propio protocolo, sobre todo `Device.LocalAgent`, con los controladores, los transportes, las suscripciones y los permisos. Ocupan el lugar que en TR-069 tenía `Device.ManagementServer`.
- **Los comandos y eventos** pasan a ser parte del árbol, como viste arriba.
- **El árbol `InternetGatewayDevice` de TR-098 no existe en USP.** Los equipos que todavía lo usan, como el lote antiguo de la marca C de Fibra Ejemplo, tienen que pasar primero a `Device` con un firmware nuevo, o quedarse en TR-069 hasta que se reemplacen.

## Convivir y migrar

Hay cientos de millones de equipos con TR-069 en el mundo, y ningún operador los va a cambiar de un día para otro. Por años, los dos protocolos conviven, y la migración se hace por etapas:

*Diagrama: **La migración de Fibra Ejemplo a USP, en cuatro etapas.** De izquierda a derecha. En la primera, toda la flota habla TR-069 con el ACS. En la segunda, los equipos nuevos llegan con los dos protocolos, y el ACS, que ya habla los dos, los gestiona por TR-069 mientras se prueba USP con un lote piloto. En la tercera, los equipos con los dos protocolos pasan a USP para las funciones nuevas (la aplicación del cliente, los avisos en tiempo real) y siguen usando TR-069 para lo de siempre. En la cuarta, los equipos solo TR-069 que quedan son los más viejos y se van retirando al ritmo de su vida útil. Debajo de cada etapa, qué porcentaje de la flota habla cada protocolo y qué hace falta para pasar a la siguiente.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/16-tr-369-usp.html#16-diagrama-3))

Lo que Fibra Ejemplo decide en cada etapa:

- **Un controlador que hable los dos.** Muchas plataformas, comerciales y abiertas, gestionan TR-069 y USP desde una misma pantalla, con la misma ficha de equipo. Así, para el agente de atención, el protocolo es invisible.
- **Equipos con los dos protocolos.** En la compra, el pliego del capítulo 6 ya no dice «TR-069 con TR-181», sino «TR-069 y USP, con TR-181».
- **Cómo encuentra el agente a su controlador.** Como en la instalación sin tocar del capítulo 7: de fábrica, por DHCP o, en un equipo que ya habla TR-069, porque el ACS le escribe por TR-069 los datos de su controlador USP en `Device.LocalAgent`. El ACS viejo presenta al nuevo.
- **Un dueño de cada cosa.** Si un equipo habla los dos protocolos, hay que decidir quién manda en qué, para que el ACS y el controlador USP no se pisen escribiendo el mismo parámetro.
- **El intermediario de mensajes es una pieza más.** Mantener cien mil conexiones abiertas cuesta memoria, y el peor día del capítulo 15 tiene su versión USP: cuando vuelve la luz, cien mil agentes se reconectan al intermediario a la vez. Las mismas defensas sirven: reintentos crecientes al azar y capacidad para el pico.

> **Un caso real.** Un operador FTTH de la región empezó su paso a USP por donde más valor veía: la aplicación del cliente. Compró sus equipos nuevos con los dos protocolos, dejó el ACS de siempre a cargo de la configuración y del firmware, y usó USP solo para la aplicación, con un rol que permitía manejar el Wi-Fi y pausar aparatos. Las llamadas por «cambiar la clave del Wi-Fi» bajaron porque los clientes lo hacían solos, al instante. Dos años después, con la mayoría de la flota renovada, empezó a mover también los diagnósticos a USP. La lección: la migración no necesita una fecha de corte; avanza función por función, empezando por la que el cliente nota.

Antes de cerrar, haz correr un agente USP de verdad.

### Práctica (en la terminal): Un agente USP, un intermediario MQTT y un controlador de prueba en tu computadora

Vas a compilar **OB-USP-Agent**, el agente USP de código abierto que publica el Broadband Forum, conectarlo a un intermediario **Mosquitto** y pedirle un valor con un controlador de prueba de unas cuarenta líneas escrito en **Python**. Todo corre en tu computadora y solo usa paquetes de Ubuntu: el agente se compila desde su código fuente y Mosquitto viene como paquete. El agente está hecho para Linux. En Windows, usa WSL con Ubuntu 24.04, como en el capítulo 3. En macOS, usa una máquina virtual con Ubuntu, por ejemplo con Multipass (`brew install --cask multipass`, `multipass launch 24.04 --name usp` y `multipass shell usp`), y dentro de ella los mismos comandos. La compilación tarda unos minutos la primera vez.

```
sudo apt-get update
sudo apt-get install -y build-essential autoconf automake libtool pkg-config git libssl-dev libcurl4-openssl-dev libsqlite3-dev libz-dev libmosquitto-dev mosquitto python3-venv
mkdir usp-lab
cd usp-lab
git clone https://github.com/BroadbandForum/obuspa.git
cd obuspa
autoreconf --force --install
./configure --disable-websockets
make
cd ..
```

1. Con esos comandos instalas las herramientas para compilar, las bibliotecas que usa el agente y Mosquitto, bajas el código del agente y lo compilas sin WebSockets, porque aquí solo hace falta MQTT. El programa queda en `usp-lab/obuspa/obuspa`.
2. En la carpeta `usp-lab`, crea un archivo `agente.txt` (por ejemplo con `nano agente.txt`) con esta configuración de fábrica. Dice cómo se llama el agente, a qué intermediario se conecta y quién es su controlador:

```
Device.LocalAgent.EndpointID "os::012345-FEJ0001203"
Device.LocalAgent.MTP.1.Alias "cpe-1"
Device.LocalAgent.MTP.1.Enable true
Device.LocalAgent.MTP.1.Protocol "MQTT"
Device.LocalAgent.MTP.1.MQTT.ResponseTopicConfigured "/usp/agent"
Device.LocalAgent.MTP.1.MQTT.Reference "Device.MQTT.Client.1"
Device.MQTT.Client.1.Alias "cpe-1"
Device.MQTT.Client.1.Enable true
Device.MQTT.Client.1.BrokerAddress "127.0.0.1"
Device.MQTT.Client.1.BrokerPort "1884"
Device.MQTT.Client.1.ProtocolVersion "5.0"
Device.MQTT.Client.1.TransportProtocol "TCP/IP"
Device.MQTT.Client.1.KeepAliveTime "60"
Device.MQTT.Client.1.Username ""
Device.MQTT.Client.1.Password ""
Device.MQTT.Client.1.ClientID ""
Device.LocalAgent.Controller.1.Alias "cpe-1"
Device.LocalAgent.Controller.1.Enable true
Device.LocalAgent.Controller.1.EndpointID "self::usp-controller"
Device.LocalAgent.Controller.1.AssignedRole "Device.LocalAgent.ControllerTrust.Role.1"
Device.LocalAgent.Controller.1.MTP.1.Alias "cpe-1"
Device.LocalAgent.Controller.1.MTP.1.Enable true
Device.LocalAgent.Controller.1.MTP.1.Protocol "MQTT"
Device.LocalAgent.Controller.1.MTP.1.MQTT.Reference "Device.MQTT.Client.1"
Device.LocalAgent.Controller.1.MTP.1.MQTT.Topic "/usp/controller"
Internal.Reboot.Cause "LocalFactoryReset"
```

3. Crea en la misma carpeta el controlador de prueba, `controlador.py`. Arma a mano un registro USP con un `Get`, lo publica en el tema del agente y muestra los textos de la respuesta:

```
import re, sys, time
import paho.mqtt.client as mqtt
from paho.mqtt.packettypes import PacketTypes
from paho.mqtt.properties import Properties

AGENTE = "os::012345-FEJ0001203"
CONTROLADOR = "self::usp-controller"
RUTA = sys.argv[1] if len(sys.argv) > 1 else "Device.DeviceInfo."

def varint(v):
    b = b""
    while v > 127:
        b += bytes([v & 127 | 128]); v >>= 7
    return b + bytes([v])

def campo(n, d):  # un campo de protobuf con largo: texto o mensaje
    d = d.encode() if isinstance(d, str) else d
    return varint(n << 3 | 2) + varint(len(d)) + d

encabezado = campo(1, "get-1") + b"\x10\x01"           # msg_id y tipo GET
cuerpo = campo(1, campo(1, campo(1, RUTA)))            # request > get > param_paths
msg = campo(1, encabezado) + campo(2, cuerpo)
record = campo(1, "1.3") + campo(2, AGENTE) + campo(3, CONTROLADOR) + campo(7, campo(2, msg))

def al_recibir(cliente, datos, m):
    print(f"Respuesta del agente: {len(m.payload)} bytes. Textos que trae:")
    for t in re.findall(rb"[ -~]{3,}", m.payload):
        print("   ", t.decode())

c = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, protocol=mqtt.MQTTv5)
c.on_message = al_recibir
c.connect("127.0.0.1", 1884)
c.subscribe("/usp/controller")
c.loop_start()
time.sleep(1)
p = Properties(PacketTypes.PUBLISH)
p.ResponseTopic = "/usp/controller"
c.publish("/usp/agent", record, properties=p)
print(f"Get enviado al agente: {len(record)} bytes, pidiendo {RUTA}")
time.sleep(5)
c.loop_stop()
```

4. Abre tres terminales en la carpeta `usp-lab`. En la primera, arranca Mosquitto con su registro a la vista (`-v`) en el puerto 1884, para no chocar con el servicio que Ubuntu deja corriendo en el 1883 al instalar el paquete; así solo acepta conexiones de tu propia computadora. En la segunda, arranca el agente, también con su registro a la vista. En la tercera, prepara Python con la biblioteca de MQTT y corre el controlador dos veces, la segunda con otra rama del árbol:

```
mosquitto -v -p 1884
obuspa/obuspa -p -v4 -r agente.txt -f usp.db
python3 -m venv venv
venv/bin/pip install paho-mqtt
venv/bin/python controlador.py
venv/bin/python controlador.py Device.LocalAgent.MTP.
```

5. Al terminar, detén el agente y Mosquitto con Ctrl+C. Si cambias `agente.txt`, borra antes `usp.db`: el agente lee su configuración de fábrica solo cuando no encuentra su base.

**Qué observar:** el `Get` que manda el controlador ocupa menos de cien bytes, sin XML: las rutas y los nombres se leen, pero el resto son números de campo. En el registro del agente (la opción `-p` lo muestra decodificado) verás llegar el `Get` y salir el `GetResp`, con los parámetros de `Device.DeviceInfo.` y sus valores. En la terminal de Mosquitto verás que el agente se conectó una sola vez, al arrancar, y **no se desconectó**: cada corrida del controlador entra, pregunta y sale, mientras la conexión del agente sigue abierta y lista. Esa es la diferencia con TR-069: no hubo timbre, ni Inform, ni sesión que abrir. El agente de ejemplo trae un árbol pequeño, sin Wi-Fi ni hosts, porque está pensado para que cada fabricante le agregue el suyo. Si el agente no responde, revisa en su registro que `EndpointID` y los temas coincidan con los del controlador.

## El cierre del curso

Fibra Ejemplo recorrió en dieciséis capítulos el camino completo de la gestión remota. Entendió el mapa y quién configura qué; escuchó la conversación entre sus equipos y el ACS; ordenó el árbol de datos de tres marcas; instaló sin tocar, atendió llamadas con diagnósticos y cuidó el Wi-Fi; cambió cien mil equipos y su firmware sin romper ninguno; y aprendió a proteger el ACS, a dimensionarlo para el peor día y a prepararse para USP. La regla del capítulo 1 sigue en pie y ahora tiene herramientas detrás: todo lo que se puede resolver por la red se resuelve por la red; la visita queda para lo físico.

Para seguir, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) profundiza en los protocolos que sostienen todo esto, y [Cómo funciona un telco](https://aaramirez.github.io/telco/) muestra el resto del operador alrededor del ACS.

La idea con la que termina el capítulo, y el curso: **USP mantiene el modelo de datos y cambia la conversación: conexión abierta, mensajes livianos y varios dueños con permisos.**

### Pruébate

- **¿Qué tres límites de TR-069 resuelve USP?**
  Respuesta: Las sesiones pesadas en XML con muchas idas y vueltas, la necesidad de despertar al equipo con un timbre para hablarle, y que el equipo tiene un solo dueño (una sola dirección de ACS).
- **¿Por qué con USP sobre MQTT ya no hace falta el Connection Request?**
  Respuesta: Porque el agente abre una conexión hacia el intermediario y la deja abierta, con mensajes de mantenimiento; el controlador puede publicar un mensaje en el tema del agente en cualquier momento y le llega por esa conexión.
- **¿Qué diferencia hay entre un comando y un evento en el árbol de USP? Da un ejemplo de cada uno.**
  Respuesta: Un comando es algo que el controlador manda ejecutar con `Operate`, y su nombre termina en paréntesis, como `Device.Reboot()`; un evento es algo que el agente avisa con `Notify`, y su nombre termina en signo de exclamación, como `Device.Boot!`.
- **¿Qué quiere decir el permiso `r--n` sobre `Device.Hosts.`?**
  Respuesta: Que ese controlador puede leer la lista de aparatos conectados y recibir avisos cuando cambia, pero no escribir ni ejecutar comandos en esa parte del árbol.
- **¿Qué parte de lo aprendido sobre TR-181 sigue sirviendo con USP y qué cambia?**
  Respuesta: Sirve todo el árbol `Device` y sus nombres, los perfiles por marca y las extensiones del fabricante. Cambia que aparece `Device.LocalAgent` para el propio protocolo, que comandos y eventos son parte del árbol, y que el árbol antiguo `InternetGatewayDevice` no existe en USP.
- **¿Cómo puede un equipo que ya habla TR-069 enterarse de su controlador USP?**
  Respuesta: El ACS le escribe por TR-069 los datos del controlador y del transporte en `Device.LocalAgent`, porque los dos protocolos comparten el árbol; también puede venir de fábrica o por DHCP.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funcionan los niveles de calidad de servicio (QoS 0, 1 y 2) de MQTT y cuál conviene para mensajes de gestión?
   Pista: busca «MQTT QoS levels».
2. ¿Qué es la seguridad de punta a punta de USP (*session context*) y por qué puede hacer falta aunque la conexión con el intermediario ya vaya cifrada con TLS?
   Pista: busca «USP end-to-end message exchange session context».
3. ¿Qué es prplMesh o RDK-B, y qué papel juegan los programas de código abierto en los equipos de la casa que hablan USP?
   Pista: busca «prpl Foundation prplOS USP».
4. ¿Qué es un esquema `.proto` y cómo sigue funcionando un programa viejo cuando la norma agrega campos nuevos a un mensaje?
   Pista: busca «protobuf backward compatibility field numbers».
5. ¿Qué es Matter y en qué se parece y en qué no a USP como forma de gestionar aparatos de la casa?
   Pista: busca «Matter smart home standard CSA».

### Para saber más

- [Especificación de TR-369, User Services Platform (Broadband Forum, inglés)](https://usp.technology/specification/index.htm) · norma
- [OB-USP-Agent, el agente USP de código abierto del Broadband Forum (inglés)](https://github.com/BroadbandForum/obuspa) · herramienta
- [Modelo de datos TR-181 para USP, con Device.LocalAgent (Broadband Forum, inglés)](https://usp-data-models.broadband-forum.org/tr-181-2-17-0-usp.html) · referencia
- [MQTT: el protocolo y sus implementaciones (inglés)](https://mqtt.org/) · lectura
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

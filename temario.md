---
titulo: "Tabla de contenido"
curso: "Gestión remota de equipos (ACS)"
url: https://aaramirez.github.io/gestion-remota-de-equipos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

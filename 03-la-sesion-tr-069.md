---
titulo: "La sesión TR-069 paso a paso"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/03-la-sesion-tr-069.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

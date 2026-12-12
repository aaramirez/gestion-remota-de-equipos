---
titulo: "El ACS entre los demás sistemas: quién configura qué"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

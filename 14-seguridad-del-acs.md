---
titulo: "Seguridad del ACS y del equipo del cliente"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/14-seguridad-del-acs.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

---
titulo: "Las órdenes: leer, escribir, crear, descargar y reiniciar"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/04-las-ordenes-del-acs.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

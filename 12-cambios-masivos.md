---
titulo: "Campañas y cambios masivos sin romper nada"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/12-cambios-masivos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

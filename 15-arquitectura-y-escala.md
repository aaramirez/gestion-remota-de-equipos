---
titulo: "La arquitectura de un ACS y el peor día del año"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/15-arquitectura-y-escala.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

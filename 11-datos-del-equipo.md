---
titulo: "El equipo como sensor: recolección de datos y cuidado proactivo"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

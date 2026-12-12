---
titulo: "Diagnósticos remotos: el ACS en la llamada de soporte"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

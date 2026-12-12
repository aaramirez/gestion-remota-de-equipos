---
titulo: "El Wi-Fi de la casa, gestionado desde el operador"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

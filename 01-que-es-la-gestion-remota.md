---
titulo: "La visita que no se hizo: qué es la gestión remota de equipos"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La visita que no se hizo: qué es la gestión remota de equipos

*El operador deja un equipo en cada casa y responde por él. Este capítulo muestra qué se puede arreglar por la red, qué exige ir y por qué esa frontera cambia las cuentas de todas las áreas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html.

Un martes a las nueve de la noche, una clienta llama a su operador de Internet. Dice que el Wi-Fi «no anda» en el cuarto de su hija. La historia puede terminar de dos maneras.

En la primera, el agente le pide que reinicie el equipo, espera, le pide que lo reinicie otra vez y, como nada cambia, agenda una visita técnica para el jueves. El jueves llega un técnico en camioneta, entra a la configuración del equipo, cambia el canal del Wi-Fi y se va. Fueron dos días sin buen servicio, una camioneta, un técnico y una hora de trabajo para mover un número.

En la segunda, el agente escribe el número de cliente, ve en su pantalla el equipo de esa casa, nota que el Wi-Fi está en un canal que comparten los doce vecinos del edificio y lo cambia a uno libre. Seis minutos después la clienta cuelga contenta. Nadie fue a ninguna casa.

La diferencia entre las dos historias no es el agente: es la **gestión remota de equipos** (*remote device management*), la capacidad del operador de configurar, actualizar y diagnosticar por la red los equipos que tiene en casa de sus clientes. De eso trata este curso, y este capítulo dibuja el mapa: qué equipos son, qué se puede hacer sin ir, qué no, quién lo usa y cuánto cambia las cuentas.

*Diagrama: **Dónde estamos.** Tres franjas: a la izquierda, la casa del cliente con sus equipos; en el medio, la red del operador; a la derecha, los sistemas del negocio. La línea naranja gruesa es la fibra, que llega de la OLT a la ONT. Las flechas rosadas son la gestión remota: cada equipo de la casa llama por la red al servidor de autoconfiguración (ACS), y el ACS le devuelve órdenes en esa misma llamada. A la derecha, las pantallas de atención, el CRM y el inventario le piden al ACS lo que necesitan. Este curso vive en las flechas rosadas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-1))

## El equipo del cliente: lo que el operador deja en cada casa

Todo lo que el operador instala dentro de la casa se llama **CPE** (*Customer Premises Equipment*, equipo en las instalaciones del cliente). En una red de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) suelen ser cuatro tipos de aparatos:

- **La ONT** (*Optical Network Terminal*, terminal de red óptica), la caja donde termina la fibra y la luz se convierte en datos. Muchas veces trae adentro el **router** (enrutador), que reparte la conexión entre los dispositivos de la casa, y el **Wi-Fi**, la red inalámbrica que sigue las normas IEEE 802.11. Otras veces la ONT y el router son dos cajas separadas.
- **Los puntos de Wi-Fi adicionales**: extensores o equipos **de malla** (*mesh*), varios puntos que trabajan como una sola red para cubrir una casa grande.
- **El decodificador** (*set-top box*, STB), la caja que recibe la televisión por la red y la muestra en el televisor.
- **El teléfono**: un puerto de voz en la propia ONT o un adaptador aparte, al que se conecta el teléfono fijo de siempre.

Esos aparatos están en la casa del cliente, pero en la mayoría de los operadores siguen siendo del operador. Se entregan en **comodato** (*loan for use*, préstamo de uso): el cliente los usa mientras tenga el servicio y los devuelve al darse de baja. Hay tres razones de fondo:

1. **El operador responde por el servicio hasta el Wi-Fi**, no solo hasta la puerta. Si el Wi-Fi anda mal, para el cliente «el Internet anda mal», y el reclamo llega al operador.
2. **Un equipo uniforme es un equipo gestionable.** Si cada cliente comprara el suyo, habría cientos de modelos y nadie podría configurarlos a todos de la misma manera.
3. **Un equipo vulnerable es un problema de toda la red.** Un router con una falla de seguridad puede terminar atacando a otros. El operador necesita poder actualizarlo.

Para el área de finanzas, el comodato tiene otra cara: decenas de miles de equipos que son **activos** (*assets*) del operador, repartidos en casas ajenas, que hay que inventariar y recuperar. Volveremos a eso.

### Práctica (en la terminal): Encuentra el CPE de tu casa

Vas a ver la dirección del equipo que te conecta a Internet y su dirección física, que dice quién lo fabricó. Solo se lee: no cambia nada.

```
# Windows (PowerShell)
ipconfig
arp -a

# macOS
route -n get default
arp -a

# Linux
ip route
ip neigh
```

1. Busca la **puerta de enlace** (*default gateway*): en Windows, la línea «Puerta de enlace predeterminada»; en macOS, `gateway`; en Linux, la dirección después de `default via`. Suele ser algo como `192.168.1.1` o `192.168.0.1`.
2. En la salida de `arp -a` o `ip neigh`, busca esa dirección y anota la **dirección MAC** (*Media Access Control address*, dirección de control de acceso al medio) que aparece al lado: seis pares de caracteres como `a4-91-b1-…` (Windows los separa con guiones; macOS y Linux, con dos puntos).
3. Copia los primeros seis caracteres y búscalos en [maclookup.app](https://maclookup.app/), un buscador público y gratuito de fabricantes.

**Qué observar:** la puerta de enlace es tu CPE, la frontera entre tu casa y la red del operador. Los primeros seis caracteres de la MAC identifican al fabricante: casi siempre es una marca de equipos para operadores, no una que se vende en tiendas. Si en tu casa hay un router propio detrás del equipo del operador, verás el tuyo, no el del operador. Algunos equipos muestran una MAC «aleatoria» que el buscador no reconoce.

## La analogía del mecánico a distancia

> **Imagínalo así.** Piensa en un auto moderno. El fabricante puede, sin que lo lleves al taller, actualizar el software del GPS, ajustar la radio, leer los códigos de falla del motor y avisarte que te toca un cambio de aceite. Lo hace porque el auto tiene su propia conexión y, cada tanto, se comunica con la computadora del taller. Pero si se pincha una llanta o se rompe un espejo, nadie lo arregla por Internet: alguien tiene que ir con las manos.

En la gestión remota, el auto es el equipo de la casa, el taller es el operador y la computadora del taller es el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración): un **servidor** (*server*), una computadora que da un servicio a otras, que conoce a cada equipo, guarda su configuración y le da órdenes.

El idioma entre los dos lo fija una norma del **Broadband Forum**, el consorcio de la industria de banda ancha: **TR-069** (*Technical Report 069*, informe técnico 069), cuyo nombre oficial es **CWMP** (*CPE WAN Management Protocol*, protocolo de gestión del equipo del cliente desde la red del operador). Se publicó en 2004 y hoy lo habla la gran mayoría de los routers y ONT residenciales. Su sucesor es **TR-369**, llamado **USP** (*User Services Platform*, plataforma de servicios de usuario). Los dos hablan del mismo catálogo de datos, el **modelo de datos** (*data model*) **TR-181**, un árbol donde cada dato del equipo tiene un nombre fijo, como `Device.WiFi.SSID.1.SSID` para el nombre de la red.

La analogía tiene un detalle que conviene retener desde ya: **es el auto el que llama al taller**, no al revés. El equipo de la casa suele estar detrás de **NAT** (*Network Address Translation*, traducción de direcciones de red), que comparte una dirección pública entre varios aparatos, y desde afuera no se le puede hablar directamente. Por eso el equipo llama al ACS cuando arranca y cada cierto tiempo, y el ACS aprovecha esa llamada para darle sus órdenes. Si el ACS tiene apuro, solo puede tocarle el timbre para que llame antes. El capítulo 3 cuenta esa conversación mensaje por mensaje; el capítulo 28 de [Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) la presenta en una página.

## Lo que se puede hacer sin ir

Casi todo lo que el operador le hace a un equipo a distancia cabe en cinco verbos:

| Verbo | Ejemplos | Por dentro |
|---|---|---|
| **Configurar** | Cuenta de Internet, línea de voz, control parental, puertos para la consola | Escribe parámetros y crea objetos del árbol TR-181 (cap. 4, 7 y 8) |
| **Cambiar el Wi-Fi** | Nombre, clave, canal, banda, red de invitados | Escribe parámetros de `Device.WiFi` (cap. 10) |
| **Reiniciar** | Reiniciar o volver a valores de fábrica | Órdenes `Reboot` y `FactoryReset` (cap. 4) |
| **Actualizar** | Instalar una versión nueva del **firmware**, el software interno del equipo | Orden `Download` con la dirección del archivo (cap. 13) |
| **Diagnosticar** | Ver si está en línea, sus dispositivos conectados y la señal de la fibra; un **ping** (la prueba que mide si algo responde y cuánto tarda) o una prueba de velocidad | Lee parámetros y le pide al equipo que corra pruebas (cap. 9 y 11) |

Hay un sexto verbo que no se ve pero que sostiene a los otros: **saber**. El ACS sabe qué modelo hay en cada casa, qué firmware tiene, cuándo llamó por última vez y cómo estaba su Wi-Fi ayer. Con eso, el agente de atención deja de preguntar «¿qué luces tiene encendidas?» y empieza a mirar.

Así se ve una de las tareas más comunes, cambiar la clave del Wi-Fi, de punta a punta:

*Diagrama: **Cambiar la clave del Wi-Fi sin visita.** Cuatro participantes: la clienta, el agente de atención con su pantalla, el ACS y el equipo de la casa; el tiempo corre hacia abajo. En la fase de consulta (② y ③) el agente busca el equipo y ve su ficha. En la de orden (④ a ⑧) el ACS despierta al equipo con un *Connection Request*, el equipo llama y se presenta con un *Inform*, recibe la orden `SetParameterValues` con la clave nueva y confirma con estado 0, que quiere decir «aplicado». En la de aviso (⑨ y ⑩) la confirmación vuelve hasta la clienta. Las flechas rosadas son mensajes entre sistemas; las grises, la conversación telefónica. Todo cabe en menos de un minuto. En la sesión real hay un par de mensajes más entre ⑥ y ⑦, que el capítulo 3 muestra uno por uno.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-2))

Pruébalo tú: en este laboratorio eres el agente, y el equipo de la casa responde, o no, según el escenario.

> **Laboratorio interactivo: Consola del agente: el equipo de la casa 1203**
>
> Elige un escenario y aprieta una acción. Mira viajar los mensajes entre tu pantalla, el ACS y el equipo, y lee qué respondió. Con «Anterior» y «Siguiente» recorres el mismo flujo mensaje por mensaje, hacia adelante y hacia atrás; marca «Paso a paso» para que una acción empiece detenida en el primer paso. Prueba después con «Fibra cortada» o «Equipo desenchufado»: ¿qué ve el ACS cuando el equipo no llama?
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-3

### Práctica (en el navegador): Lo que ve el ACS, en pequeño: la página de tu router

Abre en el navegador la dirección de la puerta de enlace que encontraste en la práctica anterior (por ejemplo `http://192.168.1.1`). Si te pide usuario y clave, suelen estar en la etiqueta del equipo. **Solo mira: no cambies nada.** Si no tienes la clave o el operador bloqueó el acceso, salta al paso 3.

1. En la página de estado (*Status*), anota el modelo, la versión de firmware y el tiempo encendido (*uptime*).
2. Busca una sección llamada «TR-069», «Gestión remota», «ACS» o *Remote management*. Si existe, mira si tiene una dirección de ACS escrita y un intervalo de aviso periódico (*Periodic Inform Interval*).
3. Si no pudiste entrar, busca en la web «manual» y el modelo de tu equipo, y encuentra en el manual esa misma sección.

**Qué observar:** el modelo, el firmware y el tiempo encendido son de los primeros datos que el ACS lee de cada equipo. Si encuentras una dirección de ACS, tu operador gestiona tu equipo a distancia; muchas veces esa sección está oculta o bloqueada para el cliente, justamente para que nadie la cambie por error. El intervalo, si aparece, dice cada cuántos segundos tu equipo llama al operador «solo para reportarse».

## Lo que siempre exige visita

La gestión remota tiene un límite claro: **el ACS solo puede hablar con un equipo que lo llama**. Y para llamar, el equipo necesita estar encendido, tener luz en la fibra y una conexión que funcione. Todo lo que rompe esa cadena es físico, y lo físico exige ir:

- **La fibra rota o doblada.** Un poste caído, un cable pisado, un conector sucio. La luz no llega o llega muy débil, y el equipo queda mudo.
- **El equipo quemado o sin energía.** Una tormenta eléctrica, una gotera, una fuente de alimentación dañada. Si no enciende, no llama.
- **El equipo mal ubicado.** El ACS puede medir que el Wi-Fi no llega al tercer piso, pero no puede mover la caja ni tender un cable. Puede, eso sí, darle al técnico el diagnóstico antes de salir.
- **Las instalaciones y las mudanzas.** Alguien tiene que llevar la fibra hasta la casa nueva.

Cuando el equipo no llama, el ACS es ciego, y la pregunta pasa a otro sistema: la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las ONT de una zona. La OLT sí sabe si a esa ONT le llega luz. Si dice **LOS** (*Loss of Signal*, pérdida de señal), el problema es la fibra. Si recibió un ***dying gasp*** («último suspiro»), el aviso que la ONT manda al quedarse sin energía, lo primero es preguntar si se fue la luz en la casa. El capítulo 2 reparte el trabajo entre la OLT, el ACS y los demás sistemas.

*Diagrama: **¿Remoto o visita?** El árbol que sigue un agente bien entrenado, de arriba hacia abajo. La primera pregunta es si el equipo llamó hace poco al ACS. Si llamó (rama izquierda), casi todo lo que no es físico se resuelve a distancia; lo físico, como la ubicación, sale en visita pero con el diagnóstico hecho. Si no llamó (rama derecha), se le pregunta a la OLT: sin luz, la visita es para la fibra; con un «último suspiro», basta con revisar la energía en la casa; con luz pero sin llamadas al ACS, el problema está en la gestión y lo resuelve soporte a distancia. En verde lo que se resuelve sin ir; en naranja, lo que exige visita; en violeta, lo que se resuelve hablando con el cliente.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-3))

Ahora clasifica tú. Los reclamos de este laboratorio son los típicos de cualquier operador FTTH.

> **Laboratorio interactivo: ¿Remoto o visita?**
>
> Lee cada reclamo y decide si se resuelve por la red o exige que alguien vaya. Después de cada respuesta verás por qué, y con qué sistema. Al final, compara cuántas visitas habría sin un ACS y cuántas con él.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-1

## Quién lo usa y para qué

Un ACS no es una herramienta del área técnica. En un operador mediano, la usan a diario personas de casi todas las áreas, cada una con su propia ventana y sus propios permisos:

- **Atención al cliente** (el primer nivel, quienes atienden la llamada): ve la ficha del equipo, cambia el nombre y la clave del Wi-Fi, reinicia. Su meta es resolver en la primera llamada.
- **Soporte técnico** (el segundo nivel): corre diagnósticos, lee parámetros avanzados, reaplica la configuración de un equipo que quedó mal.
- **El NOC** (*Network Operations Center*, centro de operaciones de red): mira la flota entera. Si cientos de equipos de un barrio dejan de llamar al mismo tiempo, hay una falla en la red, no en las casas.
- **Campo** (los técnicos que instalan y reparan): confirma desde el celular que el equipo recién instalado ya se presentó al ACS y recibió su configuración, antes de irse.
- **Ventas**: si el ACS muestra que el Wi-Fi no llega a toda la casa, hay una razón concreta para ofrecer un punto de malla, y si el cliente sube de plan, de 200 a 500 Mbps por ejemplo, el ACS ayuda a ver si su equipo puede con esa velocidad.
- **Finanzas**: sabe cuántos equipos hay en la calle, de qué modelo, cuáles están en casas de clientes dados de baja y cuántas visitas se evitaron.
- **Ingeniería**: prepara las configuraciones por modelo, las actualizaciones de firmware y los cambios masivos.

*Diagrama: **Quién usa el ACS.** En el centro, el ACS; alrededor, las siete áreas que lo usan, cada una con lo que hace. La etiqueta de abajo de cada recuadro es su permiso: **ver** (solo lee), **un equipo** (puede actuar sobre un equipo a la vez) o **la flota** (puede cambiar miles a la vez). Cuanto más alcance tiene un permiso, menos personas lo tienen: un error de atención afecta a una casa, uno de ingeniería, a cien mil.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-4))

El reparto de permisos no es burocracia. Un ACS es la herramienta más poderosa del operador sobre la casa del cliente: con un clic se cambia la configuración de un equipo, y con otro, la de todos. Por eso cada área ve solo lo que necesita, y todo queda registrado: quién cambió qué, cuándo y en qué equipo. Los capítulos 12 y 14 vuelven sobre esto.

> **En la práctica.** Antes de agendar una visita, un agente con ACS puede revisar en un minuto: ¿cuándo llamó el equipo por última vez?, ¿qué dice la OLT de la luz?, ¿cuántos dispositivos hay conectados y con qué señal?, ¿el firmware es el vigente? Si las cuatro respuestas están bien y el problema sigue, la visita sale con un diagnóstico en la orden de trabajo, y el técnico llega sabiendo qué buscar.

## Las cuentas que cambian

La gestión remota se justifica con tres cuentas que cualquier área de finanzas puede seguir.

**Visitas evitadas.** Una visita técnica, que en la industria se llama *truck roll* («hacer rodar el camión»), cuesta horas de técnico, vehículo, combustible, coordinación y, muchas veces, una segunda visita si el cliente no estaba. Cada reclamo que se resuelve por la red es una visita que no se paga. La cuenta es una multiplicación: equipos × reclamos que terminarían en visita × porcentaje que el ACS resuelve × costo de una visita.

**Llamadas más cortas y que no se repiten.** Con la ficha del equipo en pantalla, el agente no adivina. Baja el **tiempo medio de atención** (*Average Handle Time*, AHT) y sube la **resolución en el primer contacto** (*First Contact Resolution*, FCR), el porcentaje de casos que se cierran sin que el cliente tenga que volver a llamar.

**Clientes que no se van.** Esperar dos días por una visita para un problema que se arreglaba en seis minutos es una buena razón para cambiar de operador. Los operadores miden la **tasa de bajas** (*churn*), el porcentaje de clientes que se van cada mes, y la satisfacción con encuestas como el **NPS** (*Net Promoter Score*, índice de recomendación neta). Los reclamos mal resueltos se notan en los dos.

*Diagrama: **El mismo reclamo, dos caminos.** Arriba, con visita: la llamada, la espera de la agenda (que se cuenta en días y por eso la barra se corta), el viaje del técnico, el trabajo en la casa y el cierre de la orden. Abajo, a distancia: una sola llamada. A la derecha, cuántas personas y qué recursos intervienen en cada camino. Los tiempos son de ejemplo; en cada operador cambian, pero la proporción entre días y minutos se repite.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-5))

Las cuentas tienen también una columna de costos: el ACS se paga, sea en licencias de una plataforma comercial o en servidores y personas si se usa una de **código abierto** (*open source*), cuyo código es público, como GenieACS. Hay que integrarlo con los demás sistemas, preparar configuraciones por modelo y entrenar a las áreas. Mueve los números y mira cuándo se recupera.

> **Laboratorio interactivo: Calculadora de visitas evitadas**
>
> Mueve el número de equipos, cuántos reclamos terminan hoy en visita, el porcentaje que se resolvería a distancia, el costo de una visita y lo que cuesta el ACS: su puesta en marcha, que se paga una vez, y su operación de cada año. Las barras muestran el ahorro acumulado mes a mes durante dos años; la línea, lo gastado en el ACS. Donde las barras alcanzan a la línea, el ACS se pagó.
>
> Cifras de ejemplo, no de un operador real. La puesta en marcha incluye integrar el ACS con los demás sistemas y preparar las configuraciones; la operación, licencias o servidores y las personas que lo atienden.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-2

Hay un efecto que la calculadora no muestra y que a veces pesa más: la **cola de visitas**. Los técnicos son pocos y su agenda tiene un límite. Si llegan más reclamos que requieren visita de los que las cuadrillas pueden atender, la espera crece día tras día. Sacar de la cola los casos que se resuelven a distancia no solo ahorra esas visitas: acorta la espera de todos los demás, los que sí necesitan a alguien en la casa.

> **Laboratorio interactivo: La cola de visitas**
>
> Elige cuántos reclamos que piden visita llegan por día, cuántos técnicos hay y qué porcentaje resuelve el ACS a distancia. Aprieta «Reproducir el mes» y mira crecer, o vaciarse, la cola de visitas pendientes. La línea gris es el mismo mes sin ACS.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-lab-4

> **Un caso real.** En un operador FTTH de la región, la gestión remota empezó como una herramienta del área técnica, usada por pocas personas. El cambio grande llegó cuando la abrieron a atención al cliente, con una pantalla simple y pocos botones: ver la ficha, cambiar el Wi-Fi, reiniciar, correr una prueba. Las visitas por problemas de Wi-Fi bajaron de forma notoria y la agenda de los técnicos quedó libre para instalaciones, que son las que traen ingresos. La lección que suelen repetir estos operadores es que el valor no está en tener el servidor, sino en ponerlo en manos de quien atiende la llamada, con permisos acotados y un registro de cada cambio.

## El operador que recorre este curso

Para que las ideas no queden en el aire, todo el curso sigue a un mismo operador, inventado: **Fibra Ejemplo**. Sus datos son ficticios, elegidos para que las cuentas sean fáciles:

- **Cien mil clientes** de fibra hasta el hogar, en tres ciudades.
- **Equipos de tres marcas**, que llamaremos A, B y C: ONT con router y Wi-Fi de la marca A en la mayoría de las casas, equipos de malla de la marca B para las casas grandes y un lote antiguo de la marca C que todavía habla un modelo de datos viejo.
- **Un ACS** en `acs.ejemplo.com`, conectado al CRM (*Customer Relationship Management*, gestión de la relación con el cliente), donde vive la ficha de cada cliente, al inventario de equipos y a la mesa de ayuda.
- **Planes de ejemplo** de 200 y 500 Mbps, y una línea de voz opcional.

*Diagrama: **Fibra Ejemplo a lo largo del curso.** Las seis paradas son las seis partes del curso, de izquierda a derecha. Debajo de cada una, lo que le pasa a Fibra Ejemplo en esa parte: entender el mapa, escuchar la conversación entre el equipo y el ACS, ordenar el árbol de datos de tres marcas, instalar y atender sin visitas, cambiar cien mil equipos sin romper ninguno y sobrevivir al día en que todos llaman a la vez.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/01-que-es-la-gestion-remota.html#01-diagrama-6))

En el capítulo 2, Fibra Ejemplo pone orden entre sus sistemas: quién configura qué. En los capítulos 3 y 4 escuchamos a sus equipos conversar con el ACS. En la parte 3, sus ingenieros pelean con tres marcas que entienden la norma cada una a su manera. En la parte 4, instala sin tocar, atiende llamadas y cuida el Wi-Fi de sus clientes. En la parte 5, actualiza el firmware de toda la flota. Y en la parte 6, después de un corte eléctrico, cien mil equipos llaman al ACS en el mismo minuto.

Si los términos de redes de este capítulo (dirección IP, NAT, puerta de enlace) te resultan nuevos, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) los explica desde cero, y [Cómo funciona un telco](https://aaramirez.github.io/telco/) muestra el viaje completo de la fibra a Internet.

La regla con la que Fibra Ejemplo trabaja, y con la que termina este capítulo, es simple: **todo lo que se puede resolver por la red se resuelve por la red; la visita queda para lo físico.**

### Pruébate

- **¿Qué es un CPE y qué aparatos lo forman en una casa con fibra?**
  Respuesta: Es el equipo en las instalaciones del cliente: la ONT (muchas veces con router y Wi-Fi), los puntos de Wi-Fi adicionales o de malla, el decodificador de TV y el puerto o adaptador de voz.
- **¿Por qué el equipo de la casa suele ser del operador y no del cliente?**
  Respuesta: Porque el operador responde por el servicio hasta el Wi-Fi, porque equipos uniformes se pueden gestionar en masa y porque necesita actualizar equipos vulnerables. Se entrega en comodato y se recupera en la baja.
- **¿Cuáles son los cinco verbos de la gestión remota?**
  Respuesta: Configurar, cambiar el Wi-Fi, reiniciar, actualizar el firmware y diagnosticar; detrás de todos está «saber» qué equipo hay en cada casa y cómo está.
- **Un equipo no llama al ACS desde hace dos días. ¿Qué sistema conviene mirar y qué puede decir?**
  Respuesta: La OLT. Si dice LOS (pérdida de señal), el problema es la fibra y hace falta visita; si registró un dying gasp, el equipo se quedó sin energía; si ve luz, el problema está en la gestión y se revisa a distancia.
- **¿Por qué no todas las áreas tienen los mismos permisos en el ACS?**
  Respuesta: Porque el alcance de un error crece con el permiso: un cambio sobre un equipo afecta a una casa, uno sobre la flota puede afectar a todas. Cada área ve y hace solo lo que necesita, y todo queda registrado.
- **Además de ahorrar las visitas que evita, ¿qué otro efecto tiene la gestión remota sobre las visitas?**
  Respuesta: Acorta la cola: los técnicos quedan libres para los casos que sí son físicos, y la espera de esos clientes baja.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién reparte los prefijos de fabricante de las direcciones MAC y cómo se obtiene uno?
   Pista: busca «IEEE Registration Authority OUI».
2. ¿Cómo se gestiona a distancia un cablemódem en una red de cable coaxial (DOCSIS), y en qué se parece y en qué no a un ACS?
   Pista: busca «DOCSIS configuration file CMTS».
3. ¿Por qué muchos decodificadores de TV se gestionan desde la plataforma de televisión (el *middleware*) y no siempre desde el ACS?
   Pista: busca «IPTV middleware set-top box management».
4. ¿Cómo se calcula el NPS y qué críticas se le hacen como medida de satisfacción?
5. ¿Qué dice el regulador de telecomunicaciones de tu país sobre el equipo que el operador entrega en comodato: quién paga si se daña y si el cliente puede usar el suyo?
   Pista: busca el reglamento de servicios o de protección al usuario de tu regulador.

### Para saber más

- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura
- [TR-069: CPE WAN Management Protocol (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [USP, TR-369 (Broadband Forum, inglés)](https://usp.technology/) · lectura
- [GenieACS, un ACS de código abierto: código y documentación (inglés)](https://github.com/genieacs/genieacs) · referencia

---
titulo: "TR-181: el árbol de parámetros del equipo"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# TR-181: el árbol de parámetros del equipo

*Todo lo que el ACS puede leer o cambiar en un equipo tiene un nombre fijo dentro de un árbol. Este capítulo enseña a leer ese árbol: sus carpetas, sus fichas, sus números y sus dos versiones, la vieja y la nueva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html.

En la parte anterior escuchamos la conversación entre el equipo y el ACS: el equipo llama con un *Inform*, el ACS le da órdenes como `GetParameterValues` o `SetParameterValues`, y la sesión se cierra. Pero toda orden necesita decir **sobre qué** actúa. «Cambia la clave del Wi-Fi» no le sirve a una máquina: necesita la dirección exacta de ese dato dentro del equipo.

Una ingeniera de Fibra Ejemplo, el operador ficticio que recorre este curso, recibe un pedido del área de atención: «queremos ver en la pantalla del agente la potencia de la fibra de cada cliente». La pregunta que se hace no es de protocolo, es de geografía: **¿dónde vive ese dato?** La respuesta está en el **modelo de datos** (*data model*), el catálogo que dice cómo se llama cada dato del equipo, de qué tipo es y si se puede cambiar. El de hoy se llama **TR-181**, lo publica el **Broadband Forum** (el consorcio de la industria de banda ancha que también escribió TR-069) y este capítulo enseña a recorrerlo.

*Diagrama: **El árbol TR-181, visto desde arriba.** A la izquierda, la raíz `Device.`; de ella salen las ramas que más usa un operador, cada una con un color según la capa de red de la que habla: naranja para la fibra, verde para el enlace y la LAN, azul para la red IP, rosado para lo que es de aplicación o de gestión. Cada rama termina en algunas de sus hojas, los parámetros, en letra monoespaciada. Las marcas `{i}` indican que esa carpeta puede repetirse: una por banda de Wi-Fi, una por dispositivo conectado. A la derecha, el recuadro gris recuerda que las ramas `X_…` son del fabricante, no de la norma.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-1))

## La analogía del archivero

> **Imagínalo así.** Piensa en el archivero de una oficina antigua. Tiene cajones con etiquetas («Personal», «Proveedores»), dentro de cada cajón hay carpetas («Contratos», «Facturas») y dentro de cada carpeta hay fichas, cada una con un solo dato escrito. Para pedirle a alguien un dato, no le dices «búscame lo de aquel proveedor»: le dices «cajón Proveedores, carpeta Facturas, ficha 2025». Si todos los archiveros de la empresa están ordenados igual, cualquier persona encuentra cualquier dato en cualquier oficina.

El modelo de datos es ese archivero, y la norma garantiza que todos los equipos lo ordenen igual. Tiene dos tipos de piezas:

- Los **objetos** (*objects*) son los cajones y las carpetas. No guardan valores: agrupan. Su nombre termina en punto, como `Device.WiFi.` o `Device.DeviceInfo.`.
- Los **parámetros** (*parameters*) son las fichas. Cada uno guarda un solo valor: un texto, un número, un sí o un no. Su nombre no termina en punto, como `Device.DeviceInfo.SoftwareVersion`.

Todo cuelga de una sola **raíz** (*root*): `Device.` en TR-181. Por eso se habla de un **árbol** (*tree*): una raíz, ramas que se abren y hojas al final. Las hojas son los parámetros.

El árbol es la frontera de lo que se puede gestionar. Si un dato no tiene ficha en el archivero del equipo, el ACS no tiene cómo pedirlo ni cómo cambiarlo, por más que el equipo lo conozca por dentro.

## Nombres con puntos: leer una ruta de izquierda a derecha

La dirección completa de un dato se llama **ruta** (*path name*): los nombres de cada nivel, separados por puntos, desde la raíz hasta la hoja. Se lee de izquierda a derecha, de lo general a lo particular, como una dirección postal al revés (primero el país, al final el número de la casa).

| Pedazo | Qué es | En el archivero |
|---|---|---|
| `Device` | La raíz: el equipo completo | El archivero |
| `WiFi` | Todo lo que tiene que ver con el Wi-Fi | El cajón |
| `SSID` | La tabla de redes Wi-Fi que el equipo anuncia | La carpeta de redes |
| `1` | La primera red de esa tabla | La primera subcarpeta |
| `SSID` | El nombre de esa red, el **SSID** (*Service Set Identifier*, identificador del conjunto de servicios) | La ficha |

Así, `Device.WiFi.SSID.1.SSID` es «el nombre de la primera red Wi-Fi del equipo». Que la palabra `SSID` aparezca dos veces no es un error: la primera es la carpeta (la tabla de redes) y la segunda, la ficha (el nombre de una de ellas).

Las rutas que terminan en punto tienen un uso práctico que viste en el capítulo 4: una **ruta parcial** (*partial path*) como `Device.WiFi.` le pide al equipo **toda** la rama de una vez. Es cómodo, pero puede devolver cientos de parámetros, y en una flota de cien mil equipos eso se nota en el ACS. Pedir solo las hojas necesarias es una buena costumbre.

## Instancias numeradas: varias redes, varios puertos, varios dispositivos

Muchas carpetas del árbol pueden repetirse. Un equipo con Wi-Fi de dos bandas anuncia al menos dos redes; una casa tiene siete u ocho celulares y computadoras conectados; el router tiene cuatro puertos de red. Cada copia de una carpeta repetible es una **instancia** (*instance*), y se distingue por un número: `Device.WiFi.SSID.1.`, `Device.WiFi.SSID.2.`.

En la norma, esas carpetas se escriben con `{i}` en lugar del número, como `Device.Hosts.Host.{i}.`: «aquí va el número de instancia». Y cada tabla tiene a su lado un contador que dice cuántas filas hay, como `Device.Hosts.HostNumberOfEntries`.

Hay tres detalles que ahorran muchos errores:

1. **Los números los pone el equipo**, no el ACS. Cuando el ACS crea una instancia con `AddObject` (capítulo 4), el equipo responde con el número que le asignó.
2. **No siempre son consecutivos.** Si se borra la instancia 2, la tabla queda con 1 y 3, y la siguiente que se cree puede ser la 4. Contar «de 1 a N» falla.
3. **El número no dice qué es.** En un equipo, la red de 5 GHz es `SSID.2`; en otro, `SSID.5`. Para saber cuál es cuál hay que leer sus parámetros, por ejemplo la banda de la radio a la que está conectada.

Por eso los ACS permiten buscar instancias por su contenido en lugar de por su número. En GenieACS, un ACS de **código abierto** (*open source*, de código público), se puede escribir un comodín (`Host.*`) o un filtro como «la conexión cuya forma de obtener la dirección es DHCP» en lugar de un número fijo. El capítulo 6 muestra cómo se aprovecha esto para que una misma acción sirva en equipos de varias marcas.

### Las carpetas se apilan: la pila de interfaces

TR-181 tiene una idea que el modelo anterior no tenía: las interfaces del equipo se **apilan** como las capas de la red. Cada interfaz tiene un parámetro `LowerLayers` que apunta a la interfaz de abajo. Así, en lugar de una gran carpeta «la conexión a Internet», el árbol tiene piezas pequeñas encadenadas.

*Diagrama: **La pila de interfaces de una ONT con router.** Se lee de abajo hacia arriba, como las capas de una red. A la izquierda, el lado de la fibra (WAN): la interfaz óptica, el enlace Ethernet, la etiqueta de VLAN, la sesión PPP y, arriba, la interfaz IP con la dirección pública. A la derecha, el lado de la casa (LAN): las dos radios Wi-Fi, sus redes, el puente que las une a los puertos de cable y la interfaz IP de la red de la casa. Cada flecha punteada es un parámetro `LowerLayers` que dice «estoy encima de esta otra». Los colores son los de las capas: naranja la física, verde el enlace, azul la red.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-2))

Para el día a día alcanza con saber que la dirección pública del cliente no está en «la carpeta de la conexión», sino en `Device.IP.Interface.{i}.IPv4Address.{i}.IPAddress`, y que para saber cuál de las interfaces IP es la de Internet hay que seguir la cadena de `LowerLayers` hacia abajo. Un buen ACS hace ese recorrido por ti.

## Tipos de dato, lectura o escritura, y unidades

Cada parámetro tiene en la norma una ficha técnica con tres datos que importan para gestionarlo.

**El tipo** (*data type*) dice qué clase de valor guarda:

| Tipo | Qué guarda | Ejemplo en el árbol |
|---|---|---|
| `string(:32)` | Texto, aquí de hasta 32 caracteres | `Device.WiFi.SSID.{i}.SSID` |
| `string(8:63)` | Texto de entre 8 y 63 caracteres | `…AccessPoint.{i}.Security.KeyPassphrase` |
| `unsignedInt` | Número entero sin signo (cero o más) | `Device.DeviceInfo.UpTime` |
| `int` | Número entero que puede ser negativo | `Device.Optical.Interface.{i}.OpticalSignalLevel` |
| `boolean` | Sí o no (`true`/`false`, o `1`/`0`) | `Device.Hosts.Host.{i}.Active` |
| `dateTime` | Fecha y hora | `Device.Hosts.Host.{i}.ActiveLastChange` |
| `hexBinary` y `base64` | Datos binarios escritos como texto | Certificados, identificadores |

Muchos parámetros de texto son además una **enumeración** (*enumeration*): solo aceptan valores de una lista. `Device.WiFi.AccessPoint.{i}.Security.ModeEnabled`, por ejemplo, acepta `None`, `WPA2-Personal` o `WPA3-Personal`, entre otros, pero no «WPA2» a secas.

**El acceso** dice si el ACS puede cambiarlo: `R` (*read-only*, solo lectura) o `W` (*writable*, lectura y escritura). La versión del firmware, el tiempo encendido o la lista de dispositivos conectados son `R`: los produce el equipo y nadie puede escribirlos desde afuera. El nombre y la clave del Wi-Fi son `W`. Si el ACS intenta escribir un parámetro de solo lectura, el equipo responde con la falla 9008 que viste en el capítulo 4.

**La unidad** (*unit*) dice cómo leer el número, y es donde más se equivoca la gente. `UpTime` está en segundos: 86400 es un día. La potencia de la señal de la fibra, `OpticalSignalLevel`, está en **milésimas de dBm**: el equipo no dice −19,5, dice `-19500`. Una pantalla que muestra el valor crudo le hace creer al agente que el cliente tiene una señal absurda. Para comparar, el rango de trabajo de una ONT GPON de clase B+ va de −8 a −27 dBm (UIT-T G.984.2): −19,5 está bien; −28,4 ya está fuera.

Ahora recorre tú el árbol. Es un TR-181 de ejemplo, recortado, de una ONT con Wi-Fi de la marca A de Fibra Ejemplo.

> **Laboratorio interactivo: Explorador del árbol TR-181**
>
> Abre las carpetas y toca cualquier parámetro para ver su ruta completa, su tipo, si se puede escribir y su unidad. Cumple las tres misiones de arriba: encontrar la clave del Wi-Fi, la lista de equipos conectados y la potencia óptica. En los parámetros que se pueden escribir, prueba un valor nuevo y mira si el equipo lo aceptaría o qué falla devolvería.
>
> Misiones:
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-lab-1

## De TR-098 a TR-181: por qué conviven dos árboles

TR-181 no fue el primero. En 2005, cuando casi todo el acceso a Internet era por cobre, el Broadband Forum publicó **TR-098**, un modelo pensado para el **gateway** (puerta de enlace) residencial de DSL: una caja con una conexión hacia afuera y una red local hacia adentro. Su raíz es `InternetGatewayDevice.` y su forma refleja ese mundo: cajones `WANDevice` y `LANDevice`, y dentro de la LAN una carpeta `WLANConfiguration` que mezcla en un solo lugar la radio, el nombre de la red y la seguridad.

Con los años aparecieron equipos que no encajaban en ese molde: ONT de fibra, routers con varias conexiones, mallas Wi-Fi, decodificadores, equipos con IPv6. En 2010 el Broadband Forum publicó la versión 2 de TR-181, con raíz `Device.` y la pila de interfaces de la sección anterior: piezas pequeñas que se combinan para describir cualquier equipo. Por eso su nombre formal es *Device:2*. Desde entonces es el modelo que se actualiza; TR-098 quedó para los equipos que ya lo hablaban.

*Diagrama: **El mismo dato en los dos árboles.** Cada fila es un dato que un operador usa todos los días; a la izquierda, su ruta en TR-098 (`InternetGatewayDevice.`), a la derecha, en TR-181 (`Device.`). Para que las rutas quepan, «IGD» abrevia `InternetGatewayDevice`. Las flechas del medio unen los equivalentes. Fíjate en las tres filas del Wi-Fi: en TR-098 salen de la misma carpeta `WLANConfiguration.1`; en TR-181 se reparten entre `Radio`, `SSID` y `AccessPoint`. La última fila, la potencia de la fibra, no tiene equivalente en TR-098: los equipos que hablan el modelo viejo la ponen en una rama propia del fabricante.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-diagrama-3))

¿Por qué no se migra todo de una vez? Porque el modelo de datos vive en el firmware del equipo, no en el ACS. Un equipo instalado en 2016 que habla TR-098 lo seguirá hablando mientras no reciba un firmware nuevo con TR-181, y muchos fabricantes nunca lo publicaron para sus modelos viejos. Un equipo en casa de un cliente dura fácilmente cinco a ocho años. El resultado es que casi todo operador con historia tiene una flota mixta, y su ACS tiene que entender los dos árboles. Fibra Ejemplo lo vive con su lote de la marca C, que solo habla TR-098.

Hay incluso un caso curioso: el simulador de equipos de GenieACS, el que usaste en la práctica del capítulo 3, simula un equipo con TR-098. Si miras su árbol, verás `InternetGatewayDevice.` en todas las rutas.

> **Laboratorio interactivo: El mismo dato en TR-098 y en TR-181**
>
> Elige un dato o escribe una ruta en cualquiera de los dos modelos y mira su equivalente en el otro, pedazo por pedazo. Busca los casos en que una carpeta del modelo viejo se reparte en varias del nuevo, y el dato que solo existe en una rama del fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/05-el-arbol-tr-181.html#05-lab-2

## Las extensiones del fabricante: lo que no está en la norma

La norma no cubre todo. Un fabricante que agrega una función propia (un modo de ahorro de energía, un indicador de temperatura, una lista de bloqueo de su marca) necesita poner esos datos en algún lugar del árbol. Para eso TR-069 reserva un prefijo: todo nombre que no es de la norma empieza con `X_`, seguido de un identificador del fabricante y otro guion bajo. El identificador puede ser su **OUI** (*Organizationally Unique Identifier*, identificador único de organización), el código de seis caracteres que el IEEE le asigna a cada fabricante y que también abre las direcciones MAC, o su nombre de dominio con guiones en lugar de puntos.

Así, `Device.DeviceInfo.X_0A1B2C_Temperature` sería una ficha que agregó el fabricante con OUI `0A1B2C` (inventado para este ejemplo). Las extensiones pueden ser fichas sueltas dentro de una carpeta de la norma o carpetas completas, como `InternetGatewayDevice.X_0A1B2C_GponInterface.` en un equipo TR-098.

Las extensiones resuelven un problema y crean otro:

- **Resuelven**: el operador puede gestionar funciones que la norma todavía no describe. Antes de que TR-181 tuviera `Device.Optical.`, la única forma de leer la potencia de la fibra era una rama `X_`.
- **Complican**: cada marca la llama distinto, a veces en otra unidad, y puede cambiarla de lugar en el siguiente firmware. Lo que se construye sobre una extensión se construye sobre arena.

La regla de trabajo de Fibra Ejemplo es sencilla: si el dato está en la norma, se usa la norma, aunque el fabricante ofrezca también su versión; si solo existe como extensión, se anota en el perfil de ese modelo y de ese firmware, que es el tema del capítulo 6.

## Los objetos que más usa un operador

El TR-181 completo tiene miles de parámetros. Un operador usa a diario unas pocas decenas, concentradas en siete ramas:

| Rama | Qué guarda | Lo usa para |
|---|---|---|
| `Device.DeviceInfo.` | Fabricante, modelo, número de serie, firmware, tiempo encendido | Identificar el equipo y saber si se reinicia solo |
| `Device.ManagementServer.` | La dirección del ACS, el intervalo del Inform, la dirección para despertarlo | La propia gestión (capítulo 3) |
| `Device.PPP.` y `Device.IP.` | La conexión a Internet: usuario, estado, dirección pública | Saber si el cliente navega |
| `Device.Optical.` | La potencia de la fibra que recibe y que envía la ONT | Separar un problema de fibra de uno de configuración |
| `Device.WiFi.` | Radios, redes, seguridad, dispositivos conectados y su señal | El reclamo número uno (capítulo 10) |
| `Device.Hosts.` | Todos los dispositivos de la casa, por cable o Wi-Fi | La ficha del cliente: «tiene 9 equipos conectados» |
| `Device.Services.VoiceService.` | La línea de voz: cuenta, estado, llamadas | El teléfono fijo |

Y una más, especial: las ramas de **diagnóstico** (*diagnostics*), como `Device.IP.Diagnostics.`, donde el ACS escribe «haz un ping a tal dirección» y luego lee el resultado. Son parámetros que se usan como botones; el capítulo 9 las explica.

### Práctica (en el navegador): Lee en la norma qué sabe el equipo de cada dispositivo de tu casa

Vas a abrir la definición pública de TR-181 que publica el Broadband Forum y a leer la ficha de la tabla de dispositivos conectados. Abre el [modelo de datos TR-181 para TR-069](https://cwmp-data-models.broadband-forum.org/tr-181-2-22-0-cwmp.html) en la computadora. Es una página enorme: dale unos segundos para que cargue.

1. Con Ctrl+F (Cmd+F en macOS), busca `Device.Hosts.Host.{i}.` y baja por la tabla de parámetros que aparece debajo.
2. Para cada parámetro, anota su nombre, su tipo (*Type*) y su acceso (*Write*): `R` es solo lectura y `W`, escritura.
3. Busca en particular `PhysAddress`, `IPAddress`, `HostName`, `Active`, `ActiveLastChange` e `InterfaceType`, y lee la descripción de cada uno.
4. Sube hasta `Device.Hosts.` y busca el contador `HostNumberOfEntries`.

**Qué observar:** casi toda la tabla es `R`: la arma el propio equipo a medida que ve dispositivos en la casa, y el ACS solo puede leerla, nunca agregar un dispositivo. `PhysAddress` es la dirección MAC; `Active` dice si el dispositivo está presente ahora mismo y `ActiveLastChange`, desde cuándo; `InterfaceType` dice si está por cable o por Wi-Fi. Con esos pocos campos, el agente de atención puede decir «veo nueve dispositivos, dos se desconectaron hace diez minutos». Fíjate también en la columna *Version*: dice desde qué versión de la norma existe cada parámetro, y algunos aparecen marcados como obsoletos, una señal de que la norma también cambia.

> **En la práctica.** La ingeniera de Fibra Ejemplo terminó la pantalla de atención con apenas ocho parámetros: modelo y firmware (`DeviceInfo`), tiempo encendido, potencia de la fibra (convertida a dBm y con un semáforo según el rango de la ONT), estado de la conexión a Internet, nombre de las dos redes Wi-Fi y número de dispositivos activos. No necesitó más. La tentación es mostrar el árbol entero; el agente, con un cliente en la línea, necesita pocos datos en su idioma.

> **Un caso real.** Un operador FTTH de la región quiso mostrar la potencia de la fibra en su pantalla de atención para toda la flota. En los equipos nuevos funcionó al primer intento con el parámetro `OpticalSignalLevel` de `Device.Optical.Interface.1.` En un lote antiguo con TR-098, el dato existía solo como extensión del fabricante, en otra unidad (dBm con decimales, no milésimas) y, en una versión de firmware, con el signo invertido. La pantalla mostró durante una semana señales «perfectas» en equipos que en realidad tenían la fibra casi cortada. La lección que suelen sacar estos operadores: cada dato que llega a una pantalla se valida modelo por modelo y firmware por firmware, y nunca se asume la unidad.

Si te interesa cómo otros protocolos de gestión ordenan sus datos en árboles parecidos, el capítulo 27 de [Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) cuenta el de SNMP. Y para la idea de capas sobre la que se apila TR-181, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) la explica desde cero.

La idea con la que cierra este capítulo es la frontera de todo el curso: **si un dato no está en el árbol del equipo, el ACS no lo puede ver ni cambiar.**

### Pruébate

- **¿Qué diferencia hay entre un objeto y un parámetro en TR-181?**
  Respuesta: El objeto es una carpeta: agrupa y su nombre termina en punto (`Device.WiFi.`). El parámetro es una ficha: guarda un solo valor y no termina en punto (`Device.DeviceInfo.SoftwareVersion`).
- **En `Device.WiFi.SSID.2.SSID`, ¿qué significa el 2 y qué significa cada `SSID`?**
  Respuesta: El 2 es el número de instancia: la segunda red de la tabla de redes Wi-Fi. El primer `SSID` es la tabla (la carpeta) y el segundo, el parámetro con el nombre de esa red.
- **¿Por qué un ACS no debe suponer que la red de 5 GHz es siempre `SSID.2`?**
  Respuesta: Porque los números de instancia los asigna el equipo, no siempre son consecutivos y no dicen qué es cada instancia. Hay que leer sus parámetros (por ejemplo, la radio a la que está conectada) para saberlo.
- **Un equipo reporta `OpticalSignalLevel = -24100`. ¿Qué potencia es y está dentro del rango de una ONT GPON B+?**
  Respuesta: Son −24,1 dBm, porque el parámetro está en milésimas de dBm. Está dentro del rango de −8 a −27 dBm, aunque más cerca del límite bajo.
- **¿Por qué un operador tiene equipos con TR-098 y con TR-181 al mismo tiempo?**
  Respuesta: Porque el modelo de datos vive en el firmware de cada equipo; los equipos viejos siguen hablando TR-098 mientras no reciban un firmware con TR-181, y duran años en las casas.
- **¿Qué indica el prefijo `X_` en una ruta y qué riesgo tiene usarla?**
  Respuesta: Que es una extensión del fabricante, fuera de la norma. Su nombre, su unidad y su lugar pueden cambiar entre marcas y entre versiones de firmware.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un dBm y por qué −27 dBm es menos luz que −8 dBm?
   Pista: busca «dBm escala logarítmica milivatio».
2. ¿En qué se parece y en qué se diferencia el árbol de una MIB de SNMP, con sus números separados por puntos, del árbol de nombres de TR-181?
   Pista: busca «SNMP OID MIB tree» y compáralo con una ruta de TR-181.
3. ¿Qué formato de fecha y hora usan los parámetros de tipo `dateTime` y qué significa la fecha 0001-01-01T00:00:00Z en ellos?
   Pista: busca «TR-106 dateTime unknown time».
4. ¿Qué norma del Broadband Forum describe la rama de voz `Device.Services.VoiceService.` y qué cuenta guarda para la línea telefónica?
   Pista: busca «TR-104 VoiceService».
5. ¿Qué es un esquema XML y cómo publica el Broadband Forum sus modelos de datos en archivos que una máquina puede leer?
   Pista: busca «Broadband Forum data model XML schema cwmp-datamodel».

### Para saber más

- [Modelo de datos TR-181 para TR-069 (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-22-0-cwmp.html) · referencia
- [Modelo de datos TR-098, el anterior (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-098-1-8-0.html) · referencia
- [Índice de todos los modelos de datos de CWMP (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/) · referencia
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

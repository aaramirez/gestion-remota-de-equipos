---
titulo: "Varias marcas, un solo modelo: perfiles, plantillas y diferencias"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Varias marcas, un solo modelo: perfiles, plantillas y diferencias

*Todos los equipos dicen hablar TR-069 y casi ninguno lo habla igual. Este capítulo muestra cómo un operador convive con tres marcas sin que el agente de atención, el CRM ni el cliente se enteren: perfiles por modelo, plantillas de servicio y una capa que traduce.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html.

En el capítulo 5 aprendimos a leer el árbol de un equipo. Si Fibra Ejemplo, el operador ficticio de este curso, tuviera una sola marca, con eso bastaría: se aprende un árbol y se usa siempre. Pero tiene tres. La marca A, ONT con router y Wi-Fi, está en la mayoría de las casas. La marca B, equipos de malla Wi-Fi, va a las casas grandes. Y un lote antiguo de la marca C todavía habla el modelo viejo, TR-098.

Un martes, el área de atención pide algo sencillo: un botón «Cambiar clave del Wi-Fi» en la pantalla del agente. El primer intento lo programa alguien del equipo de sistemas con la ruta que conoce, la de la marca A. En las casas de la marca A funciona. En las de la marca B cambia la clave del nodo principal, pero no la de los demás nodos de la malla, y el cliente llama de nuevo porque «la mitad de la casa no se conecta». En las de la marca C el equipo responde con una falla: esa ruta no existe en su árbol.

Este capítulo trata de cómo evitar ese martes.

## Por qué dos equipos «compatibles con TR-069» no se comportan igual

> **Imagínalo así.** Piensa en un control remoto universal. Tiene un botón «subir volumen», uno solo, pero cada marca de televisor espera una señal distinta para hacer lo mismo. Por eso el control trae una tabla: para el televisor de esta marca, envía este código; para el de aquella, este otro. Tú aprietas el mismo botón y el control traduce. Si no tiene la marca en su tabla, el botón no hace nada, o peor, cambia el canal.

TR-069 garantiza la conversación (el Inform, las órdenes, las fallas) y TR-181 garantiza los nombres de la norma. Pero entre «la norma lo permite» y «este equipo lo hace así» queda mucho espacio. Las diferencias más comunes son siete:

1. **El modelo de datos.** Un equipo habla TR-181 (`Device.`) y otro TR-098 (`InternetGatewayDevice.`). Las rutas no se parecen.
2. **Los números de instancia.** La red de 5 GHz es `SSID.2` en una marca y `SSID.5` en otra. La norma no fija el número.
3. **Lo opcional.** La norma define miles de parámetros, pero la mayoría son opcionales. Un fabricante puede no tener `Device.Optical.` aunque sea una ONT.
4. **Las extensiones.** Lo que no está en la norma va en ramas `X_` del fabricante, con su nombre, su unidad y su lugar (capítulo 5).
5. **Los valores.** Un equipo acepta `WPA2-Personal`; otro, más viejo, espera dos fichas, `BeaconType` y un modo de cifrado.
6. **Cuándo se aplica el cambio.** Uno aplica la clave nueva en el acto; otro responde con `Status 1`, que en TR-069 significa «lo guardé, pero se aplicará cuando reinicie».
7. **Los errores del firmware.** Un parámetro que dice ser escribible y no guarda el valor, uno que se borra al reiniciar, una falla con el código equivocado.

Ninguna de estas diferencias viola la norma por sí sola (la última sí, pero existe). Por eso «compatible con TR-069» es una condición necesaria para comprar un equipo, nunca suficiente.

## Identificar el equipo: fabricante, clase, serie y firmware

Antes de traducir hay que saber con quién se habla. Cada Inform trae, en su encabezado, la **identificación del equipo** (`DeviceId`) con cuatro campos:

| Campo | Qué es | Ejemplo |
|---|---|---|
| `Manufacturer` | El nombre del fabricante, en texto libre | «Marca A» |
| `OUI` | El **OUI** (*Organizationally Unique Identifier*, identificador único de organización) del fabricante: seis caracteres hexadecimales que asigna el **IEEE** (*Institute of Electrical and Electronics Engineers*, instituto de ingenieros eléctricos y electrónicos) | `0A1B2C` |
| `ProductClass` | La **clase de producto** (*product class*): el modelo o la familia, como la nombra el fabricante | `ONT-AX3000` |
| `SerialNumber` | El número de serie de ese equipo, único dentro del fabricante | `MRCA00012345` |

Con los tres últimos, el ACS arma un nombre único para cada equipo. GenieACS, el ACS de **código abierto** (*open source*) que usamos en las prácticas, lo escribe así: `OUI-ProductClass-SerialNumber`, por ejemplo `0A1B2C-ONT-AX3000-MRCA00012345`.

Falta un dato que no viene en el `DeviceId` pero sí en los parámetros del Inform: la versión del **firmware** (el software que trae el equipo de fábrica y que se puede actualizar), en `DeviceInfo.SoftwareVersion`. Y conviene leer también `DeviceInfo.HardwareVersion`, porque el mismo modelo a veces cambia de placa a mitad de su vida.

El par que importa para gestionar es **modelo + firmware**. Dos equipos del mismo modelo con firmware distinto pueden comportarse como dos marcas diferentes: un parámetro que se agregó, una extensión que cambió de lugar, un error que se corrigió.

## Perfiles por modelo y por firmware

El **perfil** (*device profile*) es la tabla del control remoto universal: un documento, uno por cada combinación de modelo y rango de firmware, que dice cómo se hace cada cosa en ese equipo. El perfil de Fibra Ejemplo para la marca A con firmware 3.x tiene, entre otras, estas entradas:

- **Modelo de datos:** TR-181.
- **Wi-Fi:** la red de 2,4 GHz es `SSID.1` y la de 5 GHz, `SSID.2`; las dos usan la misma clave en `AccessPoint.1` y `AccessPoint.2`.
- **Óptica:** `Device.Optical.Interface.1.OpticalSignalLevel`, en milésimas de dBm.
- **Cambios que exigen reinicio:** ninguno en el Wi-Fi; el cambio de **VLAN** (*Virtual LAN*, red local virtual), sí.
- **Parámetros que no se tocan:** `ManagementServer.URL`, para no perder el equipo.
- **Errores conocidos:** en el firmware 3.1 el canal automático no se guarda; usar 3.2 o posterior.

El perfil de la marca C, que habla TR-098, dice otra cosa en casi cada línea: la red de 5 GHz es `WLANConfiguration.5`, la clave puede estar en dos lugares, la potencia de la fibra es una extensión en dBm con decimales.

Ahí entra la regla del capítulo 5: si el dato está en la norma, se usa la norma; si solo existe como extensión, se anota en el perfil, con su unidad, y se vuelve a comprobar en cada firmware nuevo.

### Práctica (en el navegador): Lee el árbol completo de un equipo real y cuenta sus extensiones

El simulador de GenieACS que instalaste en el capítulo 3 no inventa su árbol: lo lee de un archivo con el árbol de un equipo real de una marca del mercado. Ese archivo es público y GitHub lo muestra como tabla. Abre el [modelo de datos del simulador genieacs-sim](https://github.com/genieacs/genieacs-sim/blob/master/data_model_202BC1-BM632w-8KA8WA1151100043.csv) en la computadora; si es la primera vez, dale unos segundos.

1. Mira las primeras filas: empiezan con `DeviceID.` y traen `Manufacturer`, `OUI`, `ProductClass` y `SerialNumber`. Compáralos con el nombre del archivo.
2. Lee las columnas: `Parameter` es la ruta, `Object` dice si es carpeta, `Writable` si se puede escribir, `Value` el valor y `Value type` el tipo.
3. Con Ctrl+F (Cmd+F en macOS), busca `X_` y mira cuántas coincidencias marca el navegador. Compáralo con el total de filas, que GitHub muestra arriba de la tabla.
4. Busca `WLANConfiguration` y anota cuántas instancias tiene y qué número lleva cada una.

**Qué observar:** el nombre del archivo es el mismo identificador que arma GenieACS: OUI, clase de producto y número de serie, separados por guiones. Todas las rutas empiezan con `InternetGatewayDevice.`: es un equipo TR-098. Y la cuenta de `X_` sorprende: de unas mil filas, unas cuatrocientas son extensiones del fabricante. Casi la mitad del árbol de este equipo no está en la norma, y otra marca tendría otra mitad distinta. Ese es el trabajo que hace un perfil.

## Plantillas de servicio: el plan escrito una vez

El perfil dice **cómo** se hace algo en cada equipo. Falta decir **qué** hay que hacer para cada cliente. Eso es la **plantilla de servicio** (*service template*): el plan del cliente escrito en el idioma del negocio, sin una sola ruta.

La plantilla «Hogar 500» de Fibra Ejemplo dice, por ejemplo:

- Wi-Fi en dos bandas, con el mismo nombre y la misma clave en las dos.
- Seguridad **WPA2** y **WPA3** (*Wi-Fi Protected Access*, acceso protegido al Wi-Fi, versiones 2 y 3) a la vez, para que funcionen los dispositivos viejos y los nuevos.
- Red de invitados apagada.
- Línea de voz activa si el cliente la contrató.
- Inform periódico cada hora y hora local de la región.

Esta plantilla se escribe una sola vez y la leen todas las áreas: ventas sabe qué vende, atención sabe qué debería ver en el equipo, y el ACS la aplica en cada marca usando su perfil. El día que «Hogar 500» cambie (por ejemplo, para encender la red de invitados), se cambia la plantilla, no tres programas distintos.

La velocidad del plan, los 500 Mbps, no está en la plantilla del ACS: la aplican **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza la conexión del cliente) y la red del operador, como vimos en el capítulo 2.

## La capa de normalización: una acción, muchas formas

Con perfiles y plantillas aparece la pieza que resuelve el martes del botón: la **capa de normalización** (*normalization layer*). Es un programa que vive entre el negocio y los equipos y que solo entiende **acciones**: «cambiar la clave del Wi-Fi», «leer la potencia de la fibra», «contar los dispositivos conectados». Cuando recibe una, mira el modelo y el firmware del equipo, busca su perfil y traduce la acción a las órdenes de TR-069 que ese equipo entiende.

*Diagrama: **Las capas entre el negocio y el equipo.** Se lee de arriba hacia abajo. Arriba, quienes piden: el agente de atención, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y la aplicación del cliente, que solo hablan de acciones («cambiar clave del Wi-Fi»). Debajo, la plantilla de servicio, que dice qué debe tener cada cliente. En el medio, la capa de normalización, que recibe la acción y consulta el perfil del equipo. Debajo, los perfiles por modelo y firmware de las marcas A, B y C. Abajo de todo, las órdenes de TR-069 que salen hacia cada equipo, distintas para cada marca. La línea punteada marca la frontera: arriba de ella nadie escribe una ruta del árbol.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-diagrama-1))

La regla que hace funcionar todo esto es una sola: **ningún sistema del negocio escribe rutas del árbol.** El CRM no sabe qué es `AccessPoint.2`; sabe que el cliente pidió cambiar su clave. Si un sistema de arriba se salta la capa y manda rutas directas, el martes vuelve.

### La capa en un ACS real

En los ACS comerciales, la capa de normalización suele venir como «perfiles de equipo» o «acciones» que se configuran en pantallas. En GenieACS se arma con dos piezas que vale la pena conocer, porque muestran la idea al desnudo:

- Los **parámetros virtuales** (*virtual parameters*): un parámetro inventado por el operador, como `VirtualParameters.WiFiClave`, que no existe en ningún equipo. Detrás tiene un pequeño programa que, al escribirlo, busca la ruta real en el equipo que tenga delante. La propia documentación de GenieACS trae como ejemplo una clave del Wi-Fi que funciona igual en equipos TR-181 y TR-098.
- Las **provisiones** (*provisions*): programas cortos que describen el estado que debe tener un equipo («esta clave, este nombre de red»). Se activan con **preajustes** (*presets*), reglas que dicen a qué equipos y en qué eventos se aplica cada provisión.

El agente o el CRM escriben en el parámetro virtual, y el ACS se encarga del resto. Es el control remoto universal construido dentro del ACS.

> **Laboratorio interactivo: Traductor de marcas**
>
> Elige una acción del negocio y mira las órdenes que salen hacia tres equipos distintos de Fibra Ejemplo: la ONT de la marca A, la malla de la marca B y el equipo viejo de la marca C. Primero apaga la capa de normalización: el sistema manda a todos la ruta de la marca A. Luego enciéndela y compara cuántos equipos quedan bien.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-lab-1

> **En la práctica.** El equipo de sistemas de Fibra Ejemplo rehízo el botón «Cambiar clave del Wi-Fi» en una tarde, pero sobre la capa de normalización. El botón ahora manda una sola acción con la clave nueva. La capa resolvió, para la marca A, dos parámetros; para la marca B, tres (las dos bandas del nodo principal y una extensión de la marca que copia la clave a los demás nodos de la malla); para la marca C, dos rutas de TR-098 en instancias distintas. Lo que más tiempo tomó no fue programar: fue completar los perfiles y probarlos con un equipo de cada modelo en el laboratorio.

## Homologar un equipo nuevo antes de comprarlo

Cada marca nueva o cada firmware nuevo es un perfil nuevo, y un perfil nuevo puede romper algo que ya funcionaba. Por eso un operador ordenado **homologa** (*device qualification*, calificación de equipos): antes de comprar en volumen, pasa el equipo por una lista fija de pruebas en un laboratorio, con su ACS real y una copia de la red.

*Diagrama: **El camino de un equipo nuevo hasta la flota.** De izquierda a derecha: la muestra llega del fabricante; en el laboratorio corre la lista de pruebas; si pasa, se escribe su perfil y se prueba con un lote piloto de clientes reales que aceptaron participar; si el piloto sale bien, se compra en volumen y entra a la flota. Cada rombo es una decisión: una falla crítica en el laboratorio devuelve el equipo al fabricante con el informe; una falla menor se anota en el perfil como restricción. Debajo, una flecha de vuelta: cada firmware nuevo del mismo modelo repite el camino desde el laboratorio.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-diagrama-2))

La lista de Fibra Ejemplo tiene doce pruebas, agrupadas en cuatro bloques:

| Bloque | Qué se prueba | Por qué importa |
|---|---|---|
| Presentarse | El Inform trae OUI, clase y serie correctos; manda `0 BOOTSTRAP` al salir de fábrica; respeta el intervalo del Inform periódico | Si no se identifica bien, el ACS no sabe qué perfil usar |
| Obedecer | Lee y escribe las rutas de la plantilla; responde 9007 a un valor inválido; el cambio persiste después de un reinicio | Si dice «sí» y no guarda, el agente cree que resolvió |
| Volver | Responde al *Connection Request*; después de un reinicio de fábrica vuelve a llamar al ACS; acepta un firmware nuevo y vuelve al anterior si falla | Si no vuelve, es una visita |
| Cuidarse | Habla con el ACS por **HTTPS** (*HTTP Secure*, HTTP cifrado) y valida su certificado; trae una contraseña distinta en cada equipo; no deja abierta la gestión desde Internet | Un equipo inseguro es un problema de toda la red (capítulo 14) |

No todas las fallas pesan lo mismo. Que el equipo no vuelva al ACS después de un reinicio de fábrica es **crítico**: cada cliente que aprieta el botón de reinicio se convierte en una visita. Que el canal automático no se guarde es **menor**: se fija el canal desde la plantilla y se anota en el perfil. La decisión final tiene tres salidas: entra a la red, entra con restricciones anotadas en el perfil o vuelve al fabricante con el informe.

> **Laboratorio interactivo: Homologación de un equipo nuevo**
>
> Fibra Ejemplo evalúa dos candidatos para reemplazar al lote viejo de la marca C. Corre la lista de pruebas sobre cada uno, mira qué falla y cuánto pesa cada falla, y decide: entra a la red, entra con restricciones o vuelve al fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html#06-lab-2

> **Un caso real.** Un operador FTTH de la región compró un lote grande de ONT de un modelo nuevo porque el precio era muy bueno y la hoja de datos decía «compatible con TR-069 y TR-181». No lo homologó con su ACS: lo probó con un solo equipo, en una oficina, durante una tarde. A los dos meses empezaron las llamadas: después de un reinicio de fábrica, el equipo volvía con la dirección de un ACS de pruebas del fabricante y quedaba fuera de gestión. Cada caso terminó en una visita. La solución llegó en un firmware nuevo, que hubo que instalar a mano en los equipos que ya no llamaban. La lección que suelen sacar estos operadores: la homologación cuesta semanas; saltársela cuesta visitas durante años.

Si quieres ver cómo el mismo problema aparece en las plataformas de gestión del resto de la red, el capítulo 29 de [Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) muestra cómo se gestionan equipos de varios fabricantes en la red del operador.

La idea con la que cierra este capítulo es la que sostiene toda la gestión de una flota mixta: **el negocio habla de acciones; una capa de perfiles las traduce a los parámetros de cada marca y firmware.**

### Pruébate

- **¿Por qué «compatible con TR-069» no basta para saber cómo se comportará un equipo?**
  Respuesta: Porque la norma deja muchas cosas abiertas: el modelo de datos (TR-098 o TR-181), los números de instancia, los parámetros opcionales, las extensiones `X_`, los valores aceptados y el momento en que se aplica un cambio. Además, el firmware puede tener errores.
- **¿Qué cuatro campos trae el `DeviceId` de un Inform y cuál falta para elegir el perfil?**
  Respuesta: Fabricante, OUI, clase de producto y número de serie. Para elegir el perfil falta la versión de firmware, que viene en `DeviceInfo.SoftwareVersion`.
- **¿Qué diferencia hay entre un perfil y una plantilla de servicio?**
  Respuesta: El perfil dice cómo se hace cada cosa en un modelo y firmware (rutas, instancias, unidades, errores). La plantilla dice qué debe tener el cliente según su plan, sin rutas.
- **Un equipo responde a un `SetParameterValues` con `Status 1`. ¿Qué significa?**
  Respuesta: Que guardó el valor, pero lo aplicará después de reiniciarse.
- **¿Por qué ningún sistema del negocio debería escribir rutas del árbol?**
  Respuesta: Porque las rutas cambian con la marca y el firmware. Si el CRM o la pantalla del agente las escriben directo, cada marca nueva rompe esos sistemas; la capa de normalización concentra ese conocimiento en un solo lugar.
- **¿Por qué no volver al ACS después de un reinicio de fábrica es una falla crítica en la homologación?**
  Respuesta: Porque cada cliente que reinicia el equipo de fábrica lo deja fuera de gestión, y la única forma de recuperarlo es una visita.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo asigna el IEEE un OUI a un fabricante y qué diferencia hay entre los bloques MA-L, MA-M y MA-S?
   Pista: busca «IEEE registration authority MA-L MA-M MA-S».
2. ¿Qué es el versionado semántico y cómo ayuda a escribir un perfil para «el firmware 3.x»?
   Pista: busca «semantic versioning MAJOR.MINOR.PATCH».
3. ¿Qué diferencia hay entre WPA2 y WPA3, y por qué existe un modo de transición que acepta los dos?
   Pista: busca «WPA3 transition mode SAE».
4. ¿Tiene el Broadband Forum un programa de certificación para equipos TR-069 y qué cubre?
   Pista: busca «Broadband Forum certification TR-069 test plan».
5. ¿Qué es un archivo CSV y por qué tantas herramientas lo usan para intercambiar tablas?
   Pista: busca «CSV comma-separated values [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)».

### Para saber más

- [Parámetros virtuales en GenieACS, con el ejemplo de la clave del Wi-Fi en TR-181 y TR-098 (inglés)](https://docs.genieacs.com/en/latest/virtual-parameters.html) · referencia
- [Provisiones en GenieACS (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [El árbol de un equipo real en el simulador genieacs-sim (GitHub)](https://github.com/genieacs/genieacs-sim/blob/master/data_model_202BC1-BM632w-8KA8WA1151100043.csv) · práctica
- [Las plataformas de gestión en la práctica, capítulo 29 de Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) · lectura

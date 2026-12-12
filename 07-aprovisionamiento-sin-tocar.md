---
titulo: "Aprovisionamiento sin tocar (zero-touch)"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aprovisionamiento sin tocar (zero-touch)

*El técnico conecta la fibra, enchufa el equipo y se va. Lo demás lo hacen los sistemas: el equipo encuentra a su ACS, se presenta, el ACS sabe de qué cliente es y le carga su plan. Este capítulo sigue esa primera hora, paso a paso, y muestra dónde se rompe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html.

Son las diez de la mañana en la casa 1203. El técnico de Fibra Ejemplo, el operador ficticio de este curso, terminó de tender la fibra desde la caja de la calle hasta la sala. Saca de su caja un equipo de la marca A, nuevo, en blanco: no sabe quién es el cliente, qué plan tiene ni cómo debe llamarse su Wi-Fi. El técnico escanea el código de barras de la etiqueta con su teléfono, conecta la fibra, enchufa el equipo a la corriente y espera.

Cuatro minutos después, la aplicación de su teléfono dice «Servicio listo». El Wi-Fi se llama como la clienta pidió al contratar, el teléfono fijo tiene tono y la conexión navega a 500 Mbps. El técnico no abrió ninguna pantalla de configuración.

Eso es el **aprovisionamiento sin tocar** (*zero-touch provisioning*): el equipo sale del almacén igual para todos y los sistemas le ponen, a distancia, todo lo que lo hace de un cliente. Este capítulo recorre esos cuatro minutos.

> **Imagínalo así.** Piensa en un empleado nuevo que llega el primer día a una oficina grande. No trae nada configurado: ni credencial, ni escritorio, ni correo. En la recepción dice su nombre; la recepcionista lo busca en la lista de ingresos que mandó recursos humanos, confirma a qué área va y le entrega su credencial, su computadora y su clave. Si su nombre no está en la lista, no entra, por mucho que diga que lo contrataron. El equipo nuevo es el empleado, el ACS es la recepción, y la lista de ingresos es el inventario con la orden de instalación.

*Diagrama: **Los cuatro minutos de la casa 1203.** Seis carriles de izquierda a derecha: la aplicación del técnico, el inventario, la OLT, el equipo, el ACS y RADIUS. El tiempo corre hacia abajo. ① El técnico escanea la serie y el inventario la asocia a la orden de la casa 1203. ② La OLT autoriza la ONT por su serie y le arma la conexión de gestión. ③ El equipo obtiene su dirección y la URL del ACS. ④ El equipo llama con un Inform que trae `0 BOOTSTRAP` y `1 BOOT`. ⑤ El ACS pregunta al inventario de quién es esa serie y recibe el cliente y su plan. ⑥ El ACS revisa el firmware y escribe la plantilla del plan con el perfil de la marca A. ⑦ El equipo abre su sesión de Internet y RADIUS la autoriza. ⑧ El ACS lee de vuelta lo que escribió, ve la conexión arriba y avisa a la aplicación del técnico: «Servicio listo».* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-diagrama-1))

## Cómo encuentra el equipo a su ACS

Un equipo en blanco no sabe nada del operador, salvo una cosa: la dirección de su ACS, la **URL** (*Uniform Resource Locator*, la dirección web) a la que debe llamar. Hay cuatro maneras de que la tenga, y un operador suele usar más de una.

1. **Valores de fábrica.** El operador le pide al fabricante que grabe su URL en el firmware antes de enviar el lote. Es lo más simple y lo más rígido: si un día cambia la URL, los equipos que estén en el almacén llevan la vieja.
2. **DHCP**, el **protocolo de configuración dinámica de equipos** (*Dynamic Host Configuration Protocol*) que le da la dirección IP al equipo cuando se conecta. TR-069 define que el equipo se presente en la opción 60 con el texto `dslforum.org` y que el servidor DHCP le responda con la URL del ACS dentro de la opción 43, la de información del fabricante. En **IPv6** (*Internet Protocol version 6*, la versión 6 del protocolo de Internet), el equivalente viaja en la opción 17 de DHCPv6.
3. **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la terminal óptica), para las **ONT** (*Optical Network Terminal*, terminal de red óptica). La **OLT** (*Optical Line Terminal*, terminal de línea óptica), que ya habla con la ONT por la fibra, le entrega la URL del ACS junto con la conexión de gestión. Es el camino de TR-142 que contó el capítulo 2, y el más común en **FTTH** (*Fiber To The Home*, fibra hasta la casa).
4. **A mano.** Un técnico entra a la página del equipo y escribe la URL. Funciona, pero deja de ser «sin tocar».

Cuando hay varias fuentes, el equipo sigue un orden de preferencia que define cada fabricante; por eso el perfil del capítulo 6 lo anota. La URL, una vez aprendida, queda en `ManagementServer.URL`, el parámetro que el perfil marca como «no se toca».

*Diagrama: **Cuatro caminos para la misma URL.** En el centro, el equipo nuevo, con el parámetro `ManagementServer.URL` vacío. Llegan a él cuatro flechas: desde arriba, el firmware de fábrica con la URL grabada; desde la izquierda, el servidor DHCP con la opción 43 (y la opción 17 en IPv6); desde abajo, la OLT por OMCI, el camino de las ONT; abajo a la izquierda, un técnico que la escribe a mano, en gris y punteado porque rompe el «sin tocar». A la derecha, ya con la URL, la flecha que sale hacia el ACS: el primer Inform, con `0 BOOTSTRAP`.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-diagrama-2))

## El primer contacto: el evento `0 BOOTSTRAP`

Con la URL en la mano, el equipo llama. Su primer Inform es distinto a todos los que vendrán: trae el evento **`0 BOOTSTRAP`** (arranque inicial). TR-069 manda enviarlo en dos casos:

- La **primera vez** que el equipo habla con un ACS, al salir de fábrica o después de un reinicio de fábrica.
- Cada vez que **cambia la URL del ACS**. Para el ACS nuevo, ese equipo es un desconocido.

Casi siempre viaja junto con **`1 BOOT`** (el equipo se acaba de encender), porque las dos cosas pasan en el mismo momento.

`0 BOOTSTRAP` le dice al ACS: «olvida lo que sabías de mí; empiezo en blanco». Un buen ACS lo toma al pie de la letra. Si ya tenía datos guardados de ese número de serie (por ejemplo, porque el equipo estuvo en otra casa y volvió reacondicionado), los descarta y vuelve a leer el árbol desde cero. Y lo trata como la señal para arrancar el aprovisionamiento.

En GenieACS, el ACS de código abierto de las prácticas, esto se arma con un **preajuste** (*preset*) que se activa con el evento `0 BOOTSTRAP` y llama a una **provisión** (*provision*), el pequeño programa que dice qué debe tener el equipo. Los ACS comerciales tienen lo mismo con otros nombres: reglas, flujos o políticas de arranque.

## Reconocer al equipo y saber de qué cliente es

El Inform trae el número de serie del equipo, pero el número de serie no dice nada del cliente. Para unirlos, el ACS necesita una pieza que no es suya: el **inventario**, el sistema que sabe qué equipo salió del almacén y a qué casa fue.

Hay dos formas de hacer esa unión:

- **Antes de salir.** El almacén asigna un equipo a cada orden de instalación y el técnico se lo lleva ya asociado. Es ordenado, pero frágil: si el técnico cambia el equipo en la casa (porque el primero no encendía), la asociación queda mal.
- **En la casa.** El técnico escanea la serie del equipo que realmente instaló y la aplicación la asocia a la orden. Es lo que hizo el técnico de la casa 1203, y es lo que usan la mayoría de los operadores con aplicación de campo.

Con la serie asociada a la orden, el ACS puede preguntar y recibir: esta serie es de la clienta de la casa 1203, plan «Hogar 500», con línea de voz, Wi-Fi llamado «Casa-1203». Si es una ONT, la OLT necesita la misma serie para autorizarla, y por eso el escaneo del técnico alimenta a los dos.

## Cargar el plan

Con el cliente identificado, el ACS aplica la plantilla de servicio del capítulo 6, traducida por el perfil del modelo. El orden importa, y el de Fibra Ejemplo es este:

1. **Firmware.** Si el equipo trae un firmware que no está aprobado, primero se actualiza con un `Download`. El equipo se reinicia y vuelve a llamar con `1 BOOT` y `7 TRANSFER COMPLETE`. Configurar antes sería trabajo perdido, porque un firmware nuevo puede cambiar el árbol.
2. **Valores por defecto del operador.** Lo que es igual para todos: el intervalo del Inform periódico, el servidor de hora, la zona horaria, una contraseña de administrador única para ese equipo, la gestión cerrada desde Internet.
3. **El plan del cliente.** El Wi-Fi (nombre y clave elegidos al contratar, o los de la etiqueta), la cuenta de voz, los puertos que el plan incluye.
4. **Verificación.** El ACS vuelve a leer lo que escribió y revisa que la conexión a Internet esté arriba. Solo entonces avisa «Servicio listo».

La velocidad no está en esa lista: como vimos en el capítulo 2, los 500 Mbps los aplican **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza la conexión del cliente) y la red. El ACS solo comprueba, al final, que la sesión se abrió.

> **Laboratorio interactivo: Primer contacto**
>
> Conecta un equipo nuevo y mira cada paso, del `0 BOOTSTRAP` al servicio listo, con el reloj corriendo. Después apaga una pieza (el equipo no está en el inventario, la orden no tiene cliente, falta el perfil del modelo, el firmware es viejo) y mira dónde se detiene y qué ve el técnico en su aplicación.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-lab-1

### Práctica (en la terminal): Mira llegar a un equipo que el ACS nunca vio

Vas a usar el GenieACS y el simulador que instalaste en la práctica del capítulo 3 para ver qué hace el ACS con un equipo nuevo. Todo corre en tu computadora. Con la base de datos y los tres servicios de GenieACS corriendo (`genieacs-cwmp`, `genieacs-nbi` y `genieacs-ui`), abre otra terminal en la carpeta `genieacs-sim` (en Windows, dentro de WSL) y lanza un equipo con un número de serie distinto al del capítulo 3:

```
./genieacs-sim -u http://127.0.0.1:7547/ --serial 7
```

1. En la terminal del simulador verás `Simulator 000007 started`: es un equipo que el ACS no conoce.
2. Abre `http://localhost:3000`, entra a *Devices* y busca el equipo `202BC1-BM632w-000007`. Fíjate en su columna de última llamada (*Last inform*).
3. Entra al equipo y mira su árbol: ¿cuántos parámetros conoce ya el ACS? Vuelve a mirar al cabo de un minuto.
4. Entra a *Admin* → *Presets*. Si al crear tu usuario aceptaste la configuración inicial, verás algunos preajustes. Mira su columna *Events* y busca si alguno se activa con `0 BOOTSTRAP`.

**Qué observar:** el ACS crea la ficha del equipo en su primera llamada, armando el nombre con OUI, clase de producto y serie, sin que nadie lo haya cargado antes. Al principio conoce apenas los parámetros del Inform; después lee el resto del árbol. El simulador se presenta con `2 PERIODIC` aun la primera vez, como viste en el capítulo 3; un equipo real diría `0 BOOTSTRAP`, y ese es el evento que activaría el preajuste de arranque. Fíjate también en lo que **no** pasa: el ACS no sabe de qué cliente es este equipo, porque tu GenieACS no tiene inventario. Al terminar, detén el simulador con Ctrl+C.

## Qué pasa cuando algo falta

La casa 1203 salió bien al primer intento. No siempre es así, y lo que distingue a un buen aprovisionamiento es qué hace cuando una pieza falta. La regla de Fibra Ejemplo es que **el ACS nunca adivina**: si no sabe de quién es un equipo, no le pone el plan de nadie.

| Lo que falta | Qué hace el ACS | Qué ve el técnico |
|---|---|---|
| La serie no está en el inventario | Lo pone en **cuarentena** (*quarantine*): solo los valores por defecto, sin Wi-Fi de cliente, y una alerta al almacén | «Equipo no registrado: escanea de nuevo o llama al almacén» |
| La serie está, pero la orden no tiene cliente o el cliente está dado de baja | Lo mismo que arriba, con una alerta a ventas | «Orden incompleta» |
| No hay perfil para ese modelo o ese firmware | No escribe nada: sin perfil no sabe cómo. Alerta a ingeniería | «Modelo no homologado» |
| El firmware es viejo | Lo actualiza primero; tarda unos minutos más | «Actualizando, no desconectes» |
| La OLT no autorizó la ONT | Nada: el equipo no puede llamar | «Sin señal de gestión» |

La cuarentena es la pieza más importante de esta tabla. Un equipo que llama sin estar en el inventario puede ser un error de escaneo, un equipo robado o un equipo de otro operador conectado por error. En los tres casos, ponerle el plan de alguien sería peor que no ponerle nada.

> **Laboratorio interactivo: El orden de la instalación**
>
> Cinco sistemas participan en una instalación: la orden de servicio en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el inventario, la OLT, RADIUS y el ACS. Ordénalos con las flechas y pulsa «Instalar». Mira qué falla cuando una pieza llega antes que la que necesita, y cuánto se alarga la instalación.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html#07-lab-2

## Medir la instalación

Una instalación sin tocar que funciona a medias no ahorra visitas: las cambia de día. Por eso Fibra Ejemplo mide cada una con tres números:

- **Listos al primer intento** (*first-time right*): el porcentaje de equipos que llegaron a «Servicio listo» sin que nadie tocara nada más. Es el número que manda.
- **Tiempo hasta el servicio listo**: los minutos desde el `0 BOOTSTRAP` hasta la verificación. Si crece, algo se atascó (un firmware pesado, un inventario lento).
- **Causas de falla**: cuántos fueron a cuarentena, cuántos sin perfil, cuántos sin autorizar en la OLT. Cada causa tiene un dueño distinto: almacén, ventas, ingeniería, red.

> **En la práctica.** Durante un mes, el «listos al primer intento» de Fibra Ejemplo bajó de un día para otro. La causa no estaba en el ACS: el almacén había recibido un lote de equipos de la marca A con un firmware nuevo, que no tenía perfil. El ACS hizo lo correcto (no escribió nada y avisó), pero el aviso iba a un buzón que nadie leía. Desde entonces, la alerta «modelo no homologado» abre un ticket en la mesa de ayuda, y el almacén no recibe lotes con firmware sin homologar.

> **Un caso real.** Un operador FTTH de la región quiso acelerar sus instalaciones y le pidió a su ACS que, si un equipo llamaba sin estar en el inventario, le pusiera «el plan más común» para no hacer esperar al técnico. Funcionó durante semanas. Hasta que un equipo de reemplazo, mal escaneado, recibió ese plan en la casa de un cliente que tenía otro más caro: el cliente quedó con menos velocidad, menos servicios y una línea de voz que no era la suya. Hubo que revisar a mano todos los equipos que habían entrado por esa puerta. La lección que suelen sacar estos operadores: un equipo desconocido va a cuarentena, nunca a un plan por defecto.

Si quieres ver la misma instalación desde el lado de la red y del negocio, el capítulo 40 de [Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) la cuenta de punta a punta.

La idea con la que cierra este capítulo es la que hace posible instalar miles de equipos por mes: **el equipo llega en blanco y el sistema le pone el plan; el técnico solo conecta.**

### Pruébate

- **¿Cuáles son las cuatro maneras en que un equipo puede conocer la URL de su ACS?**
  Respuesta: Grabada de fábrica en el firmware, por DHCP (opción 43, u opción 17 en DHCPv6), por OMCI desde la OLT en el caso de las ONT, y escrita a mano por un técnico.
- **¿En qué dos casos manda un equipo el evento `0 BOOTSTRAP`?**
  Respuesta: La primera vez que habla con un ACS (al salir de fábrica o después de un reinicio de fábrica) y cada vez que cambia la URL del ACS.
- **¿Por qué el número de serie no alcanza para saber qué plan cargar?**
  Respuesta: Porque la serie solo identifica al equipo. Para saber de qué cliente es, el ACS necesita que el inventario la haya asociado a una orden de instalación.
- **¿Por qué se actualiza el firmware antes de cargar el plan, y no después?**
  Respuesta: Porque un firmware nuevo puede cambiar el árbol de parámetros; lo configurado antes podría perderse o quedar en rutas que ya no existen.
- **¿Qué hace un buen ACS con un equipo que llama y no está en el inventario?**
  Respuesta: Lo pone en cuarentena: valores por defecto, ningún plan de cliente y una alerta. Nunca le pone un plan por defecto.
- **¿Qué mide «listos al primer intento» y por qué es el número que manda?**
  Respuesta: El porcentaje de equipos que llegan a «Servicio listo» sin intervención extra. Si baja, las visitas que el aprovisionamiento debía ahorrar vuelven.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la opción 60 de DHCP (*vendor class identifier*) y por qué TR-069 usa el texto «dslforum.org», si el consorcio hoy se llama Broadband Forum?
   Pista: busca «DSL Forum Broadband Forum rename 2008».
2. ¿Qué diferencia hay entre DHCPv6 con estado y sin estado, y en cuál de los dos puede viajar la URL del ACS?
   Pista: busca «DHCPv6 stateless stateful [RFC 8415](https://www.rfc-editor.org/rfc/rfc8415)».
3. ¿Qué es una dirección MAC y por qué la etiqueta de un equipo con Wi-Fi suele traer más de una?
   Pista: busca «MAC address WAN LAN WLAN label router».
4. ¿Qué significa el número de serie GPON de una ONT (cuatro letras y ocho caracteres hexadecimales) y quién asigna las letras?
   Pista: busca «GPON serial number vendor ID format».
5. ¿Qué es el *zero-touch provisioning* en los equipos de red de una empresa (switches y routers), y en qué se parece al de los equipos de la casa?
   Pista: busca «ZTP zero touch provisioning switch DHCP option 67».

### Para saber más

- [TR-069, la norma del protocolo, con los eventos y el descubrimiento por DHCP (Broadband Forum, inglés, PDF)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · referencia
- [Provisiones en GenieACS (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [Gestionar el equipo en casa del cliente, capítulo 28 de Cómo funciona un telco](https://aaramirez.github.io/telco/28-gestionar-el-equipo-en-casa-del-cliente.html) · lectura

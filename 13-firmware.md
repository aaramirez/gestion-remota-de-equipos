---
titulo: "Actualizar el firmware de la flota"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Actualizar el firmware de la flota

*Cambiar un parámetro es mover una perilla; cambiar el firmware es cambiarle el cerebro al equipo mientras está en la casa del cliente. Este capítulo muestra cómo se hace con TR-069, cómo se elige la versión correcta para cada modelo, qué protege al equipo de quedar inservible y a qué ritmo se libera una versión en cien mil casas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html.

El fabricante de la marca A le escribe a Fibra Ejemplo: hay una versión nueva, la 5.1, para las ONT con Wi-Fi 6. Corrige una **vulnerabilidad** (*vulnerability*), una falla de seguridad que permite a un atacante entrar al equipo desde internet, arregla los reinicios de madrugada que el tablero del capítulo 11 encontró en la versión 4.2 y suma soporte para USP. Son cuarenta mil equipos.

En el capítulo 12, Fibra Ejemplo aprendió a cambiar un parámetro en toda la flota. El firmware es otra cosa. Un parámetro mal escrito se corrige con otro parámetro. Un firmware que deja al equipo sin arrancar no se corrige con nada que viaje por la red, porque el equipo ya no llama. Por eso el firmware es el cambio más delicado de todos, y tiene su propio método.

El capítulo 4 mostró la mecánica de la orden `Download`. Aquí vamos más adentro: qué pasa dentro del equipo, cómo se elige la versión correcta para cada modelo, qué lo salva de quedar convertido en un ladrillo y a qué ritmo se libera una versión.

## Qué es el firmware y por qué hay que actualizarlo

> **Imagínalo así.** Piensa en un medicamento nuevo. Antes de venderse a millones, se prueba en pocas personas, después en algunos miles, y solo entonces se libera. Aun así, se vigila: si aparecen efectos raros, se frena la venta o se retira del mercado. Y la dosis se elige según el paciente: lo que le sirve a un adulto puede dañar a un niño. El firmware se libera igual: en dosis pequeñas, vigilado, con la versión justa para cada modelo y con la posibilidad de retirarlo.

El **firmware** (*firmware*) es el software que viene dentro del equipo y lo hace funcionar. En una ONT o un router moderno es un sistema completo, casi siempre basado en Linux, con varias capas:

- **El cargador de arranque** (*bootloader*): el primer programa que corre al encender. Decide qué versión del sistema arrancar.
- **El núcleo** (*kernel*) y los **controladores** (*drivers*): el corazón del sistema operativo y los programas que manejan el chip óptico, las radios Wi-Fi y los puertos.
- **Las aplicaciones**: el router, el Wi-Fi, la voz, la página de administración y el **agente** de TR-069 o de USP, el programa que habla con el ACS.

Todo eso viaja en un solo archivo, la **imagen** (*image*) de firmware, de entre 20 y 100 MB según el equipo. Hay tres razones para cambiarla:

1. **Seguridad.** Las vulnerabilidades públicas se registran con un código **CVE** (*Common Vulnerabilities and Exposures*, vulnerabilidades y exposiciones comunes). Un equipo con una CVE conocida y sin parche es una puerta abierta en la casa del cliente, y a veces un soldado de un ataque contra otros (capítulo 14).
2. **Fallas.** El Wi-Fi que se cae cada tantos días, la llamada de voz que se corta, los reinicios de madrugada.
3. **Funciones.** Una banda nueva, WPA3, soporte para USP o para una malla EasyMesh.

## El flujo completo: del archivo al aviso `TransferComplete`

La orden es la del capítulo 4: `Download`, con el tipo de archivo `1 Firmware Upgrade Image`. Lo nuevo aquí es lo que pasa entre que el equipo acepta y el momento en que el ACS puede decir «actualizado».

*Diagrama: **Una actualización de firmware, por dentro.** Cuatro participantes, de izquierda a derecha: el ACS, el equipo con su agente TR-069, la memoria del equipo con sus dos bancos (los dos dentro del recuadro punteado de la casa) y el servidor de archivos. En la orden (① y ②) el ACS manda `Download` con la URL de la imagen, su tamaño y una etiqueta, y el equipo acepta con estado 1. En la transferencia (③ y ④) el equipo pide el archivo por HTTPS y lo recibe. Dentro del equipo (⑤ a ⑦) verifica la firma, graba la imagen en el banco que no está usando, cambia la marca de arranque y se reinicia. En el aviso (⑧ a ⑩) vuelve con un Inform que trae `1 BOOT`, `7 TRANSFER COMPLETE` y `M Download`, manda `TransferComplete` y el ACS lee la versión para confirmar. Debajo de cada paso que puede fallar, en naranja, el código de falla que el equipo devolvería.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-1))

Tres detalles del diagrama valen oro:

- **El servidor de archivos** (*file server*) no es el ACS. Cuarenta mil equipos bajando 60 MB son 2,4 TB de tráfico: van a un servidor preparado para eso, con la imagen publicada en una dirección como `https://fw.ejemplo.com/a6/5.1/imagen.bin`, por HTTPS y con usuario y clave, para que nadie más la baje ni la cambie.
- **La verificación antes de grabar.** El equipo calcula un **resumen criptográfico** (*hash*), una huella del archivo como el SHA-256: si un solo bit cambió en el camino, la huella no coincide. Los equipos modernos además comprueban la **firma digital** (*digital signature*) del fabricante: una huella cifrada con una clave que solo el fabricante tiene. Una imagen alterada o de otro fabricante se rechaza con la falla `9019` (*file authentication failure*).
- **Confirmar con una lectura.** `TransferComplete` sin falla dice que la transferencia terminó. Que el equipo esté corriendo la versión nueva lo dice `Device.DeviceInfo.SoftwareVersion`, leído después del reinicio. Es el «leer después de escribir» del capítulo 12, aplicado al firmware.

Las fallas tienen códigos propios en TR-069, y conviene conocer los más comunes, porque dicen dónde mirar: `9015` (no pudo contactar al servidor de archivos), `9017` (no pudo terminar la descarga), `9018` (archivo dañado), `9019` (falló la autenticación del archivo) y `9010` (falla genérica de la transferencia).

TR-069 tiene además una variante, `ScheduleDownload`, que le da al equipo **ventanas de tiempo** (*time windows*) en lugar de una orden inmediata: «descarga e instala entre la 1 y las 5 de la mañana». Cada ventana tiene un **modo** (*window mode*), y uno de ellos, `3 When Idle`, le pide al equipo que espere a estar sin uso. No todos los equipos la soportan; los que sí, resuelven solos parte del problema de no molestar.

El modelo TR-181 describe el estado de cada imagen en `Device.DeviceInfo.FirmwareImage.{i}`: su versión (`Version`), si está lista (`Available`) y su estado (`Status`), con valores como `Downloading`, `Validating`, `Available`, `ValidationFailed` o `ActivationFailed`. `Device.DeviceInfo.ActiveFirmwareImage` dice cuál está corriendo y `BootFirmwareImage`, cuál arrancará la próxima vez. En USP (capítulo 16), la descarga y la activación son dos comandos separados, `Download()` y `Activate()`: el equipo puede bajar la imagen de día y activarla de noche.

Puedes comprobar tú la huella de una imagen de firmware real.

### Práctica (en la terminal): La huella de una imagen de firmware

Vas a bajar una imagen pública de OpenWrt, un firmware libre para routers, y comparar su huella SHA-256 con la que publica el proyecto. Necesitas unos 7 MB de descarga. No se instala nada: el archivo solo se lee.

```
# Windows (PowerShell)
curl.exe -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl.exe -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
certutil -hashfile openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin SHA256
Select-String -Path sha256sums.txt -Pattern "mi-router-4a-gigabit-squashfs-sysupgrade"

# macOS
curl -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
shasum -a 256 openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
grep mi-router-4a-gigabit-squashfs-sysupgrade sha256sums.txt

# Linux
curl -O https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
curl -s https://downloads.openwrt.org/releases/23.05.5/targets/ramips/mt7621/sha256sums -o sha256sums.txt
sha256sum openwrt-23.05.5-ramips-mt7621-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin
grep mi-router-4a-gigabit-squashfs-sysupgrade sha256sums.txt
```

1. Los dos primeros comandos bajan la imagen de un router doméstico y la lista de huellas que publica el proyecto.
2. El tercero calcula la huella del archivo que bajaste; el cuarto busca la huella publicada para ese mismo archivo.
3. Compara las dos cadenas de 64 caracteres.
4. Abre `sha256sums.txt` con cualquier editor y busca la línea de `mi-router-4a-gigabit-v2-squashfs-sysupgrade`: es el mismo router, en su segunda revisión de hardware.

**Qué observar:** si las dos huellas coinciden, el archivo llegó entero e igual al publicado. Si un solo bit del archivo cambiara, la huella sería otra por completo: así detecta un equipo una imagen dañada (`9018`). La revisión `v2` del mismo router tiene su propia imagen, con otra huella: es la compatibilidad de la sección siguiente, vista en un archivo. Fíjate en el nombre del archivo: lleva el modelo exacto del router y la palabra `sysupgrade`, el tipo de imagen para actualizar un equipo que ya tiene OpenWrt; cada modelo tiene la suya. Una huella publicada en el mismo sitio que el archivo protege contra errores, no contra un atacante que cambie los dos: para eso está la firma digital. Al terminar, borra los dos archivos.

## Compatibilidad: qué versión va con qué equipo

Una imagen de firmware se compila para un hardware concreto: su chip, su memoria, sus radios. Darle a un equipo la imagen de otro es como darle a un niño la dosis de un adulto. Por eso, antes de cada campaña, ingeniería arma una **matriz de compatibilidad** (*compatibility matrix*) con tres preguntas:

- **¿Para qué modelo y qué revisión de hardware?** Dos equipos con el mismo nombre comercial pueden tener por dentro chips distintos, y el fabricante los distingue con la **revisión de hardware** (*hardware revision*), en `Device.DeviceInfo.HardwareVersion`. La «A6 rev. 1» y la «A6 rev. 2» pueden necesitar imágenes distintas.
- **¿Desde qué versión se puede saltar?** Algunas versiones cambian cómo se reparte la memoria o el formato de la configuración guardada. El fabricante dice, por ejemplo, que a la 5.1 solo se llega desde la 4.x; un equipo en la 3.8 tiene que pasar primero por la 4.2. Esa versión intermedia se llama **escalón** (*stepping stone*), y la campaña se arma en dos saltos.
- **¿Qué cambia en el árbol de datos?** Un firmware nuevo puede renombrar parámetros, sumar objetos o, como en el lote C de Fibra Ejemplo, pasar del modelo antiguo `InternetGatewayDevice` al nuevo `Device`. Si el ACS no se entera, sus perfiles (capítulo 6) dejan de funcionar el día después. Por eso, después de actualizar, el ACS vuelve a descubrir el árbol del equipo y le reaplica su configuración deseada.

*Diagrama: **La matriz de compatibilidad de Fibra Ejemplo.** Cada fila es un modelo con su revisión de hardware y su versión actual; cada columna, una imagen disponible. Las celdas verdes son saltos permitidos; la naranja con flecha, un salto que exige pasar primero por un escalón; las rosadas con una cruz, imágenes que dejarían al equipo inservible por ser de otro hardware. Debajo, el camino de un equipo A6 rev. 1 en la versión 3.8: primero a la 4.2, después a la 5.1, con una verificación en el medio.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-2))

Elige tú las imágenes.

> **Laboratorio interactivo: La versión correcta**
>
> Hay cinco grupos de equipos de Fibra Ejemplo, cada uno con su modelo, revisión y versión de partida. Para cada uno, elige qué imagen mandar en esta campaña. Aprieta «Revisar» y mira cuántos equipos quedarían actualizados, cuántos esperarían un escalón y cuántos quedarían inservibles.
>
> Notas del fabricante y grupos inventados. Una imagen de otro hardware o un salto que el fabricante no permite pueden dejar el equipo sin arrancar; los dos bancos de memoria salvan a algunos, pero no conviene contar con eso.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-lab-2

En la práctica, la matriz no la escribe una persona en cada campaña: se guarda en el ACS como regla. En GenieACS, por ejemplo, una provisión puede decir «si el modelo es este, la revisión es esta y la versión es menor que esta, descarga esta imagen», y el ACS lo evalúa en cada sesión. El navegador sirve para ver cómo publica un proyecto real una imagen distinta por modelo.

### Práctica (en el navegador): Una imagen por modelo

Vas a usar el selector de firmware público de OpenWrt para ver cómo una misma versión se publica en imágenes distintas para cada equipo. No hace falta registrarse ni bajar nada.

1. Abre el [selector de firmware de OpenWrt](https://firmware-selector.openwrt.org/).
2. Escribe en el buscador una marca de router conocida, por ejemplo `TP-Link Archer`, y mira cuántos modelos aparecen con nombres casi iguales y la revisión al final («v1», «v2», «v5»).
3. Elige dos revisiones del mismo modelo y compara las imágenes que ofrece para cada una: el nombre del archivo y su huella SHA-256.
4. Fíjate si alguna revisión no aparece o si el sitio dice que ya no tiene versión nueva.

**Qué observar:** el mismo nombre comercial con distinta revisión lleva imágenes distintas, porque por dentro son equipos distintos. Es la primera columna de una matriz de compatibilidad. Que un modelo antiguo deje de recibir versiones nuevas es el **fin de soporte** (*end of support*): llegado ese punto, sus vulnerabilidades ya no se corrigen, y el operador tiene que decidir si lo reemplaza. Los nombres exactos de los modelos cambian con el tiempo.

## Los equipos «ladrillo» y las memorias dobles

Un equipo que queda sin poder arrancar se llama, en la jerga, **ladrillo** (*brick*): sirve para sostener una puerta, no para dar internet. Hay dos maneras clásicas de fabricar uno a distancia: cortar la luz mientras el equipo graba la imagen, o mandar una imagen que no arranca en ese hardware.

La defensa está en el diseño del equipo: **dos bancos de memoria** (*dual bank*), A y B, cada uno con una versión completa del firmware. El equipo corre con uno, el activo, y la actualización se graba en el otro. El cargador de arranque decide cuál arrancar, y lleva la cuenta.

*Diagrama: **Dos bancos y un contador de arranques.** Arriba, tres momentos de izquierda a derecha. En el primero, el equipo corre la 4.2 desde el banco A; el B guarda la 4.1. En el segundo, la 5.1 se graba en el banco B mientras A sigue funcionando: si se corta la luz aquí, el equipo vuelve a arrancar desde A como si nada. En el tercero, el cargador de arranque prueba el banco B y cuenta los intentos. Después, los dos finales posibles: a la derecha, si la 5.1 arranca y el agente logra llamar al ACS, B queda como activo; abajo, si falla tres veces seguidas, el cargador vuelve solo a A y el equipo llama con la 4.2 y un registro de la falla. El recuadro de abajo recuerda lo que los bancos no ven.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-diagrama-3))

El contador de intentos es la pieza fina. Un firmware que arranca a medias, que levanta el sistema pero no logra conectarse, es tan malo como uno que no arranca. Por eso muchos equipos solo dan por buena la versión nueva cuando el agente TR-069 logró hablar con el ACS. Si no lo logra en unos minutos, el equipo se reinicia y el contador sube; al tercer fracaso, el cargador vuelve al banco anterior. TR-181 deja la huella en `Device.DeviceInfo.FirmwareImage.{i}.BootFailureLog`.

Los dos bancos tienen un límite que no hay que olvidar: protegen contra la versión que **no arranca**, no contra la que **arranca y anda mal**. Una 5.1 que arranca, llama al ACS y corta el Wi-Fi de 5 GHz cada dos días pasa todas las pruebas del cargador. Eso solo lo detectan los indicadores del capítulo 11, y lo frena el ritmo de la campaña.

## Actualizar sin molestar

Una actualización deja la casa sin internet entre uno y cuatro minutos: el tiempo de reiniciar y volver a conectarse. En una película es una molestia; en una videollamada de trabajo o en una llamada de voz, un reclamo. Las reglas que usan muchos operadores son pocas:

- **De madrugada**, dentro de la ventana de mantenimiento del capítulo 12.
- **Sin uso**: antes de mandar la orden, el ACS lee el tráfico del equipo o si tiene una llamada de voz activa, y si lo está, espera a la próxima sesión. Con `ScheduleDownload` y el modo `3 When Idle`, el equipo lo decide solo.
- **Con aviso**, cuando la actualización es grande o cambia algo visible: un mensaje en la aplicación o un SMS el día antes.
- **Sin insistir a la hora de la cena**: si el equipo estuvo apagado toda la noche y aparece a las ocho de la noche, la tarea espera a la ventana siguiente, salvo que sea un parche de seguridad urgente.

La urgencia cambia las reglas. Un parche para una vulnerabilidad que ya se está explotando en internet no espera a la ventana de la semana que viene: se acorta el piloto y se acepta molestar un poco más. Esa decisión no es técnica: la toman juntos ingeniería, seguridad y atención al cliente.

## El ritmo de una actualización masiva

El firmware sigue los tramos del capítulo 12, pero más despacio, porque los problemas de un firmware tardan más en verse. Un parámetro mal puesto falla en minutos; un firmware con una pérdida de memoria puede tardar tres días en reiniciar el equipo. Un ritmo típico para la 5.1 de Fibra Ejemplo:

| Tramo | Equipos | Se mira durante | Qué lo frena |
|---|---|---|---|
| Laboratorio | 10 equipos propios | 1 semana | Cualquier falla |
| Empleados | 100 | 1 semana | Cualquier queja |
| Piloto | 2 % (800) | 1 semana | Más del 1 % de fallas de instalación, o más reinicios que la versión anterior |
| Tramo 2 | 10 % | 4 días | Llamadas por cada mil equipos por encima del grupo de control |
| Tramo 3 | 50 % | 4 días | Lo mismo |
| Resto | 100 % | hasta el 98 % | Lo mismo |

El **grupo de control** (*control group*) es la idea clave: equipos del mismo modelo y la misma zona que todavía no se actualizaron. Comparar los actualizados con ellos, y no con «la semana pasada», separa el efecto del firmware del de un feriado, una lluvia o una falla de red. Si los actualizados se reinician o llaman más que su grupo de control, el firmware tiene algo.

La campaña se declara terminada cuando la versión vieja queda por debajo de un umbral, por ejemplo el 2 % de la flota, y los que faltan están en una lista con su motivo. Para esos, hay un seguro adicional: el aprovisionamiento del capítulo 7 revisa el firmware de todo equipo que vuelve a presentarse, así que un equipo que estuvo meses en un cajón se actualiza al volver.

> **Laboratorio interactivo: Actualización por tramos**
>
> Elige qué tan buena es la versión que mandó el fabricante (sin saberlo, como en la vida real, o eligiéndolo) y libérala al 2 %. Cada tramo dura unos días: mira los reinicios y las llamadas de los equipos actualizados frente a su grupo de control, y decide si avanzar, esperar unos días más o revertir. La lectura final cuenta cuántos clientes sufrieron la versión.
>
> Flota de 40.000 equipos A6. Modelo simplificado: los números observados tienen el ruido natural de contar pocos casos, que baja cuando hay más equipos o más días de observación. Un tramo se observa 4 días; «Esperar» suma 3.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html#13-lab-1

> **Un caso real.** Un operador FTTH de la región liberó una versión de firmware que había pasado sin problemas el laboratorio, los empleados y un piloto del 2 %. En el tramo del 10 %, la tasa de llamadas de los equipos actualizados subió apenas por encima de la de su grupo de control: una diferencia que, mirada sola, parecía ruido. El equipo de ingeniería pausó igual, porque esa era la regla escrita. Al cruzar los datos encontraron que el problema solo aparecía en una revisión de hardware de ese modelo, que en el piloto casi no estaba: su radio de 5 GHz se colgaba con ciertos celulares. La versión se revirtió en esa revisión y siguió en las demás. La lección: el piloto pequeño no ve lo raro, la regla de parada sí, y la matriz de compatibilidad necesita la revisión de hardware, no solo el modelo.

Cómo se construye un firmware por dentro, con su cargador de arranque, su sistema de archivos y sus particiones, está en el curso de [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html). El lado del cliente y del negocio de las campañas de firmware está en el capítulo 41 de [Cómo funciona un telco](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html).

La regla con la que Fibra Ejemplo libera cada versión cierra el capítulo: **el firmware se libera como un medicamento: dosis pequeñas, vigilancia y la posibilidad de retirarlo.**

### Pruébate

- **¿Por qué el firmware es más delicado que un cambio de parámetro?**
  Respuesta: Porque un parámetro mal puesto se corrige con otro, pero un firmware que deja al equipo sin arrancar impide que el equipo vuelva a llamar al ACS, y ninguna orden por la red lo alcanza.
- **¿Por qué `TransferComplete` sin falla no alcanza para decir que el equipo quedó actualizado?**
  Respuesta: Porque dice que la transferencia terminó, no qué versión está corriendo. Hay que leer `Device.DeviceInfo.SoftwareVersion` después del reinicio.
- **Un equipo devuelve la falla 9019. ¿Qué pasó?**
  Respuesta: Falló la autenticación del archivo: la firma o la huella de la imagen no coinciden, y el equipo se negó a instalarla. Puede ser una imagen dañada, de otro fabricante o alterada.
- **¿Qué es un escalón en una actualización?**
  Respuesta: Una versión intermedia por la que hay que pasar porque el fabricante no permite saltar directo desde la versión de partida a la de destino.
- **¿De qué protegen los dos bancos de memoria y de qué no?**
  Respuesta: Protegen de un corte de luz durante la grabación y de una versión que no arranca o no logra llamar al ACS, porque el equipo vuelve al banco anterior. No protegen de una versión que arranca y anda mal: eso lo detectan los indicadores y lo frena el ritmo de la campaña.
- **¿Para qué sirve el grupo de control en una campaña de firmware?**
  Respuesta: Para comparar los equipos actualizados con otros iguales que todavía no se actualizaron, y así separar el efecto del firmware del de un feriado, el clima o una falla de red.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la memoria flash NAND y por qué se desgasta con cada escritura?
   Pista: busca «NAND flash wear leveling».
2. ¿Cómo funciona el arranque seguro (*secure boot*) y qué impide que se instale un firmware no firmado?
   Pista: busca «secure boot chain of trust router».
3. ¿Qué es el CVSS y cómo se decide si una vulnerabilidad es crítica?
   Pista: busca «CVSS puntuación severidad».
4. ¿Qué es una lista de materiales de software (SBOM) y por qué los operadores empiezan a pedírsela a los fabricantes de equipos?
   Pista: busca «SBOM firmware».
5. ¿Cómo se usa la multidifusión (*multicast*) para enviar una misma imagen a muchos equipos a la vez, y por qué es poco común en las redes de los hogares?
   Pista: busca «multicast firmware download TR-069».

### Para saber más

- [TR-069: CPE WAN Management Protocol, con Download, ScheduleDownload y los códigos de falla (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma
- [Modelo de datos TR-181 en línea, con Device.DeviceInfo.FirmwareImage (Broadband Forum, inglés)](https://cwmp-data-models.broadband-forum.org/tr-181-2-18-0-cwmp.html) · referencia
- [Autogestión del Wi-Fi y actualizaciones de firmware, capítulo 41 de Cómo funciona un telco](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html) · lectura
- [Selector de firmware de OpenWrt (inglés)](https://firmware-selector.openwrt.org/) · herramienta

---
titulo: "Del alta a la baja: el equipo en los procesos del negocio"
curso: "Gestión remota de equipos (ACS)"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del alta a la baja: el equipo en los procesos del negocio

*Un equipo pasa años en una casa: cambia de plan, se daña, se muda, se corta, se reconecta y un día vuelve al almacén. Este capítulo sigue esa vida y muestra qué hace el ACS en cada momento y qué espera de los demás sistemas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html.

En el capítulo 7 vimos cómo un equipo de Fibra Ejemplo llega en blanco a una casa, se presenta al ACS con un `0 BOOTSTRAP` y recibe su plan sin que el técnico toque una pantalla. Esa es la primera hora de su vida. Le quedan, con suerte, cinco o seis años más. En este capítulo seguimos a uno de ellos, el de la casa 1207, que empezó con el plan de 200 Mbps.

En ese tiempo, la clienta va a subir de plan, un rayo va a quemar la fuente del equipo, su hija va a tomar el servicio a su nombre, la familia se va a mudar dos calles más allá, un mes se le va a olvidar pagar y, algún día, va a darse de baja. Cada uno de esos momentos nace en un sistema del negocio (el CRM, la facturación, el inventario) y termina, o no, en el equipo de la casa.

Este capítulo sigue esa vida completa. La pregunta en cada parada es la misma: **¿qué tiene que pasar en el equipo, quién lo ordena y qué dato necesita el ACS de los demás para hacerlo bien?** El capítulo 2 repartió el trabajo entre sistemas; aquí lo vemos moverse en el tiempo.

## El ciclo de vida: alta, operación, cambio, reemplazo y baja

> **Imagínalo así.** Piensa en un auto de una empresa de alquiler a largo plazo. Sale del concesionario, se entrega a un cliente, recibe sus revisiones, a veces cambia de conductor o de ciudad, a veces se avería y se reemplaza por otro igual mientras lo reparan, y al final del contrato vuelve, se limpia por dentro, se revisa y se alquila de nuevo. La empresa lleva una ficha de cada auto y una de cada cliente, y lo importante es que las dos fichas siempre digan lo mismo.

El equipo de la casa vive el mismo recorrido. En la industria se le dice **ciclo de vida** (*lifecycle*) y tiene cinco etapas grandes:

1. **Alta** (*activation*): el equipo sale del almacén, se instala y se asocia a un cliente. Es el aprovisionamiento del capítulo 7.
2. **Operación** (*in service*): el día a día. El equipo llama al ACS cada tanto, atención le cambia la clave del Wi-Fi, soporte corre un diagnóstico.
3. **Cambio** (*modify*): algo del contrato se mueve: el plan, el titular, la dirección o los servicios contratados.
4. **Reemplazo** (*swap*): el equipo se daña o queda viejo y otro toma su lugar, con la misma configuración del cliente.
5. **Baja** (*deactivation*): el cliente se va, el equipo se recupera, se borra y vuelve al almacén para empezar otra vida.

Hay además un estado que no es una etapa sino una pausa: la **suspensión** por falta de pago, que va y vuelve dentro de la operación.

*Diagrama: **El ciclo de vida del equipo.** Las cajas son los estados por los que pasa un equipo; las flechas, los eventos del negocio que lo hacen pasar de uno a otro. El ciclo empieza arriba a la izquierda, en el almacén, y se cierra cuando el equipo reacondicionado vuelve a él. Debajo del nombre de cada caja está el sistema que manda en ese estado: el inventario en el almacén, el ACS en el alta y la operación, RADIUS en la suspensión. La caja punteada de abajo a la derecha es el reemplazo: el equipo dañado sale del ciclo hacia reparación y otro entra en su lugar sin que el cliente pierda su configuración.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-1))

Detrás del dibujo hay una regla de oro: **el equipo tiene dos dueños de datos y los dos tienen que estar de acuerdo**. El inventario sabe qué número de serie está en qué casa; el CRM sabe qué contrató cada cliente. El ACS no inventa ninguna de las dos cosas: las recibe y actúa. Si el inventario dice que la serie ZYX123 está en la casa 1207 pero en realidad está en la 1204, el ACS le cargará a un vecino el Wi-Fi de otro. Por eso cada evento del ciclo empieza por corregir esas fichas, y solo después llega al equipo.

Recorre tú la vida de un equipo durante tres años y mira quién trabaja en cada momento.

> **Laboratorio interactivo: Línea de vida de un equipo**
>
> Avanza por los diez eventos de tres años de la casa 1207, con los botones o tocando cada punto de la línea. En cada evento se encienden los sistemas que actúan y se atenúan los que solo se enteran. Lleva la cuenta: ¿en cuántos eventos trabaja el ACS y en cuántos no lo necesitan?
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-lab-1

## Cambio de plan: lo que cambia en la red y lo que cambia en el equipo

La clienta de la casa 1207 pasa de 200 a 500 Mbps. Para ventas es un clic en el CRM. Para la red son varias piezas que se mueven, y el orden importa.

**Lo que cambia en la red.** La velocidad del plan no la pone el equipo de la casa, la pone la red. RADIUS guarda el perfil del cliente y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que atiende las sesiones de los clientes, aplica el límite. Para que el cambio valga sin cortar la conexión, RADIUS le manda al BNG un **CoA** (*Change of Authorization*, cambio de autorización), el mismo mensaje del corte suave del capítulo 2, ahora para subir la velocidad. En algunas redes también cambia el perfil de ancho de banda que la OLT reserva para esa ONT en la fibra compartida. Todo eso ocurre en segundos y sin el ACS.

**Lo que cambia en el equipo.** A veces nada. Pero muchas veces hay ajustes que sí son del ACS:

- **Revisar que el equipo pueda.** Un equipo viejo con Wi-Fi de una sola banda o puertos de 100 Mbps nunca entregará 500 Mbps. El ACS sabe qué modelo y qué firmware hay en la casa, y por eso el CRM le pregunta antes de vender el plan.
- **Ajustar el Wi-Fi.** Para que 500 Mbps lleguen al celular hace falta la banda de 5 GHz con canales anchos. Si el plan anterior dejaba el equipo con ajustes conservadores, el ACS los cambia (el capítulo 10 los explica).
- **Cambiar límites locales.** Algunos operadores aplican parte de la **calidad de servicio** (*Quality of Service*, QoS), las reglas que priorizan unos tráficos sobre otros, dentro del propio equipo. Si es así, el ACS las actualiza.
- **Verificar.** Al final, el ACS le pide al equipo una prueba de velocidad hacia un servidor del operador. Si mide 480 Mbps, el cambio quedó; si mide 190, algo no se aplicó. El capítulo 9 muestra cómo se hace esa prueba.

**El orden.** Primero la red, después el equipo, al final la verificación. Si el ACS verifica antes de que el BNG suba el límite, la prueba de velocidad dará el plan viejo y el sistema creerá que falló. Y si el equipo no puede con el plan nuevo, se descubre antes de vender, no después.

*Diagrama: **Cambio de plan de 200 a 500 Mbps.** Cinco participantes: el CRM, RADIUS con el BNG, la OLT, el ACS y el equipo de la casa; el tiempo corre hacia abajo. En la fase de revisión (① y ②) el CRM le pregunta al ACS si el modelo de la casa puede con 500 Mbps. En la de red (③ a ⑤) el CRM pide el cambio, RADIUS sube el límite con un CoA al BNG y la OLT, si hace falta, amplía lo que le reserva a esa ONT. En la de equipo (⑥ y ⑦) el ACS ajusta el Wi-Fi en la próxima sesión. En la de verificación (⑧ a ⑩) el equipo mide la velocidad y el ACS le confirma al CRM que el plan quedó. Las flechas azules son de la red; las rosadas, del ACS; las grises, avisos entre sistemas.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-2))

> **En la práctica.** El error más común en un cambio de plan es venderlo antes de mirar el equipo. El cliente paga 500 Mbps, la red se los entrega hasta la ONT, y su Wi-Fi de una sola banda de 2,4 GHz le muestra 90 Mbps en el celular. El reclamo llega al día siguiente. Los operadores que lo evitan hacen que el CRM consulte al ACS antes de ofrecer el plan: si el modelo no alcanza, el cambio de plan viene con un cambio de equipo. El capítulo 43 de [Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) cuenta el mismo proceso visto desde el negocio.

## Reemplazo de equipo: llevarse la configuración al equipo nuevo

Una tormenta quema la fuente del equipo de la casa 1207. El técnico llega con un equipo nuevo, y Fibra Ejemplo ya no compra la marca A para ese tipo de casa: el que trae es de la marca B. El cliente solo quiere una cosa: que su Wi-Fi se llame igual, tenga la misma clave y que la consola de su hijo siga funcionando. Si el equipo nuevo arranca con la red `MarcaB-4F2A` y la clave impresa en la etiqueta, cada dispositivo de la casa (celulares, televisores, cámaras, la impresora) habrá que conectarlo de nuevo. Para el cliente, eso es empezar de cero.

El reemplazo bien hecho tiene tres pasos que se encadenan:

1. **Las fichas primero.** El técnico escanea con su aplicación el número de serie del equipo que se lleva y el del que deja. El inventario cambia la asociación: la serie nueva queda en la casa 1207 y la vieja pasa a «en reparación». El gestor de OLT autoriza la ONT nueva en el puerto de la fibra.
2. **El equipo nuevo se presenta.** Arranca, llama al ACS con un `0 BOOTSTRAP` y el ACS, al ver una serie que el inventario ya asoció al cliente 1207, sabe de quién es.
3. **El ACS le pone la vida del anterior.** Aplica el plan del cliente y además todo lo que se fue cambiando en estos años: el nombre y la clave del Wi-Fi, la red de invitados, el puerto abierto para la consola. Si el equipo nuevo es de otra marca, la capa de perfiles del capítulo 6 traduce cada cosa a los parámetros de esa marca.

*Diagrama: **Reemplazo de un equipo dañado por uno de otra marca.** Cinco participantes: la aplicación del técnico, el inventario, el gestor de OLT, el ACS y el equipo nuevo. En la fase de fichas (① a ③) el técnico escanea las dos series, el inventario cambia la asociación y avisa al gestor de OLT, que autoriza la ONT nueva. En la de presentación (④ y ⑤) el equipo nuevo llama con un `0 BOOTSTRAP` y el ACS, después de consultar el inventario, lo reconoce como el de la casa 1207. En la de restauración (⑥ a ⑧) el ACS traduce la configuración guardada del cliente al perfil de la marca B, la escribe y la vuelve a leer para comprobarla. En ⑨ la aplicación del técnico muestra «listo» antes de que se vaya de la casa.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-3))

La pregunta clave es: **¿qué guardó el ACS del equipo anterior?** No todo se traslada igual. Lo que el operador configuró a través del ACS se puede llevar a cualquier marca. Lo que el cliente cambió por su cuenta en la página del equipo, si el ACS nunca se enteró, se pierde con la fuente quemada. Y algunas cosas no conviene copiarlas: el canal del Wi-Fi que era el mejor con el equipo viejo, con otra antena y otra potencia, puede no serlo con el nuevo.

> **Laboratorio interactivo: Reemplazo: qué se traslada y qué se pierde**
>
> El equipo de la casa 1207 era de la marca A. Elige la marca del equipo nuevo y cómo guardaba Fibra Ejemplo la configuración del cliente. La tabla muestra, para cada ajuste de esa casa, si pasa solo al equipo nuevo, si alguien tiene que rehacerlo o si se pierde. Prueba la marca C, que todavía habla el modelo de datos viejo TR-098.
>
> Las marcas, los modelos y las extensiones son de ejemplo. Los nombres de parámetros de la norma son reales; los que empiezan con `X_` son extensiones inventadas de cada fabricante.
>
> Se usa en la página: https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-lab-2

## Mudanza y cambio de titular: el equipo se queda, el cliente cambia

Hay eventos en los que el equipo no cambia pero lo que lo rodea sí. Son los que más errores de datos producen, porque cada sistema se entera por un camino distinto.

**Mudanza** (*relocation*). La familia se va a otra casa y se lleva el equipo. Para el ACS es el mismo equipo, con el mismo número de serie, la misma configuración y la misma clave del Wi-Fi: la familia llega, lo enchufa y su celular se conecta solo. Lo que cambia está fuera del ACS: la fibra llega a otra caja, la ONT queda en otro puerto de otra OLT, el inventario cambia la dirección y la zona. Hay dos cosas que el ACS sí debe hacer: actualizar sus **etiquetas** (*tags*), las marcas con que agrupa a los equipos por zona, porque de ellas dependen los cambios masivos y los diagnósticos por zona; y revisar el Wi-Fi, porque los vecinos de la casa nueva usan otros canales.

**Cambio de titular** (*change of ownership*). La clienta le pasa el servicio a su hija, que vive en la misma casa. El equipo no se mueve, la fibra tampoco, pero el contrato es nuevo: otra persona, otra cuenta de facturación, a veces otro plan. Aquí aparece la privacidad. Si el titular nuevo es otra familia (por ejemplo, alguien que compró la casa con el servicio instalado), el equipo guarda cosas de los anteriores: el nombre y la clave del Wi-Fi, la lista de dispositivos conocidos, el historial de diagnósticos. Lo correcto es que el ACS le aplique una configuración limpia, con el plan del titular nuevo y una clave nueva, y que el historial del titular anterior quede separado del nuevo.

En los dos casos, la regla del capítulo 2 se cumple al pie de la letra: el cambio nace en el CRM; el inventario y el ACS se enteran después. Nunca al revés.

## Corte y reconexión por falta de pago

El capítulo 2 lo dejó claro: **el corte lo hace RADIUS, no el ACS**. Facturación marca la deuda, RADIUS le pide al BNG que cierre la sesión o la limite al portal de pago, y el equipo de la casa conserva su configuración intacta. Al pagar, RADIUS levanta la restricción y el servicio vuelve en segundos, sin nada que reconfigurar. El capítulo 44 de [Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) cuenta el proceso desde el negocio.

Entonces, ¿qué hace el ACS mientras el cliente está suspendido? Tres cosas, ninguna de ellas el corte:

- **Avisar dentro de la casa, si el operador lo decidió.** Algunos equipos permiten mostrar un aviso en su página o cambiar el comportamiento de una luz, casi siempre con parámetros propios del fabricante (las extensiones `X_…` del capítulo 5). Es un complemento: si el equipo no lo soporta, el corte funciona igual.
- **Marcar al equipo como suspendido.** Una etiqueta en el ACS evita que una campaña masiva o una actualización de firmware se ensañe con equipos que, por estar limitados, quizás no llegan al servidor de archivos. Y evita que un agente de soporte pierda tiempo diagnosticando un «no tengo Internet» que en realidad es una factura impaga.
- **No tocar nada más.** Nada de volver el equipo a fábrica ni de borrar el Wi-Fi como castigo. Si el cliente paga a las tres horas, tiene que volver a navegar como estaba.

> **Un caso real.** Un operador FTTH de la región probó, en sus inicios, a cortar el servicio desde el ACS: una orden que desactivaba la conexión de Internet del equipo. Funcionó hasta que los clientes descubrieron que, al volver el equipo a fábrica con el botón de atrás, el equipo se presentaba de nuevo, recibía su plan completo y navegaba. Además, la reconexión dependía de que el equipo llamara al ACS, y algunos clientes que ya habían pagado esperaban hasta la próxima sesión. Pasaron el corte a RADIUS y dejaron al ACS solo para el aviso en la casa. La lección es la del capítulo 2: lo que se controla en la red no se puede saltar desde la casa.

## Baja y recuperación del equipo

La clienta se va. En el CRM es una orden de baja; en el resto de los sistemas, una cadena de tareas que conviene hacer en orden:

1. **Facturación y RADIUS** cierran la cuenta: se emite la última factura y la cuenta de acceso deja de autorizar.
2. **El gestor de OLT** desautoriza la ONT en su puerto, para que ese lugar quede libre para otro cliente.
3. **El ACS** hace un último respaldo de la configuración (por si el cliente se arrepiente en una semana) y marca el equipo como «por recuperar».
4. **El inventario** abre la tarea de recuperación: el equipo es un **activo** (*asset*) del operador y está en una casa ajena.

La recuperación tiene un costo y el ACS ayuda a decidir si vale la pena. Sabe qué modelo es (un equipo de cinco años quizás no justifica una visita), cuándo llamó por última vez y en qué estado estaba. Muchos operadores piden al cliente que lo devuelva en una tienda y mandan a recogerlo solo los modelos que valen.

Cuando el equipo vuelve, se **reacondiciona** (*refurbish*):

- **Se borra.** Un `FactoryReset` elimina el Wi-Fi, la clave, los dispositivos conocidos y cualquier dato del cliente anterior. Se hace en el taller y no a distancia antes de recuperarlo: un equipo borrado en la casa pierde la configuración con la que llamaba al ACS, y con ella la única pista de si sigue encendido.
- **Se actualiza.** Se le instala el firmware vigente antes de que salga, para que no empiece su segunda vida con una falla ya corregida.
- **Se limpia su ficha.** En el ACS, el historial del cliente anterior se separa del equipo. En el inventario, vuelve a estar «disponible» con el estado «reacondicionado».

Y el ciclo se cierra: ese equipo será, quizás, el próximo `0 BOOTSTRAP` de otra casa.

## Respaldo de la configuración de cada equipo

Todo el capítulo descansa en una pieza silenciosa: el ACS sabe qué configuración tiene cada casa. Hay dos formas de saberlo, y la diferencia importa.

**Copia del archivo del fabricante.** TR-069 tiene una orden `Upload` que le pide al equipo que suba un archivo a un servidor, y uno de los tipos de archivo que define es `1 Vendor Configuration File`: el archivo de configuración completo, en el formato propio del fabricante. Para devolverlo existe la orden `Download` con el tipo `3 Vendor Configuration File`. Es rápido y lo guarda todo, incluso lo que el ACS no conoce. Pero tiene dos límites: solo sirve para el mismo modelo, y a veces para el mismo firmware; y es una caja cerrada, porque nadie puede leerla para saber qué clave tenía el Wi-Fi.

**Configuración deseada** (*desired state*). En vez de guardar el archivo, el ACS guarda una lista de lo que esa casa debe tener, escrita en el idioma del negocio: «plan 500 Mbps, Wi-Fi `Casa-1207` con tal clave, red de invitados activa, puerto 3074 abierto hacia la consola». Cada vez que un agente cambia algo a través del ACS, esa lista se actualiza. Cuando llega un equipo nuevo, de cualquier marca, la capa de perfiles traduce la lista a sus parámetros. Lo que no está en la lista, como un cambio que el cliente hizo en la página del equipo, se pierde, a menos que el ACS se haya enterado gracias a una notificación activa (capítulo 4).

*Diagrama: **Dos formas de respaldar un equipo.** En la columna de la izquierda, la copia del archivo del fabricante: una caja cerrada que se sube con `Upload` y se devuelve con `Download`, completa pero atada a una marca y un firmware. En la de la derecha, la configuración deseada: una lista legible, en el idioma del negocio, que el ACS traduce a cualquier marca. Las filas comparan qué guarda cada una, si sirve para otra marca, si se puede leer y qué se pierde; el verde marca la ventaja y el naranja, el límite. Muchos operadores usan las dos: la lista como fuente de verdad y el archivo como seguro adicional para el mismo modelo.* ([ver el diagrama](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html#08-diagrama-4))

GenieACS, el ACS de código abierto que usamos como ejemplo del mercado, está construido sobre la segunda idea. Míralo por dentro.

### Práctica (en el navegador): Cómo declara un ACS la configuración deseada

Vas a leer cómo GenieACS describe lo que un equipo debe tener, en lugar de dar órdenes sueltas. Solo se lee: no hace falta instalar nada.

1. Abre la página de [Provisions de GenieACS](https://docs.genieacs.com/en/latest/provisions.html) (en inglés; el traductor del navegador ayuda).
2. Lee la descripción de la función `declare()` y su ejemplo, que pone como nombre del Wi-Fi el número de serie del equipo.
3. Busca la nota que dice que las operaciones que cambian el modelo de datos son **idempotentes** (*idempotent*) y que el guion se repite hasta llegar a un estado estable.
4. Mira el ejemplo de la función `clear()` y en qué evento recomienda aplicarlo.

**Qué observar:** `declare()` no dice «escribe este valor ahora», dice «este parámetro debe valer esto». El ACS compara con lo que el equipo informó y solo escribe si hay diferencia; por eso se puede aplicar mil veces sin daño, que es lo que significa idempotente. Es la configuración deseada de este capítulo. El ejemplo de `clear()` se aplica en el evento `0 BOOTSTRAP`: cuando un equipo vuelve a fábrica, lo que el ACS creía saber de él ya no vale y hay que leerlo de nuevo, justo lo que pasa en un reemplazo o un reacondicionamiento.

Con la configuración deseada, el reemplazo deja de ser una visita de una hora reconectando dispositivos y se vuelve un trámite de cinco minutos. Por eso el capítulo termina con su idea central: **cada evento del negocio dispara una acción en el equipo, y el respaldo de la configuración hace que cambiar de equipo no sea empezar de cero.**

### Pruébate

- **¿Cuáles son las cinco etapas del ciclo de vida de un equipo y qué estado aparece como pausa dentro de la operación?**
  Respuesta: Alta, operación, cambio, reemplazo y baja. La suspensión por falta de pago es una pausa que va y vuelve dentro de la operación.
- **En un cambio de plan de 200 a 500 Mbps, ¿por qué se ajusta primero la red y se verifica al final?**
  Respuesta: Porque la velocidad la limita el BNG, no el equipo. Si el ACS verifica antes de que RADIUS mande el CoA, la prueba de velocidad mide el plan viejo y el cambio parece fallido.
- **¿Por qué el ACS debe opinar antes de vender un plan más rápido?**
  Respuesta: Porque conoce el modelo y el firmware de la casa. Si el equipo no puede entregar la velocidad nueva (Wi-Fi de una banda, puertos lentos), el cambio de plan tiene que incluir un cambio de equipo.
- **En un reemplazo por un equipo de otra marca, ¿qué ajustes se pierden aunque el operador use configuración deseada?**
  Respuesta: Los que el cliente hizo por su cuenta en la página del equipo sin que el ACS se enterara, y las funciones que el modelo nuevo no tiene. El canal del Wi-Fi conviene recalcularlo en lugar de copiarlo.
- **¿Por qué el borrado de un equipo dado de baja se hace en el taller y no a distancia antes de recuperarlo?**
  Respuesta: Porque un equipo vuelto a fábrica en la casa pierde la configuración con la que llamaba al ACS, y con ella la única pista de si sigue encendido y dónde.
- **¿Qué hace el ACS durante una suspensión por falta de pago?**
  Respuesta: No corta: eso lo hace RADIUS. Puede mostrar un aviso en la casa si el equipo lo soporta, etiqueta al equipo como suspendido para excluirlo de campañas y no toca nada más, para que la reconexión sea inmediata.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se registra y se deprecia contablemente un equipo entregado en comodato?
   Pista: busca «depreciación de equipos en comodato» y «CPE capitalization telecom».
2. ¿Qué norma internacional se usa para borrar de forma segura los datos de un dispositivo antes de reutilizarlo?
   Pista: busca «NIST SP 800-88 media sanitization».
3. ¿Qué es la portabilidad numérica y qué pasa con la línea de voz del equipo cuando el cliente se lleva su número a otro operador?
4. ¿Cómo calcula un operador si le conviene recuperar un equipo de una baja o darlo por perdido?
   Pista: busca «CPE recovery cost reverse logistics telecom».
5. ¿Qué ley de protección de datos personales rige en tu país y qué dice sobre los datos que un operador guarda de un cliente que se dio de baja?
   Pista: busca la ley de tu país y el «derecho de supresión».

### Para saber más

- [Cambio de plan, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) · lectura
- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [GenieACS: Provisions (inglés)](https://docs.genieacs.com/en/latest/provisions.html) · referencia
- [TR-069: CPE WAN Management Protocol, con las órdenes Upload y Download (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-069-1-6-1.pdf) · norma

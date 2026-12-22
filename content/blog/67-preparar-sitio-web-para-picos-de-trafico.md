---
title: "Cómo preparar tu sitio web para el Buen Fin y picos de tráfico"
slug: preparar-sitio-web-para-picos-de-trafico
type: post
status: publish
date: 2026-12-23 11:00
excerpt: "Cómo preparar tu sitio web para el Buen Fin, el Hot Sale y cualquier pico de tráfico: qué revisar, qué probar y qué congelar antes del día de ofertas."
seo_title: "Cómo preparar tu web para picos de tráfico"
seo_description: "Cómo preparar tu sitio web para el Buen Fin y picos de tráfico: caché, pruebas de carga, pagos, inventario y un plan para cuando algo falle. Checklist de CTO."
focus_keyword: "preparar sitio web para picos de tráfico"
categories: [desarrollo-web]
tags: [Buen Fin, Hot Sale, comercio electrónico, velocidad de carga, pruebas de carga, infraestructura, CTO]
featured_image: images/preparar-sitio-web-para-picos-de-trafico.png
featured_alt: "Portada: cómo preparar tu sitio web para el Buen Fin y picos de tráfico"
---

El Buen Fin terminó hace un mes y ya pasó lo de siempre: alguien pregunta en la junta por qué el sitio se cayó el viernes a las 10 de la noche, y alguien más responde "es que hubo mucho tráfico". Como si el tráfico fuera un desastre natural y no justo lo que pagamos en anuncios para conseguir.

Aquí va lo incómodo: un sitio que se cae en el día de ofertas casi nunca se cae por el servidor. Se cae por lo que nadie probó. Y la mejor fecha para preparar el siguiente pico es ahora, cuando nadie tiene prisa.

<div class="fm-tldr" markdown="1">
**La versión corta:**

- El canal digital ya es una quinta parte del Buen Fin: según la AMVO, [las ventas en línea de 2026 sumaron 51.8 mil millones de pesos](https://www.excelsior.com.mx/finanzas/buen-fin-dos-cada-10-pesos-vendidos-generaron-por-canal-digital), el 21.5% del total.
- La velocidad se paga en dinero: un estudio de Deloitte para Google (2020) encontró que [mejorar 0.1 segundos la carga en móvil subió 8.4% las conversiones en retail](https://web.dev/case-studies/milliseconds-make-millions).
- Lo que tumba un sitio en un pico suele ser lo que no controlas: la pasarela de pago, el inventario conectado al ERP, un script de terceros o una promoción mal configurada.
- Lo que haría yo: medir el pico anterior, hacer una prueba de carga real con el flujo de compra, congelar cambios dos semanas antes y tener escrito qué hacer cuando algo falle.
</div>

[TOC]

## Por qué un sitio se cae en el día de ofertas

Un sitio se cae en un pico porque alguna pieza del flujo de compra no aguanta el volumen, y casi nunca es la que todos señalan. El servidor web, en una nube decente o en Shopify, suele escalar. Lo que no escala es lo que está conectado a él.

En los proyectos en los que he estado, los culpables se repiten:

- **La base de datos o el ERP.** El sitio consulta el inventario en tiempo real contra un sistema que fue diseñado para que lo usaran 40 personas en una oficina, no 5,000 al mismo tiempo.
- **La pasarela de pago.** Funciona perfecto un martes cualquiera. En el pico responde lento, el cliente da clic dos veces y ahora tienes un cargo duplicado y una queja en redes.
- **Scripts de terceros.** El chat, los píxeles de cinco plataformas de anuncios, el mapa de calor, el widget de reseñas. Cada uno agrega peso y cada uno puede fallar por su cuenta.
- **El cambio de último minuto.** Alguien sube el banner nuevo el jueves en la noche con un plugin que nadie probó. Spoiler: ese es el que más veces he visto.

## Lo que dicen las cifras del Buen Fin 2026

El Buen Fin 2026 confirmó que el canal digital ya no es un experimento. La AMVO reportó [ventas en línea por 51.8 mil millones de pesos](https://www.excelsior.com.mx/finanzas/buen-fin-dos-cada-10-pesos-vendidos-generaron-por-canal-digital), dos de cada diez pesos de toda la campaña.

Dos detalles más importan para quien maneja un sitio:

1. **El crecimiento se desaceleró.** Según el mismo estudio de la AMVO citado por Expansión, [las ventas en línea crecieron 12.8% contra 31% del año anterior](https://expansion.mx/tecnologia/2026/12/16/buen-fin-2026-ventas-online-crecimiento-desaceleracion). Con menos crecimiento, cada venta perdida por un sitio lento duele más.
2. **Los picos son brutales.** En la misma nota, Mercado Libre reportó más de 6,000 compras por minuto en su hora más alta del lunes 16 de noviembre. El patrón aplica a cualquier tienda: el tráfico llega en oleadas, cuando sale el correo o arranca la campaña.

Ojo: la Secretaría de Economía dio otra cifra para el comercio electrónico (más baja), con otra metodología. Para planear capacidad no importa cuál uses. Importa que conozcas **tu** pico, no el del país.

## Cuánto cuesta un sitio lento en un pico de tráfico

Un sitio lento cuesta conversiones, y en un día de ofertas las cuesta multiplicadas. El estudio *Milliseconds Make Millions*, hecho por Deloitte para Google en 2020 con datos de 37 marcas y más de 30 millones de sesiones, encontró que una mejora de 0.1 segundos en la carga móvil se tradujo en [8.4% más conversiones en retail y 9.2% más gasto por pedido](https://web.dev/case-studies/milliseconds-make-millions).

Hagamos cuentas al revés. Si en el pico tu sitio tarda el doble en responder, no pierdes 0.1 segundos: pierdes varios, justo cuando más pagaste por traer a la gente.

Por eso no veo la velocidad como un tema de SEO (aunque también lo es, como conté en [posicionamiento web para buscadores y para IA](/blog/posicionamiento-web-seo-geo/)). La veo como un tema de ventas. Y sobre cómo reducir el tiempo de carga en la práctica, escribí un ejemplo con [Joomla 5](/blog/reducir-tiempo-carga-sitio-web-joomla/) que aplica igual a casi cualquier CMS.

## Checklist técnico para preparar tu sitio web

Preparar un sitio web para un pico de tráfico es revisar cada pieza del flujo de compra con el volumen que esperas, no con el de un día normal. Este es el orden en que lo reviso:

1. **Mide el pico anterior.** Visitas por minuto en la hora más alta, pedidos por minuto, tiempo de respuesta y errores. Sin ese número todo lo demás es adivinanza. Mi regla: planear para el doble de lo que viste.
2. **Caché y CDN para todo lo que no cambia.** Páginas de producto, imágenes, hojas de estilo. Si cada visita al catálogo pega en la base de datos, ya perdiste antes de empezar.
3. **Prueba de carga del flujo completo.** No solo la página de inicio. Buscar, agregar al carrito, aplicar cupón, pagar. Herramientas como k6, JMeter o Locust sirven; lo importante es simular el recorrido real y avisarle antes a tu proveedor de pagos y de hosting.
4. **Desacopla el inventario.** Si el sitio consulta el ERP en cada visita, cambia a una copia sincronizada cada pocos minutos y valida contra el ERP solo al pagar.
5. **Audita los scripts de terceros.** Quita lo que no vas a revisar esa semana. Cada píxel que sobra es peso y un punto de falla más.
6. **Congela cambios dos semanas antes.** Nada de plugins nuevos, nada de "cambio rapidito" en el tema. Los banners y precios se cargan y se prueban antes, con fecha de activación programada.
7. **Monitoreo con alertas que alguien vea.** Tiempo de respuesta, errores de pago y pedidos por minuto. Si los pedidos caen a cero a las 11 de la noche, alguien tiene que enterarse en minutos, no el lunes.

## Lo que no es técnico pero tumba igual

No todo lo que falla en un pico es infraestructura. He visto sitios aguantar el tráfico perfecto y aun así perder la campaña por esto:

- **Promociones mal configuradas.** Un cupón que se acumula con otro y deja productos casi regalados. Se prueba con casos raros, no solo con el caso feliz.
- **Inventario que no cuadra.** Vender lo que no hay es peor que no vender: trae cancelaciones y contracargos.
- **Atención que no da abasto.** El pico de visitas es también un pico de preguntas. Si vas a usar un [chatbot con IA para atención al cliente](/blog/chatbot-con-ia-para-atencion-al-cliente/), que esté probado semanas antes y con una salida clara a un humano.
- **Nadie sabe quién decide.** Si a las 10 de la noche hay que apagar una promoción, ¿quién da la orden? Eso se acuerda antes, por escrito.

Si tu tienda está en Shopify, buena parte de la infraestructura ya la resuelve la plataforma, pero la lista de arriba sigue siendo tuya. Lo expliqué con más detalle en la [guía de Shopify para principiantes en México](/blog/guia-definitiva-shopify-principiantes-mexico-2026/).

## La IA también cambia de dónde llega el tráfico

El siguiente pico no va a llegar solo desde Google y los anuncios. Para el Hot Sale 2026, la AMVO estimó que [6 de cada 10 usuarios interactuarían con herramientas de inteligencia artificial](https://www.cronista.com/mexico/finanzas-economia/hot-sale-2026-80-de-los-compradores-digitales-usara-la-ia-como-guia-y-soporte-para-sus-compras/) para comparar y validar compras.

Eso tiene una consecuencia técnica: los rastreadores de esos asistentes también consultan tu sitio, y hay que distinguir ese tráfico del humano sin bloquear al que te puede recomendar. Si la IA va a comparar tu precio y disponibilidad, más vale que esa información sea correcta y rápida de leer. Lo que aparece en esas respuestas depende mucho de lo que expliqué sobre [SEO, GEO y AEO](/blog/seo-geo-aeo-diferencias/).

## Lo que haría yo

Si hoy me toca preparar un sitio para el siguiente pico (el Hot Sale de mayo o el Buen Fin de noviembre), esto es lo que haría, en este orden:

1. **Esta semana:** sacar los números del Buen Fin que acaba de pasar. Pico de visitas por minuto, pedidos por minuto, errores y tiempos de respuesta. Si no los tienes, ese es el primer hallazgo.
2. **En enero:** dibujar el flujo de compra con cada sistema que toca (sitio, inventario, ERP, pagos, envíos, correo) y marcar cuál nunca se ha probado con carga. Ese es el riesgo real.
3. **Ocho semanas antes del pico:** prueba de carga del flujo completo al doble del pico anterior. Corregir lo que falle y repetir.
4. **Cuatro semanas antes:** auditar scripts de terceros, dejar listas las promociones con fecha programada y probar los cupones con casos raros.
5. **Dos semanas antes:** congelar cambios. Escribir el plan de contingencia en una página: quién decide, qué se apaga primero si algo se satura y cómo se avisa a los clientes.
6. **El día del pico:** alguien de tecnología de guardia con acceso a todo y las alertas a la vista. Y al día siguiente, una revisión de 30 minutos para que el próximo año no sea igual.

Nada de esto es glamoroso. Pero el día de ofertas no es para descubrir cómo funciona tu sitio, es para cobrar lo que preparaste.

¿Tu sitio aguantó el último Buen Fin o todavía no sabes por qué se cayó? [Platiquemos](/contacto/): me interesa saber qué pieza fue la que falló en tu caso.

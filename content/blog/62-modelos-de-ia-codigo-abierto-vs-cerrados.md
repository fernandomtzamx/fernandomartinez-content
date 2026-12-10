---
title: "Modelos de IA de código abierto vs. cerrados: diferencias para empresas"
slug: modelos-de-ia-codigo-abierto-vs-cerrados
type: post
status: publish
date: 2026-12-11 11:00
excerpt: "Modelos de IA de código abierto o cerrados: qué cambia en costo, control, privacidad y operación, y cómo elegir según tu caso de uso, no según la moda."
seo_title: "Modelos de IA de código abierto o cerrados"
seo_description: "Diferencias entre modelos de IA de código abierto y cerrados para empresas: costo real, control, privacidad, licencias y operación. Cómo elegir sin casarte."
focus_keyword: "modelos de ia de código abierto"
categories: [ia-y-tecnologia]
tags: [modelos de IA, código abierto, open weights, LLM, proveedores de IA, costos de IA, CTO]
featured_image: images/modelos-de-ia-codigo-abierto-vs-cerrados.png
featured_alt: "Portada: modelos de IA de código abierto vs. cerrados para empresas"
---

Cada dos semanas alguien me manda un enlace con el mismo mensaje: "salió un modelo abierto que le gana a GPT, ¿ya no pagamos?". Y cada dos semanas contesto lo mismo: depende menos del modelo que de quién lo va a operar.

La discusión entre modelos abiertos y cerrados se vende como ideología. En una empresa es una decisión de costos, control y capacidad del equipo. Aquí va cómo la veo yo.

<div class="fm-tldr" markdown="1">
**La versión corta:**

- La brecha de calidad casi se cerró: Mozilla calcula que la diferencia con los mejores sistemas propietarios [se redujo a cerca de 3%](https://blog.mozilla.org/en/mozilla/mozilla-state-of-open-source-ai-report/) (2026).
- Pero el dinero sigue en los cerrados: los modelos abiertos son [19% del uso y solo 4% del gasto empresarial](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf) según Menlo Ventures (2026).
- El cuello de botella no es el modelo, es operarlo: solo 51% de quienes adoptan modelos abiertos los llevan a producción, contra 63% con cerrados (Mozilla, 2026).
- Lo que haría yo: empezar con un modelo cerrado por API, diseñar para poder cambiarlo y mover a abierto solo las tareas con volumen alto, datos sensibles o necesidad de control.
</div>

[TOC]

## Qué es un modelo de IA de código abierto (y qué no)

Un modelo cerrado es el que usas por API o por aplicación sin ver por dentro: GPT, Claude, Gemini. Pagas por uso, el proveedor lo opera y tú no puedes descargarlo.

Un modelo "abierto" es el que puedes descargar y correr en tu infraestructura: Llama, Qwen, DeepSeek, Mistral, Kimi. Aquí va lo incómodo: casi ninguno es código abierto en sentido estricto. Lo correcto es decir **pesos abiertos** (*open weights*): te dan el modelo entrenado, no necesariamente los datos ni el código con que se entrenó.

La Open Source Initiative publicó una definición formal que exige acceso a [todo el código, los datos y los parámetros necesarios](https://opensource.org/ai/faq). En su propio análisis, modelos como Llama 2, Grok, Phi-2 y Mixtral no la cumplieron por componentes faltantes o licencias incompatibles.

¿Importa para una empresa? Sí, por una razón práctica: **la licencia**. Algunos modelos "abiertos" traen restricciones de uso, de tamaño de empresa o de atribución. Antes de construir encima, alguien tiene que leer la licencia completa. Spoiler: casi nunca es el equipo técnico.

## La calidad ya no es el argumento principal

Hace dos años la discusión era corta: los cerrados eran claramente mejores. Hoy ya no.

Menlo Ventures reportaba a mitad de 2025 que los modelos abiertos iban [entre nueve y 12 meses atrás](https://menlovc.com/insights/2025-mid-year-llm-market-update) de los cerrados de frontera. Para 2026, el reporte de Mozilla sobre el estado de la IA abierta calcula la brecha de capacidad en alrededor de 3% y una caída de costos de hasta 50 veces en tres años.

Traducido: para clasificar correos, extraer datos de facturas, resumir llamadas o responder preguntas sobre tus documentos, un buen modelo abierto ya alcanza. Para razonamiento largo, código complejo o agentes que encadenan muchos pasos, los cerrados de frontera todavía suelen llevar ventaja, y esa ventaja se nota justo en los casos más difíciles.

Por eso no comparo "abierto contra cerrado" en general. Comparo con mis casos reales, como expliqué en [cómo evaluar un agente de IA](/blog/como-evaluar-un-agente-de-ia/).

## Las diferencias que sí pesan en una empresa

### Costo: barato por token, caro por operación

El token de un modelo abierto es barato. Menlo Ventures midió que su precio promedio cayó 3.3 veces en un año, a 13 centavos de dólar por millón de tokens ([Menlo Ventures, 2026](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)).

Pero el token no es el costo total. Si lo corres tú, pagas servidores con GPU (encendidos aunque nadie los use), monitoreo, actualizaciones, seguridad y a la persona que sabe hacer todo eso. Con un modelo cerrado esa factura la paga el proveedor y te la cobra en el precio por uso.

Hagamos cuentas: con poco volumen, la API cerrada casi siempre sale más barata en costo total. Con volumen alto y estable, el modelo abierto empieza a ganar. El punto de cruce depende de tu caso, y lo detallo en [cuánto cuesta implementar inteligencia artificial](/blog/cuanto-cuesta-implementar-inteligencia-artificial/).

### Control y privacidad

Aquí el abierto gana sin discusión. Si el modelo corre en tu nube o en tus servidores, los datos no salen de tu perímetro, tú decides cuándo cambiar de versión y nadie te retira el modelo con un correo de aviso.

En México esto pesa en sectores como salud, financiero y gobierno, donde el área legal pregunta primero dónde se procesan los datos y después qué hace el sistema. Ojo: los proveedores cerrados grandes ofrecen contratos empresariales donde no entrenan con tus datos y, en algunos casos, eligen región. Muchas veces eso basta. Pero "basta" lo decide legal, no tecnología.

### Operación y talento

Este es el punto que más se subestima. El mismo reporte de Mozilla encontró que [solo 51% de quienes adoptan modelos abiertos los llevan a producción](https://blog.mozilla.org/en/mozilla/mozilla-state-of-open-source-ai-report/), contra 63% con cerrados, y lo atribuye más a infraestructura faltante que a calidad del modelo.

En los proyectos en los que he estado, lo que tumba un modelo abierto no es que responda mal. Es que nadie quedó a cargo de mantenerlo: la versión se queda vieja, la GPU se cae un sábado y el que lo instaló ya se fue a otra empresa.

### Dependencia del proveedor

Con un modelo cerrado dependes de su precio, sus políticas y su calendario de versiones. Con uno abierto dependes de ti mismo, que también es una dependencia, solo que más cara de mantener.

La diferencia real está en el diseño. Si tu aplicación habla con el modelo a través de una capa propia (y tus datos, prompts y evaluaciones son tuyos), cambiar de modelo es una tarde de trabajo. Si todo está amarrado a las funciones exclusivas de un proveedor, es un proyecto.

## Qué está haciendo el mercado

Los números cuentan una historia con dos caras.

McKinsey, con la Fundación Mozilla y la Fundación Patrick J. McGovern, encuestó en 2025 a más de 700 líderes de tecnología en 41 países: más de la mitad ya usa tecnologías de IA abiertas en alguna parte de su stack, y [76% espera aumentar su uso](https://www.mckinsey.com/capabilities/quantumblack/our-insights/open-source-technology-in-the-age-of-ai). Los beneficios más citados fueron menor costo de implementación (60%) y de mantenimiento (46%). Las preocupaciones: ciberseguridad (62%), cumplimiento regulatorio (54%) y propiedad intelectual (50%).

Al mismo tiempo, el gasto empresarial se concentra en los cerrados. Menlo Ventures reporta que los modelos abiertos ya son 19% de los tokens que consumen las empresas, pero solo 4% del gasto, y que 89% de ese gasto en abiertos va a modelos chinos como Kimi, DeepSeek, GLM y Qwen.

Ese último dato importa más de lo que parece. Antes de usar un modelo abierto, revisa de dónde viene, quién lo publicó y qué licencia trae. Correrlo en tu propia infraestructura reduce el riesgo de que tus datos viajen a otro país, pero no te exime de revisar el modelo.

## Cuándo elegir cada uno

**Modelo cerrado por API**, cuando:

- Estás empezando y aún no sabes si el caso de uso vale la pena.
- Necesitas la máxima calidad en razonamiento, código o agentes.
- El volumen es bajo o variable.
- No tienes un equipo que sepa operar GPU y modelos en producción.

**Modelo abierto**, cuando:

- Los datos no pueden salir de tu infraestructura por regulación o por contrato.
- Tienes una tarea acotada con volumen alto y estable (clasificación, extracción, resúmenes).
- Necesitas ajustar el modelo con tus propios datos o controlar exactamente qué versión corre.
- Tienes, o puedes contratar, a alguien que lo opere.

La respuesta más común en las empresas serias es **las dos cosas**: un modelo cerrado para lo difícil y uno abierto para lo repetitivo. Es la misma lógica de [comprar o desarrollar IA](/blog/comprar-o-desarrollar-inteligencia-artificial/): no es una religión, es una decisión por tarea.

## Lo que haría yo

1. **Empiezo con un modelo cerrado por API.** Valido el caso de uso con usuarios reales antes de invertir en infraestructura.
2. **Diseño para cambiar de modelo desde el día uno.** Una capa propia entre la aplicación y el modelo, prompts versionados y un set de pruebas con casos reales que pueda correr contra cualquier modelo.
3. **Mido costo por tarea terminada.** Cuando una tarea tiene volumen alto y estable, la pruebo con dos o tres modelos abiertos usando el mismo set de pruebas.
4. **Muevo a abierto solo lo que pasa tres filtros:** la calidad es equivalente con mis casos, el ahorro paga la operación con margen y hay una persona con nombre responsable de mantenerlo.
5. **Paso la licencia y el origen del modelo por legal** antes de cualquier despliegue. Diez minutos de lectura ahorran meses de problema.
6. **Si el problema es que el modelo no conoce mi información**, antes de cambiar de modelo reviso si lo que necesito es [RAG](/blog/que-es-rag-inteligencia-artificial/). Casi siempre lo es.

## Cierre

El debate abierto contra cerrado es entretenido en redes, pero en una empresa la pregunta útil es otra: ¿quién va a operar esto dentro de un año y cuánto nos cuesta cada tarea bien hecha? Con esa respuesta, el modelo casi se elige solo.

Si estás decidiendo entre un modelo abierto y uno cerrado y quieres una segunda opinión con números, [platiquemos](/contacto/).

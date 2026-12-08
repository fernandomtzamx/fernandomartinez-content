---
title: "Cómo evaluar un agente de IA antes de comprarlo"
slug: como-evaluar-un-agente-de-ia
type: post
status: publish
date: 2026-12-09 11:00
excerpt: "Cómo evaluar un agente de IA antes de firmar: pruebas con tus propios casos, confiabilidad repetida, permisos, costo por tarea y la salida del contrato."
seo_title: "Evaluar un agente de IA antes de comprarlo"
seo_description: "Cómo evaluar un agente de IA antes de comprarlo: pruebas con tus casos reales, confiabilidad repetida, permisos mínimos, costo por tarea y la salida."
focus_keyword: "evaluar agente de ia"
categories: [ia-y-tecnologia]
tags: [agentes de IA, evaluación, proveedores de IA, seguridad, compras de tecnología, CTO, IA]
featured_image: images/como-evaluar-un-agente-de-ia.png
featured_alt: "Portada: cómo evaluar un agente de IA antes de comprarlo"
---

Ninguna demo de un agente de IA sale mal. Ese es justo el problema: la demo es el único día en que el agente trabaja con casos que eligió el proveedor.

Tu operación no se parece a la demo. Tiene clientes que escriben con faltas, pedidos con excepciones y un sistema de inventario de 2014. Aquí va cómo lo evalúo yo antes de firmar, sin necesidad de un laboratorio.

<div class="fm-tldr" markdown="1">
**La versión corta:**

- La demo no cuenta. Lo que cuenta es una prueba con **tus casos reales**, incluidos los feos, corrida varias veces.
- Un agente que acierta una vez puede fallar la siguiente: en el benchmark τ-bench, el mejor agente probado, en tareas de comercio, [bajó a cerca de 25% de éxito al repetir la misma tarea ocho veces](https://sierra.ai/uk/blog/benchmarking-ai-agents) (Sierra, 2024).
- Revisa permisos antes que inteligencia: OWASP clasifica la **agencia excesiva** como uno de los [10 riesgos principales de las aplicaciones con LLM](https://genai.owasp.org/llmrisk/llm06/) (2025).
- Compara en **costo por tarea terminada bien**, no en precio por usuario, y negocia la salida antes de la entrada.
</div>

[TOC]

## Por qué la demo no sirve para evaluar un agente

Un agente de IA no responde preguntas: ejecuta pasos en tus sistemas. Por eso evaluarlo se parece más a contratar a alguien que a comprar software. Ya expliqué la diferencia entre un asistente y un agente en [qué son los agentes de IA y dónde usarlos](/blog/agentes-de-ia-que-son-y-donde-usarlos/); aquí me concentro en qué hacer cuando ya tienes una propuesta sobre la mesa.

La demo tiene tres trampas. Los casos los eligió el proveedor. Se corre una sola vez. Y los datos están limpios, cosa que en tu empresa, seamos honestos, no pasa (de eso hablé en [calidad de datos para IA](/blog/calidad-de-datos-para-inteligencia-artificial/)).

El mercado no ayuda. Gartner encuestó a 360 líderes de aplicaciones de TI en 2025: el 75% ya pilotea o despliega algún tipo de agente, pero solo el [19% confía mucho en que su proveedor los protege contra alucinaciones](https://www.gartner.com/en/newsroom/press-releases/2025-09-30-gartner-survey-finds-just-15-percent-of-it-application-leaders-are-considering-piloting-or-deploying-fully-autonomous-ai-agents). Es decir, casi todos compran algo en lo que no confían del todo. Mejor llegar con método.

## Paso 1: define la tarea y qué significa "bien hecha"

Antes de ver cualquier producto, escribe en una página:

- **La tarea exacta.** No "atención a clientes", sino "responder estatus de pedido y reagendar entregas".
- **Qué cuenta como éxito.** El pedido correcto, el dato correcto en el sistema, el cliente sin tener que volver a escribir.
- **Qué cuenta como error grave.** Prometer una fecha imposible, cambiar una dirección sin validar, dar información de otro cliente.
- **Cuándo debe pasarle el caso a una persona.**

Si tu equipo no se pone de acuerdo en esa página, el problema no es el agente. Y te ahorraste una cotización.

## Paso 2: arma tu propio set de pruebas

Junta entre 50 y 100 casos reales de los últimos meses (anonimizados). La mezcla que uso:

1. **Los casos comunes**, que son la mayoría del volumen.
2. **Las excepciones** que tu equipo resuelve con criterio: el cliente que pide factura a otro RFC, el pedido dividido en dos envíos.
3. **Los casos que deben escalarse.** Quiero ver que el agente sabe rendirse.
4. **Casos con mala intención**: un cliente que intenta sacarle información de otro o que mete instrucciones raras en el mensaje.

Para cada caso, anota la respuesta correcta antes de la prueba. Si la calificas después de ver lo que hizo el agente, vas a ser generoso. Todos lo somos.

## Paso 3: mide confiabilidad, no solo aciertos

Aquí está lo que casi ninguna propuesta menciona. Un agente es probabilístico: la misma tarea puede salir bien el lunes y mal el martes.

Sierra publicó en 2024 el benchmark τ-bench, que simula conversaciones con clientes y uso de herramientas siguiendo políticas de negocio. Introdujeron una métrica llamada pass^k: si el agente resuelve la misma tarea k veces seguidas. El mejor agente que probaron tuvo [menos de 50% de éxito promedio, y en el dominio de comercio su pass^8 cayó a cerca de 25%](https://sierra.ai/uk/blog/benchmarking-ai-agents). Las fallas más comunes: no seguir las reglas de forma consistente.

Los modelos han mejorado desde entonces, pero la lección sigue vigente. Lo que hago:

- Corro cada caso de mi set **al menos tres veces**.
- Cuento como bueno solo el caso que salió bien **todas** las veces.
- Separo los errores por tipo: dato equivocado, acción equivocada, no escaló cuando debía, escaló sin necesidad.

Un agente con 90% de aciertos en una corrida y 60% en tres corridas no es un agente de 90%. Es uno de 60% con buena suerte.

## Paso 4: revisa permisos antes que inteligencia

Lo que más me preocupa de un agente no es que se equivoque. Es lo que puede hacer cuando se equivoca.

OWASP, la organización de referencia en seguridad de aplicaciones, incluye en su lista de 2025 el riesgo de *Excessive Agency*: un sistema que [permite acciones dañinas ante salidas inesperadas, ambiguas o manipuladas](https://genai.owasp.org/llmrisk/llm06/) del modelo. Lo atribuye a tres causas: funcionalidad de más, permisos de más y autonomía de más.

Las preguntas que hago al proveedor:

- **¿Qué herramientas puede usar el agente y con qué permisos exactos?** Si necesita leer pedidos, quiero acceso de solo lectura, no un usuario administrador.
- **¿Actúa con los permisos del usuario o con una cuenta general?**
- **¿Qué acciones requieren aprobación humana?** Reembolsos, cambios de precio, borrados y correos a clientes, de entrada, sí.
- **¿Qué pasa si un correo o documento trae instrucciones escondidas?** Es la inyección de prompts, y un agente que lee correos de clientes está expuesto.
- **¿Hay bitácora de cada acción**, con qué vio, qué decidió y qué ejecutó? Sin bitácora no hay auditoría, y sin auditoría no lo pasas por legal.

Gartner encontró en la misma encuesta que el [74% de los líderes de TI ve a los agentes como un nuevo vector de ataque](https://www.gartner.com/en/newsroom/press-releases/2025-09-30-gartner-survey-finds-just-15-percent-of-it-application-leaders-are-considering-piloting-or-deploying-fully-autonomous-ai-agents) y solo 13% está muy de acuerdo en que tiene la gobernanza adecuada. Comprar con prisa no mejora ese número.

## Paso 5: haz las cuentas por tarea terminada

El precio por usuario o por mes no sirve para comparar. Lo que sirve es el **costo por tarea terminada bien**:

1. Costo total del mes: licencia, consumo, integración prorrateada y las horas de la persona que revisa.
2. Entre el número de tareas que salieron bien sin que un humano las rehiciera.
3. Compáralo contra lo que hoy cuesta esa misma tarea hecha a mano.

Las tareas que el agente intentó y una persona tuvo que corregir cuentan doble: pagaste al agente y a la persona. Si quieres el desglose completo de costos, está en [cuánto cuesta implementar inteligencia artificial](/blog/cuanto-cuesta-implementar-inteligencia-artificial/).

## Paso 6: negocia la salida antes de firmar

Un agente se vuelve parte del proceso muy rápido. Por eso pregunto por la salida desde el primer día:

- **¿Mis datos, configuraciones y bitácoras se pueden exportar** en un formato que otro sistema lea?
- **¿Puedo cambiar el modelo de fondo** si sale uno mejor o más barato?
- **¿Qué pasa con mis datos** al terminar el contrato, y se usan para entrenar algo?
- **¿Cuánto aviso me dan** antes de cambiar precio o funcionalidad?

Gartner recomienda no depender de un solo proveedor de agentes y tener una gobernanza independiente de la plataforma. Coincido. Esto conecta con la decisión de fondo de [comprar o desarrollar IA](/blog/comprar-o-desarrollar-inteligencia-artificial/): comprar está bien, quedarse atrapado no.

## Lo que haría yo

Si mañana me llega una propuesta de agente, así la evalúo en cuatro semanas:

1. **Semana 1.** Escribo la página de la tarea, con éxito, error grave y regla de escalamiento. Junto 50 casos reales y anoto la respuesta correcta de cada uno.
2. **Semana 2.** Pido al proveedor un ambiente de prueba conectado a una copia de mis datos, no a su demo. Corro cada caso tres veces.
3. **Semana 3.** Reviso permisos, bitácora y aprobaciones con alguien de seguridad y alguien de legal. Pruebo los casos con mala intención.
4. **Semana 4.** Hago las cuentas por tarea terminada y reviso las cláusulas de salida.

Mi regla para decidir: si pasa los casos comunes de forma consistente, escala bien los difíciles, no tiene más permisos de los necesarios y el costo por tarea gana a la operación actual, va a un piloto con métrica y fecha. Si falla en permisos, no avanza, aunque sea brillante. Y si el proveedor no acepta una prueba con mis casos, ya me dijo todo lo que necesitaba saber.

## Cierre

Evaluar un agente no requiere un equipo de ciencia de datos. Requiere disciplina: tus casos, varias corridas, permisos mínimos y cuentas honestas. Lo demás es la demo.

¿Tienes una propuesta de agente encima del escritorio y no sabes si es buena? [Platiquemos](/contacto/). Con gusto la reviso contigo con esta lista en la mano.

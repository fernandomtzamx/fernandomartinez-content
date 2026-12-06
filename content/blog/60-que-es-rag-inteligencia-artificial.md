---
title: "Qué es RAG en inteligencia artificial y para qué sirve"
slug: que-es-rag-inteligencia-artificial
type: post
status: publish
date: 2026-12-07 11:00
excerpt: "Qué es RAG en inteligencia artificial, cómo funciona, para qué sirve en una empresa, cuándo conviene más que el fine-tuning y qué necesitas antes de empezar."
seo_title: "Qué es RAG en IA y para qué sirve"
seo_description: "Qué es RAG (generación aumentada por recuperación), cómo funciona, para qué sirve en una empresa, sus límites y qué revisar antes de implementarlo."
focus_keyword: "qué es rag"
categories: [ia-y-tecnologia]
tags: [qué es rag, RAG, inteligencia artificial, LLM, fine-tuning, base de conocimiento, dirección de tecnología]
featured_image: images/que-es-rag-inteligencia-artificial.png
featured_alt: "Portada: qué es RAG en inteligencia artificial y para qué sirve"
---

Le preguntas a ChatGPT por la política de devoluciones de tu empresa y te contesta con mucha seguridad. El problema es que nunca la ha leído. Inventa una que suena razonable, y eso es peor que no contestar.

RAG es la forma más común de arreglar eso. Y también la más malentendida en las propuestas que me llegan.

<div class="fm-tldr" markdown="1">
**La versión corta:**

- RAG (*retrieval-augmented generation*, generación aumentada por recuperación) es hacer que el modelo busque primero en tus documentos y luego conteste con lo que encontró.
- Sirve para que un asistente responda con información de tu empresa: políticas, catálogos, contratos, manuales, tickets. Sin reentrenar el modelo.
- Es la arquitectura más usada en empresas: una encuesta de Menlo Ventures (2024) la ubica en 51% de las implementaciones, contra 9% de modelos con fine-tuning.
- Reduce las respuestas inventadas, pero no las elimina. Si tus documentos están desordenados o viejos, RAG solo te contesta mal más rápido.
</div>

[TOC]

## Qué es RAG, en una frase

RAG es una técnica en la que, antes de responder, el sistema busca los fragmentos relevantes en una fuente de información que tú controlas y se los pasa al modelo junto con la pregunta. El modelo redacta la respuesta usando esos fragmentos, no solo lo que "recuerda" de su entrenamiento.

El término viene de un artículo de 2020 de Patrick Lewis y otros investigadores, presentado en NeurIPS: [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401). Ahí lo describen como modelos que combinan "memoria paramétrica y no paramétrica" para generar lenguaje. Traducido: lo que el modelo aprendió (paramétrica) más un índice de documentos que puede consultar (no paramétrica). En el artículo original ese índice era Wikipedia. En tu empresa es tu Drive, tu CRM o tu mesa de ayuda.

La analogía que uso con dirección: un modelo sin RAG es un empleado nuevo muy listo que contesta de memoria. Con RAG es el mismo empleado, pero antes de contestar abre el manual en la página correcta.

## Cómo funciona RAG, paso por paso

Sin entrar al código, un sistema RAG tiene dos momentos.

**Antes de que alguien pregunte (preparación):**

1. Juntas los documentos que el asistente puede usar.
2. Los partes en fragmentos manejables (párrafos, secciones, preguntas frecuentes).
3. Conviertes cada fragmento en un vector, una representación numérica de su significado, y lo guardas en un índice que permite buscar por parecido.

**Cuando alguien pregunta (consulta):**

1. La pregunta también se convierte en vector.
2. El sistema recupera los fragmentos más parecidos.
3. Arma una instrucción para el modelo: "contesta esta pregunta usando solo estos fragmentos y di de dónde salió".
4. El modelo redacta la respuesta, idealmente con la cita al documento.

Aquí va lo incómodo: casi todo el valor y casi todos los problemas están en los pasos 1 a 3 de la preparación y en el paso 2 de la consulta. El modelo es la parte fácil. Si el buscador trae el fragmento equivocado, el mejor modelo del mundo va a redactar con mucha elegancia una respuesta equivocada.

## Para qué sirve RAG en una empresa

RAG sirve cuando la respuesta correcta existe en algún documento tuyo y el problema es encontrarla y explicarla. Los casos que más veo:

- **Atención al cliente de primer nivel.** Políticas, garantías, tiempos de entrega, preguntas frecuentes. El asistente responde con la política vigente y cita la fuente.
- **Soporte interno.** Recursos humanos, sistemas, compras. Las preguntas que hoy llegan por WhatsApp a la misma persona de siempre.
- **Ventas.** Fichas técnicas, listas de precios, comparativos contra la competencia. El vendedor pregunta y no tiene que buscar en tres carpetas.
- **Documentos largos.** Contratos, licitaciones, normas. Encontrar la cláusula y resumirla.
- **Operación.** Manuales de procedimientos y bitácoras de incidentes para el turno de la noche.

Lo que no resuelve: preguntas cuya respuesta no está escrita en ningún lado, cálculos que dependen de datos en vivo (para eso el sistema tiene que consultar tu ERP o tu base de datos, que es otra integración) y decisiones que requieren juicio. Si tu proceso necesita varios pasos que dependen de lo que va encontrando, ya hablamos de un agente, que expliqué en [agentes de IA: qué son y dónde usarlos](/blog/agentes-de-ia-que-son-y-donde-usarlos/). Muchos agentes usan RAG por dentro, pero no son lo mismo.

## RAG o fine-tuning: cuál conviene

Es la pregunta que más me hacen, casi siempre porque un proveedor ofreció "entrenar un modelo con tus datos".

**RAG** cambia lo que el modelo *lee* en cada pregunta. **Fine-tuning** cambia cómo el modelo *se comporta*, ajustando el modelo con ejemplos.

| Si necesitas... | Conviene |
|---|---|
| Que conteste con información tuya que cambia seguido | RAG |
| Que cite de qué documento salió la respuesta | RAG |
| Controlar quién ve qué información | RAG (filtrando por permisos al buscar) |
| Un formato o tono muy específico y repetitivo | Fine-tuning, o mejores instrucciones primero |
| Una tarea muy acotada con miles de ejemplos etiquetados | Fine-tuning |

El mercado ya votó. La encuesta de [Menlo Ventures de 2024](https://menlovc.com/2024-the-state-of-generative-ai-in-the-enterprise/), hecha a 600 tomadores de decisión de TI en empresas de Estados Unidos, encontró que RAG estaba en 51% de las implementaciones, contra 31% el año anterior. Solo 9% de los modelos en producción tenían fine-tuning. Es un dato de Estados Unidos, pero en los proyectos en los que he estado en México la proporción se siente parecida.

Mi regla: empieza con RAG y buenas instrucciones. Si después de medir el asistente sigue fallando en formato o estilo, ahí evalúas fine-tuning. Al revés casi nunca sale bien, porque un modelo ajustado con tu información de enero no sabe lo que cambió en marzo.

## Los límites de RAG que nadie pone en la propuesta

**No elimina las alucinaciones.** Las reduce. Un equipo de Stanford evaluó en 2024 herramientas comerciales de investigación jurídica basadas en RAG, y el titular de su reporte lo dice todo: [los modelos jurídicos alucinan en 1 de cada 6 consultas o más](https://hai.stanford.edu/news/ai-trial-legal-models-hallucinate-1-out-6-queries). Si le pasa a productos especializados, a tu primer piloto también.

**Hereda el desorden de tus documentos.** Tres versiones del mismo manual, una lista de precios de 2023 que nadie borró, políticas que contradicen al correo del director. RAG no sabe cuál es la buena. Lo expliqué a detalle en [calidad de datos para inteligencia artificial](/blog/calidad-de-datos-para-inteligencia-artificial/): el modelo no ordena tu información, la amplifica.

**Los permisos importan más de lo que parece.** Si indexas todo el Drive sin respetar quién puede ver qué, tu asistente le va a contestar al practicante con el tabulador de sueldos. El filtro por permisos va en el diseño desde el día uno.

**Hay que medirlo.** "Contesta bien" no es una métrica. Necesitas un conjunto fijo de preguntas reales con su respuesta correcta y correrlo cada vez que cambias documentos, fragmentación o modelo.

**Tiene costo de operación.** El índice se tiene que actualizar, los documentos tienen dueño y el consumo del modelo crece con cada fragmento que le mandas. Lo desglosé en [cuánto cuesta implementar inteligencia artificial](/blog/cuanto-cuesta-implementar-inteligencia-artificial/).

## ¿Lo construyes o lo compras?

Para muchos casos ya no tienes que construir nada. Las suites de oficina, los CRM y las mesas de ayuda traen asistentes que buscan en tus documentos. Para preguntas internas genéricas, eso suele bastar.

Construyes cuando necesitas conectar fuentes que ningún producto junta, controlar permisos finos o meter el asistente dentro de un proceso tuyo. La lógica completa está en [comprar o desarrollar inteligencia artificial](/blog/comprar-o-desarrollar-inteligencia-artificial/).

Un detalle para quien viene del marketing, como yo: los buscadores con IA (ChatGPT con búsqueda, Perplexity, Modo IA de Google) funcionan con una idea parecida. Buscan, recuperan y redactan. Por eso tener contenido claro y bien estructurado importa para aparecer ahí, como explico en [posicionamiento web SEO y GEO](/blog/posicionamiento-web-seo-geo/).

## Lo que haría yo

Si mañana me piden un asistente con RAG, así lo arranco:

1. **Elijo una sola pregunta de negocio.** "Que soporte de primer nivel conteste garantías y devoluciones". No "un asistente que sepa todo de la empresa".
2. **Junto 50 preguntas reales.** De tickets, correos o WhatsApp, con la respuesta correcta que daría la mejor persona del equipo. Esa es mi prueba.
3. **Limpio los documentos de ese tema.** Una versión vigente de cada uno, con dueño y fecha. Lo viejo se archiva fuera del índice.
4. **Pruebo primero con lo que ya pago.** Si el asistente de mi suite o mi mesa de ayuda pasa la prueba, no construyo nada.
5. **Si construyo, exijo citas.** Cada respuesta dice de qué documento salió. Si no hay fragmento relevante, el asistente dice "no sé" y canaliza a una persona.
6. **Mido cada semana.** Aciertos contra las 50 preguntas, preguntas sin respuesta y casos escalados. Si en 60 días no mejora el número, se ajusta o se apaga.

## Cierre

RAG no es magia ni un producto: es una forma de conectar un modelo de lenguaje con lo que tu empresa sabe. Funciona tan bien como estén tus documentos y tu buscador. Por eso el primer proyecto de RAG casi siempre termina siendo un proyecto de ordenar información, y eso no es mala noticia.

¿Qué documento de tu empresa es el que más preguntas genera y nadie quiere contestar? Si quieres revisar si un asistente con RAG tiene sentido ahí, [platiquemos](/contacto/).

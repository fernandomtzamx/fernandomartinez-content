---
title: "Shadow AI: qué es y cómo controlarlo en tu empresa"
slug: shadow-ai-que-es
type: post
status: publish
date: 2026-12-18 11:00
excerpt: "Qué es shadow AI, por qué tu equipo ya usa IA sin permiso, cuánto cuesta en brechas de datos según IBM y Gartner, y cómo controlarlo sin prohibir todo."
seo_title: "Shadow AI: qué es y cómo controlarlo"
seo_description: "Qué es shadow AI, por qué tu equipo ya usa IA sin permiso, qué riesgos tiene según IBM y Gartner, y cómo controlarlo en tu empresa sin prohibirlo todo."
focus_keyword: "shadow ai"
categories: [ia-y-tecnologia]
tags: [shadow ai, inteligencia artificial, seguridad de la información, gobierno de IA, datos personales, dirección de tecnología, CTO]
featured_image: images/shadow-ai-que-es.png
featured_alt: "Portada: shadow AI, qué es y cómo controlarlo en tu empresa"
---

Si en tu empresa nadie ha aprobado una herramienta de IA, eso no significa que nadie la use. Significa que no sabes quién la usa, con qué cuenta ni qué le está pegando en la ventana del chat.

Eso es shadow AI. Y aquí va lo incómodo: casi nunca nace de mala fe. Nace de gente que quiere terminar su trabajo antes de las siete.

<div class="fm-tldr" markdown="1">
**La versión corta:**

- Shadow AI es el uso de herramientas de inteligencia artificial que el área de tecnología no aprobó ni puede ver: cuentas personales de ChatGPT, extensiones del navegador, transcriptores de juntas.
- No es raro, es lo normal: Microsoft encontró que [78% de quienes usan IA en el trabajo lleva sus propias herramientas](https://blogs.microsoft.com/blog/2024/05/08/microsoft-and-linkedin-release-the-2024-work-trend-index-on-the-state-of-ai-at-work/) (2024).
- Sale caro: según IBM, [las empresas con mucho shadow AI pagaron en promedio 670,000 dólares más por brecha](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls) (2025).
- Lo que haría yo: no prohibir a ciegas. Dar una herramienta aprobada que sea mejor que la pirata, escribir tres reglas claras sobre datos y revisar el tráfico cada trimestre.
</div>

[TOC]

## Qué es shadow AI

Shadow AI es cualquier uso de inteligencia artificial dentro de la empresa que ocurre fuera de la vista y del control del área de tecnología. Es el primo joven del *shadow IT*, ese Dropbox personal o ese Trello que alguien abrió con su correo de Gmail hace cinco años y que hoy guarda contratos.

En la práctica se ve así:

- **Cuentas personales de asistentes de IA** usadas con información de la empresa: el contrato que alguien pega para "resumirlo rápido".
- **Extensiones del navegador** que leen todo lo que hay en pantalla para "ayudarte a escribir".
- **Transcriptores de juntas** que alguien conectó a su calendario y que ahora graban las reuniones de dirección.
- **Funciones de IA que se encendieron solas** dentro de software que ya pagas, sin que nadie revisara a dónde van los datos.
- **Scripts y automatizaciones** que un analista armó con una llave de API personal y que hoy sostienen un reporte que ve el director general.

La diferencia con el shadow IT clásico es el tipo de dato. Antes el riesgo era un archivo en el lugar equivocado. Con la IA, el riesgo es que alguien le explique a un modelo externo, con lujo de detalle, cómo funciona tu negocio.

## Por qué tu equipo ya lo hace (y no es por rebelde)

Tu equipo usa IA sin permiso porque le resuelve algo hoy, y el permiso tarda tres meses. Así de simple.

El Work Trend Index de Microsoft y LinkedIn, con una encuesta a 31,000 personas en 31 países, encontró en 2024 que [75% de los trabajadores del conocimiento ya usaba IA en el trabajo](https://blogs.microsoft.com/blog/2024/05/08/microsoft-and-linkedin-release-the-2024-work-trend-index-on-the-state-of-ai-at-work/) y que 78% de esos usuarios llevaba sus propias herramientas. En el mismo estudio, 60% de los líderes dijo preocuparle que su empresa no tuviera un plan para la IA.

Junta esos dos datos y tienes la receta: gente que ya encontró algo útil y directivos que todavía no deciden qué hacer. El hueco lo llena la tarjeta de crédito personal.

Gartner lo confirma desde el lado de seguridad. En una encuesta a 302 líderes de ciberseguridad hecha entre marzo y mayo de 2025, [69% de las organizaciones sospecha o tiene pruebas de que su gente usa IA generativa pública prohibida](https://www.gartner.com/en/newsroom/press-releases/2025-11-19-gartner-identifies-critical-genai-blind-spots-that-cios-must-urgently-address0). Prohibida. O sea, la prohibición ya existe y no sirvió.

## Los riesgos reales del shadow AI (con cifras)

El riesgo principal es la fuga de datos: información de clientes, precios, código o estrategia que sale de la empresa por una herramienta que nadie revisó. Y no es un riesgo teórico.

El reporte *Cost of a Data Breach 2025* de IBM, elaborado con Ponemon Institute sobre 600 organizaciones con brechas entre marzo de 2024 y febrero de 2025, trae los números más claros que he visto:

- **Una de cada cinco organizaciones** reportó una brecha [causada por shadow AI](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls).
- Las que tenían **niveles altos de shadow AI pagaron en promedio 670,000 dólares más** por brecha que las que tenían poco o nada.
- En esos incidentes se comprometieron **datos personales en 65% de los casos** (contra 53% del promedio general) y **propiedad intelectual en 40%** (contra 33%).
- **63% de las organizaciones con brechas no tenía política de gobierno de IA** o la seguía escribiendo. Y de las que sí tenían, solo 34% hacía auditorías regulares para detectar IA no autorizada.

Para tener escala: el costo promedio global de una brecha en ese reporte fue de 4.44 millones de dólares. El shadow AI no es la mayor parte de la cuenta, pero sí es la parte más fácil de evitar.

Hacia adelante, Gartner predice que [para 2030 más de 40% de las empresas tendrá incidentes de seguridad o de cumplimiento ligados a shadow AI](https://www.gartner.com/en/newsroom/press-releases/2025-11-19-gartner-identifies-critical-genai-blind-spots-that-cios-must-urgently-address0).

Hay otros riesgos menos vistosos que también he visto en proyectos:

- **Decisiones con datos inventados.** Un análisis hecho con un modelo que nadie validó termina en una presentación al consejo. Nadie sabe de dónde salió el número.
- **Cumplimiento.** En México, si un colaborador sube la base de clientes a una herramienta externa, la empresa sigue siendo responsable de esos datos personales. Nadie va a aceptar "fue el practicante" como respuesta.

## Prohibir no funciona (y lo digo como CTO)

La reacción natural del área de tecnología es bloquear todo. Pero bloquear sin ofrecer alternativa solo cambia el lugar donde ocurre el shadow AI: del laptop de la empresa al celular personal, donde ya no ves nada.

Lo que sí funciona es lo que en seguridad se llama "el camino pavimentado": hacer que la opción aprobada sea más cómoda que la pirata. Si la herramienta oficial pide tres autorizaciones, no tiene las funciones que la gente ya usa o es más lenta, la gente va a seguir con su cuenta personal. Y va a tener razón.

Los tres pasos que recomienda Gartner van en esa línea: políticas claras para toda la empresa, auditorías regulares de actividad de shadow AI y evaluar el riesgo de IA generativa cuando compras cualquier software. Ninguna de las tres dice "prohíbelo todo".

Si todavía no tienes una estrategia de IA, el shadow AI es tu mejor investigación de mercado gratis: te dice qué problemas quiere resolver tu gente. Lo platico en [estrategia de inteligencia artificial para empresas](/blog/estrategia-de-inteligencia-artificial-para-empresas/).

## Cómo detectar shadow AI en tu empresa

La forma más rápida de detectarlo es preguntar. En serio. Una encuesta anónima de cinco preguntas te va a decir más que cualquier herramienta, siempre que la gente sepa que no hay castigo.

Después, la parte técnica:

1. **Revisa el tráfico de red y DNS** hacia dominios de servicios de IA conocidos. No necesitas leer el contenido, solo saber quién va a dónde y con qué frecuencia.
2. **Audita las extensiones del navegador** instaladas en equipos de la empresa. Ahí suele estar la sorpresa más grande.
3. **Revisa las aplicaciones conectadas** a tu correo y a tu calendario corporativo (los permisos de OAuth). Los transcriptores de juntas aparecen ahí.
4. **Revisa los gastos.** Las suscripciones pagadas con tarjeta corporativa o reembolsadas como "software" son una pista directa.

## Lo que haría yo

Si mañana llegara a una empresa con shadow AI (spoiler: todas tienen), esto es lo que haría en los primeros 60 días:

**Semana 1 y 2: inventario sin culpables.** Encuesta anónima, revisión de tráfico, extensiones y aplicaciones conectadas. El objetivo es entender, no castigar. Si la primera acción es un regaño, la segunda encuesta va a salir limpia y falsa.

**Semana 3: tres reglas sobre datos, no sobre herramientas.** Algo así: no se suben datos personales de clientes ni de empleados a herramientas no aprobadas; no se sube código ni información financiera no publicada; todo lo que la IA produzca para un cliente lo revisa una persona. Tres reglas que quepan en una tarjeta valen más que un manual de 40 páginas que nadie abre. El lunes publico una plantilla completa de política de uso de IA.

**Semana 4 a 6: el camino pavimentado.** Contratar una o dos herramientas de IA con cuentas empresariales, con contrato que diga que tus datos no se usan para entrenar modelos, y dárselas a quien ya demostró que las necesita. Para decidir entre opciones, uso el mismo criterio que en [comprar o desarrollar inteligencia artificial](/blog/comprar-o-desarrollar-inteligencia-artificial/).

**Semana 7 y 8: un canal para pedir herramientas nuevas.** Un formulario sencillo con respuesta en una semana, no en un trimestre. Si alguien encontró una herramienta mejor, quiero saberlo, no descubrirlo en la siguiente auditoría.

**Cada trimestre: revisar y ajustar.** Repetir la revisión de tráfico y de aplicaciones conectadas, y actualizar la lista de herramientas aprobadas. Si te ayuda, usa las mismas preguntas que en [cómo evaluar un agente de IA](/blog/como-evaluar-un-agente-de-ia/) para cada herramienta nueva.

Y una cosa más: antes de conectar cualquier IA aprobada a tus sistemas, revisa qué datos va a leer. Si tu CRM tiene duplicados y permisos mal puestos, la IA los va a heredar. Lo expliqué en [calidad de datos para inteligencia artificial](/blog/calidad-de-datos-para-inteligencia-artificial/).

## Shadow AI también es una señal

Me quedo con una idea: el shadow AI es un problema de seguridad, pero también es la prueba de que tu gente ya encontró valor en la IA antes que tú. Eso no se combate, se canaliza.

La pregunta útil no es "¿quién está usando IA sin permiso?". Es "¿qué están resolviendo con ella y por qué no se los dimos nosotros primero?".

Si quieres revisar cuánto shadow AI hay en tu empresa o armar el camino pavimentado sin frenar a nadie, [platiquemos](/contacto/). Y si estás armando tu stack de herramientas desde cero, empieza por [qué es martech](/blog/que-es-martech/).

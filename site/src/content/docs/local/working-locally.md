---
title: Trabajo en local
lastUpdated: 2026-12-02
sidebar:
  order: 1
description: Cómo planifico y corro el loop en local, que es mi forma de trabajo principal.
---

Local es mi forma de trabajo principal: la uso en casi todos mis proyectos profesionales. El loop es el mismo que describe el capítulo [El loop](/loop/introduction/). Lo que cambia es que corre en mi computadora y lo voy supervisando.

## Antes del loop: planificar

Nada se implementa hasta que está cerrado qué se va a hacer.

- **Brainstorming**, solo o con la IA: preguntas, alternativas y dudas sobre la mesa.
- **Verificación** en fuentes oficiales y actuales antes de dar algo por cierto.
- **Alcance, criterios de aceptación y decisiones** cerrados por escrito.
- **Lo visual** se aprueba primero con mockups, comparando varias alternativas.

## El loop

1. El agente crea el issue a partir de lo que ya quedó cerrado.
2. Corre el loop: plan, implementación, revisión y publicación.
3. Reviso el pull request y lo mergeo.

El loop completo de una sola vez lo uso solo cuando el plan está muy bien armado. Si no, avanzo etapa por etapa.

No edito código a mano: si hay que corregir algo, se lo pido al agente.

## Qué cambia respecto de cloud

| | Local | Cloud |
| :- | :- | :- |
| **Cuándo lo uso** | Casi todos los proyectos profesionales | Pocas cosas, o trabajo ya muy bien planificado |
| **Supervisión** | Apruebo las etapas a medida que avanzan | El loop corre sin frenar hasta el pull request, que reviso antes de mergear |
| **GitHub** | Directo desde mi computadora, con mi identidad de git | A través del proxy de la sesión |
| **Pie de atribución** | No aparece | Lo agrega el proxy y lo borra un workflow |

## Cuando el loop frena

Si aparece una decisión que no estaba cerrada, el loop se detiene. La resuelvo fuera del loop y se la devuelvo al agente de forma textual, como decisión del dueño.

## Revisión y merge

Todo cambio que no sea documentación pasa por revisión antes de publicarse. El merge lo hace siempre una persona.

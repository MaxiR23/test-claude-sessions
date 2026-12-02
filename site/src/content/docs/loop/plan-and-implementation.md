---
title: Plan e implementación
sidebar:
  order: 3
description: Cuándo hay plan, cómo se implementa y qué es el gate.
lastUpdated: 2026-12-02
---

## Cuándo hay plan

`plan-issue` corre para issues que agregan o cambian comportamiento, una página, un componente o la estructura del sitio. Un typo, un ajuste solo de documentación o un cambio de configuración va directo a `implement-issue`, y el alcance y los criterios de aceptación del issue hacen de plan.

El loop no frena a esperar que se apruebe el plan. El trabajo de pensar y verificar se hace antes, al definir el issue; el plan solo lo traduce a pasos, y lo que se revisa es el resultado, en el pull request. [Antes del loop: planificar](/local/working-locally/#antes-del-loop-planificar).

## Implementar

`implement-issue` trabaja desde el plan y no vuelve a leer las fuentes que el plan cita, porque `plan-issue` ya las verificó y dejó citado lo necesario. Si el plan está mal o no se puede cumplir, frena y pregunta en lugar de desviarse. Al terminar devuelve el diff stat.

## Verificar en local: el gate

El gate es el comando que declara `CLAUDE.md`. En este repo es el build del sitio.

```text frame="terminal" title="gate"
pnpm --dir site build
```

`implement-issue` lo corre una sola vez, cuando el plan está implementado. Si falla, corrige y lo vuelve a correr, hasta tres intentos. Después se detiene y reporta. Si `CLAUDE.md` no declara un gate, lo dice y sigue.

## Fuentes

- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Astro CLI reference](https://docs.astro.build/en/reference/cli-reference/)

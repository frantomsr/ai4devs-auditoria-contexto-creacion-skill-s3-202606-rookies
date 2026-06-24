# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:**francisco santos
- **Fecha de entrega:**21 de junio 2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): _p. ej. "monorepo TypeScript de trabajo, ~8 meses"_
Web de anciones 3 meses
---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1.No pudo inferir o no explico de que se trata el proyecto, el proyecto es una web que recomienda canciones segun tus preferencias
2.No hablo de los agentes que se ejecutan diariamente, hay una agente que busca canciones diariamente y las muestra al usuario
3.No supo identificar el branding y pidio cambios de estilo, el branding esta en la carpeta brand , todos los cambios de estilo que pidas busca primero ahi para tomar referencia.


---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: KibanaLogsFormatter
description:Configure structured logging in Python projects that sends each log to Elasticsearch using the official elasticsearch-py client, with documents containing three fields: date+time (@timestamp), log level (level), and log description (message).
---

## Instructions
1: Usa siempre esta skill que el usuario pida guardar logs
2: Usa siempre esta skill aunque no lo mencione explicitamente en la implementación de funcionalidades
3: En caso de no nombrar salvar logs pregunta para crear un logging.

---

## 3. Diario de decisiones

*Skill creada:* KibanaLogsFormatter crear un logging con más criterio

*Decisiones de diseño tomadas:*
-  Decisión 1: Quiero que todos los logs se formen de la misma manera usando las buenas practicas de python y logger
-  Decisión 2: Quiero que se ejecute siempre que vayamos a meter trazas en codigo
-  Decisión 3: Formato  three fields: date+time (@timestamp), log level (level), and log description (message).
-  Decisión 4: Guardar los logs en elastic
-  Decisión 5: Empezamos por los campos minimos y veremos como funciona para ir iterando 

*Qué me resultó fácil:*
-Nombre

*Qué me resultó ambiguo o difícil de decidir:*
- Iteraria con un proyecto real para ver si funciona bien

*Tiempo real invertido:*
- "30 minutos"

*Qué probarías si tuvieras más tiempo:*
- proyecto real

*¿Usaste IA para crear la skill?* No
-

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Si
- ¿El resultado fue el que querías? No, necesito mas detalle
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento) debria asegurarme que salta siempre

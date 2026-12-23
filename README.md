# El Consejo

Skill para Claude que somete una decisión a cinco asesores con formas de pensar distintas. Responden por separado, se revisan entre sí de forma anónima y un presidente redacta el veredicto.

## Los cinco asesores

| Asesor | Qué hace |
| --- | --- |
| El Crítico | Busca fallos, huecos y lo que puede salir mal |
| El de Primeros Principios | Replantea qué problema se quiere resolver |
| El Expansionista | Busca el potencial que no se está viendo |
| El Forastero | Lee la consulta sin ningún contexto previo |
| El Ejecutor | Baja la idea a un primer paso concreto |

## Instalación

1. Descarga `SKILL.md`.
2. Adjúntalo en un chat con Claude y pide: "Instálame esta skill".
3. Guárdala desde la tarjeta que aparece.

## Uso

Solo se activa de dos formas:

- `/elconsejo` seguido de tu consulta
- "Tengo una consulta para el consejo superior"

```
/elconsejo ¿Lanzo un taller de 97 $ o un curso de 497 $? Mi público son autónomos sin perfil técnico.
```

Cada sesión lanza diez subagentes (cinco asesores y cinco revisores) más la síntesis, así que consume bastante. Úsala en decisiones en las que equivocarse salga caro.

## Créditos

Versión en español de [claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council). El README original atribuye la skill a [Ole Lehmann](https://x.com/itsolelehmann), basada en el [LLM Council](https://github.com/karpathy/llm-council) de Andrej Karpathy.

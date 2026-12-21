Title: model-capabilities: tiers de modelos por dominio sobre models.dev
Date: 2026-12-21 12:00
Category: IA
Tags: ia, modelos, benchmarks, opencode, models-dev, herramientas
Slug: model-capabilities-prime-radiant
Lang: es
featured_image: /images/model-capabilities.png
Summary: Prime Radiant publica model-capabilities: tiers S/A/B/C en 20 ejes de capacidad, esfuerzo recomendado y frontera coste/calidad sobre models.dev, con JSON abierto y filtros para OpenCode. Muy en la línea de aa-opencode.

[model-capabilities](https://primeradiant.com/model-capabilities/) (código en [prime-radiant-inc/model-capabilities](https://github.com/prime-radiant-inc/model-capabilities)) es una base de datos abierta de capacidades de modelos de IA construida encima de `models.dev`, actualizada a diario por GitHub Actions y publicada como web estática y artefactos consumibles sin API key.

![Explorador web de model-capabilities de Prime Radiant](/images/model-capabilities.png)

Lo que la hace especialmente interesante frente a los rankings habituales:

- **Tiers por dominio, no una sola nota**: clasifica más de 600 modelos en niveles `S / A / B / C` (calibrados con un modelo bayesiano Beta-IRT sobre la cohorte activa de los últimos 6 meses) a lo largo de **20 ejes** concretos —ingeniería de software, terminal, arquitectura, UI, tareas largas, orquestación, *fast grunt*, etc.— cruzando benchmarks independientes (Epoch AI, Terminal-Bench, LMArena, OSWorld-V2, Aider Polyglot, OpenRouter).
- **Esfuerzo y frontera de coste**: además del tier, indica el nivel de esfuerzo recomendado (`high`, `xhigh`, `max`) y una vista *Frontiers* de coste frente a capacidad.
- **Pensada para herramientas y agentes**: expone directamente [`capabilities.json`](https://primeradiant.com/model-capabilities/capabilities.json), [`capabilities.md`](https://primeradiant.com/model-capabilities/capabilities.md) y `llms.txt` bajo licencia MIT / CC-BY 4.0, sin registro ni claves.

## Cómo encaja con aa-opencode

En su día monté [aa-opencode](https://pablocaro.es/aa-opencode) ([GitHub](https://github.com/pcaro/aa-opencode)) por exactamente el mismo problema: mirar el catálogo de OpenCode y saber qué modelo merece la pena sin elegir a ciegas.

Lo curioso es lo bien que se complementan. `aa-opencode` tira de Artificial Analysis (requiere API key y emparejamiento heurístico de slugs) para cruzar **velocidad (tok/s)** y **diferencia de precio real en OpenCode** con índices generales de inteligencia y código. `model-capabilities`, en cambio, ya trabaja directamente sobre los IDs canónicos de `models.dev` —de hecho, trae filtros de serie para **OpenCode** y **OpenCode Go**— y aporta justo lo que faltaba: desglose fino por tipo de tarea, nivel de esfuerzo e histórico de cambios diarios.

Con `capabilities.json` abierto y usando los mismos IDs de `models.dev`, cruzarlo como fuente adicional en `aa-opencode` (o consultarlo directo desde un agente con `capabilities.md`) es casi trivial.

*Fuentes originales*: [primeradiant.com/model-capabilities](https://primeradiant.com/model-capabilities/) y [prime-radiant-inc/model-capabilities](https://github.com/prime-radiant-inc/model-capabilities)

# LangGraph PoC #4 — Deploy Pipeline Guardian
> Este archivo es el inicializador del proyecto. Léelo completo antes de escribir una sola línea de código.

---

## Contexto del proyecto

Cuarto PoC de una serie de 5 construidos con **LangGraph** en Python. El foco es **Human in the Loop** — cómo el grafo pausa, espera input humano y retoma el flujo con el contexto intacto.

**Serie completa:**
1. ✅ News Summarizer *(Graphs + Nodes + Edges)*
2. ✅ RPG Decision Engine *(State Management)*
3. ✅ Symptom Classifier *(Conditional Edges)*
4. 👉 **Deploy Pipeline Guardian** *(Human in the Loop)* ← este proyecto
5. ⬜ Multi-agent con LangGraph

---

## Objetivo del PoC

Un pipeline de deploy que pausa en 3 checkpoints críticos esperando aprobación humana antes de continuar. Si el humano rechaza en cualquier punto, el grafo termina limpiamente con un reporte de cancelación.

---

## ¿Qué hace el sistema?

```
INPUT: --proyecto nombre_proyecto --entorno staging|production

GRAFO:
Node 1 — Analyzer    → analiza código y detecta riesgos
         ⏸ PAUSE #1  → humano aprueba o cancela
Node 2 — Tester      → corre checklist de tests simulados
         ⏸ PAUSE #2  → humano revisa resultados
Node 3 — Documenter  → genera release notes automáticas
         ⏸ PAUSE #3  → humano aprueba mensaje de deploy
Node 4 — Deployer    → ejecuta deploy (simulado)
Node 5 — Reporter    → genera reporte final

Si humano rechaza en cualquier PAUSE → Reporter genera reporte de cancelación → END
```

---

## Estado compartido

```python
class DeployState(TypedDict):
    proyecto:       str          # Nombre del proyecto
    entorno:        str          # staging | production
    riesgos:        list[str]    # Detectados por Analyzer
    tests:          list[dict]   # Resultados del Tester
    release_notes:  str          # Generadas por Documenter
    aprobaciones:   list[dict]   # Historial de cada checkpoint
    cancelado:      bool         # True si humano rechazó
    motivo_cancel:  str          # Razón del rechazo
    output_md:      str          # Reporte final
```

---

## Arquitectura del grafo con interrupts

```python
graph = StateGraph(DeployState)

graph.add_node("analyzer",   analyzer_node)
graph.add_node("tester",     tester_node)
graph.add_node("documenter", documenter_node)
graph.add_node("deployer",   deployer_node)
graph.add_node("reporter",   reporter_node)

graph.add_edge(START,        "analyzer")
graph.add_edge("analyzer",   "tester")
graph.add_edge("tester",     "documenter")
graph.add_edge("documenter", "deployer")
graph.add_edge("deployer",   "reporter")
graph.add_edge("reporter",   END)

# Checkpoints de interrupción
graph.compile(
    interrupt_before=["tester", "documenter", "deployer"]
)
```

---

## Flujo de interacción humana

```python
# main.py — loop de aprobación
while True:
    state = graph.invoke(state)

    if graph.get_state().next == "tester":
        print(f"Riesgos detectados: {state['riesgos']}")
        aprobacion = input("¿Continuar con tests? (s/n): ")
        if aprobacion == "n":
            state["cancelado"] = True
            state["motivo_cancel"] = "Rechazado en análisis"
            break

    elif graph.get_state().next == "documenter":
        print(f"Tests completados: {state['tests']}")
        aprobacion = input("¿Aprobar resultados? (s/n): ")
        if aprobacion == "n":
            state["cancelado"] = True
            state["motivo_cancel"] = "Rechazado en testing"
            break

    elif graph.get_state().next == "deployer":
        print(f"Release notes:\n{state['release_notes']}")
        aprobacion = input("¿Ejecutar deploy? (s/n): ")
        if aprobacion == "n":
            state["cancelado"] = True
            state["motivo_cancel"] = "Rechazado antes del deploy"
            break

    else:
        break  # Llegó a END
```

---

## Estructura de carpetas

```
langgraph-poc4-deploy-guardian/
├── main.py                  # Entry point + loop de aprobación humana
├── graph.py                 # Definición del grafo con interrupt_before
├── state.py                 # DeployState TypedDict
├── nodes/
│   ├── __init__.py
│   ├── analyzer_node.py     # Detecta riesgos en el proyecto
│   ├── tester_node.py       # Checklist de tests simulados
│   ├── documenter_node.py   # Genera release notes
│   ├── deployer_node.py     # Simula ejecución del deploy
│   └── reporter_node.py     # Reporte final (éxito o cancelación)
├── prompts/
│   ├── analyzer.txt
│   ├── tester.txt
│   └── documenter.txt
├── outputs/
├── .env.example
├── requirements.txt
└── README.md
```

---

## Cómo se ejecuta

```bash
# Instalar dependencias
pip install langgraph langchain-openai python-dotenv

# Configurar variables de entorno
cp .env.example .env

# Ejecutar
python main.py --proyecto "mi-api-rest" --entorno staging
python main.py --proyecto "mi-api-rest" --entorno production

# Output en: outputs/deploy_report_mi-api-rest.md
```

---

## Variables de entorno

```env
DEEPSEEK_API_KEY=your_deepseek_api_key
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

---

## Formato del output esperado

### Deploy exitoso
```markdown
# Deploy Report: mi-api-rest
**Entorno:** production
**Estado:** ✅ Exitoso
**Fecha:** YYYY-MM-DD HH:MM

## Checkpoints aprobados
- ✅ Análisis de riesgos — aprobado
- ✅ Testing — aprobado
- ✅ Release notes — aprobado

## Riesgos detectados
- Dependencia desactualizada: requests 2.28
- Variable de entorno sin validar: DB_TIMEOUT

## Tests
- Conexión DB: ✅
- Endpoints críticos: ✅
- Variables de entorno: ⚠️

## Release Notes
v1.2.3 — Mejoras de rendimiento en endpoints /users y /orders
```

### Deploy cancelado
```markdown
# Deploy Report: mi-api-rest
**Estado:** ❌ Cancelado
**Motivo:** Rechazado antes del deploy
**Cancelado en:** Checkpoint #3
```

---

## Conceptos LangGraph que se practican

| Concepto | Dónde aparece |
|---|---|
| **interrupt_before** | Pausa antes de tester, documenter y deployer |
| **graph.compile()** | Donde se definen los checkpoints |
| **graph.invoke() en loop** | Retoma el grafo desde donde pausó |
| **Estado persistente** | El estado se mantiene entre cada reanudación |
| **Cancel flow** | Rechazo humano termina el grafo limpiamente |
| **Múltiples interrupts** | 3 puntos de pausa distintos en el mismo grafo |

---

## Diferencia clave vs PoCs anteriores

| | PoC #3 Symptom | PoC #4 Deploy Guardian |
|---|---|---|
| Intervención humana | Ninguna | 3 checkpoints obligatorios |
| Flujo | Automático completo | Pausa y espera en cada etapa crítica |
| Cancel | No existe | Cancelación limpia con reporte |
| invoke() | Una vez | Loop hasta END o cancelación |

---

## Restricciones de scope

- ❌ El deploy no es real — todo simulado
- ❌ No conectar a GitHub, CI/CD ni servicios reales
- ✅ Los 3 interrupts deben funcionar correctamente
- ✅ Cancelación en cualquier punto genera reporte limpio
- ✅ El estado debe persistir correctamente entre reanudaciones

---

## Definition of Done

- [ ] `DeployState` definido con todos los campos
- [ ] `interrupt_before` configurado en los 3 nodos correctos
- [ ] Loop de aprobación humana funciona en `main.py`
- [ ] Rechazo en cualquier checkpoint termina el grafo limpiamente
- [ ] Reporter genera reporte distinto para éxito y cancelación
- [ ] Output guardado en `/outputs`
- [ ] Funciona con `python main.py --proyecto X --entorno Y`

---

## Orden de avance

```
✅ 1 — Graphs + Nodes + Edges    (News Summarizer)
✅ 2 — State Management          (RPG Decision Engine)
✅ 3 — Conditional Edges         (Symptom Classifier)
👉 4 — Human in the Loop         (Deploy Pipeline Guardian) ← estás aquí
⬜ 5 — Multi-agent con LangGraph
```

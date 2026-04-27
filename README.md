# LG-PoC-DeployPipelineGuardian

PoC #4
¿Qué hace?
INPUT: Nombre del proyecto + entorno (staging | production)

GRAFO:
Node 1 — Analyzer    → analiza el código y detecta riesgos
         ⏸ PAUSE     → humano aprueba o cancela
Node 2 — Tester      → corre checklist de tests
         ⏸ PAUSE     → humano revisa resultados
Node 3 — Documenter  → genera release notes automáticas
         ⏸ PAUSE     → humano aprueba el mensaje de deploy
Node 4 — Deployer    → ejecuta el deploy (simulado)
Node 5 — Reporter    → genera reporte final del proceso

OUTPUT: deploy_report_PROYECTO.md

Lo que aprendés de LangGraph
ConceptoDónde apareceInterrupt beforePausa antes de cada etapa críticaHuman approvalEl flujo no continúa sin input humanoResume con contextoEl grafo retoma desde donde pausóMúltiples checkpoints3 puntos de interrupción distintosCancel flowSi el humano rechaza → el grafo termina limpio

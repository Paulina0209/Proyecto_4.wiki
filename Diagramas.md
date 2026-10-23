# Diagramas

Diagramas de arquitectura del copiloto clínico oncológico y de sus tres agentes de IA. Las fuentes editables (`.drawio`, se abren en [diagrams.net](https://app.diagrams.net)) están junto a cada imagen y también en el repositorio, en `docs/diagramas/`.

- [Arquitectura del sistema](#arquitectura-del-sistema)
- [Agentes del copiloto](#agentes-del-copiloto)
  - [Agente 1 · Asistente clínico (RAG)](#agente-1--asistente-clínico-rag)
  - [Agente 2 · Agente de tratamiento](#agente-2--agente-de-tratamiento)
  - [Agente 3 · Agente de actualización de guías](#agente-3--agente-de-actualización-de-guías)

## Arquitectura del sistema

Contenedores y componentes del sistema y los sistemas externos con los que se comunica (notación C4):

- **Usuarios y aplicación web:** oncología, enfermería, admisiones, dirección médica, administración y auditoría usan la interfaz clínica (HTML, CSS y JavaScript), que llama a la API por HTTPS en el puerto 8443.
- **Contenedor `copiloto`** (Docker, FastAPI y Uvicorn): una pasarela web que valida la sesión y los permisos por rol, y enruta a cuatro grupos de componentes: seguridad y cumplimiento, gestión, apoyo a la decisión e inteligencia artificial.
- **Persistencia:** bases SQLite (expediente, pacientes, usuarios, configuración, conversaciones y documentos), el índice vectorial ChromaDB y las guías computables en YAML, todo en volúmenes de Docker.
- **Integraciones:** imágenes diagnósticas (PACS, DICOMweb) y detalle de pacientes desde cBioPortal.
- **Servicios externos de IA:** OpenAI (GPT y embeddings), Anthropic (Claude, para el agente de guías) y Langfuse (trazas de los agentes).
- **Tareas de mantenimiento:** preparación de datos, indexación, agente de guías y scraper de ESMO.

![Diagrama de arquitectura del copiloto](imagenes/diagramas/arquitectura_copiloto.png)

Fuente: [arquitectura_copiloto.drawio](imagenes/diagramas/arquitectura_copiloto.drawio)

## Agentes del copiloto

Grafos de ejecución de los tres agentes de IA del proyecto en una sola vista. La leyenda distingue los nodos deterministas, los nodos con modelo de lenguaje, las herramientas, la intervención humana y las aristas condicionales.

![Agentes del copiloto](imagenes/diagramas/agentes_copiloto.png)

Fuente: [agentes_copiloto.drawio](imagenes/diagramas/agentes_copiloto.drawio)

### Agente 1 · Asistente clínico (RAG)

`asistente/grafo.py` · LangGraph `StateGraph`. Valida la intención, resuelve el paciente y su consentimiento, recupera contexto (ChromaDB y funciones clínicas) y solo responde si el contexto es suficiente; si no, rechaza. Los saludos se responden sin consultar datos. Todo termina guardando el historial.

![Agente 1 · Asistente clínico](imagenes/diagramas/agente_1_asistente.png)

Fuente: [agente_1_asistente.drawio](imagenes/diagramas/agente_1_asistente.drawio)

### Agente 2 · Agente de tratamiento

`tx_clinica/agent.py` · LangChain `create_agent`. El modelo (GPT) llama herramientas. Las de lectura se ejecutan directamente; las de escritura (registrar la decisión de tratamiento, datos clínicos o la conciliación de medicamentos) pasan por `HumanInTheLoop`, que pausa hasta que el oncólogo aprueba o rechaza. El estado se guarda por conversación y las trazas van a Langfuse.

![Agente 2 · Agente de tratamiento](imagenes/diagramas/agente_2_tratamiento.png)

Fuente: [agente_2_tratamiento.drawio](imagenes/diagramas/agente_2_tratamiento.drawio)

### Agente 3 · Agente de actualización de guías

`guidelineUpdate/agent/graph.py` · LangGraph `StateGraph`, se ejecuta fuera de línea (`python -m guidelineUpdate.main`). El scraper detecta guías nuevas de ESMO, las descarga y las compara con las reglas actuales. Claude detecta y clasifica los cambios y redacta en paralelo una propuesta por archivo de reglas (hasta 2 intentos cada una). El resultado queda en `proposed_rules/` pendiente de revisión clínica: nunca se aplica solo. Cada módulo procesado deja una traza en Langfuse.

![Agente 3 · Agente de actualización de guías](imagenes/diagramas/agente_3_guias.png)

Fuente: [agente_3_guias.drawio](imagenes/diagramas/agente_3_guias.drawio)

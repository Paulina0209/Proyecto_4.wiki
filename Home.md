# Proyecto: Copiloto Clínico para Oncología 

## Información general del proyecto 

Número de equipo: Equipo 7 
Nombre del proyecto: Copiloto Clínico para Oncología 
Tipo de proyecto: Sistema de apoyo a la toma de decisiones clínicas basado en inteligencia artificial. 

Integrantes: Natalia Mejía, Paulina Medina y Santiago Toro y Laura Reyes  

Repositorio de GitHub:  https://github.com/Paulina0209/Proyecto_4 

## Caso de uso 

Copiloto clínico inteligente para oncología 

El proyecto propone el desarrollo de una plataforma digital de acompañamiento clínico dirigida principalmente a médicos oncólogos. La solución busca funcionar como un copiloto clínico, es decir, una herramienta que apoye al profesional durante el análisis de cada paciente sin sustituir su conocimiento, razonamiento ni responsabilidad sobre las decisiones médicas. 

El caso de uso surge de identificar que, durante la atención de un paciente oncológico, el médico debe analizar grandes cantidades de información que pueden encontrarse distribuidas entre historias clínicas, resultados de laboratorio, estudios de imágenes, biopsias, biomarcadores, tratamientos anteriores y diferentes fuentes de evidencia científica. Al mismo tiempo, debe mantenerse actualizado frente a guías clínicas, nuevos tratamientos y evidencia científica, todo dentro de un tiempo de consulta. 

La plataforma busca centralizar esta información y presentarla de manera estructurada, permitiendo que el oncólogo comprenda rápidamente la situación del paciente y cuente con apoyo para procesos como el diagnóstico diferencial, la estadificación, la selección de estudios necesarios, la evaluación de alternativas terapéuticas y el seguimiento de la evolución clínica. 

La inteligencia artificial actuaría como una herramienta de apoyo y no como un mecanismo autónomo de decisión. Las recomendaciones generadas por el sistema deberán ser explicables, trazables y respaldadas por evidencia científica, conservando el oncólogo la autoridad sobre la decisión clínica final. 

## Problema identificado 

Durante la etapa inicial del proyecto se analizaron las necesidades y dificultades que enfrenta un oncólogo en su trabajo cotidiano. Se identificó que uno de los principales problemas no es necesariamente la falta de información, sino la fragmentación y el volumen de información clínica y científica que debe analizarse para tomar una decisión. 

La información de un mismo paciente puede estar distribuida en diferentes sistemas y documentos. El médico debe consultar antecedentes, laboratorios, imágenes diagnósticas, reportes de patología, biomarcadores y tratamientos anteriores y, posteriormente, contrastar esta información con guías clínicas y evidencia científica. 

Esta situación genera diferentes dificultades: aumenta el tiempo requerido para preparar y analizar un caso, incrementa la carga administrativa y puede dificultar la identificación oportuna de información relevante. 

Adicionalmente, la oncología es un área en constante evolución. Nuevos medicamentos, biomarcadores, indicaciones terapéuticas y resultados de investigaciones pueden modificar las alternativas disponibles para determinados pacientes. Por ello, el profesional necesita herramientas que le permitan acceder a evidencia actualizada sin abandonar constantemente su flujo de trabajo. 

## Necesidades principales identificadas 

- Centralizar la información clínica del paciente. 

- Reducir el tiempo dedicado a buscar y consolidar información. 

- Identificar información clínica relevante que pueda estar faltando. 

- Facilitar el acceso a evidencia científica y guías clínicas actualizadas. 

- Apoyar el diagnóstico y la estadificación. 

- Apoyar la evaluación de alternativas terapéuticas. 

- Detectar posibles interacciones, contraindicaciones y riesgos. 

- Reducir tareas administrativas repetitivas. 

- Automatizar la generación de resúmenes y documentación clínica. 

- Mantener la trazabilidad de las recomendaciones. 

- Permitir una interacción sencilla mediante lenguaje natural. 

- Mantener al médico como responsable de la decisión clínica. 

## Descripción de la solución propuesta 

La solución propuesta consiste en una plataforma digital que integre diferentes componentes del proceso de atención oncológica dentro de una experiencia centrada en el paciente. 

Al ingresar al expediente de un paciente, el oncólogo podría visualizar de manera consolidada información como antecedentes, diagnóstico, estadio clínico, tratamientos anteriores, resultados relevantes, biomarcadores, alergias y comorbilidades. 

Sobre esta información funcionaría un asistente clínico basado en inteligencia artificial, con el cual el profesional podría interactuar utilizando lenguaje natural. El sistema podría analizar el contexto disponible, identificar información faltante y presentar información relevante para apoyar el razonamiento clínico. 

Por ejemplo, ante un caso determinado, la plataforma podría ayudar a identificar qué información adicional se requiere para completar una estadificación, mostrar alternativas terapéuticas contempladas en las guías seleccionadas o advertir sobre posibles contraindicaciones. 

Un principio fundamental del sistema será la explicabilidad. La plataforma no debería limitarse a indicar una recomendación, sino presentar su fundamento, las fuentes utilizadas y, cuando corresponda, el nivel de evidencia disponible. 

Además, se contempla la automatización de actividades administrativas, como la elaboración de resúmenes y notas clínicas, buscando que el oncólogo pueda dedicar una mayor proporción del tiempo de consulta al paciente y al razonamiento clínico. 

## Product Goal 

Desarrollar un copiloto clínico inteligente para oncología que optimice el flujo de trabajo del oncólogo mediante la centralización de la información clínica del paciente, la reducción de la carga administrativa y el apoyo al diagnóstico, estadificación, selección de tratamientos y seguimiento, proporcionando información y recomendaciones explicables, auditables y respaldadas por evidencia científica y guías clínicas actualizadas, mientras se preserva la autonomía del médico y su responsabilidad sobre la decisión clínica final. 

## Usuarios del sistema 

### Usuario principal: oncólogo 

El usuario principal es el médico oncólogo encargado de analizar la información del paciente y tomar decisiones relacionadas con diagnóstico, estadificación, tratamiento y seguimiento. 

El sistema debe adaptarse a un entorno en el que el tiempo disponible es limitado. Por esta razón, la interfaz debe priorizar información relevante, reducir la navegación innecesaria y evitar obligar al profesional a ingresar nuevamente datos que ya existen. 

## Observaciones recibidas (Primer sprint)

Durante la revisión del proyecto se consideró que la estructura general del backlog se encontraba correctamente planteada. Sin embargo, se identificaron oportunidades de mejora relacionadas principalmente con la estimación de complejidad y la definición del MVP. 

### Se recomendó: 

1. Revisar las historias estimadas con valores altos dentro de la escala Fibonacci, especialmente aquellas valoradas en 13 Story Points, con el fin de determinar si contienen un alcance demasiado amplio. 

2. Subdividir las historias de alta complejidad cuando sea posible obtener historias más pequeñas, independientes y manejables. 

3. Revisar la clasificación de las historias pertenecientes al MVP, garantizando que únicamente se incluyan aquellas necesarias para validar la propuesta de valor de la primera versión. 

4. Mantener una adecuada organización y priorización del backlog para facilitar la posterior planeación de los sprints. 
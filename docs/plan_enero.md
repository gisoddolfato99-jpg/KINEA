# Plan de trabajo - Enero 2027 (KINEA)

Objetivo del mes: entregar un MVP funcional de principio a fin usando únicamente datos ficticios o de prueba, donde el fisioterapeuta asigna un ejercicio en KINEA Profesional, el paciente lo graba en KINEA Paciente, KINEA CORE analiza el movimiento y el fisioterapeuta revisa el resultado para tomar la decisión clínica final.

Principios transversales:
- Límites clínicos: el sistema no emite diagnósticos automáticos ni instrucciones clínicas autónomas; el fisioterapeuta siempre toma la decisión final y KINEA Paciente solo muestra actividades asignadas por el profesional.
- Datos y seguridad: uso exclusivo de datos ficticios o de prueba; prohibido subir videos de personas reales, datos de pacientes, contraseñas o claves al repositorio.
- Stack tecnológico: los lenguajes, frameworks y base de datos se acuerdan en la Semana 1 antes de fijar dependencias definitivas.

---

## Semana 1: 4 al 10 de enero

**Objetivo general del equipo:** Definir el stack tecnológico, los contratos de datos entre módulos y dejar operativos el repositorio y los entornos base para construir el MVP.

**Objetivos por persona:**
- **Harold (Backend):** Definir el modelo de datos mínimo (perfiles ficticios, actividades asignadas, sesiones y resultados) y exponer los contratos de interfaz iniciales para conectar KINEA ACCESS y KINEA CORE.
- **Amanda (Frontend):** Diseñar y validar los flujos navegables básicos de KINEA Profesional (asignar actividad) y KINEA Paciente (ver y grabar actividad asignada) sin gráficos complejos ni diagnósticos automáticos.
- **Diego (IA y datos):** Definir el conjunto de datos de prueba ficticios y el formato de entrada/salida de KINEA CORE para el seguimiento articular, ángulos básicos e indicadores preliminares de CAFRM.
- **Yuming (DevOps):**
  - Estructurar el repositorio con una estrategia de ramas clara (rama principal protegida, ramas de integración y ramas por funcionalidad) para evitar conflictos entre backend, frontend e IA.
  - Definir la plantilla de variables de entorno y la política de manejo de claves fuera del repositorio, explicando al equipo cómo separar configuración local y compartida.
  - Preparar entornos de desarrollo y pruebas reproducibles para que todo el equipo ejecute el proyecto de la misma forma desde el primer día.

**Qué necesita recibir Yuming y qué entrega:**
- **Recibe de Harold, Amanda y Diego:** La decisión conjunta de lenguajes, frameworks, base de datos y requisitos mínimos de ejecución/pruebas de cada módulo.
- **Entrega a Harold, Amanda y Diego:** Repositorio estructurado con reglas de ramas, guía de entorno reproducible y plantilla segura de variables de entorno.

**Dependencias:** Harold necesita el formato de salida de Diego para cerrar contratos de datos, Amanda necesita los contratos de Harold para alinear vistas, y Yuming necesita las decisiones técnicas de los tres para configurar el repositorio y los entornos.

---

## Semana 2: 11 al 17 de enero

**Objetivo general del equipo:** Lograr que cada componente funcione de forma aislada con datos ficticios: asignación en backend, grabación en KINEA Paciente y análisis biomecánico básico en CORE, respaldados por integración continua.

**Objetivos por persona:**
- **Harold (Backend):** Implementar la gestión de pacientes ficticios, la asignación de actividades por el fisioterapeuta y la recepción de sesiones grabadas listas para enviarse a análisis.
- **Amanda (Frontend):** Construir las pantallas funcionales de KINEA Profesional para asignar ejercicios y de KINEA Paciente para mostrar únicamente las actividades asignadas y capturar el video de prueba.
- **Diego (IA y datos):** Implementar el procesamiento base de KINEA CORE sobre videos de prueba para identificar articulaciones, calcular métricas biomecánicas esenciales y detectar patrones compensatorios preliminares con CAFRM.
- **Yuming (DevOps):**
  - Configurar el flujo de integración continua (CI) para ejecutar verificaciones automáticas en cada cambio antes de integrarlo a la rama principal, reduciendo errores de integración temprana.
  - Levantar un entorno de pruebas compartido (staging) donde puedan convivir backend, frontend y el servicio de análisis con datos ficticios.
  - Centralizar el manejo de variables de entorno y secretos en el entorno compartido sin exponer credenciales en el código.

**Qué necesita recibir Yuming y qué entrega:**
- **Recibe de Harold, Amanda y Diego:** Comandos estándar de instalación, ejecución y prueba de cada módulo, además de la lista de variables de entorno requeridas.
- **Entrega a Harold, Amanda y Diego:** Pipeline de CI activo en el repositorio y entorno de pruebas compartido accesible para validar integraciones.

**Dependencias:** Amanda depende de los endpoints iniciales de Harold para conectar asignación y envío de video; Diego depende de los requisitos de entrada definidos con Harold; Yuming depende de los comandos y variables de los tres para automatizar CI y staging.

---

## Semana 3: 18 al 24 de enero

**Objetivo general del equipo:** Integrar el flujo completo de principio a fin en el entorno de pruebas: el fisioterapeuta asigna, el paciente graba, CORE analiza y el fisioterapeuta revisa el informe en KINEA Profesional.

**Objetivos por persona:**
- **Harold (Backend):** Conectar el flujo completo entre KINEA ACCESS y KINEA CORE, almacenando resultados de análisis, calidad de datos e historial básico por sesión para consulta profesional.
- **Amanda (Frontend):** Integrar en KINEA Paciente la retroalimentación sencilla de posición/seguimiento y en KINEA Profesional la vista de revisión de resultados e historial básico, manteniendo la decisión final en el profesional.
- **Diego (IA y datos):** Ajustar la generación del informe biomecánico de CORE y las comparaciones básicas entre sesiones de prueba, asegurando salidas interpretables para el fisioterapeuta y sin lenguaje diagnóstico.
- **Yuming (DevOps):**
  - Completar el despliegue continuo hacia el entorno de pruebas para que los cambios aprobados de los tres módulos se publiquen de forma predecible.
  - Implementar registros centralizados y monitoreo básico de salud y errores en los servicios para detectar fallos durante la integración completa.
  - Configurar copias de seguridad automáticas de la base de datos y del almacenamiento de pruebas para evitar pérdida de datos ficticios o configuraciones.

**Qué necesita recibir Yuming y qué entrega:**
- **Recibe de Harold y Diego:** Puntos de verificación de estado y formato de registros relevantes para diagnosticar fallos entre backend y CORE.
- **Recibe de Amanda:** Confirmación de rutas y configuraciones de entorno necesarias para servir la interfaz conectada al backend en staging.
- **Entrega a Harold, Amanda y Diego:** Despliegue continuo operativo, consulta de registros y respaldo automático del entorno de pruebas.

**Dependencias:** Harold y Diego dependen mutuamente para estabilizar el intercambio entre backend y CORE; Amanda depende del backend integrado de Harold para mostrar informes reales de prueba; Yuming depende de los puntos de verificación de Harold y Diego para activar monitoreo y alertas básicas.

---

## Semana 4: 25 al 31 de enero

**Objetivo general del equipo:** Validar la estabilidad, seguridad y límites clínicos del MVP completo de principio a fin con casos de prueba ficticios y dejarlo listo para demostración controlada.

**Objetivos por persona:**
- **Harold (Backend):** Verificar la consistencia de datos en todo el ciclo de telerrehabilitación, el control de acceso entre rol profesional y rol paciente, y el cumplimiento de límites clínicos en las respuestas del sistema.
- **Amanda (Frontend):** Validar la usabilidad del flujo completo en dispositivos convencionales (teléfono y computadora de prueba), confirmando que KINEA Paciente sea simple y KINEA Profesional permita decidir sobre el plan.
- **Diego (IA y datos):** Validar la estabilidad del análisis de CORE y CAFRM frente a distintos escenarios de prueba ficticios (iluminación, encuadre y calidad de seguimiento), documentando limitaciones conocidas.
- **Yuming (DevOps):**
  - Ejecutar la verificación final de seguridad del repositorio y entornos (confirmar ausencia de claves, datos reales o videos de personas) y probar la restauración de una copia de seguridad.
  - Estabilizar el entorno de demostración con monitoreo activo, registros accesibles y procedimiento claro de despliegue y reversión ante fallos.
  - Documentar la operación mínima del entorno (cómo desplegar, revisar registros y restaurar respaldos) para el cierre de enero.

**Qué necesita recibir Yuming y qué entrega:**
- **Recibe de Harold, Amanda y Diego:** Confirmación de cierre de cambios del MVP, lista de casos de prueba finales y confirmación de que no existen archivos sensibles en sus ramas.
- **Entrega a Harold, Amanda y Diego:** Entorno de demostración estable, verificación de respaldos y auditoría básica de seguridad y operación lista para la demo.

**Dependencias:** Todo el equipo depende de la congelación de cambios de cada módulo para validar el flujo completo sin regresiones, y Yuming depende de esa estabilidad para certificar el entorno de demostración y la prueba de restauración.


---

## Lo que queda para después de enero

Las siguientes capacidades descritas en `Kinea_Final_ES.docx` quedan fuera del alcance de enero de 2027 para proteger la entrega de un MVP funcional y seguro:

1. **KINEA NEURO (prioridad posterior):** El simulador de neuronas y vías de señales del cerebro dirigido a médicos e investigadores para explorar vías de respaldo tras un ACV no entra en enero. Requiere modelado especializado, validación científica y una interfaz independiente restringida que no aporta al flujo clínico mínimo de telerrehabilitación del MVP, además de exigir controles estrictos para garantizar que nunca emita diagnósticos ni instrucciones.
2. **Modo sin conexión (offline) y procesamiento local completo:** En enero se prioriza el flujo conectado de extremo a extremo; el procesamiento 100 % local en dispositivos de gama baja y la sincronización diferida para comunidades sin conectividad quedan para una fase siguiente.
3. **Videoconsultas y mensajería clínica avanzada:** La programación y ejecución de videollamadas integradas desde KINEA Profesional quedan para después; en el MVP solo se contempla la revisión asíncrona de sesiones y resultados.
4. **Monitoreo longitudinal avanzado y modelos CAFRM ampliados:** En enero se cubre la comparación básica entre sesiones de prueba; la caracterización profunda de múltiples movimientos compensatorios, cohortes amplias y reportes longitudinales avanzados requieren más datos de validación e iteraciones posteriores.
5. **Despliegue productivo con pacientes reales y programas subsidiados:** El paso a producción con datos reales exige cumplimiento normativo, validación clínica formal, acuerdos institucionales y endurecimiento de infraestructura fuera del alcance de un mes inicial.


# 🏠 Caso de Estudio: Automatización de Búsqueda Inmobiliaria Dinámica (IA-Driven)

### 🛡️ Nota de Privacidad y Entorno de Producción
> Esta automatización ha sido diseñada e implementada de forma personalizada para el negocio de un familiar, encontrándose actualmente en **fase de producción activa**. Debido a que el flujo maneja información privada, credenciales de acceso directo y datos de clientes reales vinculados a una actividad económica familiar, **no se proporciona el archivo de exportación (.json)**. El propósito de este Case Study es ilustrar la capacidad de diseño arquitectónico, el manejo de lógica de "fallback" y la integración con backends personalizados mediante documentación técnica anonimizada.

---

## 🎯 El Problema
El proceso de búsqueda de propiedades durante una llamada con un agente de IA requería una lógica flexible que pudiese adaptarse a la información parcial proporcionada por el cliente. El sistema debía ser capaz de identificar inmuebles sin importar si el usuario facilitaba una referencia exacta, un presupuesto o simplemente una ubicación preferida.

## 💡 La Arquitectura de la Solución
Se ha desarrollado un motor de búsqueda con lógica de "cascada" en **n8n** que garantiza que ninguna consulta se quede sin respuesta, optimizando la conversión de leads interesados.

### 🏗️ Fases del Flujo:
1. **Captura de Intención:** Recepción vía Webhook de los datos extraídos por el agente de IA tras la llamada.
2. **Filtro de Relevancia:** El flujo evalúa una variable booleana enviada por la IA para determinar si la consulta cumple con los requisitos mínimos para ser registrada y procesada por el sistema.
3. **Motor de Búsqueda Dinámico (Fallback Logic):** El sistema prioriza la información disponible en el siguiente orden:
    * **Prioridad 1:** Búsqueda por **Número de Referencia** único.
    * **Prioridad 2 (Fallback):** Búsqueda por **Rango de Precio** aproximado.
    * **Prioridad 3 (Fallback):** Búsqueda por **Ubicación** geográfica.
4. **Gestión de Resultados:** * **Éxito en la búsqueda:** Si se localizan propiedades coincidentes en el CRM, el sistema empaqueta los datos y los envía a un **script PHP personalizado**. Este backend se encarga de generar y enviar un correo automático al cliente con las fichas de los inmuebles.
    * **Sin coincidencias:** Si no se encuentra nada, el flujo notifica a un segundo endpoint de PHP que activa una alerta inmediata a un agente humano para una gestión manual.

## 🛠️ Stack Tecnológico
* **Orquestación:** n8n.
* **Backend:** PHP (Custom Scripts para envío de email y gestión de lógica).
* **CRM:** Integración con API Inmobiliaria.
* **Lógica:** Fallback Routing, Data Normalization, Webhooks.
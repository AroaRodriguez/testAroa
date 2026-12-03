---
icon: user-robot
---

# Fase RAG AI 1 y 2

### Fase 1 · Preparar SAP BTP y SAP HANA Cloud

1. **Crear la subcuenta del proyecto.** Desde la cuenta global acordada, crear la subcuenta y habilitar Cloud Foundry. Identificar la organización y el _space_ donde se aprovisionarán los servicios.
2. **Asignar los planes de servicio.** En la cuenta global, revisar **Entitlements → Service Assignments**. En la subcuenta, asignar los planes de **SAP AI Core Extended**, **SAP AI Launchpad Standard**, **SAP HANA Cloud** y **SAP HANA Schemas & HDI Containers (`hdi-shared`)**. Si se utiliza un _Booster_, comprobar qué planes ha asignado a la subcuenta. [SAP Help Portal](https://help.sap.com/docs/btp/sap-business-technology-platform/c8248745dde24afb91479361de336111.html?utm_source=chatgpt.com)
3. **Crear la instancia de SAP HANA Cloud.** Desde **SAP HANA Cloud Central**, crear la base de datos con la configuración aprobada para la PoC. Si se parte de un JSON, utilizar la plantilla del proyecto. Configurar la asociación de la base de datos con el _space_ de Cloud Foundry y verificar que la instancia está disponible. [SAP Help Portal](https://help.sap.com/docs/HANA_CLOUD/sap-hana-cloud-administration-guide/create-sap-hana-database-instance-using-sap-hana-cloud-central?locale=en-US\&utm_source=chatgpt.com)
4. **Crear el contenedor HDI.** En el _space_ del proyecto, crear una instancia de **SAP HANA Schemas & HDI Containers** con el plan **`hdi-shared`**. Utilizar `{}` si la configuración no requiere parámetros adicionales. Si hay varias bases HANA asociadas al mismo _space_, indicar la base de destino mediante `database_id`. Ante un error de acceso, comprobar la pertenencia a la organización y el rol del usuario en el _space_.

<figure><img src="../../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

### Fase 2 · Configurar el entorno de IA

1. **Aprovisionar SAP AI Core y SAP AI Launchpad.** Crear la instancia de **SAP AI Core** con el plan **Extended** y activar la suscripción de **SAP AI Launchpad** con el plan **Standard**. Si se utiliza un _Booster_, verificar en **Instances and Subscriptions** que ambos recursos están disponibles. [help.sap.com](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/c7244c6a7e3b4ffc928a2564c216e7c7.html?utm_source=chatgpt.com)
2. **Conectar SAP AI Launchpad con SAP AI Core.** En **AI Launchpad → Workspaces → Add**, añadir la conexión mediante la _service key_ de AI Core. Seleccionar el _resource group_ del proyecto y comprobar que la conexión da acceso al entorno esperado. [SAP Help Portal](https://help.sap.com/docs/AI_LAUNCHPAD/cdafa069e3834fd398b1507245be0844/71dfe2cab0e94cf5bec9d707140ea0d1.html?utm_source=chatgpt.com)
3. **Documentar y validar los modelos.** Registrar el nombre y la versión del **modelo de chat** y del **modelo de embeddings**, junto con el _resource group_ y la configuración de orquestación utilizada. Ejecutar una consulta breve con el modelo de chat y generar un embedding de prueba. Guardar la evidencia de ambas comprobaciones.



<figure><img src="../../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>


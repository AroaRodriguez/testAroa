---
icon: user-robot
---

# Fase RAG AI 3

La **fase 3** empieza por **3.1, preparar SharePoint**, y por una decisión que conviene resolver ya con HFL: **¿el RAG puede usar el repositorio gestionado por SAP AI Core o los vectores deben quedar en la instancia de HANA Cloud que habéis aprovisionado?** El pipeline nativo genera embeddings y los almacena en el **HANA Vector Store de Document Grounding**. La API documentada para SharePoint no ofrece un parámetro para seleccionar vuestra instancia de HANA Cloud como destino. Esa decisión cambia cómo ejecutáis las tarjetas **3.2 a 3.5**. [GitHub](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/data-management-apis-ba55285.md?utm_source=chatgpt.com)

### 3.1 · Preparar SharePoint y registrar la aplicación — HFL IT

1. **Preparar el sitio piloto** y colocar los 20 documentos en una carpeta de la **biblioteca de documentos predeterminada**. Inventariad nombre, formato, enlace y audiencia autorizada. Para la primera prueba, usad dos o tres PDF, DOCX o TXT que contengan información fácil de verificar. El conector permite limitar la ingesta a una carpeta de esa biblioteca. [help.sap.com](https://help.sap.com/doc/5945759df2d34b69b681c53bb2dd7b9f/CLOUD/en-US/038a6194f65c4ef68885f6f16360dbc4.pdf?utm_source=chatgpt.com#page=94)
2. En **Microsoft Entra admin center → App registrations → New registration**, registrar una aplicación en el tenant de HFL. En **API permissions → Add a permission → Microsoft Graph → Application permissions**, añadir **`Sites.Selected`** y conceder el consentimiento de administrador. [Microsoft Learn](https://learn.microsoft.com/en-us/graph/auth-register-app-v2?utm_source=chatgpt.com)
3. Conceder a esa aplicación el rol **`read` sobre el sitio piloto**. Es un paso adicional al consentimiento de Entra. HFL IT debe facilitaros el **Tenant ID**, el **Client ID**, la **URL del sitio**, el **Site ID** si lo han obtenido y la **ruta de la carpeta**. El _client secret_ se entrega por el canal seguro acordado. [Microsoft Learn](https://learn.microsoft.com/graph/permissions-selected-overview?utm_source=chatgpt.com)

**Cierre:** con las credenciales de la aplicación, podéis listar la carpeta y leer un fichero de prueba. Comprobad también que la aplicación carece de acceso a un sitio de control fuera del alcance. [Microsoft Learn](https://learn.microsoft.com/graph/permissions-selected-overview?utm_source=chatgpt.com)

### 3.2 · Configurar el acceso OAuth 2.0 — uDefine

**Si vais por Document Grounding nativo**, en **AI Launchpad → SAP AI Core Administration** seleccionad o cread un **Resource Group** con _Document Grounding_ habilitado. Después, en **Generic Secrets → Add**, elegid **Microsoft SharePoint**, configurad `OAuth2ClientCredentials` con los datos de Entra y guardad el secreto en ese grupo. Podéis llamarlo `hfl-sharepoint-grounding`. **Ese es el nombre que utilizará la API en `configuration.destination`.** En esta variante, actualizaría la tarjeta 3.2 para que su entregable sea el **Generic Secret de AI Core**. [help.sap.com](https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/create-resource-group-for-ai-data-management?locale=en-US\&state=PRODUCTION\&version=CLOUD\&utm_source=chatgpt.com)

**Si una aplicación propia en BTP va a leer SharePoint**, configurad la Destination de la tarjeta en **Subaccount → Connectivity → Destinations**. Usad estos valores para Microsoft Graph y probad una lectura real de la carpeta desde el componente que consumirá la Destination. [SAP Help Portal](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/oauth-client-credentials-authentication?locale=en\&utm_source=chatgpt.com)

| Campo                     | Valor                                                             |
| ------------------------- | ----------------------------------------------------------------- |
| Name                      | `HFL_SHAREPOINT_GRAPH`                                            |
| Type / Proxy Type         | `HTTP` / `Internet`                                               |
| URL                       | `https://graph.microsoft.com`                                     |
| Authentication            | `OAuth2ClientCredentials`                                         |
| Client ID / Client Secret | Credenciales de la aplicación Entra                               |
| Token Service URL         | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |
| Token Service URL Type    | `Dedicated`                                                       |
| Scope                     | `https://graph.microsoft.com/.default`                            |

**Cierre:** Generic Secret disponible en el _resource group_ del piloto, o Destination validada con una llamada a Graph si el consumidor será una aplicación propia.

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

### 3.3 · Crear el pipeline mediante la API de AI Core — uDefine

Para la vía nativa, utilizad la **URL de la API de AI Core** y un **token de AI Core** obtenido con las credenciales de su _service key_. Enviad `Authorization: Bearer <TOKEN_AI_CORE>`, `AI-Resource-Group: <RESOURCE_GROUP>` y `Content-Type: application/json`. En el ejemplo, la carpeta `RAG-Piloto` está dentro de la biblioteca predeterminada. [SAP Developer Center](https://developers.sap.com/tutorials/ai-core-orchestration-grounding-v2/?utm_source=chatgpt.com)

```
POST <AI_API_URL>/v2/lm/document-grounding/pipelines
```

```
{
  "type": "MSSharePoint",
  "configuration": {
    "destination": "hfl-sharepoint-grounding",
    "sharePoint": {
      "site": {
        "name": "<NOMBRE_DEL_SITIO>",
        "includePaths": ["/RAG-Piloto"]
      }
    }
  }
}
```

**Cierre:** guardad el `pipelineId` devuelto y consultad `GET /v2/lm/document-grounding/pipelines/<PIPELINE_ID>/status` con el mismo _resource group_. El ID acredita que el pipeline se creó. La siguiente tarjeta valida que procesó los documentos. [SAP Developer Center](https://developers.sap.com/tutorials/ai-core-orchestration-grounding-v2/?utm_source=chatgpt.com)

### 3.4 · Ejecutar la ingesta y validar metadatos y permisos — uDefine

1. En **AI Launchpad → Generative AI Hub → Grounding Management**, abrid el repositorio y revisad **History** y **Documents**. Si necesitáis relanzar el procesamiento completo, usad `POST /v2/lm/document-grounding/pipelines/trigger` con `pipelineId` y `metadataOnly: false`. El pipeline nativo se encarga de la extracción, la fragmentación y los embeddings. [help.sap.com](https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/0ee0f52c4a824cd1b2950fb349fadbc5.html?utm_source=chatgpt.com)
2. **Validar metadatos.** Recuperad un fragmento y comprobad si devuelve el documento y la referencia de origen que necesitáis. Si HFL exige **metadatos personalizados** en el índice, SAP documenta un **Metadata API Server** y especifica que `metadata` e `includePaths` no se pueden combinar en el mismo payload de SharePoint. Para esa variante, usaría un sitio dedicado que contenga solo el corpus aprobado. [SAP Help Portal](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-pipeline-with-microsoft-sharepoint-4b8d58ce4f6a40f0a1cafe9b63ddd38b?q=SAP+AI+Hub\&utm_source=chatgpt.com)
3. **Validar permisos en la consulta.** La aplicación Entra controla qué puede **leer el pipeline**. Si hay permisos distintos por fichero, probad con dos usuarios, uno autorizado y otro sin acceso al mismo documento, y comprobad que el segundo no recupera sus fragmentos ni su contenido en la respuesta. Si esa separación todavía no está verificada, limitad el piloto a documentos con una audiencia común. [Microsoft Learn](https://learn.microsoft.com/graph/permissions-selected-overview?utm_source=chatgpt.com)

**Cierre:** tras la prueba inicial, procesad los **20 documentos**, conciliad el listado con SharePoint y registrad cualquier fallo. Guardad una recuperación correcta con su fuente y, si el alcance exige permisos por documento, la prueba con el usuario sin acceso.

### 3.5 · Verificar el almacenamiento vectorial y obtener el identificador — uDefine

| Si HFL requiere…                                        | Qué hacer y qué evidencia guardar                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Repositorio nativo de Document Grounding**            | En el mismo _resource group_, llamad a `GET /v2/lm/document-grounding/retrieval/dataRepositories`. Identificad el repositorio del piloto, guardad su **Repository ID** y probad `POST /v2/lm/document-grounding/retrieval/search` filtrando por ese ID. Cerrad la tarjeta con el ID y un resultado que recupere el fragmento esperado. [SAP Help Portal](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/retrieve-list-of-all-data-repositories-2ce9848a6d824f5d8aa2766678594825?utm_source=chatgpt.com)            |
| **Vectores en la instancia de HANA Cloud del proyecto** | Implementad un flujo propio, por ejemplo con **CAP**, que lea SharePoint mediante la Destination, extraiga y fragmente los documentos, genere embeddings y guarde fragmentos, vectores y metadatos en HANA. Buscad con `COSINE_SIMILARITY` usando el mismo modelo de embeddings para documentos y consultas, y aplicad los permisos antes de enviar fragmentos al LLM. La evidencia de cierre es una **consulta vectorial en vuestra instancia** con un resultado trazable. El identificador de ese corpus lo define la aplicación. |

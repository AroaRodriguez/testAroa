---
icon: user-robot
---

# Fase RAG AI 3

La **fase 3** empieza por **3.1, preparar SharePoint**, y por una decisión que conviene resolver ya con HFL: **¿el RAG puede usar el repositorio gestionado por SAP AI Core o los vectores deben quedar en la instancia de HANA Cloud que habéis aprovisionado?** El pipeline nativo genera embeddings y los almacena en el **HANA Vector Store de Document Grounding**. La API documentada para SharePoint no ofrece un parámetro para seleccionar vuestra instancia de HANA Cloud como destino. Esa decisión cambia cómo ejecutáis las tarjetas **3.2 a 3.5**. [GitHub](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/data-management-apis-ba55285.md?utm_source=chatgpt.com)

### 3.1 · Preparar el origen documental y registrar la aplicación

uDefine y HFL IT

El piloto interno se preparó en el OneDrive corporativo de uDefine. Microsoft Graph confirmó la asignación del rol read a la aplicación SAP-AI-Core-RAG-Piloto sobre la carpeta RAG-Piloto. La lectura con el token de aplicación y la conexión desde SAP BTP se comprobarán en la fase 3.2.

1\. Preparar los documentos del piloto

Abrir OneDrive → Mis archivos con la cuenta corporativa propietaria de la carpeta.

En la biblioteca de OneDrive, abrir Documentos → RAG-Piloto. La URL de la vista web identificó la ruta de servidor con el sufijo /Documents/Documentos/RAG-Piloto. En la API de la unidad, la ruta relativa es /Documentos/RAG-Piloto.

Subir los tres archivos de Piloto\_RAG\_uDefine.zip. Guardar la guía de evaluación aparte para comprobar después las respuestas del modelo.

| Archivo                   | Contenido          |
| ------------------------- | ------------------ |
| 01\_VS\_Code\_uDefine.txt | Visual Studio Code |
| 02\_Git\_uDefine.txt      | Git                |
| 03\_GitHub\_uDefine.txt   | GitHub             |

2\. Registrar la aplicación en Microsoft Entra

Entrar en Microsoft Entra → Registros de aplicaciones → Nuevo registro con el directorio uDefine S.L. seleccionado.

<figure><img src="../../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

Escribir SAP-AI-Core-RAG-Piloto como nombre y seleccionar Solo inquilino único · uDefine S.L.

Dejar vacíos URI de redirección y Service management reference. Pulsar Registrar.

En Información general, guardar el Id. de aplicación (cliente) y el Id. de directorio (inquilino) para la conexión posterior. [Microsoft Learn · Registrar una aplicación](https://learn.microsoft.com/en-us/graph/auth-register-app-v2)

![](<../../.gitbook/assets/Pasted image 2026-12-03 16.27.19.bin>)

3\. Conceder el permiso de aplicación en Entra

Abrir Permisos de API → Agregar un permiso → Microsoft Graph → Permisos de aplicación.

Buscar Sites.Selected, seleccionarlo y pulsar Agregar permisos.

Un administrador de uDefine concede el consentimiento. En Permisos configurados, comprobar que Sites.Selected figura como Aplicación y Concedido para uDefine.

El consentimiento habilita la aplicación para recibir permisos sobre recursos concretos. La asignación efectiva de read se hace en Microsoft Graph sobre RAG-Piloto. [Microsoft Learn · Permisos Selected](https://learn.microsoft.com/en-us/graph/permissions-selected-overview)

![](<../../.gitbook/assets/Pasted image 2026-12-03 16.27.23.bin>)

4\. Obtener el ID de la carpeta y el ID de OneDrive

Abrir RAG-Piloto en OneDrive y comprobar la ruta en el parámetro id de la URL. La carpeta incluye un nivel intermedio Documentos.

En el mismo navegador y con la sesión de OneDrive abierta, abrir la siguiente URL. Sustituir \<HOST\_ONEDRIVE> y \<SITIO\_PERSONAL> por el dominio y el segmento personal de la URL corporativa.

https://\<HOST\_ONEDRIVE>/personal/\<SITIO\_PERSONAL>/\_api/v2.0/drive/root:/Documentos/RAG-Piloto?$select=id,name,parentReference

En el JSON, comprobar que name sea RAG-Piloto. Guardar id como FOLDER\_ID y parentReference.driveId como DRIVE\_ID.

Las consultas iniciales por nombre y a la raíz en Graph Explorer devolvieron itemNotFound. La consulta del enlace compartido mediante /shares/ devolvió accessDenied. La consulta directa anterior, con la ruta real y la sesión ya abierta, devolvió los identificadores de la carpeta. [Microsoft Learn · API directa de OneDrive para la Empresa](https://learn.microsoft.com/en-us/onedrive/developer/rest-api/concepts/direct-endpoint-differences)

5\. Asignar solo lectura a la aplicación en RAG-Piloto

Abrir [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer), iniciar sesión en uDefine y seleccionar POST.

Pegar la URL siguiente con los ID obtenidos en el paso anterior.

POST https://graph.microsoft.com/v1.0/drives/\<DRIVE\_ID>/items/\<FOLDER\_ID>/permissions\
Content-Type: application/json

<figure><img src="../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

En Request Body, pegar este JSON y sustituir \<CLIENT\_ID> por el Id. de aplicación (cliente) de Entra. Pulsar Run query.

```json
{
"grantedToV2": {
"application": {
"id": "<CLIENT_ID>"
}
},
"roles": ["read"]
}
```

Si aparece 403 Access denied, abrir Modify Permissions → Open the permissions panel, buscar Files.ReadWrite y pulsar Consent en la fila que termina exactamente en Files.ReadWrite. En el piloto, tras concederlo a Graph Explorer, se repitió el mismo POST. La cuenta también debe poder administrar los permisos de la carpeta. Si el tenant solicita la aprobación del administrador o el error persiste, IT debe ejecutar la misma petición con una cuenta autorizada. [Microsoft Learn · Crear un permiso sobre un driveItem](https://learn.microsoft.com/en-us/graph/api/driveitem-post-permissions?view=graph-rest-1.0)

Comprobar que la respuesta sea 201 Created y que devuelva roles: \["read"] y el Client ID esperado. Ese fue el resultado observado en el piloto de uDefine.

![](<../../.gitbook/assets/Pasted image 2026-12-03 16.27.24.bin>)

El POST crea un permiso sobre la carpeta. Files.ReadWrite autoriza a Graph Explorer a realizar la operación con la sesión de usuario. La aplicación de SAP recibe read sobre RAG-Piloto. La asignación directa crea permisos propios en la carpeta y rompe su herencia de permisos. [Microsoft Learn · Roles e herencia](https://learn.microsoft.com/en-us/graph/permissions-selected-overview)

<figure><img src="../../.gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

6\. Datos para continuar en SAP BTP

| Dato               | Qué conservar                                                                         |
| ------------------ | ------------------------------------------------------------------------------------- |
| Tenant ID          | Id. de directorio de uDefine                                                          |
| Client ID          | Id. de aplicación de SAP-AI-Core-RAG-Piloto                                           |
| Drive ID           | ID de OneDrive devuelto en parentReference.driveId                                    |
| Folder ID          | ID de RAG-Piloto devuelto en id                                                       |
| Ruta de la carpeta | /Documentos/RAG-Piloto desde la raíz de la unidad                                     |
| Client secret      | Crear en Entra al preparar el destino y guardar su valor en el campo protegido de BTP |

Resultado de esta fase. Quedaron preparados los tres documentos, registrada la aplicación, concedido el consentimiento de Sites.Selected y creado el rol read sobre RAG-Piloto. En la fase 3.2 se configurará el destino ONEDRIVE\_RAG de tipo OAuth2ClientCredentials hacia Microsoft Graph y se probará, con el token de la aplicación, que se pueden listar los tres TXT y descargar uno. Esta prueba valida la lectura vía Graph desde BTP. La ingesta en SAP AI Core se valida después. [SAP Help · OAuth Client Credentials Authentication](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/oauth-client-credentials-authentication)



#### 3.2 · Configurar el acceso OAuth 2.0 — uDefine

Para el piloto se ha configurado **Document Grounding nativo de SAP AI Core** con los tres TXT de la carpeta `RAG-Piloto` del OneDrive corporativo de uDefine. En este flujo, el entregable de la tarjeta 3.2 es el **secreto genérico de AI Core**, guardado desde SAP AI Launchpad. [SAP Help · Secretos genéricos para Microsoft SharePoint](https://help.sap.com/docs/sap-ai-core/generative-ai/grounding-generic-secrets-for-microsoft-sharepoint?utm_source=chatgpt.com)

1. En **AI Launchpad → Administración de SAP AI Core → Secretos genéricos**, pulsar **Añadir**.
2. Seleccionar **Grupo de recursos** como alcance y elegir el grupo del piloto. En la configuración mostrada se seleccionó `hfl-rag-prod`. El repositorio de documentos se creará en ese mismo grupo, con **Document Grounding** habilitado. [SAP Help · Crear un grupo de recursos](https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/create-resource-group-for-ai-data-management)
3. Elegir **Microsoft SharePoint** como tipo de repositorio, activar **Grounding de documentos** y completar los campos con las credenciales de `SAP-AI-Core-RAG-Piloto`, la aplicación registrada en Microsoft Entra en la fase 3.1. [SAP Help · Crear un secreto genérico](https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/create-generic-secret-for-ai-data-management?utm_source=chatgpt.com)

| Campo                                  | Valor                                                                                                                                                                               |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre**                             | El nombre con el que se guardó el secreto. En el formulario se propuso `hfl-sharepoint-grounding-dev`.                                                                              |
| **Authentication**                     | `OAuth2ClientCredentials`                                                                                                                                                           |
| **Description**                        | `Piloto RAG uDefine - carpeta RAG-Piloto`                                                                                                                                           |
| **URL**                                | URL base del OneDrive corporativo, con el formato `https://<tenant>-my.sharepoint.com/personal/<sitio-personal>`. La ruta de la carpeta se indica después, al crear el repositorio. |
| **Client ID**                          | **Id. de aplicación (cliente)** de `SAP-AI-Core-RAG-Piloto` en Entra.                                                                                                               |
| **Client Secret**                      | Campo **Valor** del secreto de cliente de Entra.                                                                                                                                    |
| **Token Service URL**                  | `https://login.microsoftonline.com/<TENANT_ID_UDEFINE>/oauth2/v2.0/token`                                                                                                           |
| **Token Service URL Type**, si aparece | `Dedicated`                                                                                                                                                                         |
| **Scope**, si aparece                  | `https://graph.microsoft.com/.default`                                                                                                                                              |

4. Guardar el secreto. Al crear el repositorio en AI Launchpad, seleccionarlo en **Document Grounding Generic Secret**. Si el repositorio se crea mediante la API, introducir el **nombre exacto del secreto** en `configuration.destination`. [SAP Help · Crear un pipeline con Microsoft SharePoint](https://help.sap.com/docs/sap-ai-core/generative-ai/create-pipeline-with-microsoft-sharepoint)

<figure><img src="../../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

3.3 · Crear el pipeline mediante la API de AI Core — uDefine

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

---
icon: user-robot
---

# Fase RAG AI 1 y 2

1. Crear subcuenta (prod).
2. Añadir suscripciones: (Booster)
   1. SAP AI CORE --> Añadir suscripción extended para lo que debemos implementar en el proyecto.
   2. SAP AI LAUNCHPAD
3. Verificar entitlements: cuenta global --> service assignments.&#x20;
4. SAP HANA CLOUD --> subcuenta --> entitlements + edit + Add service plans
5. Añadir el plan:&#x20;
   1. SAP HANA CLOUD&#x20;
   2. SAP SCHEMA Y HDI

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

6.  Dentro de la subcuenta:&#x20;

    1. SAP HANA CLOUD&#x20;

    Crear instancia SAP HANA CLOUD

    Pass: uDefine1234

Poner JSON y CREAR incluyendo CloudFoundry creado anteriomente. Si sale error del cloudFoundry puede ser que al configurar a través del booster no se ha añadido bien los roles y también revisar que la persona sea miembro del cloudFoundry.&#x20;

CloudFoundry tiene miembros y todas las personas que trabajan en el ecosistema cloudFoundry deben ser miembros.&#x20;

b. SAP HANA SCHEMA Y HDI CONTAINERS&#x20;

Crear con plan hdi-shared

Añadir el json vacío y crear la instancia.&#x20;

7.  Abrir Launchpad AI para hacer conexión dentro del Launchpad AI con SAP AI CORE.&#x20;

    1. Añadir las conexiones.&#x20;

    <figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

8. Añadir modelos LLMs y orquestración:&#x20;
   1. Modelo CHAT:&#x20;
   2. Modelo Embeddings:
9.  Compartir SharePoint:&#x20;

    1. Microsoft ENTER ID.

    <figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

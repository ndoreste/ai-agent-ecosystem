# Caso de estudio: cómo organizo y opero agentes de IA en un VPS

Documentación de la arquitectura, los roles y las medidas de seguridad de un ecosistema personal de agentes de IA que opero en un VPS y al que accedo principalmente por Telegram y Discord.

Este repositorio es **solo documentación**: no contiene código ejecutable ni la configuración real del despliegue. Todos los identificadores, dominios y credenciales se han sustituido por marcadores de posición.

## Contexto y problema

Quería tener un asistente de IA disponible fuera del portátil: accesible desde el móvil, capaz de ejecutar tareas en segundo plano y de usar herramientas (ficheros, GitHub, tareas programadas, correo) en un entorno controlado.

Al llevarlo a un VPS aparecieron dos problemas:

- **Organización**: con varias tareas distintas (operaciones, redacción, mensajería) era fácil mezclar responsabilidades.
- **Seguridad**: el despliegue maneja tokens de bots, claves de API, sesiones, bases de datos de estado y logs que no deben salir del servidor, y quería documentar el sistema públicamente sin exponer nada de eso.

## Enfoque

1. Separar el trabajo en **roles de agente** con responsabilidades delimitadas.
2. Usar la **mensajería como interfaz** principal, con un gateway que filtra quién puede hablar con el agente.
3. Ejecutar los servicios en **contenedores Docker** configurados mediante variables de entorno.
4. Mantener el **estado privado fuera de Git** y publicar solo el patrón: arquitectura, ejemplos anonimizados y lecciones aprendidas.

## Arquitectura

```mermaid
flowchart TD
    U[Usuario] --> TG[Telegram]
    U --> DC[Discord]
    TG --> GW[Gateway de mensajería<br/>allowlist de usuarios y canales]
    DC --> GW
    GW --> H[Hermes<br/>orquestador principal]
    H --> L[Lyra<br/>redacción y planificación]
    H --> C[Cygnus<br/>infraestructura y operaciones]
    A[Ara<br/>puente de mensajería] -. tareas aprobadas .-> H
    H --> I[Integraciones]
    I --> LLM[Proveedores LLM<br/>OpenRouter]
    I --> GM[Gmail]
    I --> GH[GitHub]
    I --> MG[APIs de generación de medios]
    H --> R[Respuesta al canal de origen]

    subgraph VPS [VPS - Docker]
        GW
        H
        ENV[(.env privado)]
        VOL[(volúmenes: datos y logs)]
    end
```

Roles documentados:

| Agente | Rol | Documento |
| --- | --- | --- |
| Hermes | Orquestador principal: interpreta la petición, elige herramienta o skill y devuelve el resultado | [agents/hermes.md](agents/hermes.md) |
| Lyra | Redacción, planificación y documentación | [agents/lyra.md](agents/lyra.md) |
| Cygnus | Infraestructura: Docker, VPS, comprobaciones de salud, runbooks | [agents/cygnus.md](agents/cygnus.md) |
| Ara | Puente de mensajería ligero que reenvía tareas aprobadas | [agents/ara.md](agents/ara.md) |

Más detalle en [architecture/ecosystem-overview.md](architecture/ecosystem-overview.md), [architecture/agents-map.md](architecture/agents-map.md) y [architecture/data-flow.md](architecture/data-flow.md).

## Decisiones técnicas

- **Roles con límites claros** en lugar de un único agente que lo hace todo, para no mezclar mensajería personal, acciones de infraestructura y generación de contenido ([agents-map](architecture/agents-map.md)).
- **Telegram y Discord como interfaz**: acceso desde el móvil sin desarrollar una interfaz propia ([telegram](integrations/telegram.md), [discord](integrations/discord.md)).
- **Gateway con allowlist y mención obligatoria**: solo usuarios y canales autorizados; en canales públicos de Discord el bot responde únicamente cuando se le menciona ([ejemplo](examples/discord-mention.example.md)).
- **OpenRouter como proveedor de modelos**: acceso a varios modelos con una sola API; la elección de modelo se registra aparte de los secretos ([openrouter](integrations/openrouter.md)).
- **Docker Compose y variables de entorno**: servicios en contenedores con volúmenes persistentes y configuración en `.env`. El fichero [docker/docker-compose.example.yml](docker/docker-compose.example.yml) es **ilustrativo** y no se puede ejecutar tal cual (sus imágenes son marcadores de posición).
- **Documentar el patrón, no el despliegue**: el repositorio público describe decisiones y flujos, no la configuración real ([caso de estudio del despliegue](case-studies/hermes-vps-deployment.md)).

## Seguridad

Cómo se tratan secretos y permisos, según la documentación del repositorio:

- **Secretos solo en `.env` privado**. [docker/env.example](docker/env.example) es la única plantilla pública y contiene solo marcadores de posición.
- **Estado de ejecución fuera de Git**: [.gitignore](.gitignore) excluye `.env`, `auth.json`, `state.db`, `sessions/`, copias de seguridad, bases de datos y logs.
- **Control de acceso en el gateway**: allowlist explícita de usuarios y chats/canales, y mención obligatoria en canales públicos.
- **Ejecución con aprobación**: el orquestador ejecuta comandos solo cuando procede y las tareas que pasan por el puente de mensajería deben estar aprobadas. Los ejemplos usan comprobaciones de solo lectura ([ejemplo de Telegram](examples/telegram-request.example.md)).
- **Superficie de ficheros limitada**: el envío de medios por Telegram está restringido a directorios seguros.
- **Logs redactados** antes de compartirlos y copias de seguridad nunca en el repositorio.
- **Revisión antes de publicar** con comprobaciones básicas (`git status`, `git diff --check` y búsqueda de patrones como `TOKEN` o `API_KEY`), descritas en [docs/security-notes.md](docs/security-notes.md).

## Qué no incluye este repositorio

- Código del runtime ni de los gateways.
- La configuración real: `.env`, `docker-compose` de producción, dominios, IDs de chat o de canal.
- Credenciales, tokens, sesiones, bases de datos de estado, logs ni historial de mensajes.
- Prompts privados de los agentes.

No es un producto instalable. Sirve para explicar cómo está organizado el sistema y qué decisiones se tomaron.

## Estructura

```text
ai-agent-ecosystem/
├── README.md
├── LICENSE
├── agents/          # Rol y responsabilidades de cada agente
├── architecture/    # Visión general, mapa de agentes y flujo de datos
├── case-studies/    # Casos de estudio anonimizados
├── docker/          # docker-compose ilustrativo y plantilla de entorno
├── docs/            # Notas de seguridad, lecciones aprendidas y roadmap
├── examples/        # Ejemplos anonimizados de peticiones y enrutado
└── integrations/    # Telegram, Discord, OpenRouter y Gmail
```

Casos de estudio:

- [Despliegue de Hermes en un VPS](case-studies/hermes-vps-deployment.md)
- [Gateway de Telegram](case-studies/telegram-gateway.md)
- [Enrutado entre varios agentes](case-studies/multi-agent-routing.md)
- [Lecciones de operación](case-studies/lessons-from-production.md)

Los documentos enlazados están en inglés.

## Estado

Documentación de portfolio, en evolución. La primera fase del [roadmap](docs/roadmap.md) (documentación de arquitectura, ejemplo de Compose e integraciones) está hecha; quedan pendientes, entre otros, capturas de paneles no sensibles, trazas de ejemplo con datos ficticios, escaneo de secretos en CI y registros de decisiones de arquitectura (ADR).

## Aprendizajes

- Separar roles hace que el sistema sea más fácil de mantener y de explicar.
- Un gateway de mensajería es una interfaz de producción: necesita allowlists, política de menciones y límites claros para los adjuntos.
- `.env`, sesiones, bases de datos y logs se tratan como secretos desde el principio.
- Un `env.example` con marcadores es más seguro que documentar valores reales.
- La documentación pública debe explicar el porqué de cada decisión, no solo enumerar herramientas; la revisión de seguridad forma parte del entregable.

Más en [docs/lessons-learned.md](docs/lessons-learned.md).

## Licencia

[MIT](LICENSE)

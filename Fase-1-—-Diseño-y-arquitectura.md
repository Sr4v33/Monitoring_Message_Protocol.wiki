
## 1. Descripción general del problema

El sistema propuesto corresponde a una plataforma distribuida de monitoreo de infraestructura tecnológica. Está compuesto por múltiples nodos que representan sensores, equipos de red, dispositivos IoT u otros componentes capaces de generar métricas y eventos.

Cada nodo reporta periódicamente información sobre su estado al servidor central y puede informar eventos relevantes cuando ocurre una situación anómala o crítica. El servidor central concentra esta información, mantiene el estado conocido de los nodos y permite que clientes de administración consulten la información disponible.

La comunicación sigue exclusivamente el modelo:

```text
Nodo 1 ──────┐
Nodo 2 ──────┤
Nodo N ──────┤
             ▼
      ┌────────────────┐
      │ Servidor       │
      │ central        │
      └────────────────┘
             ▲
             │
      ┌──────┴──────┐
      │             │
 Cliente 1      Cliente N
```

No existe comunicación directa entre nodos y clientes. Los clientes obtienen la información únicamente a través del servidor.

El sistema debe permitir:

- registrar nodos;
- recibir información periódica de estado;
- recibir eventos;
- mantener el estado conocido de cada nodo;
- responder consultas administrativas;
- atender múltiples clientes simultáneamente;
- manejar mensajes inválidos, conexiones fallidas y otras excepciones;
- visualizar el estado actual de los nodos y al menos cinco registros históricos por nodo.

### Visión general del protocolo

Se propone un protocolo de aplicación denominado **MMP (Monitoring Message Protocol)**.

MMP es un protocolo de capa de aplicación diseñado específicamente para coordinar la comunicación entre nodos de monitoreo, un servidor central y clientes de administración.

El protocolo opera sobre TCP/IP mediante la API de sockets Berkeley:

- `SOCK_STREAM` sobre TCP para operaciones que requieren entrega confiable y ordenada.
- `SOCK_DGRAM` sobre UDP para la información periódica de estado, cuya pérdida ocasional es tolerable.

La arquitectura utiliza el mismo número de puerto lógico configurado por el servidor para ambos transportes. TCP y UDP son protocolos de transporte diferentes y pueden coexistir con el mismo número de puerto.

### Especificación del servicio

MMP proporciona las siguientes operaciones:

| Operación      | Emisor          | Receptor          | Propósito                                 |
| -------------- | --------------- | ----------------- | ----------------------------------------- |
| `REGISTER`     | Nodo            | Servidor          | Registrar un nodo en el sistema           |
| `REGISTER_ACK` | Servidor        | Nodo              | Confirmar o rechazar el registro          |
| `STATUS`       | Nodo            | Servidor          | Informar periódicamente el estado         |
| `EVENT`        | Nodo            | Servidor          | Reportar un evento relevante              |
| `EVENT_ACK`    | Servidor        | Nodo              | Confirmar recepción del evento            |
| `QUERY`        | Cliente         | Servidor          | Solicitar información                     |
| `RESPONSE`     | Servidor        | Cliente           | Entregar información solicitada           |
| `ERROR`        | Servidor / Nodo | Otro participante | Reportar una operación inválida o fallida |

---
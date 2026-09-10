# Sistema de Monitoreo Distribuido

Proyecto de la asignatura **Internet: Arquitectura y Protocolos – Telemática (2026-2)**.

El objetivo es diseñar e implementar un sistema distribuido de monitoreo en el que múltiples nodos reportan su estado y eventos a un servidor central, mientras uno o más clientes administrativos consultan la información disponible.

## Arquitectura general

El sistema está compuesto por:

- **Nodos:** generan métricas periódicas y eventos relevantes.
- **Servidor central:** registra nodos, recibe información, mantiene su estado y responde consultas.
- **Clientes administrativos:** consultan estados actuales e información histórica.

Los nodos se comunican únicamente con el servidor central. No existe comunicación directa entre nodos y clientes.

## Protocolo

El sistema utiliza un protocolo de la capa de aplicación que se denominará **MMP (Monitoring Message Protocol)**, implementado mediante los sockets Berkeley.

Actualmente, la propuesta combina:

- **UDP** para telemetría periódica tolerante a pérdidas ocasionales.
- **TCP** para registro, eventos críticos, consultas y respuestas que requieren comunicación confiable.

## Alcance

El proyecto se desarrolla de forma incremental:

1. **Diseño y arquitectura.**
2. **Comunicación básica mediante sockets.**
3. **Concurrencia, manejo de errores, resiliencia y pruebas.**
# TAPRC-2026

Projeto acadêmico da disciplina — Azure Functions com **Timer Trigger** e **HTTP Trigger**, incluindo comunicação entre functions.

## 👥 Integrantes

- Ana Paula de Souza
- Ellen Beatriz
- Milena Damasia
- Thaynara Peron

## 👥 Turma
144-6C

## 🖼️ Diagrama

![Imagem](diagrama-azure.png)

## 📊 Dashboard PowerBI

![Imagem](dashboard.jpeg)

## Carga diária do ITSM

A Function extrai as tabelas `itsm` para CSV no container `bronze` e, em seguida,
carrega os arquivos no banco de destino:

- Extração: diariamente às 04:00 UTC (01:00 no horário de Brasília).
- Carga: diariamente às 05:00 UTC (02:00 no horário de Brasília).

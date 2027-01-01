# Observability Testing Spring Example 🚀

Este repositório é um guia prático e funcional sobre **Testes de Integração voltados para Observabilidade**. O objetivo é garantir que os sinais vitais de uma aplicação (Logs, Metrics e Traces) sejam emitidos corretamente, tratando a observabilidade como um requisito funcional crítico.

## 📅 Por que isso é relevante em 2026?

Com a maturidade das arquiteturas de microserviços e o uso massivo de Cloud, a monitoria deixou de ser apenas "ver se o site está no ar". 
* **Logs Estruturados** permitem buscas eficientes em agregadores (como ELK ou Splunk).
* **Métricas (Micrometer)** alimentam dashboards de performance e regras de auto-scaling.
* **Distributed Tracing (OpenTelemetry)** é essencial para rastrear requisições que cruzam múltiplos serviços.

Garantir que esses dados existam via **testes automatizados** evita que o time perca a visibilidade do sistema em produção após um deploy.

## 🛠️ O que este projeto demonstra:

O projeto consiste em um serviço Spring Boot com um endpoint REST que, ao ser chamado, gera os três pilares da observabilidade. O teste de integração (`ObservabilityIntegrationTest`) valida:

1.  **Logs:** Uso de `OutputCaptureExtension` para capturar a saída do console e verificar mensagens específicas.
2.  **Métricas:** Uso do `MeterRegistry` para validar se o contador de requisições HTTP (`http.server.requests`) foi incrementado.
3.  **Traces:** Validação via Regex para garantir que o **Trace ID** e o **Span ID** (padrão W3C/OpenTelemetry) foram injetados corretamente nos logs.

## 🚀 Tecnologias Utilizadas

* **Java 17**
* **Spring Boot 4.0.11**
* **Spring Boot Actuator** (Exposição de métricas)
* **Micrometer Tracing + Bridge OTel** (Instrumentação de Traces)
* **AssertJ** (Asserções fluentes de teste)

## 💻 Como Executar

Certifique-se de ter o Maven configurado e execute o comando abaixo no terminal:

```bash
./mvnw test
```

## 🔍 Exemplo de Validação de Trace no Log

O teste garante que o log da aplicação contenha o padrão identificador único:
`[880f61b7f35b0bc9fda025a2870f813a-edd2c460909d7ff6]`
*(32 caracteres de Trace ID - 16 caracteres de Span ID)*

---

Projeto desenvolvido para estudo de técnicas avançadas de QA e Observabilidade em ambientes Spring.
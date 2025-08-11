# Ponderada Programação

## Visão 1 — Business Drivers (processos de negócio)

**Contexto resumido:** Plataforma SaaS que coordena casas em condomínios para controle de **iluminação** e **detecção de invasão**. Cada casa tem sensores de passagem (entrada/saída) e sensores de presença que acendem/apagam/piscam lâmpadas via atuadores. A plataforma agrega, monitora, gera relatórios e aciona administradores/serviços públicos em alarmes.

### Principais atores

* **Morador/Residente** — interage com controles locais e app.
* **Administrador do Condomínio** — recebe relatórios e alertas; configura regras.
* **Operador da Plataforma / Suporte** — monitora saúde e escala.
* **Serviços de Emergência / Poder Público** — recebimento de acionamentos em alarmes.
* **Dispositivos IoT** — sensores (passagem/presença) e atuadores (lâmpadas, relés).

### Processos-chave (BPMN - Diagrama)

![Diagrama BPMN - Processos de Negócio](images/BPMN.png)

*O diagrama acima ilustra os principais processos de negócio da plataforma, incluindo:*
- *Provisionamento de casas e dispositivos*
- *Detecção de presença e controle de iluminação automática*
- *Detecção de invasão e sistema de alertas*
- *Geração de relatórios e telemetria*
- *Gestão de dispositivos e atualizações OTA*

### IDEF0 (alto nível — entrada, saída, controle, mecanismo)

* A0: **Gerir iluminação e segurança das residências**

  * Entradas: eventos de sensores, regras do condomínio, perfil do morador
  * Saídas: comandos para atuadores, alertas, relatórios
  * Controles: políticas de segurança, SLAs, regras de negócio do condomínio
  * Mecanismos: edge gateway, broker MQTT/Kafka, serviços de orquestração, DBs


## Visões 2 e 3 — Requisitos Funcionais e Não-Funcionais (UML: estática e dinâmica)

### Casos de Uso (UML - lista resumida)

1. **UC1 - Acender luz ao detectar passagem**

   * Ator: Sensor / Sistema local
   * Fluxo: detectar passagem - validar regra - acionar atuador - registrar evento

2. **UC2 - Detectar invasão e alarmar**

   * Ator: Sistema
   * Fluxo: detectar presença sem autorização - classificar como invasão → notificar admin/poder público

3. **UC3 - Provisionar dispositivo**

   * Ator: Administrador / Instalador
   * Fluxo: registrar dispositivo - autenticar - atribuir à casa - criar digital twin

4. **UC4 - Visualizar dashboard e relatórios**

   * Ator: Administrador, Morador
   * Fluxo: solicitar relatório - plataforma agrega - exibe/gera PDF

5. **UC5 - Configurar regras do condomínio**

   * Ator: Administrador
   * Fluxo: criar/editar regras (ex.: horários, sensibilidade), validar testes - salvar

6. **UC6 - OTA update de firmware**

   * Ator: Operador Plataforma
   * Fluxo: planejar rollout - executar por batch - monitorar - rollback se necessário

### Requisitos Funcionais (exemplos numerados)

* **RF1**: A plataforma deve receber eventos de sensores (online) em tempo real.
* **RF2**: A plataforma deve executar regras configuráveis (por dependência, por horário, por perfil).
* **RF3**: A plataforma deve enviar comandos confiáveis aos atuadores com confirmação de execução.
* **RF4**: Suportar provisionamento automatizado de dispositivos (certificados, device identity).
* **RF5**: Gerar e enviar relatórios periódicos ao administrador (diário/semana/mês).
* **RF6**: Notificar administradores e serviços públicos em eventos de alta criticidade.
* **RF7**: Registrar logs e telemetria para auditoria por pelo menos X meses.

### Requisitos Não-Funcionais (NFR) — escaláveis

* **NFR1 (Disponibilidade)**: Plataforma com SLA ≥ 99.95% (região crítica), replicação multi-AZ.
* **NFR2 (Latência)**: Comando para atuador deve ter latência mediana < 200ms (caso ideal em rede local/edge), ou < 2s considerando rede WAN e confirmações.
* **NFR3 (Escalabilidade)**: Suportar 10k casas (estimativa: 10k–100k dispositivos), picos de eventos por segundo dimensionados (ex.: 10k eventos/s).
* **NFR4 (Segurança)**: Autenticação mútua TLS para dispositivos; gerenciamento de chaves; RBAC nos painéis; logs de auditoria imutáveis.
* **NFR5 (Confiabilidade/Resiliência)**: Mensageria com persistência (QoS), retry/backoff, dead-letter queues.
* **NFR6 (Privacidade)**: Dados de moradores anonimizados em relatórios; conformidade LGPD/GDPR.
* **NFR7 (Operabilidade)**: Observabilidade (logs estruturados, métricas, tracing), dashboards e playbooks.
* **NFR8 (Manutenibilidade)**: Microserviços bem definidos, testes automatizados, CI/CD, infraestrutura-as-code.

### Modelagem Estática (Classes/Componentes — UML)

![Diagrama UML Estático - Classes e Componentes](images/UML_Estatico.png)

*O diagrama acima ilustra a estrutura de classes e componentes do sistema, incluindo:*
- *Entidades principais: Casa, Dispositivo, DeviceTwin*
- *Componentes de controle: Regra, Evento, Alerta*
- *Entidades de usuário: Usuario (Morador/Admin)*
- *Componentes de dados: Telemetria*
- *Relacionamentos e dependências entre os componentes*

### Modelagem Dinâmica (Sequência — UML)

**Cenário: sensor detecta presença e acende luz**

![Diagrama UML Dinâmico - Sequência de Interações](images/UML_Dinamico.png)

*O diagrama acima ilustra a sequência de interações entre os componentes do sistema, incluindo:*
- *Detecção de passagem pelo Sensor Passagem*
- *Detecção de presença pelo Sensor Presença*
- *Controle de iluminação via Atuador Luz*
- *Processamento centralizado pela Casa*
- *Comunicação com a Plataforma*
- *Notificação ao Condomínio em caso de invasão*

## Visão 4 — Decisões de engenharia (componentes & mecanismos)

**Arquitetura (alto nível)**: *Edge (local) - Connectivity Layer - Platform Cloud (microservices) - Data/Analytics/Integration*

### Componentes principais

1. **Edge Gateway (no condomínio / local)**

   * Função: agregação local, buffering, fallback local (autonomia curta se offline), aplicação de regras simples para latência crítica.
   * Mecanismos: executa MQTT bridge, mantém cache/queue local, TLS, device management.

2. **Protocol Broker / Ingress**

   * **MQTT Broker** (EMQX / Mosquitto / HiveMQ) para telemetria e comandos; **Kafka** para stream processing e integrações em larga escala.
   * QoS: MQTT QoS 1/2; persistência e DLQ.

3. **API Gateway / Ingress HTTP**

   * REST/GraphQL para dashboards e integradores; rate-limiting, auth (OAuth2/JWT).

4. **Rule Engine / Orchestration**

   * Responsável por avaliar regras (complexas) em tempo real; usar stream processing (Kafka Streams / Flink) ou engine baseada em CEP (Esper) para alta taxa.

5. **Device Management Service**

   * Provisionamento, certificados, firmware rollout, device twin.

6. **Command & Control Service**

   * Garantia de entrega de comandos, retries, idempotência.

7. **Alerting & Notification Service**

   * Templates, canais (push, SMS, email, webhook), escalonamento.

8. **Data Storage**

   * **Time-series DB** (TimescaleDB, InfluxDB) para telemetria.
   * **Relational DB** (Postgres) para cadastro/metadata.
   * **Object Storage** (S3) para logs/firmwares/reports.
   * **Event Store / Kafka** para ingestão de eventos.

9. **Observability**

   * Prometheus (métricas), Grafana (dashboards), ELK/Opensearch (logs), Jaeger (tracing).

10. **Security & Identity**

    * PKI para devices (mutual TLS), Vault/KMS para chaves, IAM para usuários.

11. **Multi-tenancy layer**

    * Isolamento lógico por tenancy (condomínio), schemas separados ou row-level security, quotas e billing.

12. **CD/CI & Infra**

    * Kubernetes para orquestração (EKS/GKE/AKS), Helm, Terraform para infra-as-code.

### Mecanismos selecionados (por requisito)

* **Escalabilidade**: Kubernetes horizontal autoscaling, particionamento de topics no Kafka, sharding por condomínio/cliente.
* **Resiliência**: retries exponenciais, circuit breakers, backpressure (Kafka), fallback para edge autonomy.
* **Consistência**: Eventual consistency para estados device twin; comandos críticos com confirmação.
* **Segurança**: mutual TLS, Certificate rotation, RBAC, logging de auditoria, criptografia at-rest e in-transit.
* **Observabilidade**: métricas por tenant, alertas SLO/SLA, tracing transacional para eventos críticos.


## Visão 5 — Plataformas, ferramentas e linguagens

* **Cloud**: AWS / GCP / Azure (multi-AZ)
* **Contêiner / Orquestração**: Docker + Kubernetes
* **Message Broker / Streaming**: EMQX (MQTT) + Kafka
* **Databases**: PostgreSQL (metadata) + TimescaleDB (telemetria) + Redis (caching)
* **Storage**: S3 / GCS (objetos e firmwares)
* **Languages**: Go / Rust (ingest/high-perf services), Node.js or Python (dashboards, APIs), Java/Scala (stream processing opcional)
* **Device protocols**: MQTT (principal), HTTP(s) para fallback
* **Auth & Security**: Vault / AWS KMS; OAuth2 provider (Keycloak)
* **Observability**: Prometheus, Grafana, ELK stack, Jaeger
* **Infra as Code & CI/CD**: Terraform, Helm, GitHub Actions / GitLab CI
* **Edge runtime**: lightweight container (balena/Edge runtime) ou binary em Linux embarcado; suporte para reconexão e buffering

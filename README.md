# Cliente Embarcado ISAPI (HTTP Digest) — ESP32 / ESP8266

### Integração Segura de Centrais de Alarme Hikvision e PIMA via Wi-Fi e Ethernet com Failover Automático

![Plataforma](https://img.shields.io/badge/Plataforma-ESP32%20%7C%20ESP8266-1F3A5F?style=flat-square)
![Protocolo](https://img.shields.io/badge/Protocolo-Hikvision%20ISAPI-2B4C7E?style=flat-square)
![Autenticação](https://img.shields.io/badge/Auth-HTTP%20Digest%20RFC%202617-2B4C7E?style=flat-square)
![Rede](https://img.shields.io/badge/Rede-Wi--Fi%20%2B%20Ethernet%20Failover-334E68?style=flat-square)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-1B6B52?style=flat-square)

---

Módulo embarcado em **C++ (Arduino Framework)** para **ESP32** e **ESP8266** dedicado ao consumo autenticado de APIs **ISAPI (`SecurityCP`)** em centrais de alarme profissionais **Hikvision** e equipamentos **PIMA** compatíveis.

O projeto implementa nativamente o fluxo de autenticação **HTTP Digest (RFC 2617 / MD5)** sobre uma camada de transporte polimórfica (`Client&`), unificando comunicação **Wi-Fi** e **Ethernet** com seleção configurável de prioridade e **failover automático** para monitoramento contínuo de zonas e partições.

---

## Sumário

1. [Visão Geral e Especificações Técnicas](#visão-geral-e-especificações-técnicas)
2. [Arquitetura e Fluxo de Autenticação](#arquitetura-e-fluxo-de-autenticação)
3. [Endpoints ISAPI Consumidos](#endpoints-isapi-consumidos)
4. [Arquitetura de Software e Funções Principais](#arquitetura-de-software-e-funções-principais)
5. [Integração e Configuração](#integração-e-configuração)
6. [Segurança e Cenários de Aplicação](#segurança-e-cenários-de-aplicação)
7. [Estrutura do Repositório](#estrutura-do-repositório)
8. [Licença e Contato](#licença-e-contato)

---

## Visão Geral e Especificações Técnicas

Equipamentos profissionais de segurança eletrônica (como painéis de intrusão baseados em Hikvision ISAPI) exigem autenticação **HTTP Digest** (*challenge-response*), recurso ausente nas bibliotecas HTTP padrão de microcontroladores de baixo custo. Este módulo encapsula o handshake criptográfico completo, o gerenciamento de sockets com timeout determinístico e a redundância física entre rede cabeada e sem fio em uma implementação enxuta e reutilizável.

| Parâmetro | Especificação |
| :--- | :--- |
| **Microcontroladores** | ESP32 e ESP8266 (compilação condicional via `#ifdef ESP32` / `#elif defined(ESP8266)`) |
| **Protocolo de Integração** | Hikvision ISAPI — módulo `SecurityCP` sobre HTTP/1.1 (`format=json`) |
| **Autenticação** | HTTP Digest Authentication (RFC 2617, `algorithm="MD5"`, `qop=auth`, `cnonce` aleatório e contador `nc`) |
| **Conectividade** | Wi-Fi STA + Ethernet (`ETH.h` nativo no ESP32; `Ethernet.h` W5500/ENC28J60 no ESP8266) |
| **Redundância de Rede** | Prioridade configurável (`Wi-Fi → Ethernet` ou `Ethernet → Wi-Fi`) com failover automático por requisição |
| **Abstração de Transporte** | Polimorfismo via referência `Client&` (`openConnectionGeneric`), sem duplicação de código de protocolo |
| **Ciclo de Sincronização** | Polling não-bloqueante baseado em `millis()` (intervalo de `1500 ms` intercalando zonas e partições) |
| **Armazenamento Suportado** | `SPIFFS` / `FS` e `EEPROM` para parâmetros de rede, credenciais e persistência local |

---

## Arquitetura e Fluxo de Autenticação

### Topologia e Redundância de Transporte

```mermaid
flowchart TB
    POLL["Agendador Não-Bloqueante (buscarAcoesCentral — 1500 ms)"] --> PRIO{"Prioridade de Rede"}

    PRIO -->|Wi-Fi Preferencial| WIFI1["tentarConexaoWiFi (WiFiClient)"]
    WIFI1 -->|Falha / Timeout| ETH2["Fallback: tentarConexaoEthernet (EthernetClient)"]

    PRIO -->|Ethernet Preferencial| ETH1["tentarConexaoEthernet (EthernetClient)"]
    ETH1 -->|LinkOFF / Falha| WIFI2["Fallback: tentarConexaoWiFi (WiFiClient)"]

    WIFI1 --> CORE["openConnectionGeneric(Client& client)"]
    ETH2 --> CORE
    ETH1 --> CORE
    WIFI2 --> CORE

    CORE <-->|HTTP/1.1 + Digest RFC 2617| PANEL["Central de Alarme Hikvision / PIMA (/ISAPI/SecurityCP/...)"]
    CORE -->|Payload JSON Extraído| PARSE["processarStatusCentral(carga)"]
```

### Sequência do Handshake HTTP Digest (RFC 2617)

```mermaid
sequenceDiagram
    participant ESP as ESP32 / ESP8266
    participant API as Central ISAPI (Hikvision / PIMA)

    ESP->>API: GET /ISAPI/SecurityCP/status/zones?format=json (sem auth)
    API-->>ESP: 401 Unauthorized + WWW-Authenticate (realm, nonce, qop="auth")
    Note over ESP: Extrai realm e nonce; gera cnonce (8 chars) e nc (00000001)
    Note over ESP: Calcula HA1, HA2 e response via MD5Builder
    ESP->>API: GET /ISAPI/SecurityCP/status/zones?format=json + Authorization: Digest ...
    API-->>ESP: 200 OK + Payload JSON (status de zonas / partições)
    Note over ESP: Isola JSON entre chaves e aciona processarStatusCentral()
```

O cálculo criptográfico executado em `getDigestAuth()` segue estritamente o esquema `qop=auth` da RFC 2617:

```text
HA1      = MD5( username : realm : password )
HA2      = MD5( HTTP_METHOD : request_uri )
response = MD5( HA1 : nonce : nc : cnonce : auth : HA2 )
```

---

## Endpoints ISAPI Consumidos

| Recurso | Endpoint | Método | Retorno | Finalidade |
| :--- | :--- | :--- | :--- | :--- |
| **Zonas** | `/ISAPI/SecurityCP/status/zones?format=json` | `GET` | JSON | Monitoramento em tempo real do estado de cada zona (aberta, fechada, violada, bypass, falha). |
| **Partições** | `/ISAPI/SecurityCP/status/subSystems?format=json` | `GET` | JSON | Consulta do estado operacional dos subsistemas/partições (armado, desarmado, alarme ativo). |

---

## Arquitetura de Software e Funções Principais

### Decisões Técnicas de Implementação

- **Unificação Polimórfica de Socket (`Client&`):** em vez de duplicar a máquina de estados HTTP Digest para cada interface física, `openConnectionGeneric(Client& client, const char* tipoConexao)` recebe a classe base `Client&` do ecossistema Arduino, operando de forma transparente sobre `WiFiClient` e `EthernetClient`.
- **Estabilidade do Watchdog Timer:** laços de leitura de resposta utilizam controle de timeout por inatividade (`TEMPO_ISPEIRA`) aliado a chamadas explícitas de `yield()`, evitando resets por *Task Watchdog* em redes lentas ou instáveis.
- **Portabilidade ESP32 / ESP8266:** diretivas de pré-processamento selecionam automaticamente as pilhas de rede e sistema de arquivos correspondentes a cada arquitetura (`ETH.h`/`SPIFFS.h` no ESP32; `Ethernet.h`/`FS.h` no ESP8266).
- **Extração Limpa de Payload:** após o recebimento da resposta autenticada, o delimitador JSON (`{` até o último `}`) é isolado diretamente do stream HTTP antes do repasse ao parser da aplicação.

### Mapa de Funções (`ConsumoDeApiHikvision.ino`)

| Função | Responsabilidade |
| :--- | :--- |
| `buscarAcoesCentral()` | Controla o ciclo periódico não-bloqueante (`1500 ms`), validando pré-requisitos e disparando consultas de zonas e partições. |
| `buscarAcoes(bool isParticao)` | Seleciona o endpoint ISAPI alvo, avalia a prioridade de rede e executa failover automático entre Wi-Fi e Ethernet. |
| `tentarConexaoWiFi()` / `tentarConexaoEthernet()` | Wrappers de verificação de link físico/conectividade que delegam o transporte para a rotina genérica. |
| `openConnectionGeneric(Client&, const char*)` | Executa o fluxo HTTP/1.1 em duas etapas (requisição inicial, captura de `WWW-Authenticate`, reenvio autenticado e extração do JSON). |
| `getDigestAuth(...)` | Constrói o cabeçalho `Authorization: Digest` completo com hashes `HA1`, `HA2` e `response` via `MD5Builder`. |
| `exractParam(...)` / `getCNonce(int)` | Parser leve de atributos do desafio `WWW-Authenticate` e gerador de `cnonce` alfanumérico. |
| `connectWiFi()` / `connectEthernet()` | Rotinas de inicialização e diagnóstico de IP/link das interfaces de rede no boot. |

---

## Integração e Configuração

### Dependências

| Biblioteca | Uso no Módulo |
| :--- | :--- |
| `WiFi.h` / `ESP8266WiFi.h` | Conectividade Wi-Fi STA |
| `ETH.h` / `Ethernet.h` | Conectividade Ethernet (nativa no ESP32; W5500/ENC28J60 no ESP8266) |
| `MD5Builder.h` | Cálculo dos hashes MD5 do protocolo HTTP Digest |
| `ArduinoJson.h` | Desserialização das respostas JSON da central |
| `ArduinoHttpClient.h` | Suporte auxiliar a cliente HTTP |
| `SPIFFS.h` / `FS.h` e `EEPROM.h` | Persistência de credenciais, configurações e logs locais |

### Parâmetros de Rede no Sketch

Ajuste os parâmetros de conectividade local em `ConsumoDeApiHikvision.ino`:

```cpp
const char* WIFI_SSID     = "Seu_SSID";
const char* WIFI_PASSWORD = "Sua_Senha";
byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
```

> [!NOTE]
> **Acoplamento ao Firmware Hospedeiro:** `ConsumoDeApiHikvision.ino` concentra o núcleo de comunicação ISAPI extraído de um firmware maior de gateway de segurança. Para compilação standalone ou integração em outro projeto, declare no escopo global as credenciais e estado da central (`enderecoIpCentralGlobal`, `portaCentralGlobal`, `usuarioCentralGlobal`, `senhaCentralGlobal`, `TEMPO_ISPEIRA`, flags de estado de interface/configuração) e implemente os hooks `validarDadosCentral()` e `processarStatusCentral(String carga)`.

---

## Segurança e Cenários de Aplicação

### Características de Segurança

- **Proteção de Credenciais em Trânsito:** a senha nunca é transmitida em texto claro; apenas o hash MD5 derivado de `HA1`, `nonce`, `nc`, `cnonce` e `HA2` trafega no cabeçalho `Authorization`.
- **Mitigação de Replay:** cada transação combina o `nonce` emitido pela central com um `cnonce` gerado pelo microcontrolador e o contador `nc`.
- **Recomendação para Produção:** por operar sobre HTTP/1.1 em rede local, recomenda-se isolar o tráfego em **VLAN dedicada de segurança eletrônica** ou encapsular a comunicação via túnel VPN/TLS quando houver travessia por redes externas.

### Casos de Uso

- **Gateways IoT de Segurança Eletrônica:** ponte entre centrais de intrusão legadas/ISAPI e plataformas de monitoramento em nuvem, MQTT ou SCADA.
- **Automação Predial e Industrial:** acionamento de rotinas de iluminação, climatização, controle de acesso ou alertas baseados no estado de zonas e partições.
- **Supervisão Redundante em Campo:** monitoramento contínuo com resiliência automática contra quedas de Wi-Fi ou desconexão de cabo Ethernet.

---

## Estrutura do Repositório

| Arquivo | Descrição |
| :--- | :--- |
| [`ConsumoDeApiHikvision.ino`](./ConsumoDeApiHikvision.ino) | Módulo principal com cliente HTTP Digest (RFC 2617), abstração `Client&` e failover Wi-Fi/Ethernet |
| [`README.md`](./README.md) | Documentação técnica da arquitetura, protocolo e integração |

---

## Licença e Contato

Distribuído sob a **MIT License** — livre para uso, modificação e distribuição mantendo os créditos originais.

- **Autor:** Aislan Silva Costa — Sistemas Embarcados, IoT e Segurança Eletrônica
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

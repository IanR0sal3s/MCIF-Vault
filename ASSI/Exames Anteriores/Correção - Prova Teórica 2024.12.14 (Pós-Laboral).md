---
title: Correção - Prova Teórica 2024.12.14 (Pós-Laboral)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
tags:
  - assi
  - exame
  - correcao
  - revisao
aliases:
  - Prova Teórica ASSI 2024.12.14
  - Exame ASSI 2024-25 Pós-Laboral
fonte_aula: MCIF_ASSI_PL_prova_TEORICA_2024.12.14---V1.pdf
atualizado: 2026-12-05
---

# Correção — Prova Teórica 2024.12.14 (Regime Pós-Laboral)

Resolução comentada da **1.ª Prova Escrita (Enunciado B, 2024/25 — Regime Pós-Laboral)** com ligações diretas às notas do vault onde cada resposta é fundamentada. **100% da prova cobre os Capítulos 1 a 4** (âmbito exato da 1.ª prova teórica).

> [!NOTE] Estrutura e Cotação
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla (`+1.00` certa, `-0.25` errada, `0.00` em branco).
> * **Grupo II (4 valores)**: 2 alíneas de resposta aberta (**Jump Lists em forense** e **padrões hexadecimais vs. strings em YARA**).

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **c)** | **b)** | **a)** | **d)** | **d)** | **c)** | **c)** | **c)** | **d)** | **b)** | **b)** | **b)** | **a)** | **d)** | **d)** | **a)** |

---

## Grupo I — Escolha Múltipla (16 valores)

### 1. Número máximo de ficheiros *prefetch* suportados no Windows 10/11
> [!success]- Ver Resposta
> **Opção correta**: **c) `1024`**
> **Resposta**: A partir do Windows 8 (incluindo Windows 10 e 11), o limite subiu de `128` (Windows XP/7) para **`1024`** ficheiros `.pf`.
> * **Nota de referência**: [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]]

### 2. Pasta onde se encontram armazenados os ficheiros *prefetch* (`.pf`)
> [!success]- Ver Resposta
> **Opção correta**: **b) `C:\Windows\Prefetch`**
> **Resposta**: O Prefetch é um artefacto global do sistema localizado em `C:\Windows\Prefetch` (`%SYSTEMROOT%\Prefetch`), e não no perfil do utilizador (`AppData`).
> * **Nota de referência**: [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]]

### 3. Principal função do serviço `wsearch` no Windows 11
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: **Indexar ficheiros e pastas** (e respetivos metadados/conteúdos) para permitir pesquisas rápidas.
> * **Nota de referência**: [[Windows Search]]

### 4. Principal funcionalidade do comando nativo `tasklist`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: **Exibir uma lista de processos em execução** no sistema juntamente com informações detalhadas (PID, sessão, uso de memória, serviços com `/svc`).
> * **Nota de referência**: [[Processos e linha de comandos no Windows]]

### 5. Principal função da aplicação `svchost.exe`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: **Servir de hospedeiro (*Service Host*) para a execução de serviços** do Windows implementados como DLLs, gerindo a sua execução.
> * **Nota de referência**: [[svchost.exe]]

### 6. Forma mais segura de apagar permanentemente os dados de um disco SSD
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Utilizar a funcionalidade ***Secure Erase*** (ou *Crypto Erase* / comandos ATA/NVMe) fornecida pelo fabricante do SSD, pois o *wear leveling* e blocos de *over-provisioning* tornam ineficaz a formatação comum ou sobrescrita simples.
> * **Nota de referência**: [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]]

### 7. O que é *quishing*
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Um tipo de *phishing* que utiliza **códigos QR** (*QR-code phishing*) para redirecionar a vítima para páginas maliciosas contornando filtros de links em texto.
> * **Nota de referência**: [[Smishing, Estações SMS Blaster (Downgrade 2G) e Quishing (Códigos QR)]]

### 8. O que é a autenticação multifator TOTP
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Um método de autenticação que utiliza uma **senha auxiliar (código único) que muda a cada intervalo de tempo** (tipicamente 30 segundos), calculada a partir de um segredo partilhado.
> * **Nota de referência**: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]

### 9. O que é o `PBKDF2`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: Um **algoritmo de *hashing* / derivação de chaves (*key stretching*) apropriado para guardar passwords** de forma resistente a força bruta.
> * **Nota de referência**: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]

### 10. Conceito de *passkey*
> [!success]- Ver Resposta
> **Opção correta**: **b) Nenhuma das outras**
> **Resposta**: Uma *passkey* (assente em **FIDO2 / WebAuthn**) é uma credencial criptográfica de chave pública/privada resistente a *phishing* e multiplataforma — não é uma password partilhável (a), não é exclusiva de Android (c) nem é um IDS (d).
> * **Nota de referência**: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]

### 11. Função da ferramenta `LOKI`
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Ferramenta de **deteção de ameaças e indicadores de comprometimento (IoCs)** em sistemas informáticos (combinando regras YARA, hashes, regex de nomes de ficheiros, etc.).
> * **Nota de referência**: [[Scanner de IOCs LOKI (Versão Python) - Métodos de Deteção e Configuração]]

### 12. O que é o *Mark Of The Web (MOTW)*
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Uma **marca digital adicionada aos ficheiros descarregados da Internet** (via NTFS ADS `Zone.Identifier`) para indicar a sua origem/zona de segurança.
> * **Nota de referência**: [[Mark of the Web (MOTW) e Zone.Identifier - Formato, Zonas URLZONE e Verbosidade dos Browsers]]

### 13. Afirmação verdadeira sobre ficheiros `EVTX`
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Os ficheiros `EVTX` são utilizados para **armazenar eventos do sistema** e das aplicações. São ficheiros **binários** (XML binário, não legíveis diretamente num editor de texto simples) e podem ser analisados noutras plataformas (ex.: `evtx_dump` em Linux).
> * **Nota de referência**: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]

### 14. Principal funcionalidade da ferramenta `psloglist` da Sysinternals
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: **Listar, filtrar e visualizar entradas de registo de eventos** (*Windows Event Log*) via linha de comandos.
> * **Nota de referência**: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]

### 15. O que são regras `SIGMA`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: Regras de deteção de ameaças baseadas em linguagem própria (YAML) para **análise de logs**.
> * **Nota de referência**: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

### 16. Função do comando `schtasks` no Windows
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Ferramenta de linha de comandos para **criar, eliminar, consultar e alterar tarefas agendadas** (*Task Scheduler*).
> * **Notas de referência**: [[Salvaguarda e Monitorização do Registry]] · [[Deteção Forense de PowerShell e Persistência (Task Scheduler) em EVTX]]

---

## Grupo II — Desenvolvimento (4 valores)

### a) Como é que as *Jump Lists* podem ser utilizadas em investigações forenses digitais para obter informações sobre a atividade do utilizador no Windows 11? Justifique.
> [!success]- Ver Tópicos de Resposta
> * **Atribuição ao utilizador**: As Jump Lists residem no perfil individual de cada utilizador (`%APPDATA%\...\AutomaticDestinations` e `CustomDestinations`), permitindo associar diretamente a atividade a uma conta específica.
> * **Evidência de ficheiros e aplicações**: Cada ficheiro é identificado por um **`AppID`** (que revela a aplicação usada) e contém internamente estruturas semelhantes a **ficheiros `.lnk`**, fornecendo: **caminhos completos de ficheiros abertos** (incluindo em pens USB ou partilhas de rede), **datas/horas (timestamps)** de criação/acesso, **contadores de acesso**, identificadores de volume/série do disco e endereços MAC/NetBIOS.
> * **Persistência forense**: Mantêm registo histórico mesmo depois de o ficheiro original ter sido apagado, o dispositivo USB removido ou a aplicação desinstalada.
> * **Nota de referência**: [[Jump Lists - Arquitetura, AppIDs e Carving]]

### b) Qual é a vantagem de utilizar padrões hexadecimais (e.g., `14AF4543`) em vez de strings de texto em regras YARA? Justifique.
> [!success]- Ver Tópicos de Resposta
> * **Deteção em conteúdo binário / não imprimível**: Permitem procurar **sequências exatas de bytes** (como *magic bytes* de cabeçalhos de ficheiro, *opcodes* de código máquina ou estruturas binárias) que não correspondem a carateres ASCII/Unicode imprimíveis.
> * **Maior resistência à ofuscação e flexibilidade**: Suportam **wildcards (`??`)**, **saltos de tamanho variável (`[2-6]`)** e **alternativas (`( AA | BB )`)**, permitindo detetar famílias de malware ou código polimórfico mesmo quando algumas instruções/bytes variam ou quando as strings de texto foram ofuscadas/removidas.
> * **Precisão**: Reduzem falsos positivos em comparação com strings de texto curtas ou genéricas.
> * **Nota de referência**: [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]]

---

## Navegação

* [[00 ASSI]] · [[Correção - Prova Teórica 2024.11.25 (Diurno)]] · [[Correção - Prova Teórica 2023.11.22 (Diurno)]]

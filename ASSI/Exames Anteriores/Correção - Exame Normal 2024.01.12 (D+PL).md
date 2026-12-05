---
title: Correção - Exame Normal 2024.01.12 (D+PL)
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
  - Exame Normal ASSI 2024.01.12
  - Exame ASSI 2023-24 Época Normal
fonte_aula: MCIF_ASSI_prova_TEORICA_NORMAL_2024.01.12_D+PL---V1.pdf
atualizado: 2026-12-05
---

# Correção — Exame Normal 2024.01.12 (Diurno + Pós-Laboral)

Resolução comentada do **Exame Normal (Enunciado C, 2023/24 — D+PL)** com ligações diretas às notas do vault onde cada resposta é fundamentada.

> [!NOTE] Estrutura e Cotação
> * **Grupo I (15 valores)**: 15 perguntas de escolha múltipla (`+1.00` certa, `-0.25` errada, `0.00` em branco).
> * **Grupo II (5 valores)**: 2 alíneas de resposta aberta (**WER** e **exfiltração via DNS**).
> * **Aviso de Âmbito**: As questões `1`, `4`, `8`, `9` e `Grupo II b)` pertencem ao **Capítulo 5 (DNS)** (avaliado em Época Normal).

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **d)** | **c)** | **c)** | **c)** | **c)** | **a)** | **c)** | **b)** | **b)** | **c)** | **a)** | **d)** | **a)** | **b)** | **d)** |

---

## Grupo I — Escolha Múltipla (15 valores)

### 1. Nome de um *root server* *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **d) todas as outras**
> **Resposta**: Os 13 servidores de raiz seguem o padrão `[a-m].root-servers.net`, pelo que `a.`, `f.` e `b.root-servers.net` são todos válidos.
> * **Nota de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]]

### 2. Destruição de documentos impressos com *shredders*
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: É **passível de ser revertido** com processos automáticos ou muita mão de obra (especialmente em níveis baixos de corte em tiras; não é 100% irreversível nem igualmente inseguro em todos os níveis `P-1` a `P-7`).
> * **Nota de referência**: [[Decommissioning de Equipamentos, Destruição de Papel (P-1 a P-7) e Enquadramento Legal UE]]

### 3. Diretório `%SYSTEMROOT%/Prefetch` no Windows 10
> [!success]- Ver Resposta
> **Opção correta**: **c) Nenhuma das outras**
> **Resposta**: Contém ficheiros binários `.pf` (formato comprimido `MAM`) criados pelo serviço **SysMain/Prefetch** para acelerar o arranque de **aplicações** — não são ficheiros de texto do CPU (a), nem cache DNS (b), nem passwords (d).
> * **Nota de referência**: [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]]

### 4. Saída de `dig +short yahoo.com. CAA` *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Registos **CAA (*Certification Authority Authorization*)** especificam quais as Autoridades de Certificação (neste caso `digicert.com` e `globalsign.com`) autorizadas a emitir/assinar certificados digitais para o domínio.
> * **Notas de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]] · [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]]

### 5. Captura de ecrã de menu de ficheiros recentes do PowerPoint na barra de tarefas (W11)
> [!success]- Ver Resposta
> **Opção correta**: **c) JumpLists**
> **Resposta**: A captura mostra a lista de ficheiros recentes associada ao ícone da aplicação na barra de tarefas — interface direta das **Jump Lists**.
> * **Nota de referência**: [[Jump Lists - Arquitetura, AppIDs e Carving]]

### 6. EPOCH (referência temporal) do UNIX
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: **1 de janeiro de 1970, 00h00 GMT/UTC**. (`1904` é Mac/HFS+ e `1601` é Windows `FILETIME64` / Chrome).
> * **Nota de referência**: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]

### 7. Comando complementar a `assoc .docx` (`.docx=Word.Document.12`)
> [!success]- Ver Resposta
> **Opção correta**: **c) `ftype Word.Document.12`**
> **Resposta**: `assoc` mapeia a extensão para o tipo lógico (`ProgID`), e **`ftype`** mostra o executável/comando associado a esse tipo lógico.
> * **Nota de referência**: [[Tipos de Dados e Associação de Ficheiros no Registry]]

### 8. Servidor secundário de um domínio DNS *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Réplica do servidor principal que copia periodicamente o conteúdo da zona.
> * **Nota de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]]

### 9. Saída de `nslookup -type=MX ipleiria.pt. 9.9.9.9` *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Na listagem, `ipleiria-pt.mail.protection.outlook.com` tem **`MX preference = 0`**, enquanto `mx01` e `mx02` têm **`10`**. Em registos MX, **menor valor numérico = maior prioridade**, logo o preferencial é o de preferência `0`.
> * **Notas de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]] · [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]]

### 10. Aplicação *Search Index DB Reporter (SIDR)*
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Possibilita **exportar/analisar a lista de ficheiros indexados** pelo serviço **WSearch** (Windows Search) do Windows 10/11.
> * **Nota de referência**: [[Windows Search]]

### 11. Comando `reg export HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\hivelist out.txt`
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Exporta o conteúdo da hierarquia/chave especificada (`...\hivelist`) para o ficheiro `out.txt` (não o Registry inteiro nem no sentido inverso).
> * **Nota de referência**: [[Ferramentas de Análise e Extração do Registry]]

### 12. *Application Compatibility Infrastructure* no Windows
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras**
> **Resposta**: Conjunto de mecanismos para garantir compatibilidade de aplicações mais antigas (a), tendo como exemplos forenses a **ShimCache** (b) e a **AmCache** (c).
> * **Notas de referência**: [[Mecanismos de Compatibilidade no Windows (WOW64, Shims, PCA, ShimCache e AmCache)]] · [[Application Compatibility e ShimCache (AppCompatCache)]] · [[AmCache - Arquitetura, Hives e Evolução para SQLite]]

### 13. Fórmula de entropia $E = L \cdot \log_2(R)$ e robustez de palavras-passe
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Quanto **maior** a entropia (maior comprimento $L$ e/ou diversidade $R$), maior o espaço de busca e **maior a probabilidade de a palavra-passe ser robusta** contra força bruta.
> * **Nota de referência**: [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]

### 14. Principal finalidade do *Event Viewer* no Windows
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Visualizar e analisar eventos registados no **Windows Event Log**.
> * **Nota de referência**: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]

### 15. Captura de ecrã do separador *App history* no Gestor de Tarefas
> [!success]- Ver Resposta
> **Opção correta**: **d) SRUM**
> **Resposta**: O separador *App history* (tempo de CPU, rede e notificações acumuladas por aplicação) é alimentado pelo serviço **SRUM (*System Resource Usage Monitor*)**.
> * **Nota de referência**: [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]]

---

## Grupo II — Desenvolvimento (5 valores)

### a) Porque é que programadores de software de espionagem para Windows evitam ativar o *Windows Error Reporting (WER)*?
> [!success]- Ver Tópicos de Resposta
> * Quando uma aplicação sofre um *crash*, o **WER** recolhe relatórios detalhados (`.wer`), metadados do processo, módulos carregados e frequentemente ***memory dumps* (`.dmp`)** — que ficam persistidos localmente no disco e podem ser enviados para os servidores da Microsoft.
> * Isso **expõe a presença do malware/spyware**, criando artefactos forenses persistentes que facilitam a sua deteção, análise de engenharia reversa (exposição de *payloads* ou chaves em memória) e descoberta de vulnerabilidades/técnicas usadas.
> * **Nota de referência**: [[Memory Dumps (.dmp) e Windows Error Reporting (WER)]]

### b) É possível a um software malicioso exfiltrar dados através de DNS? Justifique convenientemente. *(Cap. 5)*
> [!success]- Ver Tópicos de Resposta
> * **Sim (*DNS Tunneling* / exfiltração via DNS).**
> * **Mecanismo**: O malware codifica os dados roubados (ex.: em hexadecimal ou Base32/Base64) e coloca-os como **subdomínios** em pedidos DNS dirigidos a um domínio controlado pelo atacante (ex.: `<dados_codificados>.atacante.com`).
> * Quando o servidor DNS autoritativo do atacante recebe a consulta, extrai e reconstrói os dados. Como o tráfego DNS raramente é bloqueado nas redes corporativas, consegue contornar firewalls tradicionais.
> * **Nota de referência**: [[Ataques ao DNS e Abuso por Malware]]

---

## Navegação

* [[00 ASSI]] · [[Correção - Prova Teórica 2023.12.15 (Pós-Laboral)]] · [[Correção - Prova Teórica 2024.11.25 (Diurno)]]

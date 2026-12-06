---
title: Simulado 4 - Prova Teórica ASSI (Capítulos 1-4)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
tags:
  - assi
  - exame
  - simulado
  - revisao
aliases:
  - Simulado 4 ASSI
  - Prova Modelo 4 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-06
custom-width: 95
---

# Simulado 4 — Prova Escrita (sem consulta) — Enunciado Modelo D (Nível Difícil)

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica — Rasteiras, Correlação & Comandos CLI)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Leia cada opção com atenção redobrada — vários distratores contêm apenas um detalhe subtil trocado.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] Relativamente ao serviço *Volume Shadow Copy Service* (`VSS`) no Windows 10/11, qual das seguintes afirmações está totalmente correta?**
a) As *Shadow Copies* são armazenadas no hive `NTUSER.DAT` de cada utilizador e não podem ser apagadas mesmo com privilégios de Administrador
b) O utilitário `vssadmin` permite eliminar *Shadow Copies* a partir de uma conta de utilizador padrão sem necessidade de elevação de privilégios
c) Cada *Shadow Copy* duplica integralmente todos os ficheiros do volume, consumindo de imediato o mesmo espaço que a partição original
d) Nenhuma das outras

**2. [1 valor] Que artefacto do Windows Registry regista especificamente os caminhos de pastas locais, partilhas de rede ou URLs digitados manualmente pelo utilizador na barra de endereço do Windows Explorer, e em que hive reside?**
a) `ShellBags`, armazenado no hive `NTUSER.DAT`
b) `RunMRU`, armazenado no hive `USRCLASS.DAT`
c) `TypedPaths`, armazenado no hive `NTUSER.DAT`
d) `TypedPaths`, armazenado no hive `USRCLASS.DAT`

**3. [1 valor] Considerando a fórmula de entropia $E = L \cdot \log_2(R)$ e as diretrizes modernas do NIST (*SP 800-63-4*), qual das seguintes abordagens oferece o maior ganho real de resistência contra ataques de força bruta?**
a) Aumentar significativamente o comprimento $L$ (ex.: uma *passphrase* de várias palavras aleatórias) e verificar a senha contra listas de credenciais comprometidas
b) Manter um comprimento fixo de 8 carateres mas obrigar o utilizador a alterar a palavra-passe a cada 30 dias com símbolos obrigatórios
c) Aplicar substituições previsíveis (*leetspeak*, ex.: `P@ssw0rd1`) mantendo o comprimento reduzido, pois aumenta sempre exponencialmente a entropia real
d) Recorrer a perguntas de segurança biográficas como mecanismo principal de autenticação para compensar palavras-passe curtas

**4. [1 valor] Relativamente ao serviço *System Resource Usage Monitor* (`SRUM`) no Windows 10/11, qual das seguintes afirmações está totalmente correta?**
a) Armazena dados numa base de dados **SQLite3** (`SRUDB.dat`) e pode ser exportado nativamente com `powercfg /srumutil`
b) Armazena dados numa base de dados **ESE** (`SRUDB.dat`) e pode ser exportado nativamente com `powercfg /srumutil`
c) Armazena dados numa base de dados **ESE** (`ActivitiesCache.db`) e pode ser exportado nativamente com `wevtutil /srum`
d) Armazena dados numa base de dados **SQLite3** (`SRUDB.dat`) e regista apenas o histórico de navegação do Microsoft Edge

**5. [1 valor] Num sistema Windows 11, qual das seguintes afirmações compara corretamente `Prefetch`, `ShimCache` e `AmCache`?**
a) Tanto a `ShimCache` como o `Prefetch` guardam o *hash* SHA-1 dos executáveis, enquanto a `AmCache` regista apenas o contador de execuções
b) A `ShimCache` prova execução efetiva e identifica o utilizador; a `AmCache` reside no ficheiro `NTUSER.DAT` de cada conta
c) O `Prefetch` guarda apenas a última data de execução (limite de 128 ficheiros no W11), enquanto a `ShimCache` guarda as últimas 8 datas
d) O `Prefetch` prova execução (com contador e até 8 datas), a `AmCache` guarda metadados e *hash* SHA-1, e a `ShimCache` apenas prova presença no sistema

**6. [1 valor] Um atacante obtém uma lista vazada de pares `email:password` de uma loja online comprometida e utiliza um script automatizado para testar exatamente esses pares num portal bancário. Como se designa este ataque?**
a) *Credential Stuffing*
b) *Password Spraying*
c) *Rainbow Table Attack*
d) *Business Email Compromise (BEC)*

**7. [1 valor] Numa auditoria de palavras-passe com `Hashcat`, qual das seguintes palavras-passe NÃO corresponde à máscara `?u?l?l?l?d?d?s` num ataque de máscara (`-a 3`)?**
a) `Casa99!`
b) `Rede01#`
c) `PASS12@`
d) `Data42$`

**8. [1 valor] Relativamente ao gestor de palavras-passe `KeePassXC` e à segurança da área de transferência (*clipboard*), qual das seguintes afirmações está correta?**
a) A funcionalidade `KeeShare` cifra a área de transferência do Windows para impedir a captura de credenciais por *keyloggers* de *hardware*
b) O `KeePassXC` sincroniza automaticamente o cofre na *cloud* da Microsoft por omissão, dispensando cópias de segurança locais
c) Copiar uma palavra-passe para o *clipboard* do sistema operativo é imune a outros processos em execução sob o mesmo perfil de utilizador
d) Ativar a limpeza automática da área de transferência após poucos segundos ou recorrer ao *Auto-Type* mitiga o risco de *Copy-Paste Hijacking*

**9. [1 valor] Na norma europeia DIN 66399 (níveis `P-1` a `P-7`) para destruição de documentos impressos em papel com *shredders*, qual das seguintes afirmações está correta?**
a) O nível `P-1` produz partículas microscópicas exigidas para segredos de Estado, enquanto o `P-7` corresponde a corte em tiras largas
b) O grau de segurança cresce de `P-1` (tiras largas, facilmente reconstruíveis) até `P-7` (partículas mínimas para informação ultrassecreta)
c) A norma aplica-se exclusivamente à destruição magnética (*degaussing*) de discos rígidos HDD e fitas magnéticas LTO
d) A partir do nível `P-2` torna-se matematicamente impossível reconstruir documentos mesmo com recurso a software automatizado

**10. [1 valor] Um executivo deixa o portátil desligado num quarto de hotel durante o jantar; na sua ausência, alguém acede fisicamente ao equipamento e adultera o *bootloader* / firmware UEFI para capturar credenciais no arranque seguinte. Este ataque designa-se por…**
a) *Evil Maid*
b) *USB-Killer*
c) *StingRay (IMSI Catcher)*
d) *Quishing*

**11. [1 valor] Considere a seguinte regra YARA:**
```yara
rule analise_binaria {
  strings:
    $mz = { 4D 5A ?? [1-3] 50 45 }
    $str = "cmd.exe" fullword nocase
  condition:
    $mz at 0 and not $str
}
```
**Em qual das seguintes situações um ficheiro produz *match* nesta regra?**
a) Começa por `4D 5A`, seguido de 1 byte qualquer, depois 1 a 3 bytes quaisquer e `50 45`, e **contém** a palavra isolada `"CMD.EXE"`
b) Contém a sequência definida em `$mz` em qualquer posição do ficheiro e **não contém** a palavra `"cmd.exe"`
c) Começa no offset `0` por `4D 5A`, seguido de 1 byte qualquer, depois 1 a 3 bytes quaisquer e `50 45`, e **não contém** `"cmd.exe"` como palavra isolada (em qualquer capitalização)
d) Contém a string `"mycmd.exe"` algures no ficheiro e termina com os bytes `4D 5A 50 45`

**12. [1 valor] Num sistema Windows com sistema de ficheiros NTFS, qual das seguintes combinações de comandos permite listar os *Alternate Data Streams (ADS)* presentes nos ficheiros da diretoria atual?**
a) `dir /a` (CMD) ou `Get-ChildItem -Force` (PowerShell)
b) `dir /r` (CMD) ou `Get-Item -Path * -Stream *` (PowerShell)
c) `dir /s` (CMD) ou `Get-WinEvent -Stream *` (PowerShell)
d) `type /ads` (CMD) ou `wevtutil /ads` (PowerShell)

**13. [1 valor] Ao analisar um executável Windows (`.exe`) numa máquina Linux, o analista executa `strings malware.exe` (sem parâmetros) e não encontra uma URL que sabe estar embutida no binário em **UTF-16LE**. Qual é a causa e a solução correta?**
a) O `strings` em Linux só analisa binários ELF; é obrigatório converter previamente o `.exe` com `yarac`
b) O `strings` em Linux ignora por omissão strings com mais de 4 carateres; deve executar-se `strings -n 2`
c) O `strings` em Linux extrai apenas UTF-16BE por omissão; deve executar-se `strings -e s` para ler UTF-16LE
d) Por omissão o `strings` extrai apenas sequências de 1 byte (ASCII/UTF-8), omitindo UTF-16LE; deve usar-se `strings -e l` (ou `bstrings` no Windows)

**14. [1 valor] Qual das seguintes associações entre ferramenta forense de análise de logs e respetiva função está correta?**
a) `EvtxECmd` — executa regras SIGMA nativamente sobre ficheiros `.evtx` em sistemas Linux
b) `psloglist` — converte ficheiros `.evtx` offline para formato JSON estruturado para filtragem com `jq`
c) `evtx_dump` + `jq` — converte ficheiros `.evtx` binários para JSON em Linux e permite filtrar campos/eventos na linha de comandos
d) `Hayabusa` — compila regras YARA em formato binário a partir do log `Security` do Windows

**15. [1 valor] Qual das seguintes correspondências entre *Event ID*, canal/log do Windows e respetivo significado está totalmente correta?**
a) Event ID `1102` (log `System`) — Limpeza do registo de eventos `System`
b) Event ID `4104` (log `Microsoft-Windows-PowerShell/Operational`) — Registo de blocos de script PowerShell (*Script Block Logging*)
c) Event ID `7045` (log `Security`) — Tentativa de logon falhada com credenciais inválidas
d) Event ID `4624` (log `Application`) — Instalação de um novo serviço no sistema operativo

**16. [1 valor] Num servidor Windows com `Sysmon` (*Sysinternals*) instalado, qual é a combinação correta de *Event IDs* do Sysmon para correlacionar a criação de um processo suspeito (com linha de comandos e *hashes*) com uma ligação de rede iniciada por esse processo?**
a) Event ID `1` (*Process Create*) e Event ID `3` (*Network Connection*)
b) Event ID `3` (*Process Create*) e Event ID `1` (*Network Connection*)
c) Event ID `11` (*Process Create*) e Event ID `22` (*Network Connection*)
d) Event ID `4688` (*Process Create*) e Event ID `4624` (*Network Connection*)

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] Um utilizador afirma que *nunca* ligou nenhuma pen USB ao computador nem abriu um ficheiro confidencial `orcamento.pdf` que supostamente estava nessa pen (e que já não existe no computador). Descreva uma estratégia de correlação forense no Windows usando **pelo menos 3 artefactos distintos**, indicando o que cada um comprova e se permite ou não atribuir a ação ao utilizador.**

**b) [2 valores] Compare a finalidade e o funcionamento das regras **YARA** com as regras **SIGMA** numa resposta a incidentes, explicando em que tipo de evidência cada uma atua, como o modificador `base64` ou `xor` ajuda no YARA e como ambas se complementam na deteção de ameaças.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **d)** | **c)** | **a)** | **b)** | **d)** | **a)** | **c)** | **d)** | **b)** | **a)** | **c)** | **b)** | **d)** | **c)** | **b)** | **a)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **d) Nenhuma das outras** — As *Shadow Copies* são guardadas em `System Volume Information` (não no `NTUSER.DAT`), usam *copy-on-write* (gravando apenas blocos alterados, não duplicando 100% do disco) e exigem privilégios de Administrador no `vssadmin` — motivo pelo qual ransomware com elevação consegue apagá-las. Refs.: [[Volume Shadow Service (VSS) - Arquitetura e Funcionamento]] · [[Gestão e Manipulação de VSS (CLI, PowerShell e Permissões)]]
> 2. **c)** — `TypedPaths` reside em `NTUSER.DAT` e guarda caminhos digitados na barra de endereço do Explorer. (`ShellBags` está em `USRCLASS.DAT`; `RunMRU` é do diálogo Executar `Win+R` e está em `NTUSER.DAT`). Ref.: [[Artefactos Forenses de Interação do Utilizador (MRU e TypedPaths)]]
> 3. **a)** — Aumentar o comprimento $L$ tem impacto linear direto sobre $E = L \cdot \log_2(R)$ (muito superior a pequenos aumentos em $R$), e o NIST SP 800-63-4 recomenda *passphrases* longas + verificação contra listas comprometidas, desencorajando trocas periódicas arbitrárias e perguntas biográficas. Refs.: [[Segurança de Passwords, Paradigma xkcd e Diretrizes NIST (2003 vs SP 800-63-4)]] · [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]
> 4. **b)** — O SRUM usa base **ESE** (`SRUDB.dat`, não SQLite3) e é exportável nativamente com `powercfg /srumutil`. Refs.: [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]] · [[Análise Forense do SRUM e Ferramentas Nativas (powercfg)]]
> 5. **d)** — `Prefetch` prova execução (contador + até 8 datas, máx. 1024 no W10/11); `AmCache` guarda metadados + SHA-1; `ShimCache` (`HKLM\SYSTEM`) só prova presença no W10/11 e não identifica utilizador. Refs.: [[Extração da AmCache e Comparação Forense com a ShimCache]] · [[Taxonomia dos Artefactos de Execução no Windows]]
> 6. **a)** — Testar pares `email:password` vazados de outro serviço = ***Credential Stuffing***. (*Password Spraying* testa 1–2 passwords comuns contra muitas contas). Ref.: [[Limite do bcrypt (Okta Bypass), Credential Stuffing e Caso FortiBleed]]
> 7. **c)** — `?u?l?l?l?d?d?s` exige 1 maiúscula + **3 minúsculas** + 2 dígitos + 1 símbolo. `PASS12@` tem 4 maiúsculas (`PASS`), violando `?l?l?l`. Ref.: [[Cracking e Auditoria de Passwords com Hashcat (Hashcat 101 e Máscaras)]]
> 8. **d)** — Limpeza automática do *clipboard* ou *Auto-Type* mitigam *Copy-Paste Hijacking*. (`KeeShare` partilha entradas entre cofres locais; `KeePassXC` é offline/local). Ref.: [[Gestores de Passwords (Cloud vs KeePassXC), KeeShare e Copy-Paste Hijacking]]
> 9. **b)** — Na DIN 66399, a segurança aumenta de `P-1` (tiras largas) até `P-7` (partículas mínimas para dados ultrassecretos). Ref.: [[Decommissioning de Equipamentos, Destruição de Papel (P-1 a P-7) e Enquadramento Legal UE]]
> 10. **a)** — Acesso físico não autorizado a um dispositivo desacompanhado para adulterar *bootloader*/firmware = ***Evil Maid***. Ref.: [[Ataques Físicos em Viagens - Evil Maid (FlowCloud) e Burner Phones]]
> 11. **c)** — `$mz at 0` exige o padrão no offset `0` (`??` = 1 byte qualquer; `[1-3]` = 1 a 3 bytes quaisquer) **e** `not $str` exige a **ausência** da palavra isolada (`fullword`) `"cmd.exe"` (`nocase`). Ref.: [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]]
> 12. **b)** — `dir /r` (CMD) e `Get-Item -Path * -Stream *` (PowerShell) listam ADS. (`dir /a` e `-Force` listam apenas ficheiros ocultos/sistema). Ref.: [[Alternate Data Streams (ADS) no NTFS - Arquitetura, Manipulação em CMD e PowerShell]]
> 13. **d)** — Por omissão `strings` (Linux) só extrai strings de 1 byte (ASCII/UTF-8); para UTF-16LE usa-se `strings -e l` (ou `bstrings` no Windows). Refs.: [[Conceito de Strings e Comando strings em Unix-Linux]] · [[Eric Zimmerman bstrings - Parâmetros, Expressões Regulares e Exercícios]]
> 14. **c)** — `evtx_dump` converte `.evtx` para JSON em Linux e `jq` filtra/consulta campos. (`EvtxECmd` converte para CSV/JSON sem SIGMA; `Hayabusa` corre SIGMA, não YARA). Ref.: [[Extração e Análise Offline de EVTX (evtx_dump, jq, FullEventLogView e EvtxECmd)]]
> 15. **b)** — `4104` em `Microsoft-Windows-PowerShell/Operational` = *Script Block Logging*. (Rasteiras: `1102` é no log **`Security`**, enquanto limpeza do `System` é `104`; `7045` é novo serviço no `System`; `4624` é logon bem-sucedido no `Security`). Refs.: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]] · [[Deteção Forense de PowerShell e Persistência (Task Scheduler) em EVTX]]
> 16. **a)** — No Sysmon: **ID 1** = *Process Create* e **ID 3** = *Network Connection*. (`11` = FileCreate, `22` = DNS Query; `4688`/`4624` são do log `Security` nativo, não do Sysmon). Ref.: [[Monitorização Avançada com Sysmon (Sysinternals)]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) Correlação Forense (Pen USB + `orcamento.pdf` apagado)**:
>   * **Ligação da pen USB (sistema)**: Chave **`USBSTOR`** (e `MountedDevices` / `setupapi.dev.log`) no hive `SYSTEM` — comprova fabricante, modelo, número de série e datas de ligação da pen ao computador (artefacto de **sistema**, não identifica por si só o utilizador).
>   * **Abertura de `orcamento.pdf` por aquele utilizador**: **Ficheiros `.lnk`** (`%APPDATA%\...\Recent\`) e/ou **Jump Lists** (`AutomaticDestinations` do leitor de PDF) — residem no perfil do **utilizador** (atribuem a ação à conta), preservam o caminho completo (`E:\...\orcamento.pdf`), *timestamps* e o **número de série do volume** da pen USB mesmo após a remoção da pen ou eliminação do ficheiro.
>   * **Reforço adicional (utilizador)**: **`ShellBags`** (`USRCLASS.DAT`) comprovam navegação nas pastas da pen USB no Explorer; **`Thumbcache`** pode preservar a miniatura visual do PDF; **`Windows Search` / `Activity Timeline`** podem igualmente conter registos históricos.
>   * Refs.: [[Artefactos Forenses de Dispositivos USB]] · [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário]] · [[Jump Lists - Arquitetura, AppIDs e Carving]] · [[Matriz de Correlação Forense e Cronologia de Ativação dos Artefactos]]
> * **b) YARA vs. SIGMA**:
>   * **YARA**: Atua sobre **ficheiros binários/estáticos e memória** (padrões de texto, sequências hexadecimais, *magic bytes*, regex) para identificar e classificar malware ou artefactos. Os modificadores **`base64`** e **`xor`** permitem detetar strings mesmo quando ofuscadas/codificadas no ficheiro sem ter de escrever manualmente todas as variantes possíveis.
>   * **SIGMA**: Atua sobre **registos de eventos (*logs*, ex.: `.evtx`, Sysmon, SIEM)** usando um formato genérico em YAML independente da plataforma, descrevendo **comportamentos suspeitos** (ex.: criação de processos, comandos PowerShell, limpeza de logs).
>   * **Complementaridade**: YARA deteta o *artefacto/ficheiro* malicioso no disco ou memória (estático/conteúdo), enquanto SIGMA deteta a *atividade/comportamento* malicioso nos logs (incluindo ataques *fileless* ou abuso de LOLBins onde não existe binário malicioso tradicional).
>   * Refs.: [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]] · [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 3 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Simulado 1 - Prova Teórica ASSI (Capítulos 1-4)]]

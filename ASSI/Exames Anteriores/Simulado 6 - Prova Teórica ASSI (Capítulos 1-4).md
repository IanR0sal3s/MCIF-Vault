---
title: Simulado 6 - Prova Teórica ASSI (Capítulos 1-4)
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
  - Simulado 6 ASSI
  - Prova Modelo 6 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-06
custom-width: 100
---

# Simulado 6 — Prova Escrita (sem consulta) — Enunciado Modelo F (Ensaio Final)

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica — Simulação Final Pré-Exame)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Selecione a resposta mais completa.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] No Windows 11, qual é o papel do processo `svchost.exe` e como se pode inspecionar que serviços correm dentro de cada instância na linha de comandos?**
a) É um serviço exclusivo do *Windows Defender*, inspecionável apenas com `wevtutil`
b) Serve de hospedeiro (*Service Host*) para serviços implementados como DLLs, podendo listar-se os serviços associados a cada processo com `tasklist /svc`
c) Substitui o *Windows Explorer* na gestão de janelas gráficas, sendo inspecionável com `assoc /svc`
d) É o ficheiro binário onde ficam armazenados todos os eventos do log `Security`

**2. [1 valor] Numa consola de administrador do Windows, o que faz o comando `reg export HKLM\SYSTEM\CurrentControlSet\Services\USBSTOR usb.reg`?**
a) Importa o conteúdo do ficheiro `usb.reg` para a chave `USBSTOR` do *Registry*
b) Exporta a totalidade do *Windows Registry* para o ficheiro `usb.reg`
c) Apaga permanentemente o histórico de dispositivos USB da chave `USBSTOR`
d) Exporta apenas a hierarquia da chave especificada (`...\USBSTOR`) para o ficheiro `usb.reg`

**3. [1 valor] Ao executar `assoc .pdf` numa consola `cmd.exe`, obtém-se `.pdf=AcroExch.Document.DC`. Que comando permite confirmar o executável e os argumentos lançados quando o utilizador faz duplo clique num ficheiro `.pdf`?**
a) `ftype AcroExch.Document.DC`
b) `type AcroExch.Document.DC`
c) `assoc AcroExch.Document.DC`
d) `dir AcroExch.Document.DC`

**4. [1 valor] Em análise forense do *Windows Registry*, qual das seguintes correspondências entre artefacto, *hive* físico e âmbito (sistema vs. utilizador) está totalmente correta?**
a) `USBSTOR` $\rightarrow$ `NTUSER.DAT` (âmbito de utilizador)
b) `ShellBags` $\rightarrow$ `SYSTEM` (âmbito de sistema)
c) `TypedPaths` $\rightarrow$ `NTUSER.DAT` (âmbito de utilizador)
d) `UserAssist` $\rightarrow$ `USRCLASS.DAT` (âmbito de sistema)

**5. [1 valor] Relativamente aos artefactos de execução e compatibilidade no Windows 10/11, qual das seguintes afirmações está correta?**
a) O limite máximo de ficheiros `.pf` na pasta `C:\Windows\Prefetch` mantém-se em `128` ficheiros no Windows 11
b) A `AmCache` (`Amcache.hve`) regista metadados de ficheiros/programas incluindo o seu *hash* SHA-1, enquanto a `ShimCache` (`HKLM\SYSTEM`) apenas regista presença/existência sem provar execução
c) A `ShimCache` guarda as últimas 8 datas de execução de cada binário e identifica diretamente o utilizador que o lançou
d) O `Prefetch` é armazenado dentro de `NTUSER.DAT` e analisado com a ferramenta `SIDR`

**6. [1 valor] Que valor forense têm respetivamente a `Thumbcache` e os ficheiros `TabState` do Bloco de Notas moderno (*Notepad*) no Windows 11?**
a) A `Thumbcache` preserva miniaturas de ficheiros visualizados mesmo após apagamento; o `TabState` do Notepad persiste o conteúdo de separadores abertos mesmo que o utilizador não os tenha guardado manualmente
b) A `Thumbcache` regista ligações de rede de aplicações UWP; o `TabState` guarda exclusivamente o histórico de comandos da PowerShell
c) Ambos são artefactos globais do hive `SYSTEM` que não permitem associação a contas de utilizador
d) Nenhum deles persiste informação após o encerramento normal do computador

**7. [1 valor] Através do utilitário `ent` em Linux calculou-se a entropia de um ficheiro `relatorio.dat`, obtendo-se `Entropy = 4.182310 bits per byte`. O que se pode concluir?**
a) O ficheiro apresenta entropia próxima do máximo teórico, tratando-se quase certamente de um ficheiro cifrado com AES
b) O ficheiro está obrigatoriamente compactado em formato `.7z` ou `.zip`
c) O ficheiro apresenta uma entropia moderada (compatível com texto simples ou dados pouco comprimidos), não indicando cifragem nem compressão forte
d) O valor é inválido porque a entropia em bits por byte varia entre `0` e `64`

**8. [1 valor] Qual das seguintes afirmações sobre algoritmos de *hashing* de palavras-passe está correta?**
a) `SHA-256` simples sem *salt* é o algoritmo preferencial do NIST para armazenar passwords devido à sua elevada velocidade em GPU
b) `MD5` com *salt* fixo global é equivalente em segurança ao `Argon2` contra ataques offline
c) `bcrypt` não apresenta qualquer limite de comprimento para a entrada, processando integralmente passwords de 200 bytes
d) Nenhuma das outras

**9. [1 valor] Porque é que, ao guardar palavras-passe numa base de dados com `Argon2` ou `PBKDF2`, o ***salt* único por utilizador** continua a ser eficaz mesmo se o atacante roubar a base de dados inteira (onde os *salts* estão visíveis)?**
a) Porque o *salt* cifra o *hash* de forma reversível usando uma chave assimétrica privada
b) Porque impede o uso de *rainbow tables* pré-calculadas e garante que dois utilizadores com a mesma password produzem *hashes* distintos, obrigando a atacar cada conta individualmente
c) Porque impede fisicamente a extração da base de dados através de ataques de *SQL Injection*
d) Porque reduz o número de iterações do algoritmo de *key stretching* para acelerar o login

**10. [1 valor] Qual das seguintes correspondências entre conceito/ferramenta de segurança USB e a sua descrição está correta?**
a) `ValiDrive` — dispositivo malicioso que injeta descargas elétricas de alta tensão para destruir portas USB
b) `USB-Killer` — utilitário forense usado para verificar se uma pen USB reporta capacidade falsa
c) `BadUSB` (*Rubber Ducky*) — dispositivo USB que emula um teclado HID para injetar comandos maliciosos a alta velocidade
d) `VeraCrypt` — ataque que força o *downgrade* da rede móvel para 2G para enviar SMS falsificados

**11. [1 valor] Porque é que sobrescrever um ficheiro individual num disco **SSD** não garante a eliminação definitiva dos dados sensíveis da memória NAND?**
a) Porque o controlador do SSD utiliza *Flash Translation Layer* (FTL), *wear leveling* e áreas de *over-provisioning*, redirecionando as novas escritas para outros blocos físicos e deixando cópias residuais nos blocos antigos
b) Porque os discos SSD utilizam pratos magnéticos rotativos que exigem obrigatoriamente um *degausser* industrial
c) Porque o sistema de ficheiros NTFS impede qualquer escrita em discos SSD após a instalação do Windows
d) Porque o *Windows Search* restaura automaticamente qualquer ficheiro sobrescrito no SSD

**12. [1 valor] Relativamente às ferramentas `yara`, `yarac`, `YARA-X` (`yr`) e `LOKI`, qual das seguintes afirmações está correta?**
a) Uma regra YARA só pode ser executada se for previamente compilada com `yarac`, sendo impossível correr regras em texto
b) O `LOKI` serve exclusivamente para compilar regras YARA em formato binário mais rápido
c) O `YARA-X` (`yr`) é um módulo do Windows Event Log para exportar ficheiros `.evtx`
d) O `yarac` pré-compila regras YARA para acelerar a execução; o `YARA-X` (`yr`) é a reimplementação moderna em Rust; e o `LOKI` é um scanner de IOCs que combina regras YARA, *hashes* e regex

**13. [1 valor] Ao inspecionar um executável Windows (`.exe`) à procura de URLs e caminhos embutidos, qual é a vantagem prática de usar `strings -e l` (em Linux) ou `bstrings` (em Windows) face ao comando `strings` simples sem opções?**
a) Permite descompilar automaticamente o executável para código-fonte C++ legível
b) Permite extrair strings codificadas em **UTF-16LE** (2 bytes por caráter, muito comuns no Windows), que o `strings` padrão (ASCII/1 byte) omite, oferecendo o `bstrings` ainda filtros e regex integrados
c) Permite remover a ADS `Zone.Identifier` (MOTW) de ficheiros executáveis sem privilégios de administrador
d) Permite ler diretamente a base de dados cifrada do `SRUM` em tempo real

**14. [1 valor] Um utilizador descarrega `fatura.zip` pelo browser e extrai o seu conteúdo com o `7-Zip` (configuração por omissão). Que afirmação descreve corretamente o estado do *Mark of the Web* (`MOTW`) e como verificá-lo em NTFS?**
a) O `7-Zip` propaga automaticamente a ADS `Zone.Identifier` para todos os ficheiros extraídos, verificável com `dir /a`
b) O ficheiro `.zip` perde a MOTW no momento do download, mas os ficheiros extraídos ganham `ZoneId=3`, verificável com `dir /s`
c) O ficheiro `fatura.zip` tem a ADS `Zone.Identifier` (`ZoneId=3`), mas o `7-Zip` por omissão não a propaga para os ficheiros extraídos — o que pode ser verificado com `dir /r` ou `Get-Item -Stream *`
d) A MOTW é removida pelo Windows Defender SmartScreen assim que o ficheiro é guardado em NTFS

**15. [1 valor] Qual das seguintes afirmações sobre os ficheiros `.evtx` do *Windows Event Log* e os seus *Event IDs* críticos está correta?**
a) Os ficheiros `.evtx` são binários (XML binário), podem ser analisados noutras plataformas (ex.: `evtx_dump` em Linux), sendo o Event ID `1102` (log `Security`) indicador de limpeza do registo de auditoria e o `7045` (log `System`) indicador de novo serviço instalado
b) Os ficheiros `.evtx` são ficheiros de texto simples legíveis diretamente no Bloco de Notas e exclusivos de sistemas Windows
c) O Event ID `1102` regista logons bem-sucedidos no log `Application` e o Event ID `7045` regista tentativas de logon falhadas no log `Security`
d) Os ficheiros `.evtx` só existem quando o `Sysmon` da Sysinternals está instalado na máquina

**16. [1 valor] Qual das seguintes associações entre ferramenta de análise forense de logs e respetiva função está totalmente correta?**
a) `Timeline Explorer` — compila regras SIGMA em binários executáveis para Linux
b) `Hayabusa` — edita chaves do *Windows Registry* em modo gráfico (substituto do `regedit`)
c) `Sysmon` — extrai strings ASCII e Unicode de ficheiros compactados `.zip`
d) `Chainsaw` e `Hayabusa` — analisam grandes volumes de `.evtx` aplicando regras **SIGMA** (*threat hunting*), enquanto o `Timeline Explorer` permite carregar e filtrar ficheiros CSV de *timeline*

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] Explique porque é que o *Windows Registry* é considerado uma base de dados hierárquica, clarifique se fisicamente corresponde a um único ficheiro (indicando exemplos de *hives* de sistema e de utilizador) e nomeie dois artefactos forenses armazenados no Registry que permitem atribuir atividade diretamente a uma conta de utilizador.**

**b) [2 valores] Uma empresa pretende proceder ao *decommissioning* de equipamentos antigos contendo discos magnéticos (HDD), discos SSD/NVMe e arquivos confidenciais em papel. Indique e justifique o procedimento seguro recomendado para cada um dos três suportes, explicando porque é que a formatação comum é insuficiente e porque o *degaussing* não funciona em SSDs.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **b)** | **d)** | **a)** | **c)** | **b)** | **a)** | **c)** | **d)** | **b)** | **c)** | **a)** | **d)** | **b)** | **c)** | **a)** | **d)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **b)** — `svchost.exe` aloja serviços Windows implementados como DLLs; `tasklist /svc` lista os serviços em cada processo. Refs.: [[svchost.exe]] · [[Processos e linha de comandos no Windows]]
> 2. **d)** — `reg export <chave> <ficheiro>` exporta apenas a hierarquia da chave indicada para o ficheiro `.reg`. Ref.: [[Ferramentas de Análise e Extração do Registry]]
> 3. **a)** — `assoc` devolve o `ProgID` (`AcroExch.Document.DC`); `ftype` devolve o executável associado a esse `ProgID`. Ref.: [[Tipos de Dados e Associação de Ficheiros no Registry]]
> 4. **c)** — `TypedPaths` reside em `NTUSER.DAT` (utilizador). (`USBSTOR` = `SYSTEM`/sistema; `ShellBags` = `USRCLASS.DAT`/utilizador; `UserAssist` = `NTUSER.DAT`/utilizador). Refs.: [[Artefactos Forenses de Interação do Utilizador (MRU e TypedPaths)]] · [[Artefacto Forense ShellBags]] · [[Artefactos Forenses de Dispositivos USB]]
> 5. **b)** — `AmCache` guarda metadados + SHA-1; `ShimCache` (`HKLM\SYSTEM`) só prova presença no W10/11. (`Prefetch` tem limite `1024` em `C:\Windows\Prefetch` e é analisado com `PECmd`). Refs.: [[Extração da AmCache e Comparação Forense com a ShimCache]] · [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]]
> 6. **a)** — `Thumbcache` preserva miniaturas após apagamento; `TabState` do Notepad W11 persiste separadores não guardados. Refs.: [[Caches de Ícones e Miniaturas (IconCache e Thumbcache)]] · [[Artefacto Forense do Bloco de Notas (Notepad Windows 11)]]
> 7. **c)** — `~4.18 bits/byte` é entropia moderada (típica de texto simples), longe do máximo `8 bits/byte` (~`7.5–8.0` para cifrado/compactado). Ref.: [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]
> 8. **d) Nenhuma das outras** — `SHA-256` simples e `MD5` são demasiado rápidos/inseguros para passwords (usa-se `Argon2`/`bcrypt`/`PBKDF2` + *salt* único); e o `bcrypt` **trunca aos 72 bytes** (c falsa). Refs.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]] · [[Limite do bcrypt (Okta Bypass), Credential Stuffing e Caso FortiBleed]]
> 9. **b)** — Mesmo visível na BD, o *salt* único por utilizador inutiliza *rainbow tables* e garante *hashes* diferentes para passwords iguais. Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]
> 10. **c)** — *BadUSB* / *Rubber Ducky* emula um teclado HID. (`ValiDrive` testa pens falsas; `USB-Killer` usa descargas elétricas; `VeraCrypt` cifra volumes). Refs.: [[Vetores de Ataque USB (BadUSB, Rubber Ducky, LNK, USB-Killer) e Defesas (GPO, Pad Jack, ESD Dogs)]] · [[Pen Drives USB Falsas e Verificação com ValiDrive (Ficha 11)]]
> 11. **a)** — FTL, *wear leveling* e *over-provisioning* redirecionam escritas para novos blocos NAND, deixando cópias residuais nos blocos antigos. Ref.: [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]]
> 12. **d)** — `yarac` compila regras YARA; `YARA-X` (`yr`) é a reimplementação em Rust; `LOKI` é scanner de IOCs (YARA + hashes + regex). Refs.: [[Execução e Compilação no YARA (yara e yarac), Casos Reais (UPX, WannaCry) e LLMs]] · [[YARA-X (Reimplementação em Rust) e Ferramenta CLI yr]] · [[Scanner de IOCs LOKI (Versão Python) - Métodos de Deteção e Configuração]]
> 13. **b)** — `strings -e l` (Linux) e `bstrings` (Windows) extraem UTF-16LE (omitido pelo `strings` padrão de 1 byte), oferecendo `bstrings` regex e filtros. Refs.: [[Conceito de Strings e Comando strings em Unix-Linux]] · [[Eric Zimmerman bstrings - Parâmetros, Expressões Regulares e Exercícios]]
> 14. **c)** — `fatura.zip` recebe `Zone.Identifier` (`ZoneId=3`), mas `7-Zip` por omissão não a propaga; verifica-se com `dir /r` ou `Get-Item -Stream *`. Refs.: [[Exceções à MOTW (Ficheiros Compactados, 7-Zip, certutil LOLBin) e Microsoft Defender SmartScreen]] · [[Alternate Data Streams (ADS) no NTFS - Arquitetura, Manipulação em CMD e PowerShell]]
> 15. **a)** — `.evtx` são binários (XML binário), analisáveis em Linux (`evtx_dump`), `1102` = limpeza de `Security`, `7045` = novo serviço em `System`. Refs.: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]] · [[Extração e Análise Offline de EVTX (evtx_dump, jq, FullEventLogView e EvtxECmd)]]
> 16. **d)** — `Chainsaw` e `Hayabusa` correm regras **SIGMA** sobre `.evtx`; `Timeline Explorer` carrega e filtra CSVs de *timeline*. Ref.: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) Windows Registry (Hierarquia, Hives e Atribuição ao Utilizador)**:
>   * **Base de dados hierárquica**: Organizada em **estrutura de árvore** (semelhante a pastas/ficheiros), partindo de chaves raiz (`HKLM`, `HKCU`, `HKU`, `HKCR`, `HKCC`) que se ramificam em chaves, subchaves e valores (nome, tipo e dados).
>   * **Ficheiros físicos (*hives*)**: **Não** é um único ficheiro — está fragmentado em múltiplos *hives* de sistema em `C:\Windows\System32\config\` (`SYSTEM`, `SOFTWARE`, `SAM`, `SECURITY`, `DEFAULT`), *hives* por utilizador (`NTUSER.DAT` e `USRCLASS.DAT`) e chaves voláteis criadas apenas em RAM (`HARDWARE`).
>   * **Dois artefactos de utilizador no Registry** (qualquer par válido): **`UserAssist`** (`NTUSER.DAT`, execução GUI em ROT13), **`ShellBags`** (`USRCLASS.DAT`, pastas navegadas no Explorer), **`TypedPaths` / `RunMRU`** (`NTUSER.DAT`), ou **`BAM`** (`HKLM\SYSTEM`, indexado pelo **SID** do utilizador).
>   * Refs.: [[Estrutura e Hives do Windows Registry]] · [[Artefacto Forense UserAssist]] · [[Artefacto Forense ShellBags]]
> * **b) *Decommissioning* (HDD, SSD/NVMe e Papel)**:
>   * **Porque falha a formatação simples**: Apenas apaga/recria metadados do sistema de ficheiros (ex.: tabela MFT), mantendo os dados recuperáveis via *carving*.
>   * **Discos Magnéticos (HDD)**: ***Wiping*** (sobrescrita segura completa), ***Degaussing*** (campo magnético intenso que destrói a gravação magnética) ou **destruição física** (trituração/perfuração).
>   * **Discos SSD / NVMe**: O *degaussing* **não funciona** porque SSDs armazenam carga elétrica em células de memória flash NAND (não magnetismo), e a sobrescrita simples falha devido ao **FTL**, ***wear leveling*** e ***over-provisioning***. Deve usar-se **`Secure Erase` / *Crypto Erase*** do fabricante (que limpa células ou destrói a chave interna de cifragem) ou **destruição física** certificada.
>   * **Papel**: Destruição com *shredders* adequados ao nível de confidencialidade segundo a norma **DIN 66399 (`P-1` a `P-7`)**, usando corte em partículas finas (`P-4` a `P-7`) para evitar reconstrução manual ou automatizada (ou incineração/desintegração).
>   * Refs.: [[Sanitização e Destruição de Discos Magnéticos (HDDs) - Wiping, Degaussing e Destruição Física]] · [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]] · [[Decommissioning de Equipamentos, Destruição de Papel (P-1 a P-7) e Enquadramento Legal UE]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 5 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Simulado 1 - Prova Teórica ASSI (Capítulos 1-4)]]

---
title: Simulado 5 - Exame AFD1 (Capítulos 1-7)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
tags:
  - afd1
  - exame
  - simulado
  - revisao
aliases:
  - Simulado 5 AFD1
  - Prova Modelo 5 AFD1
fonte_aula: "Capítulos 1 a 7 de AFD1 (Estrutura: 15×6% + Q9 a 10% = 100%)"
atualizado: 2026-12-14
custom-width: 95
---

# Simulado 5 — Exame AFD1 (Capítulos 1 a 7) *(Resolvido)*

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: Pipeline Linux de Aquisição (`dcfldd`) e Montagem Segura de `EWF` (`ewfmount` vs. `xmount`)

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * **Modo Estudo Rápido**: prova já resolvida diretamente por baixo de cada pergunta para revisão acelerada.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4, Q9 [10%] (22%) | Q5, Q6 (12%) | Q7, Q8 (12%) | Q10, Q11 (12%) | Q12, Q13 (12%) | Q14, Q15, Q16 (18%) |

---

## Enunciado e Resoluções

1. **[6% · Cap. 1]** Quais são os **4 requisitos** que a **evidência digital** deve cumprir para ser aceite em tribunal? Como se aplica o **método científico** na fase de reconstrução de eventos (por exemplo, perante uma *Trojan defense*)?

> [!success] Resposta
> **4 requisitos:** **Admissível** (*admissible*), **Autêntica** (*authentic*), **Precisa/Exata** (*accurate*) e **Completa** (*complete*). No **método científico**, o perito formula uma hipótese e procura ativamente evidências que a **refutem** (provem que é impossível) — por exemplo, numa *Trojan defense* (o suspeito alega que foi *malware*), o perito reconstrói os eventos para verificar se há provas de ação humana direta no browser ou ausência de *malware* compatível. Refs.: [[Investigação Digital e Evidência Digital]] · [[Pesquisa de Evidências e Reconstrução de Eventos]]

2. **[6% · Cap. 1]** Na **Rota da Evidência Digital**, quando a localização exata da evidência é desconhecida, de que condição depende poder efetuar **Triagem (*Data Sorting*)** no local e que precauções técnicas exige?

> [!success] Resposta
> A **Triagem (*Data Sorting*)** no local **só pode ser efetuada se existir autorização legal expressa**; sem autorização, o *first responder* deve avançar diretamente para a **Preservação** (apreender/adquirir tudo). Quando autorizada, deve recorrer exclusivamente a **ferramentas portáteis (*portable*)** (para não instalar software nem contaminar o sistema) e registar todas as ações realizadas. Refs.: [[Princípios e Rota do Manuseamento de Evidência Digital]] · [[Diretrizes de Manuseamento - Identificação, Preservação, Isolamento e Correlação]]

3. **[6% · Cap. 2]** Que **3 ficheiros obrigatórios** devem permanecer numa **disquete de arranque MS-DOS forense** e para que servem os comandos `format a: /U /S` e `attrib -H -R -S` na sua preparação? Além disso, qual é a função de **`conv=fdatasync`** ao gravar uma ISO forense numa pen USB com `dd` em Linux?

> [!success] Resposta
> Os **3 ficheiros obrigatórios** são **`IO.SYS`** (nos slides: `O.SYS`/`IO.SYS`), **`MSDOS.SYS`** e **`COMMAND.COM`**. `format a: /U /S` formata incondicionalmente (`/U`) e transfere os ficheiros de sistema (`/S`); `attrib -H -R -S` remove os atributos *Hidden*, *Read-only* e *System* para permitir apagar ficheiros opcionais indesejados (ex.: `DRVSPACE.BIN`). No Linux, **`conv=fdatasync`** garante que todos os dados em *buffer* são **efetivamente gravados fisicamente** na pen USB antes de o comando terminar. Ref.: [[Dispositivos de Arranque Forense - Disquetes DOS, Live CDs Linux, WinFE e USB]]

4. **[6% · Cap. 2]** Compara as ferramentas gráficas **`Guymager`**, **`Paladin Toolbox`**, **`Tableau Imager`** e **`FTK Imager`** indicando: (i) quais suportam **aquisição lógica** (recomendada para SSDs); (ii) qual identifica e lê **`HPA`/`DCO`**; (iii) onde editar configurações do `Guymager`; e (iv) porque se usa `split = 4 096 MB` no `FTK Imager`.

> [!success] Resposta
> * **Aquisição lógica (SSDs):** suportada por **`Paladin Toolbox`** (Linux) e **`FTK Imager`** (Windows); **não** suportada por `Guymager` nem `Tableau Imager`.
> * **Lê `HPA` e `DCO`:** **`Tableau Imager`** (funciona exclusivamente com *write blockers* Tableau).
> * **Configuração do `Guymager`:** editar **apenas `/etc/guymager/local.cfg`** (nunca `/etc/guymager/guymager.cfg`).
> * **`split = 4 096 MB` no `FTK Imager`:** garante compatibilidade com discos de destino formatados em **`FAT32`** (limite máximo de `4 GB` por ficheiro).
> Refs.: [[Ferramentas Gráficas de Aquisição Forense (Guymager, Paladin Toolbox, Tableau Imager e FTK Imager)]] · [[Exercícios Práticos e de Projeto - WinFE e Aquisição Forense com FTK Imager]]

5. **[6% · Cap. 3]** Explica porque é que **codificação (*encoding*) não é encriptação (*encryption*)** e distingue **Base16**, **Base64** e **Base58** quanto ao alfabeto, *padding* e casos de uso típicos.

> [!success] Resposta
> A **encriptação** protege a confidencialidade usando uma **chave secreta**; a **codificação** **não usa qualquer chave**, é totalmente reversível, inflaciona o tamanho dos dados e serve apenas para compatibilidade em canais textuais.
> * **Base16 (Hex):** `0–9, A–F`, **duplica** o tamanho (exibição de *hashes*).
> * **Base64:** `A–Z, a–z, 0–9, +, /`, comprimento múltiplo de 4 com **`=`** como *padding* final (**MIME** em email, **OpenPGP**).
> * **Base58:** remove `+`, `/` e os 4 caracteres ambíguos **`0`, `O`, `I`, `l`** para evitar erros humanos (**Bitcoin**).
> Ref.: [[Codificação Binário-para-Texto (Base16, Base64 e Base58)]]

6. **[6% · Cap. 3]** Como é representada a palavra **`"Olá"`** (`'O'=0x4F`, `'l'=0x6C`) em **Latin-1**, **UTF-8** e **UTF-16LE**? Quais destas codificações sofrem influência do ***endianness***?

> [!success] Resposta
> * **Latin-1 (`ISO-8859-1`):** `4F 6C` **`E1`** (`'á'` ocupa 1 byte) — **não** sofre *endianness*.
> * **UTF-8:** `4F 6C` **`C3 A1`** (`'á'` ocupa 2 bytes) — **não** sofre *endianness* (lido byte a byte).
> * **UTF-16LE (Windows):** **`4F 00 6C 00 E1 00`** (2 bytes por carácter com `00` à direita) — **sofre *endianness*** (tal como UTF-32).
> Ref.: [[Codificação de Caracteres - ASCII, Latin-1 e Unicode]]

7. **[6% · Cap. 4]** Distingue memória Flash **`NOR`** de **`NAND`** e compara a **unidade mínima de escrita** versus a **unidade mínima de apagamento (*bad block*)** entre um **`HDD`** e um **`SSD`**.

> [!success] Resposta
> * **`NOR` vs. `NAND`:** `NOR` tem baixa capacidade (`< 16 MB`), usada na **BIOS**, permite execução direta sem RAM e tem escrita lenta (até 5 s); `NAND` tem alta densidade, usada em **SSDs e pens USB**, escrita rápida (até 4 ms) e acesso por blocos.
> * **Escrita vs. Apagamento:** num **`HDD`**, tanto a escrita como o apagamento operam sobre **1 setor (`512 B`)**. Num **`SSD` (`NAND`)**, a escrita mínima é **1 setor** (`512` ou `2 048 B`), mas o apagamento (e a marcação de *bad block*) obriga a apagar **1 bloco inteiro** (`16`, `32` ou `64` setores, tipicamente **`128 KB`**).
> Ref.: [[Cheat Sheet - Dispositivos de Armazenamento (HDD, ATA-SCSI, SSD e M.2)]]

8. **[6% · Cap. 4]** Um disco **`SATA-3`** pode ser ligado a uma controladora **`SAS`**? E um disco **`SAS`** a uma controladora **`SATA`**? Explica ainda porque se prefere **Direct Access** à leitura **via BIOS** na aquisição forense de discos.

> [!success] Resposta
> A compatibilidade é **assimétrica**: uma controladora **`SAS`** aceita discos **`SATA-2+`** (retrocompatibilidade), mas uma controladora **`SATA`** doméstica **não** suporta discos **`SAS`**. Na aquisição, prefere-se **Direct Access** (falar diretamente com o controlador do disco) porque a leitura **via BIOS** pode reportar uma geometria/tamanho incorreto em discos grandes, truncando a cópia. Refs.: [[Interface SCSI, SAS e Comparação SCSI vs ATA]] · [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]]

9. **[10% · Cap. 2 — Questão Prática]** Analisa o seguinte comando de aquisição em Linux:
   ```bash
   dcfldd if=/dev/sdb hash=md5,sha256 hashwindow=1G md5log=md5.txt sha256log=sha256.txt hashconv=after bs=512 conv=noerror,sync split=10G splitformat=aa of=image.dd
   ```
   Explica a função forense de **`bs=512`** (face a um `bs` grande num disco com *bad sectors*), **`hashwindow=1G`**, **`hashconv=after`** e **`conv=noerror,sync`**. Em seguida, explica como montar em Linux uma imagem em formato **`EWF` (`.E01`)** comparando a abordagem **`ewfmount` + `mount`** com **`xmount` + `udisksctl`**, indicando qual é mais segura e porquê.

> [!success] Resposta
> * **`bs=512`**: alinha o tamanho de bloco com o setor físico do HDD — com um `bs` grande, **1 único *bad sector* invalida o bloco inteiro**, desperdiçando muitos setores bons.
> * **`hashwindow=1G`**: gera hashes parciais por janelas de `1 GB` (impede que 1 bit corrompido invalide a verificação da imagem inteira e permite detetar blocos repetidos de zeros).
> * **`conv=noerror,sync`**: `noerror` impede de abortar em erros de leitura; `sync` preenche os setores ilegíveis com zeros (`0x00`) preservando o **alinhamento dos offsets**.
> * **`hashconv=after`**: garante que o hash é calculado **depois** de o `sync` inserir os zeros, fazendo o hash coincidir exatamente com a imagem final gravada!
> * **Montagem `EWF` (`ewfmount` vs. `xmount`):**
>   * **`ewfmount` + `mount`** exige `sudo`, expõe o `.E01` como `RAW` (`/mnt/raw/ewf1`) e monta *read-only* com `offset=$[63*512]` (permite opções NTFS como `show_sys_files,streams_interface=windows` para ver `$MFT` e `ADS`).
>   * **`xmount` + `udisksctl`** (`xmount --in ewf ... --out raw --cache cachefile /mnt` + `udisksctl loop-setup` / `mount`) é a opção **mais segura** porque corre **sem `sudo`** e **emula qualquer escrita num ficheiro de *cache*** separado, mantendo a imagem `.E01` original 100% intacta.
> Refs.: [[Aquisição em Linha de Comandos no Linux - dcfldd e Derivados do dd]] · [[Aquisição e Montagem em Linux - Formato EWF (ewf-tools, ewfmount e xmount)]]

10. **[6% · Cap. 5]** No **Autopsy**, explica a relação de dependência entre **File Type Identification** e **Extension Mismatch Detector**, indica o papel do módulo **E01 Verifier** e onde se configura o número de *threads* de *ingest*.

> [!success] Resposta
> O **File Type Identification** (motor **Apache Tika**) identifica o tipo real de cada ficheiro pela assinatura interna sem gerar output próprio; o **Extension Mismatch Detector** depende dele para comparar esse tipo real com a extensão do ficheiro e alertar camuflagem (embora gere falsos positivos). O **E01 Verifier** valida o hash embutido nas imagens `.E01` antes de processar para detetar corrupção. O *multi-threading* configura-se em **`Tools -> Options -> Ingest -> Settings`**. Refs.: [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]] · [[Cheat Sheet - Autopsy, Ingest Modules e Fluxo de Investigação]]

11. **[6% · Cap. 5]** Enumera as **4 áreas principais do *Tree Viewer*** do Autopsy, distingue as ferramentas **Image Gallery** e **File Search**, e indica as **2 vistas** disponíveis na **Timeline** (bem como as 3 categorias de eventos que agrega).

> [!success] Resposta
> * **4 áreas do *Tree Viewer*:** `Data sources`, `Views`, `Results` (inclui `Tags`) e `Reports`.
> * **`Image Gallery`** agrupa e facilita a triagem visual/catalogação de imagens; **`File Search`** pesquisa ficheiros por atributos (*Name*, *Size*, *MIME type*, *Date*, *Good/Bad*).
> * **Timeline:** possui 2 vistas (**`Histogram`** e **`Detailed view`**) e agrega 3 categorias de eventos: **Ficheiros (`MACB`)**, **Internet** (*downloads*, *cookies*, *bookmarks*, histórico, pesquisas) e **Outros** (mensagens, chamadas, emails, GPS).
> Refs.: [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] · [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]]

12. **[6% · Cap. 6]** Porque é que o **`RegistryReport`** não serve para inspecionar o Registry do Windows que está em execução? Como pode o **`FTK Imager Lite`** resolver a extração de hives bloqueados num ambiente `WinFE`, e que artefacto específico do `NTFS` ele consegue ainda identificar?

> [!success] Resposta
> Porque o **`RegistryReport`** foi desenhado para analisar **ficheiros de hives já extraídos** (não acede diretamente às chaves bloqueadas do SO em execução). O **`FTK Imager Lite`** (portátil, ideal para `WinFE`) contorna os bloqueios do SO permitindo **copiar ficheiros protegidos/bloqueados** (como `SAM`, `SYSTEM`, `SOFTWARE`, `NTUSER.DAT`) diretamente do sistema de ficheiros, além de identificar **`ADS` (*Alternate Data Streams*)** no `NTFS`. Refs.: [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]] · [[Ferramentas Portáteis de Triagem, Pesquisa e FTK Imager Lite]]

13. **[6% · Cap. 6]** Se optares por fazer uma **clonagem (*cloning*)** para um disco de destino de capacidade superior à do disco suspeito, que preparação prévia é obrigatória no disco destino e que risco corre esse clone ao ser ligado a um computador Windows sem proteção?

> [!success] Resposta
> É obrigatório fazer **`zero out first`** (preencher todo o disco destino com zeros) antes da clonagem para evitar que restos de casos anteriores na zona extra contaminem operações de *carving*. Ao ligar o clone a um PC Windows sem *write blocker*, o Windows faz **`auto-mount`** automaticamente e escreve metadados, corrompendo a réplica — ao contrário de ficheiros de imagem forense, que são imunes ao *auto-mount*. Ref.: [[Armazenamento da Aquisição - Clonagem vs Imagem, Formatos, Aquisição Remota e Assinatura de Hashes]]

14. **[6% · Cap. 7]** Ao inspecionar uma imagem de disco com `xxd` e `disktype`, que **4 características estruturais** permitem distinguir inequivocamente um disco **`GPT`** de um disco **`DOS/MBR`** tradicional?

> [!success] Resposta
> Num disco **`GPT`**: (1) o setor `0` contém um **Protective MBR** com tipo **`0xEE`** (ocupando todo o disco); (2) o setor `1` contém o **GPT Header** com *checksum*; (3) suporta até **128 partições** identificadas por GUID de 128 bits e endereçamento **LBA de 64 bits** (vs. 4 primárias e limite ~2 TiB no MBR); e (4) possui uma **Backup Area** redundante nos **últimos setores do disco**. Ref.: [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]]

15. **[6% · Cap. 7]** Compara **`RAID-4`**, **`RAID-5`**, **`RAID-6`** e **`RAID-10`** quanto ao mecanismo de paridade/redundância e tolerância a falhas, indicando a limitação do `RAID-4` que o `RAID-5` resolveu.

> [!success] Resposta
> * **`RAID-4`**: *block-level striping* + **1 disco dedicado só à paridade** (boa leitura, mas o disco fixo de paridade torna-se gargalo nas escritas; tolera 1 falha).
> * **`RAID-5`**: resolve o gargalo do RAID-4 usando **paridade distribuída** por todos os discos (tolera **1 falha**).
> * **`RAID-6`**: adiciona um **2.º bloco de paridade** distribuída (tolera **até 2 falhas simultâneas**).
> * **`RAID-10`**: híbrido (`RAID 1 + 0`), combina espelho e *striping* (alta velocidade e redundância, mas metade da capacidade).
> Ref.: [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]]

16. **[6% · Cap. 7]** Compara os gestores de volumes lógicos por software **Windows `LDM`** (*Logical Disk Manager*) e **Linux `LVM`** (*Logical Volume Manager*) quanto aos níveis de RAID suportados, *snapshots*, interoperabilidade e segurança forense na montagem.

> [!success] Resposta
> * **Windows `LDM`** (*dynamic volumes*): suporta apenas **`RAID 0, 1 e 5`** (não suporta `RAID-6`) e **exige *write blocker*** durante a análise no Windows.
> * **Linux `LVM`**: suporta **`RAID 0, 1, 5 e 6`**, suporta ***snapshots***, consegue **ler volumes `LDM` do Windows** e permite **montagem *read-only*** segura em ambiente forense.
> Ref.: [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 1 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 2 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 3 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 4 - Exame AFD1 (Capítulos 1-7)]]

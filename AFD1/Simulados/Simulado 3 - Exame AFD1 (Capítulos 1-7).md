---
title: Simulado 3 - Exame AFD1 (Capítulos 1-7)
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
  - Simulado 3 AFD1
  - Prova Modelo 3 AFD1
fonte_aula: "Capítulos 1 a 7 de AFD1 (Estrutura: 15×6% + Q9 a 10% = 100%)"
atualizado: 2026-12-14
custom-width: 95
---

# Simulado 3 — Exame AFD1 (Capítulos 1 a 7) *(Resolvido)*

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: Análise Forense de `$Recycle.Bin`, `SID`/`RID` e `SAM`

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * **Modo Estudo Rápido**: as respostas completas estão colocadas diretamente por baixo de cada pergunta.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4 (12%) | Q5, Q6 (12%) | Q7, Q8 (12%) | Q10, Q11 (12%) | Q9 [10%], Q12, Q13 (22%) | Q14, Q15, Q16 (18%) |

---

## Enunciado e Resoluções

1. **[6% · Cap. 1]** Segundo as regras de registo, etiquetagem e fotografia pericial do **LabCIF**, que cuidados essenciais devem ser observados ao fotografar e etiquetar equipamentos apreendidos?

> [!success] Resposta
> Fotografar primeiro em contexto (antes de mover) e **sempre depois** de aplicar etiquetas hierárquicas únicas (`ownerID.deviceID[.inside_deviceID]`, sem tapar números de série nem ventoinhas). Incluir **sempre a escala de uma régua**, cobrir as **6 vistas da caixa 3D** (`Top`, `Bottom`, `Left`, `Right`, `Front`, `Back`) + *close-ups* de S/N e IMEI, nomear os ficheiros como `tagID-view_name[-detail].jpg` e registar tudo em inventário com eventuais irregularidades físicas. Ref.: [[Registo, Etiquetagem e Fotografia Pericial (Regras LabCIF)]]

2. **[6% · Cap. 1]** Resume dois princípios fundamentais do **Código de Ética (ISFCE)** relevantes para a atuação de um perito forense em tribunal.

> [!success] Resposta
> **Objetividade e imparcialidade absoluta** (reportar factos sem preconceito, **nunca omitir** evidências relevantes — quer incriminem quer ilibem — e **nunca opinar** sobre culpa ou inocência) e **rigor/competência profissional** (usar procedimentos validados, testemunhar com verdade, preservar confidencialidade e **não aceitar tarefas além da capacidade técnica** nem exceder a autorização). Ref.: [[Código de Ética na Investigação Forense Digital (ISFCE)]]

3. **[6% · Cap. 2]** Para que servem os comandos **`ewfacquire`**, **`ewfverify`** e **`ewfmount`** no ecossistema `ewf-tools` em Linux?

> [!success] Resposta
> * **`ewfacquire`**: cria imagens forenses em formato `EWF` (`.E01`) localmente a partir de suportes físicos ou imagens.
> * **`ewfverify`**: valida os hashes internos de integridade de um conjunto `.E01` (deve ser **executado sempre antes** de iniciar a análise).
> * **`ewfmount`**: monta uma imagem `.E01` em modo *read-only*, expondo-a ao sistema como um ficheiro bruto `RAW` virtual (`/mnt/raw/ewf1`).
> Ref.: [[Aquisição e Montagem em Linux - Formato EWF (ewf-tools, ewfmount e xmount)]]

4. **[6% · Cap. 2]** Como funciona um **write blocker** (hardware vs. software) e porque é que nas diretrizes de AFD1 os *write blockers* físicos são **obrigatórios** quando se utiliza um sistema operativo que não seja forensicamente íntegro?

> [!success] Resposta
> Um *write blocker* interceta e bloqueia comandos de escrita enviados ao suporte original (**hardware** = dispositivo físico dedicado por interface entre o disco e o PC, independente do SO e mais rápido; **software** = bloqueio via driver/SO, mais barato mas contornável por chamadas de baixo nível). Num SO não forensicamente íntegro (ex.: Windows padrão), o próprio SO faz *auto-mount* e escreve metadados automaticamente assim que o disco é ligado, tornando o bloqueador físico obrigatório para preservar a integridade. Refs.: [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]] · [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]]

5. **[6% · Cap. 3]** Uma estrutura binária (`struct`) em **little-endian** contém: um `uint16_t` seguido de um `uint32_t`. Dada a sequência hexadecimal de 6 bytes:
   `0A 01 00 02 00 00`
   Indica o valor decimal de cada um dos dois campos.

> [!success] Resposta
> * **`uint16_t`** (primeiros 2 bytes `0A 01` em LE): inverte para `0x010A` $= 1 \times 256 + 10 =$ **`266`**.
> * **`uint32_t`** (4 bytes seguintes `00 02 00 00` em LE): inverte para `0x00000200` $= 2 \times 256 =$ **`512`**.
> Refs.: [[Organização de Estruturas de Dados em Binário]] · [[Endianness e Ordem de Armazenamento]]

6. **[6% · Cap. 3]** Enumera as **camadas de abstração** na análise de dados/sistemas de ficheiros segundo Brian Carrier (do suporte físico até à aplicação/ficheiro) e explica porque importa distinguir a camada de volume da camada de sistema de ficheiros.

> [!success] Resposta
> **4 Camadas:** `1. Física / Suporte (Media)` $\to$ `2. Volume / Memória` $\to$ `3. Sistema de Ficheiros / Swap / DB` $\to$ `4. Aplicação / SO`. Distinguir a camada de **Volume** da camada de **Sistema de Ficheiros** é crucial porque permite detetar **dados ocultos em espaços não alocados entre partições**, partições apagadas ou ocultas e agregações (`RAID`/`LVM`) que ficam invisíveis se analisarmos apenas o interior do sistema de ficheiros. Ref.: [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]]

7. **[6% · Cap. 4]** Qual é o limite original de capacidade do endereçamento **`CHS`** (e o limite máximo atingido com *fake geometry*)? O que é o ***Zone Bit Recording* (ZBR)** em discos `HDD` modernos?

> [!success] Resposta
> Limite original `CHS` = **`504 MB`**; com tradução por *fake geometry* = **`8,1 GB`**. O ***Zone Bit Recording* (ZBR)** agrupa as pistas concêntricas do prato em zonas, atribuindo **mais setores às pistas exteriores** (que são mais compridas) e menos às interiores, aumentando a densidade e capacidade total do disco. Ref.: [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]]

8. **[6% · Cap. 4]** Indica que comando Linux (`hdparm`) permite verificar a existência de uma **`HPA`** e compara brevemente as interfaces **`ATA/SATA`** e **`SCSI/SAS`** quanto ao público-alvo/desempenho.

> [!success] Resposta
> O comando **`sudo hdparm -N /dev/sdX`** compara o número de setores visíveis com o máximo nativo, detetando uma `HPA` (também visível em `dmesg | grep -i "Host Protected Area"`). **`ATA/SATA`** destina-se a computadores pessoais/consumo (menor custo, até 2 dispositivos por cabo paralelo, suporta `HPA`/`DCO`), enquanto **`SCSI/SAS`** visa **servidores e alta disponibilidade** (maior desempenho — 10k/15k RPM, comunicação direta por barramento, múltiplos dispositivos em paralelo — até 65 535 em SAS — e **não possui `HPA`/`DCO`**). Refs.: [[Interfaces de Disco - ATA (IDE-PATA-SATA) e Áreas Protegidas (HPA e DCO)]] · [[Interface SCSI, SAS e Comparação SCSI vs ATA]]

9. **[10% · Cap. 6 — Caso Prático]** Na análise da imagem forense de um computador Windows 10 apreendido, encontras em `C:\$Recycle.Bin\S-1-5-21-743533327-1274932866-229777416-1004\` os ficheiros `$IA1B2C3.pdf` e `$RA1B2C3.pdf`, mas ao inspecionar `HKLM\SAM\Domains\Account\Users` verificas que o `RID 1004` **não existe**. Interpreta forensicamente este cenário: explica o significado da ausência do `RID 1004`, detalha a diferença entre a informação que extrais de `$IA1B2C3.pdf` e de `$RA1B2C3.pdf`, indica qual o `RID` por omissão da conta `Administrator` e que ferramenta de triagem estudada em AFD1 permite inspecionar contas locais, `RID` e hashes `LM`/`NT` a partir dos hives extraídos.

> [!success] Resposta
> * **Ausência do `RID 1004` no `SAM`**: indica que a **conta de utilizador associada a esse `SID` foi eliminada** após enviar o ficheiro para a Reciclagem (os artefactos da pasta `$Recycle.Bin` permanecem em disco mesmo depois de a conta ser removida).
> * **`$IA1B2C3.pdf` vs. `$RA1B2C3.pdf`**: **`$IA1B2C3.pdf`** é o ficheiro de **índice** que guarda o **nome/caminho original** e a **data/hora de eliminação**; **`$RA1B2C3.pdf`** contém o **conteúdo real** do PDF mantendo a sua data/hora original.
> * **`RID` do `Administrator` e Triagem**: o `RID` por omissão da conta `Administrator` é **`500`** (`501` = Guest, `1000+` = utilizadores). A ferramenta **`ForensicUserInfo`** (a partir dos hives `SAM`, `SOFTWARE` e `SYSTEM`) extrai contas locais, `RID`, hashes `LM`/`NT` e histórico de logins.
> Refs.: [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]] · [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]]

10. **[6% · Cap. 5]** No **Autopsy**, distingue os relatórios **`KML`**, **`TSK`** e **`STIX`**, indicando que tipo de indicadores um ficheiro XML **`STIX`** aceita.

> [!success] Resposta
> * **`KML`**: exporta coordenadas **GPS** para visualização no Google Earth.
> * **`TSK`**: gera uma **linha temporal MAC** de todos os ficheiros analisados.
> * **`STIX`**: cruza os resultados do caso com indicadores de ciberameaça (**IoCs**) num ficheiro XML, aceitando **endereços IP, URLs, nomes, ligações TCP/UDP, nomes de ficheiros e hashes**.
> Ref.: [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]]

11. **[6% · Cap. 5]** Na área **Views** do *Tree Viewer* do Autopsy, porque razão um mesmo ficheiro pode aparecer listado múltiplas vezes? Indica ainda os **4 filtros** disponíveis na vista de **Timeline**.

> [!success] Resposta
> Em **`Views`**, o Autopsy agrupa os ficheiros por **múltiplas perspetivas simultâneas** (*File type*, *Recent files [7d]*, *Deleted files*, *File size*), pelo que o mesmo ficheiro pode satisfazer vários critérios e surgir em várias categorias ao mesmo tempo. **4 filtros da Timeline:** *Filter known files*, *Filter by text*, *Event type* e *Time windows*. Refs.: [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] · [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]]

12. **[6% · Cap. 6]** Qual é a diferença entre usar **`regedit`**, **`RegistryReport`** e **`RegRipper`** numa investigação forense ao Windows Registry?

> [!success] Resposta
> * **`regedit`**: ferramenta nativa do Windows, mas **oculta certas entradas** protegidas (ex.: `SAM`).
> * **`RegistryReport`**: ferramenta GUI que gera relatórios detalhados sobre hives extraídos (**não analisa o Registry do SO em execução**).
> * **`RegRipper`**: ferramenta **CLI** muito poderosa para **automatização** da análise em massa (exige bom domínio da estrutura do Registry).
> Ref.: [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]]

13. **[6% · Cap. 6]** Em que secção do relatório forense devem ser incluídos relatórios brutos de ferramentas e especificações de hardware? E qual a finalidade do **Glossário**?

> [!success] Resposta
> Relatórios brutos de ferramentas e especificações de hardware devem ser colocados nos **Anexos (*Appendices*)**, no **Epílogo** do relatório. O **Glossário** tem como finalidade explicar termos técnicos em **linguagem acessível (*lay language*)** para leitores não técnicos (magistrados, advogados, jurados). Ref.: [[Estrutura e Boas Práticas do Relatório Forense Pericial]]

14. **[6% · Cap. 7]** Que **3 verificações de consistência** devem ser efetuadas numa análise de volumes? E que duas ferramentas CLI são usadas para tentar **recuperar tabelas de partições** apagadas ou corrompidas?

> [!success] Resposta
> **3 verificações de consistência:** (1) A última partição termina no fim do volume pai? (2) As partições são consecutivas ou existem lacunas (*unallocated*) entre elas? (3) Existe sobreposição (*overlap*) entre partições? **Recuperação CLI:** **`gpart`** (`gpart -v disco.dd`) e **`testdisk`**. Ref.: [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]]

15. **[6% · Cap. 7]** Compara ***Spanning*** com **`RAID-0`** e **`RAID-1`** ao nível de desempenho e redundância.

> [!success] Resposta
> * ***Spanning***: apenas concatena/soma espaço de vários discos — **sem redundância** e **sem ganho de desempenho**.
> * **`RAID-0`** (*striping*): distribui dados em paralelo pelos discos — **aumenta o desempenho**, mas tem **0 redundância** (falha num disco perde tudo).
> * **`RAID-1`** (*mirroring*): grava cópia exata em 2 ou mais discos — oferece **alta redundância** (sacrificando metade da capacidade em 2 discos).
> Ref.: [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]]

16. **[6% · Cap. 7]** Ao correr `disktype` sobre uma imagem de disco `GPT`, porque aparece primeiro uma entrada `DOS/MBR` de tipo **`0xEE`**? E quais são os limites máximos de volume e ficheiro de **`FAT32`** vs. **`exFAT`**?

> [!success] Resposta
> O tipo **`0xEE`** (*EFI GPT protective*) corresponde ao **Protective MBR** no setor `0` de discos GPT, que ocupa todo o disco para impedir que sistemas legados incompatíveis com GPT julguem o disco vazio e o formatem. Limites: **`FAT32`** = máximo de **`32 GB`** por volume e **`4 GB`** por ficheiro; **`exFAT`** (`FAT64`) = máximo de **`128 PB`** por volume e **`128 PB`** por ficheiro. Refs.: [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] · [[Partições Apple (APM) e Suportes Removíveis]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 1 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 2 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 4 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 5 - Exame AFD1 (Capítulos 1-7)]]

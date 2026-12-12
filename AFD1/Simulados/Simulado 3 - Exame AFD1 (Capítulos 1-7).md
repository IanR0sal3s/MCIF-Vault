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
atualizado: 2026-12-11
custom-width: 95
---

# Simulado 3 — Exame AFD1 (Capítulos 1 a 7)

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: Caso Integrado SSD + `$Recycle.Bin` + Relatório Forense

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * A **resolução detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4 (12%) | Q5, Q6 (12%) | Q7, Q8 (12%) | Q10, Q11 (12%) | Q9 [10%], Q12, Q13 (22%) | Q14, Q15, Q16 (18%) |

---

## Enunciado

1. **[6% · Cap. 1]** Segundo as regras de registo, etiquetagem e fotografia pericial do **LabCIF**, que cuidados essenciais devem ser observados ao fotografar e etiquetar equipamentos apreendidos?

2. **[6% · Cap. 1]** Resume dois princípios fundamentais do **Código de Ética (ISFCE)** relevantes para a atuação de um perito forense em tribunal.

3. **[6% · Cap. 2]** Para que servem os comandos **`ewfacquire`**, **`ewfverify`** e **`ewfmount`** no ecossistema `ewf-tools` em Linux?

4. **[6% · Cap. 2]** Como funciona um **write blocker** (hardware vs. software) e porque é que nas diretrizes de AFD1 os *write blockers* físicos são **obrigatórios** quando se utiliza um sistema operativo que não seja forensicamente íntegro?

5. **[6% · Cap. 3]** Uma estrutura binária (`struct`) em **little-endian** contém: um `uint16_t` seguido de um `uint32_t`. Dada a sequência hexadecimal de 6 bytes:
   `0A 01 00 02 00 00`
   Indica o valor decimal de cada um dos dois campos.

6. **[6% · Cap. 3]** Enumera as **camadas de abstração** na análise de dados/sistemas de ficheiros segundo Brian Carrier (do suporte físico até à aplicação/ficheiro) e explica porque importa distinguir a camada de volume da camada de sistema de ficheiros.

7. **[6% · Cap. 4]** Qual é o limite original de capacidade do endereçamento **`CHS`** (e o limite máximo atingido com *fake geometry*)? O que é o ***Zone Bit Recording* (ZBR)** em discos `HDD` modernos?

8. **[6% · Cap. 4]** Indica que comando Linux (`hdparm`) permite verificar a existência de uma **`HPA`** e compara brevemente as interfaces **`ATA/SATA`** e **`SCSI/SAS`** quanto ao público-alvo/desempenho.

9. **[10% · Cap. 6 + Cap. 4 — Questão Prática Integradora]** Foste nomeado perito num processo (`NUIPC`) para examinar um portátil Windows apreendido equipado com um **SSD NVMe**.
   * **a) [3%]** Descreve os cuidados críticos no exame inicial (acesso à BIOS, relógio do sistema e o risco específico de ligar um SSD mesmo através de um *write blocker*).
   * **b) [4%]** Na análise do sistema de ficheiros encontras `C:\$Recycle.Bin\S-1-5-21-743533327-1274932866-229777416-1004\` com os ficheiros `$IA1B2C3.pdf` e `$RA1B2C3.pdf`. Contudo, o `RID 1004` **não aparece** em `HKLM\SAM\Domains\Account\Users`. O que significa essa ausência? Que informação forense extrais de `$IA1B2C3.pdf` vs. `$RA1B2C3.pdf`? Qual é o `RID` por omissão da conta `Administrator`?
   * **c) [3%]** Na redação do **Relatório Forense**, indica: (i) a diferença de numeração de páginas entre o **Preâmbulo** e o **Corpo**; (ii) os requisitos obrigatórios das **Conclusões** (especialmente quanto a evidências ilibatórias e dispositivos sem matéria relevante).

10. **[6% · Cap. 5]** No **Autopsy**, distingue os relatórios **`KML`**, **`TSK`** e **`STIX`**, indicando que tipo de indicadores um ficheiro XML **`STIX`** aceita.

11. **[6% · Cap. 5]** Na área **Views** do *Tree Viewer* do Autopsy, porque razão um mesmo ficheiro pode aparecer listado múltiplas vezes? Indica ainda os **4 filtros** disponíveis na vista de **Timeline**.

12. **[6% · Cap. 6]** Qual é a diferença entre usar **`regedit`**, **`RegistryReport`** e **`RegRipper`** numa investigação forense ao Windows Registry?

13. **[6% · Cap. 6]** Em que secção do relatório forense devem ser incluídos relatórios brutos de ferramentas e especificações de hardware? E qual a finalidade do **Glossário**?

14. **[6% · Cap. 7]** Que **3 verificações de consistência** devem ser efetuadas numa análise de volumes? E que duas ferramentas CLI são usadas para tentar **recuperar tabelas de partições** apagadas ou corrompidas?

15. **[6% · Cap. 7]** Compara ***Spanning*** com **`RAID-0`** e **`RAID-1`** ao nível de desempenho e redundância.

16. **[6% · Cap. 7]** Ao correr `disktype` sobre uma imagem de disco `GPT`, porque aparece primeiro uma entrada `DOS/MBR` de tipo **`0xEE`**? E quais são os limites máximos de volume e ficheiro de **`FAT32`** vs. **`exFAT`**?

---

## Correção e Notas de Referência

> [!success]- Ver Resolução Completa
> 1. **Regras LabCIF**: Fotografar em contexto (antes de mover), fotografar todas as faces, portas, etiquetas/números de série e interior (se aberto) de forma a permitir **identificação unívoca**; atribuir etiquetas hierárquicas únicas (sem tapar números de série ou ventoinhas) e registar tudo em inventário detalhado com eventuais irregularidades físicas. Ref.: [[Registo, Etiquetagem e Fotografia Pericial (Regras LabCIF)]]
> 2. **Código de Ética (ISFCE)**: Objetividade e imparcialidade (reportar factos sem preconceito, incluindo evidência ilibatória); não emitir conclusões fora da competência técnica ou sem suporte factual; preservar confidencialidade e integridade da evidência. Ref.: [[Código de Ética na Investigação Forense Digital (ISFCE)]]
> 3. **`ewf-tools`**: `ewfacquire` cria imagens forenses em formato `EWF` (`E01`) a partir de discos/imagens; `ewfverify` valida os hashes internos de integridade de um conjunto `E01`; `ewfmount` monta uma imagem `E01` em modo *read-only* expondo-a como ficheiro *raw* virtual (`ewf1`). Ref.: [[Aquisição e Montagem em Linux - Formato EWF (ewf-tools, ewfmount e xmount)]]
> 4. **Write Blockers**: Intercetam e bloqueiam comandos de escrita enviados ao suporte original (hardware = dispositivo físico dedicado entre o disco e a máquina de perícia; software = bloqueio ao nível do SO/driver). Num SO que não seja forensicamente íntegro (ex.: Windows padrão), o próprio SO tenta escrever metadados/montar partições automaticamente, tornando o bloqueador físico obrigatório. Refs.: [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]] · [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]]
> 5. **Dissecação de `struct` (little-endian)**:
>    * `uint16_t`: bytes `0A 01` $\to$ `0x010A` $= 1 \times 256 + 10 =$ **`266`**.
>    * `uint32_t`: bytes `00 02 00 00` $\to$ `0x00000200` $= 2 \times 256 =$ **`512`**.
>    * Refs.: [[Organização de Estruturas de Dados em Binário]] · [[Endianness e Ordem de Armazenamento]]
> 6. **Camadas de Abstração (Carrier)**: Física/Suporte (*Media*) $\to$ Volume/Partição $\to$ Sistema de Ficheiros $\to$ Aplicação/Dados. Distinguir volume de sistema de ficheiros permite detetar espaço não alocado entre partições, partições apagadas ou ocultas e agregações (`RAID`/`LVM`) antes de interpretar o FS. Ref.: [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]]
> 7. **CHS e ZBR**: Limite original `CHS` = **`504 MB`**; com *fake geometry* = **`8,1 GB`**. ***Zone Bit Recording* (ZBR)** agrupa pistas em zonas concêntricas atribuindo mais setores às pistas exteriores (mais longas) e menos às interiores, aumentando a densidade de armazenamento. Ref.: [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]]
> 8. **`HPA` (`hdparm`) e `ATA` vs. `SCSI`**: `hdparm -N /dev/sdX` verifica o número de setores visíveis vs. nativos (detetando `HPA`). `ATA/SATA` orienta-se para computadores pessoais/baixo custo, enquanto `SCSI/SAS` visa servidores e alto desempenho/fiabilidade (com múltiplos dispositivos em paralelo e maior custo). Refs.: [[Interfaces de Disco - ATA (IDE-PATA-SATA) e Áreas Protegidas (HPA e DCO)]] · [[Interface SCSI, SAS e Comparação SCSI vs ATA]]
> 9. **Questão Integradora [10%]**:
>    * **a)** Desligar fisicamente o SSD antes de aceder à BIOS; recolher data/hora da BIOS comparando com fonte fiável (Windows configura BIOS em **hora local**); lembrar que no **SSD** o *Garbage Collection* e o *Wear Leveling* correm internamente no controlador assim que há energia, podendo apagar dados eliminados mesmo com *write blocker* ligado. Refs.: [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]] · [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]]
>    * **b)** A ausência do `RID 1004` em `HKLM\SAM\Domains\Account\Users` indica que a **conta de utilizador foi eliminada**. `$IA1B2C3.pdf` contém o **nome/caminho original** e a **data/hora de eliminação**; `$RA1B2C3.pdf` contém o **conteúdo real** do PDF com a sua data/hora original. O `RID` por omissão do `Administrator` é **`500`**. Ref.: [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]]
>    * **c)** (i) **Preâmbulo** usa **numeração romana** (`i, ii...`); **Corpo** inicia **numeração árabe** (`1, 2...`). (ii) As **Conclusões** devem reconstruir os eventos com remissão explícita ao capítulo/secção de prova, reportar **todas as evidências (incriminatórias e ilibatórias)**, listar explicitamente os IDs dos dispositivos **sem** informação relevante e dos dispositivos **com** informação relevante, usando linguagem clara (remetendo termos técnicos ao Glossário). Ref.: [[Estrutura e Boas Práticas do Relatório Forense Pericial]]
> 10. **Relatórios Autopsy (`KML`, `TSK`, `STIX`)**: `KML` = coordenadas GPS para Google Earth; `TSK` = linha temporal MAC de todos os ficheiros; `STIX` = cruza resultados com indicadores de ciberameaça em XML (aceita IPs, URLs, nomes, ligações TCP/UDP, nomes de ficheiros, hashes, etc.). Ref.: [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]]
> 11. **`Views` e Filtros `Timeline`**: Em *Views*, o Autopsy agrupa ficheiros por múltiplas perspetivas (*File type*, *Recent files*, *Deleted files*, *File size*), pelo que o mesmo ficheiro pode surgir em várias vistas simultaneamente. **4 filtros de Timeline**: *Filter known files*, *Filter by text*, *Event type* e *Time windows*. Refs.: [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] · [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]]
> 12. **Ferramentas Registry**: `regedit` é nativo mas **oculta certas entradas** (ex.: `SAM`); `RegistryReport` é uma GUI que gera relatórios detalhados sobre hives; `RegRipper` é uma ferramenta CLI poderosa para **automatização** em massa (exige bom domínio da estrutura do Registry). Ref.: [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]]
> 13. **Anexos e Glossário**: Relatórios de ferramentas e especificações de hardware pertencem aos **Anexos (*Appendices*)** no Epílogo. O **Glossário** explica termos técnicos em **linguagem acessível (*lay language*)** para leitores não técnicos (magistrados, advogados, etc.). Ref.: [[Estrutura e Boas Práticas do Relatório Forense Pericial]]
> 14. **Consistência e Recuperação de Volumes**: 1) A última partição termina no fim do volume pai? 2) As partições são consecutivas (há espaços não alocados)? 3) Existe sobreposição (*overlap*) entre partições? Recuperação: **`gpart`** (`gpart -v disco.dd`) e **`testdisk`**. Ref.: [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]]
> 15. ***Spanning* vs. `RAID-0` vs. `RAID-1`**: *Spanning* apenas soma espaço (sem redundância, sem ganho de desempenho); `RAID-0` faz *striping* (aumenta desempenho, sem redundância); `RAID-1` faz *mirroring* (alta redundância por cópia exata em 2+ discos). Ref.: [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]]
> 16. **`disktype` `0xEE` e `FAT32` vs. `exFAT`**: O tipo `0xEE` (*EFI GPT protective*) é o **Protective MBR** no setor `0` de discos GPT para impedir que SOs incompatíveis formatem o disco. **`FAT32`**: máx. volume `32 GB`, máx. ficheiro `4 GB`; **`exFAT` (`FAT64`)**: máx. volume `128 PB`, máx. ficheiro `128 PB`. Refs.: [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] · [[Partições Apple (APM) e Suportes Removíveis]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 1 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 2 - Exame AFD1 (Capítulos 1-7)]]

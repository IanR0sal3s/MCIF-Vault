---
title: Simulado 4 - Exame AFD1 (Capítulos 1-7)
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
  - Simulado 4 AFD1
  - Prova Modelo 4 AFD1
fonte_aula: "Capítulos 1 a 7 de AFD1 (Estrutura: 15×6% + Q9 a 10% = 100%)"
atualizado: 2026-12-14
custom-width: 95
---

# Simulado 4 — Exame AFD1 (Capítulos 1 a 7) *(Resolvido)*

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: Dissecação de `struct` Binária em Hexadecimal (*Endianness* + IEEE 754)

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * **Modo Estudo Rápido**: prova já resolvida diretamente por baixo de cada pergunta para revisão acelerada.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4 (12%) | Q5, Q6, Q9 [10%] (22%) | Q7, Q8 (12%) | Q10, Q11 (12%) | Q12, Q13 (12%) | Q14, Q15, Q16 (18%) |

---

## Enunciado e Resoluções

1. **[6% · Cap. 1]** Enumera os **4 Princípios de Manuseamento de Evidência Digital (ACPO / ISO 27037)** e explica como deves isolar da rede um computador ligado durante uma aquisição *live* sem gerar logs de *dead link*.

> [!success] Resposta
> **4 Princípios ACPO:** (1) Nenhuma ação dos *first responders* deve alterar dados originais sujeitos a tribunal; (2) Se for excecionalmente necessário aceder aos originais, o operador deve ter **competência técnica** para testemunhar explicando o impacto; (3) Manter **cadeia de custódia** auditável que garanta **repetibilidade** por uma terceira parte independente; (4) O responsável pela investigação assume a responsabilidade legal global. **Isolamento de rede em *live*:** em vez de desligar simplesmente o cabo de rede (o que gera eventos/logs de *dead link*), liga-se o cabo a um **hub ou switch vazio**, mantendo o *link* elétrico ativo mas totalmente isolado da rede. Refs.: [[Princípios e Rota do Manuseamento de Evidência Digital]] · [[Diretrizes de Manuseamento - Identificação, Preservação, Isolamento e Correlação]]

2. **[6% · Cap. 1]** Porque é que um **hash criptográfico isolado** (mesmo `SHA-256`) não impede que alguém com acesso ao repositório altere um ficheiro e o respetivo hash? Como se resolve este problema em contexto forense? Indica ainda o cuidado obrigatório ao testar hashes de strings com `echo` em Linux.

> [!success] Resposta
> Porque o cálculo de hash $H(M)=h$ **não envolve qualquer segredo**: quem tiver acesso ao armazenamento pode alterar o ficheiro para $M'$ e substituir $h$ por $H(M')$. **Solução:** aplicar uma **Assinatura Digital** (baseada numa chave privada exclusiva do signatário, idealmente num dispositivo físico seguro como o **Cartão de Cidadão**, ou **GnuPG** combinado com um **servidor de *timestamping***). Em Linux, usar sempre **`echo -n "texto" | sha256sum`** porque sem `-n` o `echo` acrescenta um carácter de quebra de linha (`\n`), alterando completamente o hash (e lembrar que palavras simples sem *salt* são revertidas em *lookup tables* como o **CrackStation**). Refs.: [[Preservação do Sistema e Integridade de Dados]] · [[Exercícios Práticos - Integridade de Dados e Hashes]]

3. **[6% · Cap. 2]** Segundo o fluxograma de resposta inicial do **U.S. DOJ**, qual deve ser a atuação perante: (i) um PC **desligado**; (ii) um PC **ligado em rede empresarial**; e (iii) um PC ligado onde estão a decorrer **processos destrutivos** (`format`, `wipe`, `delete`)?

> [!success] Resposta
> * **PC desligado:** **NÃO ligar**; desconectar o cabo de alimentação traseiro e etiquetar cabos/portas.
> * **PC ligado em rede empresarial:** **PARAR e NÃO desligar** — chamar um especialista (risco de perda de serviços críticos e dados voláteis/rede).
> * **Processos destrutivos ativos (`format`, `wipe`, `delete`):** **remover imediatamente o cabo de alimentação** para travar a destruição de evidências.
> Ref.: [[Princípios de Aquisição Forense, Resposta Inicial e Camadas de Abstração]]

4. **[6% · Cap. 2]** Descreve os dois caminhos possíveis do fluxo de arranque do **Windows** a partir do `Bootmgr.exe` / `BCD` e explica o risco forense crítico de deixar arrancar o disco interno de uma máquina em hibernação ou *Fast Startup*.

> [!success] Resposta
> Após BIOS/MBR ou UEFI/ESP, o **`Bootmgr.exe`** lê a base de dados **`BCD`** e segue um de dois caminhos: (1) **Arranque normal:** `Winload.exe` $\to$ `KMCS` $\to$ `NToskrnl.exe` $\to$ `HAL` $\to$ `SMSS` $\to$ `Logon`; (2) **Hibernação / *Fast Startup*:** **`Winresume.exe`** $\to$ **`Hiberfil.sys`** $\to$ `Logon`. **Risco forense:** deixar arrancar uma máquina hibernada pelo disco interno faz o `Winresume.exe` consumir e **destruir a cópia da RAM guardada em `Hiberfil.sys`** (onde podiam estar chaves de cifra ou processos em claro). Ref.: [[Processo de Arranque UEFI, Secure Boot e Fluxo do Windows]]

5. **[6% · Cap. 3]** Compara o armazenamento de *timestamps* nas bases de dados SQLite do **Mozilla Firefox (`places.sqlite`)** e do **Google Chrome (`History`)** (época de origem, unidade, número típico de dígitos) e explica o significado da constante **`11644473600`**.

> [!success] Resposta
> * **Firefox (`places.sqlite`):** usa **UNIX Epoch (`1970-01-01`)** em **microssegundos ($\mu\text{s}$)**, tipicamente **16 dígitos** $\to$ conversão: `datetime(visit_date/1000000, 'unixepoch', 'localtime')`.
> * **Chrome (`History`):** usa a época **`1601-01-01`** (ciclo gregoriano de 400 anos) em **microssegundos ($\mu\text{s}$)**, tipicamente **17 dígitos** $\to$ conversão: `datetime((visit_time/1000000)-11644473600, 'unixepoch')`.
> * **Constante `11644473600`:** é o número exato de **segundos** decorridos entre `1601-01-01` e `1970-01-01` (`369` anos / `134 774` dias), necessário para alinhar datas da época de 1601 com a época UNIX.
> Ref.: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]

6. **[6% · Cap. 3]** No contexto da análise de sistemas de ficheiros, distingue **Dados Essenciais (*Essential data*)** de **Dados Não Essenciais (*Non-essential data*)**, dando um exemplo de cada e a respetiva implicação pericial.

> [!success] Resposta
> * **Dados Essenciais (*trustful*):** **nome do ficheiro** e **localização física** (*cluster* inicial e tamanho). São fiáveis porque o próprio SO depende deles para abrir o ficheiro (embora em ficheiros apagados o *cluster* possa ter sido reutilizado).
> * **Dados Não Essenciais:** ex. **`last access time`** (data/hora do último acesso). O SO não precisa deles para ler o conteúdo — podem estar errados (relógio desregulado) ou manipulados (*timestomping*) sem invalidar o ficheiro, pelo que **nunca devem ser aceites isoladamente** sem corroboração.
> Ref.: [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]]

7. **[6% · Cap. 4]** Qual é a **regra obrigatória das duas aquisições** quando um disco `ATA/SATA` apresenta uma área escondida **`HPA`** ou **`DCO`**? Indica ainda o comando `hdparm` para identificar uma `DCO` e o perigo de a remover.

> [!success] Resposta
> **Regra das 2 aquisições:** realizar **1.º** uma aquisição com a `HPA`/`DCO` **intacta (*in place*)** para preservar o estado original apreendido, e só depois desativar/remover a área escondida para fazer a **2.ª aquisição** completa (incluindo os setores ocultos). Enquanto a remoção da `HPA` pode ser temporária (um reinício restaura-a), a remoção da **`DCO`** (`sudo hdparm --dco-identify /dev/sdX` para ver; `--dco-restore` para remover) é **permanente** e **pode destruir dados** se falhar. Refs.: [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]] · [[Interfaces de Disco - ATA (IDE-PATA-SATA) e Áreas Protegidas (HPA e DCO)]]

8. **[6% · Cap. 4]** Um colega afirma que "todo o SSD com conetor `M.2` utiliza o protocolo `NVMe`". Refuta tecnicamente esta afirmação explicando as **3 camadas** de ligação do padrão `M.2` e o significado das chaves **`B`**, **`M`** e **`B & M`**.

> [!success] Resposta
> A afirmação é **falsa** porque **`M.2`** é apenas o **conetor físico (Layer 1)**. Um disco `M.2` combina três camadas independentes: **Layer 1 (Conetor)** = `M.2`; **Layer 2 (Link/Interface)** = `SATA` ou `PCIe`; **Layer 3 (Transporte)** = `SATA`, `AHCI` ou `NVMe` (logo existem SSDs `M.2 SATA` que não usam `NVMe`). **Chaves (*keying notches*):** **`B key`** (6 contactos — SATA/PCIe x2), **`M key`** (5 contactos — típico de **`PCIe x4 NVMe`**) e **`B & M key`** (ambos os entalhes — típico de `M.2 SATA` ou `PCIe x2`). Ref.: [[Arquitetura SSD vs Pen USB, Conetores M.2, PCIe e Apple SSD]]

9. **[10% · Cap. 3 — Questão Prática]** Num exame forense encontras um registo binário de 16 bytes produzido pela seguinte estrutura C (`typedef struct { char tag[8]; uint32_t id; float score; };`):
   ```text
   0000000: 41 46 44 31 2d 30 31 00  2c 01 00 00 00 00 c0 3f
   ```
   Determina se o sistema de origem é **Little-Endian** ou **Big-Endian** (justificando com os valores dos campos), descodifica o texto de `tag` (`0x41='A', 0x44='D', 0x46='F', 0x2d='-', 0x30='0', 0x31='1'`), calcula o valor decimal de `id` e o valor decimal de `score` (IEEE 754, 32 bits), e explica porque é que `tag` não inverte bytes e porque a definição da `struct` não aparece no *hexdump*.

> [!success] Resposta
> * **Sistema de origem = Little-Endian**: o byte `3f` no fim do `float` (`00 00 c0 3f` $\to$ `0x3FC00000`) e os zeros à direita do inteiro (`2c 01 00 00` $\to$ `0x0000012C`) denunciam armazenamento *Little-Endian* (se fosse Big-Endian, `0x2c010000` seria `738 263 040` e `0x0000c03f` seria um número subnormal próximo de zero).
> * **`tag[8]` (`41 46 44 31 2d 30 31 00`)**: **`"AFD1-01"`** (terminada por `0x00`). **Strings ASCII de 1 byte por carácter são imunes ao *endianness***, pelo que nunca invertem.
> * **`id` (`2c 01 00 00` em LE)**: inverte para `0x0000012C` $= 1 \times 256 + 2 \times 16 + 12 =$ **`300`**.
> * **`score` (`00 00 c0 3f` em LE)**: inverte para `0x3FC00000` = `0 | 01111111 | 1000000...` $\Rightarrow S = 0$ (`+`), $E = 127 \implies e = 127 - 127 = 0$ ($2^0 = 1$), $M = 1 + 2^{-1} = 1{,}5 \implies$ **`1,5`**.
> * **Definição da `struct`**: funciona apenas como um **mapa interpretativo** no código-fonte — não é gravada no ficheiro binário (que guarda apenas os bytes brutos dos valores e eventual *padding*).
> Refs.: [[Organização de Estruturas de Dados em Binário]] · [[Endianness e Ordem de Armazenamento]] · [[Números em Vírgula Flutuante (IEEE 754)]]

10. **[6% · Cap. 5]** Antes de correr os *Ingest Modules* no **Autopsy**, extraíste do hive `SYSTEM` de um portátil Windows o valor `ActiveTimeBias = 360` minutos (`Central Standard Time`). Usando a fórmula oficial de AFD1, qual é a hora **UTC** correspondente a um evento registado às `14:30` locais, qual o fuso (`UTC±X`) a configurar no Autopsy e o que acontece se o omitires?

> [!success] Resposta
> Fórmula: $\text{UTC} = \text{Hora Local} + \text{ActiveTimeBias} = 14:30 + 360\text{ min (6h)} =$ **`20:30 UTC`**. Deve configurar-se **`UTC-6`** (*Central Standard Time*) ao adicionar a *data source* no Autopsy. Omitir ou errar o fuso horário **distorce todos os *timestamps* locais** na *Timeline* e compromete a correlação cronológica de eventos. Ref.: [[Introdução ao Autopsy, Arquitetura e Workflow de Caso]]

11. **[6% · Cap. 5]** No **Autopsy**, explica brevemente o papel dos *Ingest Modules* **Embedded File Extraction**, **Email Parser** e **Virtual Machine Extractor**, referindo os formatos que cada um processa.

> [!success] Resposta
> * **Embedded File Extraction:** descomprime arquivos (`ZIP`, `RAR`) e extrai ficheiros embebidos em documentos Office (`DOC/X`, `PPT/X`, `XLS/X`), reenviando-os para o fluxo de *ingest* para serem analisados.
> * **Email Parser:** processa caixas de correio **`MBOX`** e **`PST`**, extraindo mensagens e anexos (que também são reprocessados).
> * **Virtual Machine Extractor:** deteta discos virtuais (**`vmdk`**, **`vhd`**) e adiciona-os automaticamente como novas *data sources* no caso.
> Ref.: [[Ingest Modules - Extração, Pesquisa, Email, Carving e VMs]]

12. **[6% · Cap. 6]** Segundo as diretrizes de exame forense, o que caracteriza um **ambiente forense controlado**? Enumera **cinco itens obrigatórios** que devem ser inspecionados/reportados ao examinar um suporte de armazenamento.

> [!success] Resposta
> Um ambiente forense está sob **controlo total do perito**, sem ações não autorizadas e com resultados previsíveis: usa **SO forensicamente íntegro** (ou *write blockers* obrigatórios se não for íntegro) e trabalha **sempre sobre cópias forenses** (nunca no original). **5 itens a reportar** (entre os obrigatórios): (1) partições/volumes e sistemas de ficheiros; (2) ficheiros do SO (*boot*, Registry, *swap*, *temp*, logs); (3) espaço não alocado (*unallocated*) e *file slack*; (4) áreas escondidas (`HPA`) ou anomalias `FAT`/`MFT`; (5) **nome, versão e validação das ferramentas** utilizadas (e hashes `MD5`+`SHA256`). Ref.: [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]]

13. **[6% · Cap. 6]** Indica onde residem fisicamente os ficheiros (*hives*) do **Windows Registry** em sistemas Windows NT/XP–10 (comparando com Windows 95/98) e enumera as **6 contas típicas** existentes num sistema Windows *single-user*.

> [!success] Resposta
> * **Windows 95/98/ME:** `<windir>\SYSTEM.DAT` e `USER.DAT`.
> * **Windows NT/XP–10:** `C:\Windows\System32\config\{SYSTEM, SOFTWARE, SECURITY, SAM, DEFAULT}` + `NTUSER.DAT` (na pasta de cada utilizador) + `UsrClass.DAT` (em `AppData\Local\Microsoft\Windows\`).
> * **6 contas típicas (*single-user*):** `Administrator`, `Default User`, `All Users`, `LocalService`, `NetworkService` e a conta do utilizador.
> Ref.: [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]]

14. **[6% · Cap. 7]** Distingue as **3 camadas de endereçamento** numa análise de volumes e indica que campos de uma tabela de partições são **dados essenciais** versus **não essenciais**.

> [!success] Resposta
> **3 Camadas de Endereçamento:** (1) **Físico** (setores do disco físico); (2) **Lógico de volume de disco** (igual ao físico num disco simples); (3) **Lógico de partição de volume** (cada partição começa no seu próprio setor `0`). **Tabela de partições:** **início e fim** da partição são **dados essenciais**; **tipo e descrição** são **não essenciais** (podem ser falsificados, como no byte `4` do MBR). Ref.: [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]]

15. **[6% · Cap. 7]** Sobre o esquema de particionamento **Apple (`APM` — Apple Partition Map)**, onde reside o código de arranque (*boot code*), que particularidade têm os ficheiros **`.dmg`** e que comando macOS lista as partições?

> [!success] Resposta
> No `APM` (usado em sistemas Apple), o *boot code* reside no **firmware** (e não na tabela de partições). Os contentores de imagem **`.dmg`** podem conter a sua **própria tabela de partições interna**. O comando de listagem no macOS é **`diskutil list`**. Ref.: [[Partições Apple (APM) e Suportes Removíveis]]

16. **[6% · Cap. 7]** No laboratório de partições (`07-Lab01`), comparaste `file`, `fdisk -l`, `disktype` e `mmls`. Indica a principal utilidade de **`disktype`** e de **`mmls`** na inspeção forense de imagens de disco.

> [!success] Resposta
> * **`disktype`**: identifica rapidamente tanto o **esquema de partições** (`MBR`, `GPT` com `0xEE`, `APM`, `BSD`) como os **sistemas de ficheiros** e volumes no interior de uma imagem.
> * **`mmls`** (*The Sleuth Kit*): lista detalhadamente a tabela de partições em setores (`Start`, `End`, `Length`), destacando espaços **`Unallocated`** e conseguindo inspecionar estruturas complexas como **múltiplas partições estendidas** (`ext-part-test-2.dd`).
> Ref.: [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 1 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 2 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 3 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 5 - Exame AFD1 (Capítulos 1-7)]]

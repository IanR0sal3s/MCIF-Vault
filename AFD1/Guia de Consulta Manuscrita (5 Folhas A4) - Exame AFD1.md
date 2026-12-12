---
title: Guia de Consulta Manuscrita (5 Folhas A4) - Exame AFD1
tipo: cheatsheet
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
tags:
  - afd1
  - exame
  - consulta
  - resumo
atualizado: 2026-12-12
custom-width: 100
---

# Guia de Consulta Manuscrita — Exame AFD1 (5 Folhas A4 · Por Temas · 2 Colunas)

> [!IMPORTANT] Regras Oficiais & Índice Rápido das 5 Folhas
> * **Regras (Miguel Frade):** Máx. **5 folhas A4 manuscritas** (frente e verso = **10 páginas**), **Nome + N.º estudante** e **numeração** (`1/5`–`5/5`) em todas, **agrafadas**, **sem folhas vazias**, **zero impressões/fotocópias**.
> * **Truque:** Dobra cada folha ligeiramente ao meio (ou traça 1 linha vertical a lápis) -> **2 colunas**. Escreve no topo de cada folha um **separador grande** com o tema:
>   * **Folha 1:** `CONTAS, HEX, CODIFICAÇÕES & TIMESTAMPS`
>   * **Folha 2:** `PROCEDIMENTO PERICIAL, AQUISIÇÃO & RELATÓRIO`
>   * **Folha 3:** `ARMAZENAMENTO, DISCOS, PARTIÇÕES & RAID`
>   * **Folha 4:** `WINDOWS (BOOT & ARTEFACTOS) & AUTOPSY`
>   * **Folha 5:** `COMANDOS CLI, FERRAMENTAS & BOOT FORENSE`

---

## FOLHA 1 — CONTAS, HEX, CODIFICAÇÕES & TIMESTAMPS

### Frente (Pág. 1): Bases, Endianness, IEEE 754, `struct` & Codificações

#### Coluna Esquerda
**Bases (`1 B = 8 bits = 2 hex`):**
`0:0000 1:0001 2:0010 3:0011 4:0100 5:0101 6:0110 7:0111`
`8:1000 9:1001 A:1010 B:1011 C:1100 D:1101 E:1110 F:1111`
*Potências 16:* $16^0=1 \cdot 16^1=16 \cdot 16^2=256 \cdot 16^3=4096$.
*Potências neg. 2:* $2^{-1}=0{,}5 \cdot 2^{-2}=0{,}25 \cdot 2^{-3}=0{,}125 \cdot 2^{-4}=0{,}0625$.

**Endianness (`0x12345678`):**
* **Big-Endian:** `12 34 56 78` (*MSB* 1.º) -> SPARC, PowerPC, MIPS, **Redes IP (*Network Byte Order*)**.
* **Little-Endian:** `78 56 34 12` (*LSB* 1.º) -> **`x86`**, **`x86-64`**.
* **Bi-Endian:** **`ARM`**.

**Estruturas (`struct`) em Binário:**
* Definição **NÃO está gravada** no disco; contar ***padding*** (alinhamento a 16 B).
* **Strings 1 B (ASCII/UTF-8):** **NÃO invertem** em LE!
* **Inteiros / floats multi-byte:** **INVERTEM** em LE!
  *Ex.:* `40 06 00 00` LE -> `0x00000640 = 1600`; `0A 01` LE -> `0x010A = 266`.

**IEEE 754 (Vírgula Flutuante):**
* **`float` (32 b / 4 B):** `1` sinal + **`8`** exp (bias **`127`**) + **`23`** mantissa.
* **`double` (64 b / 8 B):** `1` sinal + **`11`** exp (bias **`1023`**) + **`52`** mantissa.
* **Fórmula:** $(-1)^S \times (1 + M) \times 2^{E - \text{bias}}$ *(bit `1` inteiro implícito!)*.
* **Ex. (`0xC1480000`):** `1 | 10000010 | 1001000...` -> $S=1 (-)$; $E=130 \Rightarrow e=3$; $1+2^{-1}+2^{-4}=1{,}5625 \Rightarrow -1{,}5625\times 8 = \mathbf{-12{,}5}$.
* *Dica hex:* `float` entre 1 e 2 tem byte **`3F`/`40`** (à direita = **LE**).

#### Coluna Direita
**Codificação de Caracteres:**

| Padrão | Largura | Endian? | Notas / Ex. (`"Olá"`) |
| :--- | :---: | :---: | :--- |
| **ASCII** | 7 b (128) | Não | 1 B; `0x20`=' ', `0x30`=0, `0x41`=A |
| **Latin-1** | 8 b (256) | Não | 1 B; `'á'` = **`E1`** |
| **UTF-8** | **1–4 B** | **Não** | Compat. ASCII; Unix/Linux/Web; `'á'` = **`C3 A1`** |
| **UTF-16** | **2 ou 4 B** | **Sim** | Win/Java; LE: `4F 00 6C 00 E1 00` |
| **UTF-32** | 4 B fixos | Sim | 32 bits fixos por char |

**Binário-para-Texto** *(Codificação != Encriptação: **sem chave**, reversível, aumenta tamanho, p/ transporte textual)*:
* **Base16 (Hex):** `0–9, A–F`; **duplica** tamanho (hashes).
* **Base64:** `A–Z, a–z, 0–9, +, /`; múltiplo de 4 com **`=`** no fim (**MIME**, **OpenPGP**).
* **Base58:** remove `+`, `/` e os 4 ambíguos **`0, O, I, l`** (evita erros humanos — **Bitcoin**).

---

### Verso (Pág. 2): Timestamps, `CHS -> LBA`, Mapa 16 B do `MBR` & Contas `RAID`

#### Coluna Esquerda
**Timestamps & Épocas:**
* Texto (`04-05-2019`): ambíguo (`DD-MM` vs. `MM-DD`), mau p/ ordenar.
* **UNIX Epoch (`1970-01-01`):** Linux (s, 10 díg.), **Firefox** ($\mu$s, **16 díg.**).
* **Época `1601-01-01`:** **Chrome** ($\mu$s, **17 díg.**), **Windows FILETIME64 / NTFS** (intervalos de **`100 ns`** = $10^{-7}$ s).
* **Constante (`1601` -> `1970`):** **`11644473600`** s (`369` anos).
* *Conversões:* Firefox `val/1000000` · Chrome `(val/1000000)-11644473600` · Win FILETIME `(val/10000000)-11644473600`.
* *Ferramentas:* `MFT Stampede`, `BrowsingHistoryView`.

**Queries SQLite:**
* **Firefox (`places.sqlite`):** `SELECT datetime(visit_date/1000000,'unixepoch','localtime'), url FROM moz_places, moz_historyvisits WHERE moz_places.id=place_id;`
* **Chrome (`History`):** `SELECT datetime((visit_time/1000000)-11644473600,'unixepoch'), urls.url, urls.title FROM urls, visits WHERE urls.id=visits.url;`

**Fuso Horário Windows / Autopsy:**

$$\text{UTC} = \text{Hora Local} + \text{ActiveTimeBias}$$

*Ex.:* `Bias = +360 min` (6h): `14:30 local` = **`20:30 UTC`** -> configurar **`UTC-6`**.

#### Coluna Direita
**Conversão `CHS -> LBA`:**

$$\text{LBA} = (C \times \max_H + H) \times \max_S + (S - 1)$$

*(Porquê `S - 1`? **$C$ e $H$ começam em `0`**, mas **$S$ começa em `1`**).*

**Mapa de 1 Entrada `MBR` (`16 B`, ex. 1.ª em `0x1BE`):**
* Byte **`0`**: Boot flag (`0x80` = ativa/bootable, `0x00` = inativa)
* Bytes **`1–3`**: CHS ini | Bytes **`5–7`**: CHS fim
* Byte **`4`**: Tipo FS (`0x07` NTFS/exFAT · `0x05` Ext. · `0x83` Linux · `0x0B/0C` FAT32 · `0xEE` GPT)
* Bytes **`8–11`**: **LBA inicial** (4 B, **LE**)
* Bytes **`12–15`**: **Total setores** (4 B, **LE**)
* Assinatura fim setor `0` (`0x1FE–0x1FF`): **`55 aa`** (`0xAA55` LE).

**Contas Rápidas `MBR` (setor `512 B`):**
* $\text{LBA}_{\text{final}} = \text{LBA}_{\text{ini}} + \text{Total} - 1$
* $\text{Tamanho (MiB)} = \dfrac{\text{Total} \times 512}{1\,048\,576} = \mathbf{\dfrac{\text{Total}}{2048}}$

**Fórmulas de Capacidade Útil `RAID` ($N$ discos de tamanho $T$):**
* `RAID-0`: $N \times T$ (0 falhas) · `RAID-1`: $T$ em 2 discos
* **`RAID-5`:** **$(N - 1) \times T$** (tolera **1 falha**)
* **`RAID-6`:** **$(N - 2) \times T$** (tolera **2 falhas**)
* **`RAID-10`:** **$(N / 2) \times T$**

---

## FOLHA 2 — PROCEDIMENTO PERICIAL, AQUISIÇÃO & RELATÓRIO

### Frente (Pág. 3): Metodologia, Volatilidade, Integridade, LabCIF & Ética

#### Coluna Esquerda
**Evidência Digital (4 req.):** Admissível · Autêntica · Precisa · Completa. *(Método científico: tentar **refutar** a hipótese).*

**Live vs. Post-Mortem:**
* **Live:** SO suspeito ligado -> acede à **RAM** (chaves, cifra ativa, processos), mas altera sistema + risco **rootkits/dados falsos**. Só se não puder desligar.
* **Post-Mortem:** SO confiável isolado -> **100% controlado**, mas **perde RAM**. Ideal sempre que possível.

**4 Fases (cíclicas / bidirecionais!):**
1. **Preparação / Identificação:** identificar fonte, decidir *live* vs. *post-mortem*, apreender.
2. **Preservação:** manter estado, *write blocker*, cópia, **cadeia de custódia** e **hashes**.
3. **Pesquisa:** suportar/refutar hipóteses (logs, *keywords*, tempos, hashes **NSRL**).
4. **Reconstrução e Relatório:** explicar *como* ocorreu (refutar *Trojan defense*) + relatório.
* *Checklist Moodle (First Responding):* Fluxograma -> `MemDump` + `pagefile.sys` + `hiberfil.sys` -> 6 hives Registry -> *Imaging* -> Hash.

**Ordem de Volatilidade (RFC 3227 — mais -> menos):**
*(Critério: tempo de sobrevivência / facilidade de perda)*
1. **CPU, cache, registos** *(ns)*
2. **Routing table, ARP, processos, kernel**
3. **Memória RAM** *(perde sem energia)*
4. **Ficheiros temp. / swap** (`pagefile.sys`, `hiberfil.sys`)
5. **Disco local** (`HDD`, `SSD`, `USB`)
6. **Logs remotos** (`syslog`, SIEM)
7. **Arquivo / Backups** (*tapes*, óticos)

#### Coluna Direita
**Hashes & Assinatura Digital:**
* **`MD5`** (128 b): **quebrado 2004** (colisões — combinar com SHA-256).
* **`SHA-1`** (160 b) · **`SHA-256`** (padrão) · `SHA-3` · `RIPEMD` · `Whirlpool` (512 b).
* **Hash != Segredo:** atacante muda ficheiro + hash -> usar **Assinatura Digital** (chave privada: **Cartão de Cidadão** ou **GnuPG + timestamp**). Sem *salt* -> *lookup tables* (**CrackStation**).

**4 Princípios ACPO & Rota / Isolamento:**
1. Não alterar originais; (2) Acesso excecional exige competência p/ depor; (3) Cadeia de custódia + **repetibilidade**; (4) Chefe assume responsabilidade legal.
* **Triagem (*Sorting*):** só com **autorização legal** + *portable tools*.
* **Isolamento:** VMs + rede isolada. Em *live*, **não puxar cabo de rede** (gera *dead link*) -> ligar a **hub/switch vazio**.

**Regras LabCIF (Etiquetagem & Foto):**
* **Etiqueta:** `ownerID.deviceID[.inside_deviceID]` *(ex.: `A.SPH01.SIM01`)*.
* **Foto:** `tagID-view_name[-detail].jpg` *(ex.: `A.SPH01-back-serial.jpg`)*.
* Fotografar em contexto + **depois** de etiquetar + **com régua** + 6 vistas 3D (`Top, Bottom, Left, Right, Front, Back`). Não tapar S/N!

**Código de Ética ISFCE:**
* **Sempre:** objetividade, métodos validados, verdade, cumprir *scope*.
* **NUNCA:** omitir provas (**nem ilibatórias!**), opinar **culpa/inocência**, exceder autorização, aceitar fora da competência.

---

### Verso (Pág. 4): Aquisição Forense, Exame Físico/BIOS & Relatório Forense

#### Coluna Esquerda
**Fluxograma U.S. DOJ (*First Responders*):**
* **PC Off:** **NÃO ligar** -> remover cabo alimentação traseiro.
* **PC On:** (1) Rede empresarial? -> **PARAR! Chamar especialista**. (2) Processos destrutivos (`wipe/format/delete`)? -> **Tirar cabo já!** (3) Senão: fotografar ecrã -> tirar cabo (ou *RAM dump* só em servidor crítico / cifra ativa).

**4 Camadas de Abstração (Brian Carrier / Aquisição):**
*(Quanto maior a camada, menos dados; distinguir Volume de FS deteta dados ocultos entre partições!)*
1. **Física:** 1.º ao último bit (*unallocated*, MBR, HPA/DCO) — **preferir!**
2. **Volume / Memória:** partições, RAID, RAM.
3. **File System / Swap / DB:** achar ficheiros, apagados, ocultos (*foco AFD1*).
4. **Aplicação / OS:** formato interno das apps.
* **Dados FS:** **Essenciais** = nome + localização (*cluster*/tamanho — *trustful*); **Não Essenciais** = *timestamps* (`last access` — forjáveis).

**Clonagem vs. Imagem & *Bad Sectors* & *Write Blockers*:**
* **Clonagem (disco -> disco):** destino >= origem; **`zero out first`**; **sofre *auto-mount* no Windows** (exige *write blocker* na análise!).
* **Imagem (disco -> ficheiro):** permite `split`; **imune a *auto-mount***; emula escrita em *cache*. Formatos: **`RAW`** (universal) vs. **`EWF` (`.E01`)** (metadados + hashes embutidos + compressão). Remota: comprimir + cifrar canal.
* **Bad Sectors (3 regras):** (1) preencher com zeros (`00`) p/ manter **offsets**; (2) **log**; (3) reduzir `bs` ao setor (`512 B` HDD).
* **Write Blockers (CFTT):** **HW** (por interface, indep. SO, **obrigatório em SO não íntegro**) vs. **SW** (contornável por chamadas de baixo nível).

#### Coluna Direita
**Exame Físico & BIOS:**
* **REGRA DE OURO BIOS:** **Desligar fisicamente todos os suportes** (`SSD`, `HDD`, cartões) **antes** de aceder à BIOS!
* **Relógio BIOS (omissão):** **Windows = Hora Local** | **Linux / macOS = UTC**. *(Comparar com fonte fiável; anotar desvio, boot order, S/N).*
* **Itens a Reportar:** partições/volumes, sessões óticas, FS, SOs, ficheiros SO (*boot, registry, swap, temp, cache, logs*), apps, ficheiros user, *unallocated*/*slack*, anomalias `FAT`/`MFT`, `HPA`, dados recuperados + processo, **nome/versão/validação das ferramentas**, hashes (`MD5+SHA256`).

**Estrutura do Relatório Forense:**
1. **Preâmbulo — numeração ROMANA (`i, ii...`):**
   * Declaração de Honra (ou doc. separado)
   * Lista de Acrónimos (ordem alfabética)
   * Índice
2. **Corpo (*Body*) — numeração ÁRABE (`1, 2...`):**
   * **Introdução:** objetivo, **`NUIPC`**, tabela dispositivos/IDs, estrutura.
   * **Capítulos de Análise:** 1 por dispositivo/tema (ID, procedimentos, achados, AV).
   * **Conclusões:** reconstrução com remissão a cap./secção; provas **incriminatórias E ilibatórias**; lista explícita de IDs **com e sem** info relevante; linguagem clara.
3. **Epílogo (árabe):**
   * **Bibliografia:** opcional; estilo consistente (`APA`/`IEEE`/`Chicago`/`Harvard`).
   * **Anexos:** outputs brutos de ferramentas, especificações de HW.
   * **Glossário:** recomendado; **linguagem leiga** (*lay language*) p/ magistrados/advogados.

---

## FOLHA 3 — ARMAZENAMENTO, DISCOS, PARTIÇÕES & RAID

### Frente (Pág. 5): Arranque `BIOS/UEFI`, `HDD`, `HPA/DCO`, `ATA/SCSI`, `SSD` & `M.2`

#### Coluna Esquerda
**Arranque `BIOS/MBR` vs. `UEFI/ESP`:**
* *Motivação:* SSD soldado / interface proprietária -> *boot* forense.
* **BIOS + MBR:** 16-bit, 1.º setor (`512 B`), ~2 TiB / 4 primárias, sem verificação criptográfica.
* **UEFI + ESP (GPT):** executáveis **`.efi`** na partição **`ESP`** (`FAT32`), discos **`> 2 TB`**, indep. CPU, GUI, **Secure Boot** (código **assinado** -> *boot* forense tem de suportar Secure Boot!).

**`HDD`, Geometria & Áreas Ocultas (`HPA` / `DCO`):**
* **Leitura:** Via BIOS pode errar tamanho -> preferir **Direct Access**.
* **Limites `CHS`:** **`504 MB`** (original) -> **`8,1 GB`** (*fake geometry*).
* **`ZBR` (*Zone Bit Recording*):** mais setores nas pistas exteriores (mais longas) e menos nas interiores -> maior densidade.
* **`HPA` (ATA-4):** `SET MAX ADDRESS`; remoção **temporária** (reboot restaura).
* **`DCO` (ATA-6):** oculta capacidades/setores (até esconde HPA); remoção **PERMANENTE** (pode destruir dados!).
* *Porquê `dd` não copia?* Controlador só reporta ao SO o tamanho reduzido.
* **Regra das 2 Aquisições:** 1.º copiar intacto -> 2.º remover e copiar tudo.

**`ATA/SATA` vs. `SCSI/SAS`:**
* **ATA:** PC/consumo, até 2/cabo, por controlador, **TEM HPA/DCO**.
* **SCSI/SAS:** servidores/alta disponibilidade, 8–16 (SAS: **65 535**), barramento direto, 10k/15k RPM, **NÃO tem HPA/DCO**.
* **Compatibilidade:** controladora **`SAS`** aceita **`SATA-2+`**, mas `SATA` **NÃO** aceita `SAS`! (`FCP`=SAN, `UAS`=USB+SCSI).

#### Coluna Direita
**`HDD` vs. `SSD` (`NAND`) — Forense:**
* **Escrita mín.:** HDD = 1 setor (`512 B`) | SSD = 1 setor (`512`/`2048 B`).
* **Apagamento / *bad block*:** HDD = 1 setor | SSD = **1 bloco inteiro** (`16/32/64` set., típ. `128 KB`).
* **`NOR` vs. `NAND`:** `NOR` (`<16 MB`, BIOS, executa sem RAM, escrita lenta) vs. `NAND` (SSD/USB, alta densidade, blocos).
* ***Wear Leveling*:** redistribui escritas pelas células p/ equilibrar desgaste.
* ***Garbage Collection* (+ `TRIM`):** apaga blocos livres/inválidos em fundo.
* **REGRA DE OURO SSD:** ***Write blocker* NÃO trava GC nem Wear Leveling** — basta alimentação elétrica para o controlador SSD destruir dados apagados!

**Pen USB vs. SSD:**
* **Pen USB:** **sem CPU própria** -> usa driver + **CPU do PC** (ECC, *bad blocks*, *wear leveling*).
* **SSD:** **processador próprio** + cache SRAM/DRAM + Flash NOR boot + ECC -> independente da CPU; recuperação física muito complexa.

**`M.2` (`NGFF`) & Apple SSD:**
* **3 Camadas:** L1 Conetor (`M.2`) | L2 Link (`SATA`/`PCIe`) | L3 Transporte (`SATA`/`AHCI`/`NVMe`). *(M.2 != automaticamente NVMe!).*
* **Chaves M.2:** `B` (6 pinos) · **`M`** (5 pinos — **`PCIe x4 NVMe`**) · `B & M` (`SATA`/PCIe x2).
* **Apple SSD (2010–2015):** conetores proprietários `G1–G5` (adaptadores próprios).

---

### Verso (Pág. 6): Partições (`MBR`, `GPT`, `BSD`, `APM`, `CD-R`) & `Spanning`/`RAID`/`LVM`

#### Coluna Esquerda
**Conceitos & Consistência:**
* **Partição** = setores **fisicamente** consecutivos; **Volume** = vistos como consecutivos pelo SO (podem cruzar vários discos).
* *Tabela:* início/fim = **essenciais**; tipo/descrição = **não essenciais**.
* **3 Camadas Endereçamento:** Físico -> Lógico volume disco (= físico) -> Lógico partição (começa em `0`).
* **3 Verificações Consistência:** (1) última acaba no fim do volume pai? (2) lacunas (*unallocated*)? (3) *overlap*?
* **Recuperação:** assinatura `FAT` (`55 AA` nos bytes `510–511`); `gpart` e `testdisk`.

**`DOS/MBR` (Setor `0` = `512 B`):**
* `0x000–0x1BD` (`446 B`): *Boot code* (vírus!) | `0x1BE–0x1FD` (`64 B`): **4 × 16 B** | `0x1FE–0x1FF`: **`55 aa`**. *(Mapa 16 B na Folha 1 Verso!).*
* **Win vs. Linux:** **Windows** depende do byte `4` (alterar oculta partição); **Linux** ignora-o e monta o FS real.
* **Estendidas (`0x05`):** contornam limite de 4 primárias; **múltiplas estendidas** (`ext-part-test-2.dd`) são mal suportadas por ferramentas forenses (usar `mmls`).

**`GPT`, `BSD`, `APM`, Removíveis & `CD-R`:**
* **`GPT` (UEFI):** Setor `0` = **Protective MBR (`0xEE`)** (impede SO legado de formatar); Setor `1` = Header + checksum; até **128 partições** (GUID 128 b, LBA 64 b); **fim do disco** = **Backup Area**.
* **`BSD` (dentro de primária DOS):**
  * **FreeBSD** (`/dev/ad0s1a`): usa ***slices*** (`s1, s2...`), **vê DOS**.
  * **OpenBSD/NetBSD** (`/dev/wd0a`): **sem *slices***, **ignora DOS** após boot.
  * Letras: `a`=root, `b`=swap, `c`=partição completa.

#### Coluna Direita
**`APM`, Removíveis & Óticos (`CD-R`):**
* **`APM` (Apple):** *boot code* no **firmware**, `.dmg`, `diskutil list`.
* **Disquete:** `FAT12` (sem tabela).
* **Limites:** **`FAT32`** = máx. `32 GB` vol / `4 GB` fich; **`exFAT`** = `128 PB` / `128 PB`.
* **`CD-R` multisessão (`ISO 9660` / `Joliet`):** maioria dos SOs só mostra a **última sessão**!
  * **macOS:** vê todas nativamente;
  * **Linux:** monta sessões anteriores manualmente;
  * **Windows:** requer **`IsoBuster`**.

**Agregação: *Spanning* vs. `RAID`:**
* ***Spanning*:** soma espaço de discos (0 redundância, 0 ganho desempenho).
* **`RAID-0`:** *striping*, + desempenho, **0 redundância**.
* **`RAID-1`:** *mirror* (cópia exata em 2+ discos).
* **`RAID-2`/`3`:** bit/byte striping (raros).
* **`RAID-4`:** block striping + disco de paridade fixo (boa leitura).
* **`RAID-5`:** block striping + **paridade distribuída** (**tolera 1 falha**).
* **`RAID-6`:** `RAID-5` + 2.ª paridade (**tolera 2 falhas**).
* **`RAID-10`:** híbrido `1 + 0`. *(Fórmulas capacidade na Folha 1 Verso!).*

**RAID Hardware vs. Software (`LDM` vs. `LVM`):**
* **HW:** controlador dedicado, + rápido/caro; aquisição disco a disco exige reconstrução complexa -> **mais simples adquirir a nível lógico (como 1 disco)!**
* **SW:** usa CPU do SO:
  * **Windows `LDM`:** só **`RAID 0, 1, 5`** (NÃO suporta RAID-6!), exige *write blocker*.
  * **Linux `LVM`:** **`RAID 0, 1, 5, 6`**, *snapshots*, lê `LDM`, montagem *read-only*.

---

## FOLHA 4 — WINDOWS (BOOT & ARTEFACTOS) & AUTOPSY

### Frente (Pág. 7): Fluxo Boot Windows, `$Recycle.Bin`, `AppData` & Registry

#### Coluna Esquerda
**Fluxo de Arranque do Windows:**

```text
BIOS/MBR ou UEFI/ESP
  -> Bootmgr.exe -> BCD
     |-- Normal:    Winload.exe -> KMCS -> NToskrnl
     |              -> HAL -> SMSS -> Logon
     |-- Hibernado: Winresume.exe -> Hiberfil.sys
```
> **PERIGO:** Em Windows hibernado / *Fast Startup*, arrancar pelo disco interno ativa `Winresume.exe` e **destrói a cópia da RAM em `Hiberfil.sys`**!

**Diretórios Forenses do Windows:**
* **Users:** `C:\Documents and Settings` (XP) -> `C:\Users` (Win 7+).
* **`C:\$Recycle.Bin` (Vista+):**
  * Subpasta por **`SID`**: `S-1-5-21-<domínio>-<RID>` (`S`=SID, `1`=ver., `5`=auth, último=`RID`).
  * `RID = 500` -> **`Administrator`** (`501` = Guest, `1000+` = users).
  * `RID` **ausente** em `HKLM\SAM\Domains\Account\Users` => **conta apagada!**
  * **`$Ixxxxxx.yyy`**: índice (**nome/caminho original** + **data/hora de eliminação**).
  * **`$Rxxxxxx.yyy`**: **conteúdo real** + data/hora original.
* **`AppData`** *(substitui `Application Data` do XP)*:
  * **`Local`**: específico da máquina (caches, temp, browsers, `Packages` Win 8/10).
  * **`LocalLow`**: **baixa integridade** (ex.: add-ons IE).
  * **`Roaming`**: indep. do PC, acompanha perfil em rede.

#### Coluna Direita
**Windows Registry (AFD1):**
* **Win 95/98/ME:** `<windir>\SYSTEM.DAT`, `USER.DAT`.
* **NT/XP–10:**
  * `C:\Windows\System32\config\{SYSTEM, SOFTWARE, SECURITY, SAM, DEFAULT}`
  * `C:\Users\<user>\NTUSER.DAT`
  * `UsrClass.DAT` (`AppData\Local\Microsoft\Windows\`)
* **5 Chaves Raiz:**
  * **Primárias (reais):** **`HKLM`** (mais importante) e **`HKU`**.
  * **Aliases:**
    * **`HKCR`** -> `HKLM\Software\Classes`
    * **`HKCU`** -> ramo do utilizador ativo em `HKU`
    * **`HKCC`** -> `HKLM\System\CurrentControlSet\Hardware Profiles\Current`
* **6 Contas típicas (*single-user*):**
  `Administrator`, `Default User`, `All Users`, `LocalService`, `NetworkService` + utilizador.

**Ferramentas de Análise do Registry:**
* **`regedit`**: nativo, mas **oculta entradas** (ex.: `SAM`).
* **`Registry Browser`**: mostra tudo + vista *Device Manager* + relatórios.
* **`RegistryReport`**: GUI (`SAM/SOFTWARE/SYSTEM/NTUSER`), relatórios detalhados — **NÃO analisa o Registry do SO em execução** (precisa hives extraídos / WinFE).
* **`RegRipper`**: **CLI** p/ automatização em massa (exige domínio do Registry).
* **`ForensicUserInfo`**: `SAM/SOFTWARE/SYSTEM` -> `RID`, `LM/NT Hash`, datas login, grupos.

---

### Verso (Pág. 8): Autopsy (Workflow, RAM, 12 Ingest Modules, Timeline & Relatórios)

#### Coluna Esquerda
**Workflow (5 Etapas) & Time Zone:**
`1. Create Case` -> `2. Add Data Source` (`dd, E01, vmdk, vhd`, discos/pastas) -> `3. Ingest Modules` -> `4. Manual Analysis` -> `5. Report`.
* **Time Zone:** obter `ActiveTimeBias` no Registry **antes** de correr *Ingest*! (Fórmula na Folha 1 Verso). Erro distorce toda a *Timeline*.

**Otimização (Java / Jython / TSK):**
* **Linux:** + rápido (sem AV + menos processos), mas **sem OCR**.
* **Autopsy JVM:** **`4–8 GB`** (+ *cores* = + RAM).
* **Solr JVM:** **`1–2 GB`** (**NUNCA > 2 GB!**).
* **Multi-thread:** `Tools -> Options -> Ingest -> Settings`.

**Análise Manual, Timeline & Relatórios:**
* **Tree Viewer (4):**
  * `Data sources` (FS)
  * `Views` (*File type, Recent 7d, Deleted, Size* — **mesmo ficheiro repete-se** por estar em múltiplas vistas!)
  * `Results` (inclui `Tags`) · `Reports`
* **Tools:** `Image Gallery` · `File Search` (nome, tamanho, MIME, data, Good/Bad).
* **Timeline:**
  * *Eventos:* Ficheiros (`MACB`), Internet, Outros (mensagens, chamadas, GPS).
  * *2 Vistas:* *Histogram* e *Detailed view*.
  * **4 Filtros:** *Filter known files*, *Filter by text*, *Event type*, *Time windows*.
* **6 Relatórios:** `Results` · `Tagged` · `Files` · **`KML`** (GPS / Google Earth) · **`TSK`** (MAC timeline) · **`STIX`** (XML IoCs: IP, URL, nomes, TCP/UDP, ficheiros, hashes).

#### Coluna Direita
**Os 12 *Ingest Modules*:**
1. **Recent Activity:** últimos 7 dias (Web, pesquisas, programas, USB, Registry).
2. **Hash Lookup (`MD5`):**
   * *Known bad* = malicioso (**validar**, ex.: `VirusShare`);
   * *Known good* = benigno (**ignorar**, ex.: **`NSRL` / NIST**);
   * *Known* = depende do **contexto**.
3. **File Type Identification:** motor **Apache Tika** (assinatura interna). **Sem output próprio** — alimenta *Ext. Mismatch* e *Keyword Search*.
4. **Extension Mismatch:** extensão != tipo real *(pode dar falsos positivos)*.
5. **E01 Verifier:** valida hash interno do `.E01` antes de analisar.
6. **EXIF Parser:** GPS, data/hora, modelo/definições câmara.
7. **Embedded File Extraction:** extrai `ZIP/RAR` e embebidos Office (reprocessados).
8. **Keyword Search:** indexa no **Solr** + *String Extraction* (encodings/idiomas). **Armadilha:** listas default (URL, IP, tel, email) dão **muitos falsos positivos**.
9. **Email Parser:** `MBOX` e `PST` (mensagens + anexos).
10. **Interesting Files:** alertas por regras (nome, extensão, *path*, tamanho, MIME).
11. **PhotoRec Carver:** *carving* em *unallocated* — **exige "Process Unallocated Space" ativo!**
12. **Virtual Machine Extractor:** deteta `vmdk`/`vhd` e adiciona como *data source* (`FTK Imager` tb lê/converte p/ `E01`).

---

## FOLHA 5 — COMANDOS CLI, FERRAMENTAS & BOOT FORENSE

### Frente (Pág. 9): Dispositivos de Arranque, Triagem & Ferramentas GUI

#### Coluna Esquerda
**Dispositivos de Arranque Forense:**
* **Disquete MS-DOS:** 3 ficheiros obrigatórios: **`IO.SYS` (`O.SYS`)**, **`MSDOS.SYS`**, **`COMMAND.COM`**.
  * Criar: `format a: /U /S`; apagar extras (`DRVSPACE.BIN`, etc.) após `attrib -H -R -S`.
* **Live CDs Linux:** **`Paladin`** (Sumuri, inclui Autopsy e *Paladin Toolbox*) e **`DEFT`** (Ubuntu). *(Desvant.: equipa menos à vontade em Linux).*
* **`WinFE`** (*Windows Forensic Environment*): gratuito c/ lic. Win (**Brett Shavers**); construir antes; não monta discos em R/W; corre `FTK Imager`/`RegRipper`. Comerciais: `SAFE`, `Gargoyle`.
* **USB Multi-ISO:** **`Ventoy`** (`ISO/WIM/IMG/VHD/EFI`). Gravar ISO: Rufus/Etcher ou `sudo dd bs=4M if=x.iso of=/dev/sdx conv=fdatasync`.

**Ferramentas Portáteis & Triagem:**
* **`FTK Imager Lite`:** ideal p/ **WinFE**; vê apagados (cruz vermelha); copia ficheiros protegidos/bloqueados (Registry); deteta **`ADS`**; adquire disco/RAM; monta `.E01`.
* **`Agent Ransack`:** pesquisa rápida grátis com **booleanas + Perl regex**; lê dentro de **MS Office e LibreOffice**.
* **`Mitec WRR`:** hives de máquinas *crashed*, exporta `REGEDIT4`.
* **Outras *portable*:** `DataProtectionDecryptor` (credenciais/Wi-Fi/browsers) · `Windows File Analyzer` (`Prefetch, LNK, Thumbs.db, Index.dat`) · `BinText` (ASCII/Unicode) · `JumpListsView` · `EXIF Viewer`.

#### Coluna Direita
**Comparativo Ferramentas GUI de Aquisição:**

| Ferramenta | SO | Lógica SSD | Notas Críticas de Exame |
| :--- | :---: | :---: | :--- |
| **Guymager** | Lin (OS) | **Não** | **Recomendada Linux** (+ rápida); `RAW/EWF/AFF`. Editar **só `/etc/guymager/local.cfg`** (NUNCA `guymager.cfg`!). |
| **Paladin Toolbox** | Lin | **Sim** | No Live `Paladin`; ideal p/ **lógica SSD** em Linux. |
| **Tableau Imager** | Win | **Não** | Só com *write blockers* Tableau; **identifica e lê HPA e DCO**. |
| **FTK Imager** | Win | **Sim** | **Recomendada Windows**; vê `File Slack` e `[unallocated]`; **`split = 4096 MB`** (compat. **FAT32**) + compressão. |

**Resumo `dcfldd` vs. `dd` (7 extras):**
(1) Hash integrado; (2) log separado de *bad sectors*; (3) agrupa erros consecutivos; (4) verificação `vf=`; (5) progresso em tempo real; (6) `split` nativo; (7) padding zeros em *bad sectors*.
*Outros derivados `dd`:* `dc3dd`, `ddrescue`, `dd_rescue`, `rdd`.

**Código Máquina (Slide Cap. 2):**
* `0xB400` = `MOV AH, 00` (difícil distinguir visualmente de dados aleatórios).

---

### Verso (Pág. 10): Folha de Comandos Linux CLI (Prontos a Copiar)

#### Coluna Esquerda
**1. Hashes & Integridade:**

```bash
sha256sum * > SHA256.txt      # gerar manifestos
sha256sum -c SHA256.txt       # verificar integridade
echo -n "Miguel" | sha256sum  # -n obrigatório (sem \n)!
```

**2. Aquisição `dcfldd`:**

```bash
dcfldd if=/dev/sdb of=img.dd bs=512 \
  hash=md5,sha256 hashwindow=1G \
  md5log=md5.txt sha256log=sha256.txt \
  hashconv=after conv=noerror,sync \
  split=10G splitformat=aa
```
* `conv=noerror,sync`: não aborta em *bad sectors* + preenche c/ zeros (mantém **offsets**!).
* `hashconv=after`: hash calculado **após `sync`** (coincide c/ imagem gravada!).

**3. Os 7 Utilitários `ewf-tools`:**
* `ewfacquire` (adquire local) · `ewfacquirestream` (remoto)
* **`ewfverify`** *(valida E01 — correr SEMPRE antes!)*
* `ewfinfo` (metadados) · `ewfmount` (expõe `RAW`)
* `ewfexport -f raw img.E??` (converte) · `ewfrecover` (recupera)

**4. Montar EWF (2 Opções):**

```bash
# Opção A (sudo — expõe $MFT e ADS no NTFS)
sudo ewfmount img.E?? /mnt/raw
sudo mount -t ntfs -o ro,loop,show_sys_files,\
  streams_interface=windows,offset=$[63*512] \
  /mnt/raw/ewf1 /mnt/loop

# Opção B (sem sudo — + SEGURA, escrita vai p/ cache)
xmount --in ewf img.E?? --out raw --cache c /mnt
udisksctl loop-setup -f /mnt/img.dd
udisksctl mount -b /dev/loop0p1
```

#### Coluna Direita
**5. Áreas Ocultas `HPA` / `DCO` (`hdparm`) & Saúde:**

```bash
# Ver HPA (ou nos logs de arranque)
sudo hdparm -N /dev/sdX
dmesg | grep -i "Host Protected Area"

# Ver DCO vs IDENTIFY
sudo hdparm --dco-identify /dev/sdX
sudo hdparm -Iv /dev/sdX

# Remover DCO (PERIGO: permanente, pode destruir dados!)
sudo hdparm --yes-i-know-what-i-am-doing --dco-restore /dev/sdX

# Saúde de discos (SMART)
smartctl -a /dev/sdX
```

**6. Inspeção & Recuperação de Partições / Volumes:**

```bash
# Extrair setor 0 (MBR) em hexadecimal
dd if=disco.dd bs=512 skip=0 count=1 | xxd

# Identificar tabelas de partições e FS
file *.dd
fdisk -l *.dd
disktype *.dd
mmls disco.dd         # The Sleuth Kit (vê múltiplas estendidas)

# Recuperar tabela de partições apagada/corrompida
gpart -v disco.dd
testdisk
```

**7. Linux `LVM` (`lvm2` — 3 Fases + Expandir):**

```bash
pvcreate / pvscan / pvdisplay    # Fase 1: Physical Volumes
vgcreate / vgdisplay             # Fase 2: Volume Group
lvcreate / lvdisplay             # Fase 3: Logical Volume
lvextend                         # Expandir Logical Volume
```

**8. Autopsy (Ubuntu Snap):**

```bash
sudo snap install autopsy
# Local: sudo snap install --dangerous autopsy.snap
# + snap connect ... + snap run autopsy --nosplash
```

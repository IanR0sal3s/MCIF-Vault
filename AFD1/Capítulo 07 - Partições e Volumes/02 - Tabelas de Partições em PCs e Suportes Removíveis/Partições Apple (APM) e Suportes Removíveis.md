---
title: Partições Apple (APM) e Suportes Removíveis
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 2
relevancia_exame: 3
fonte_aula: "07-particoes-MCIF.pdf (slides 22–27)"
tags:
  - afd1
  - forense
  - apple-partition-map
  - dmg
  - diskutil
  - removable-storage
  - fat32
  - exfat
  - iso9660
aliases:
  - Apple Partition Map
  - Partições em Suportes Removíveis
  - Discos Óticos ISO 9660
atualizado: 2026-12-09
---

# Partições Apple (`APM`) e Suportes Removíveis

Além do `MBR`, o particionamento em computadores pessoais abrange o esquema **Apple (*Apple Partition Map*)** — presente em sistemas Apple antigos e contentores `.dmg` — bem como as especificidades de **suportes removíveis** (disquetes, cartões de memória, discos externos e discos óticos `CD`/`CD-R`).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque importa (Forense)**: Suportes removíveis e discos óticos multisessão apresentam comportamentos particulares onde evidências podem ficar invisíveis ao utilizador comum — por exemplo, **a maioria dos SOs só mostra a última sessão de um `CD-R`**, ocultando sessões anteriores.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Nas partições Apple, o **código de arranque reside no firmware** (e não na tabela de partições); além disso, ficheiros contentores **`.dmg`** podem conter a sua própria tabela de partições.
>   * **Disquetes (*floppy disks*) não têm tabela de partições** (possuem um sistema de ficheiros `FAT12` como partição única).
>   * **`FAT32`** (max. volume `32 GB`, max. ficheiro `4 GB`) vs. **`exFAT` / `FAT64`** (max. volume `128 PB`, max. ficheiro `128 PB`).

---

## 1. Partições Apple (*Apple Partition Map — APM*)

* Menos comuns do que partições DOS, mas de popularidade crescente; usadas exclusivamente em produtos Apple (**OS X** baseado em Unix e **iOS** — iPhone, iPod, iPad).
* **Características**:
  * As partições são armazenadas na estrutura ***partition map***;
  * Cada entrada descreve: **setor de início**, **tamanho**, **tipo** e **nome**;
  * Localização do código de arranque indicada na partição, estando o **código de arranque no firmware** e **não** na tabela de partições;
  * Um **ficheiro contentor** pode também conter uma tabela de partições — funciona como um arquivo comprimido especial com extensão **`.dmg`**.

### Inspeção em Ferramentas (`mmls` e `diskutil`)
* Em análise forense com **`mmls macwd.image`**, o esquema aparece identificado como `MAC Partition Map` (unidades de 512 bytes), listando entradas como `Apple_partition_map`, `Apple_HFS`, `Apple_Boot`, `Apple_UFS` e `Apple_Free`.
* Em macOS, o comando **`diskutil list`** lista os discos físicos (`/dev/disk0`, `/dev/disk1`), esquemas (`GUID_partition_scheme`, `EFI`, `Apple_CoreStorage`, `Apple_Boot Recovery HD`, `Apple_HFS`) e volumes lógicos (como um *Fusion Drive* combinado sobre `disk0s2` e `disk1s2`).

---

## 2. Suportes Removíveis (*Removable Storage*)

| Suporte | Particionamento e Sistemas de Ficheiros | Limites / Notas Forenses |
| :--- | :--- | :--- |
| **Disquetes (*Floppy disks*)** | **Não possuem tabela de partições**. | Contêm um sistema de ficheiros **`FAT12`** como partição única. |
| **Cartões de memória** | Usam tipicamente **partições DOS (`MBR`)**. | • **`FAT32`**: tamanho máx. de volume **`32 GB`**, tamanho máx. de ficheiro **`4 GB`**.<br/>• **`exFAT` (`FAT64`)**: tamanho máx. de volume **`128 PB`**, tamanho máx. de ficheiro **`128 PB`**. |
| **Discos rígidos externos** | **Partições DOS (`MBR`)**. | Comumente vendidos já formatados de fábrica com sistema de ficheiros **`NTFS`**. |

---

## 3. Discos Óticos (`CD` e `CD-R`)

* **CDs — `ISO 9660`**:
  * O padrão `ISO 9660` é muito restritivo quanto a nomes de ficheiros;
  * Existem extensões para ultrapassar essas limitações: **`Joliet`** (Windows) e **`Rock Ridge`** (Unix/Linux);
  * Existem também **CDs híbridos**: `ISO 9660 + Joliet` ou `ISO 9660 + Apple HFS+` *(grafado `HPS+` no slide)*;
  * CDs arrancáveis (*bootable*) para PCs Intel podem conter uma **partição DOS**.
* **`CD-R` (Multisessão)**:
  * Utilizam **sessões**, podendo cada sessão ser tratada como uma partição;
  * Cada vez que são adicionados novos dados ao `CD-R`, é criada uma **nova sessão**;
  * **Armadilha forense**: a maioria dos sistemas operativos mostra **apenas a última sessão criada**!
    * **macOS (OS X)**: permite ver todas as sessões nativamente;
    * **Linux**: permite montar manualmente sessões anteriores;
    * **Windows**: exige software específico, como o **`IsoBuster`**.

---

## Perguntas de revisão

1. **Porque é que um `CD-R` multisessão pode ocultar evidências num exame superficial em Windows e como contornar essa limitação?**

> [!success]- Ver Resposta
> Porque cada gravação adiciona uma nova sessão e a maioria dos sistemas operativos exibe apenas a última sessão criada. Para aceder às sessões anteriores, o macOS mostra-as diretamente, o Linux permite montá-las manualmente e o Windows requer software especializado como o **`IsoBuster`**.

2. **Quais são os limites máximos de volume e de ficheiro do `FAT32` face ao `exFAT` (`FAT64`) referidos nas aulas?**

> [!success]- Ver Resposta
> O **`FAT32`** tem um limite máximo de volume de **`32 GB`** e de ficheiro de **`4 GB`**; o **`exFAT` (`FAT64`)** eleva ambos os limites (volume e ficheiro) para **`128 PB`**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]] | `mesmo bloco` |
| **Seguinte** | [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]] | `muda para Bloco 03` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Arquitetura SSD vs Pen USB, Conetores M.2, PCIe e Apple SSD]] · `AFD1 · Cap. 4`
* [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]] · `AFD1 · Cap. 6`

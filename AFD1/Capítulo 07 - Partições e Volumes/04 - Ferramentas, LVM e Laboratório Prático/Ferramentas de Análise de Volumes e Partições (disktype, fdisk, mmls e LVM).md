---
title: Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)
tipo: ferramenta
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 4
relevancia_exame: 3
fonte_aula: "07-particoes-MCIF.pdf (slides 41–47)"
tags:
  - afd1
  - forense
  - disktype
  - fdisk
  - mmls
  - lvm
  - lvm2
  - ferramentas
aliases:
  - Ferramentas de Partições AFD1
  - disktype
  - Linux LVM
atualizado: 2026-12-09
---

# Ferramentas de Análise de Volumes e Partições (`disktype`, `fdisk`, `mmls` e `LVM`)

A análise prática de tabelas de partições e volumes lógicos recorre a utilitários de linha de comandos especializados — destacando-se **`disktype`**, **`mmls`** (*The Sleuth Kit*) e **`fdisk`** — bem como às ferramentas de gestão de volumes em Windows (*Disk Management*) e Linux (**`LVM` / `lvm2`**).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema / Forense)**: Ferramentas diferentes suportam conjuntos diferentes de esquemas de partições (`MBR`, `GPT`, `APM`, `BSD`, `ISO 9660`), sendo boa prática forense **cruzar múltiplas ferramentas** sobre a mesma imagem para evitar interpretações incompletas.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * O **`disktype`** não identifica apenas a tabela de partições (`DOS/MBR`, `GPT` com *Protective MBR* `0xEE`), mas inspeciona também o **sistema de ficheiros** interno (`ISO9660`/`Joliet`, `Ext2`/`Ext3`, `Linux swap`), `UUID` e ponto da última montagem.
>   * No **`Linux LVM`**, a criação de volumes segue estritamente **3 fases**: **Physical Volume (`pv*`)** $\to$ **Volume Group (`vg*`)** $\to$ **Logical Volume (`lv*`)**.

---

## 1. Ferramenta `disktype`

* Utilitário leve em Linux capaz de identificar numerosos tipos de partições, sistemas de ficheiros e extensões.
* **Instalação em Debian/Ubuntu**:
  ```bash
  apt-get install disktype
  ```
* Os slides recomendam imagens de teste do projeto **Digital Forensics Tool Testing Images (DFTT)**.

### Interpretação dos Exemplos Oficiais de Saída (`disktype`)
1. **Imagem `ISO 9660` com extensão `Joliet`** (`disktype iso9660-joliet.image`):
   * Mostra tamanho do ficheiro (`256 KiB`), sistema `ISO9660`, nome do volume (`"ISO9660 Joliet"`), blocos de `2 KiB` e presença explícita de `Joliet extension`.
2. **Disco com Partição DOS/MBR e Partição Estendida** (`disktype /dev/sda`):
   * `Partition 1`: tipo `0x83 (Linux)`, `bootable`, sistema `Ext3`, `UUID`, último ponto de montagem `"/"`;
   * `Partition 2`: tipo `0x05 (Extended)` a partir do setor `40138750`;
   * `Partition 5`: partição lógica no interior da estendida (`40138750+2`), tipo `0x82 (Linux swap / Solaris)`.
3. **Imagem `GPT`** (`disktype gpt.image`):
   * Deteta primeiro o `DOS/MBR partition map` com `Partition 1` de tipo **`0xEE (EFI GPT protective)`**;
   * De seguida apresenta `GPT partition map, 128 entries`, `Disk GUID`, `Partition 1` (a começar no setor `34`, `Type Basic Data`, `Partition Name "test-ext2"`, `Partition GUID`) e o sistema de ficheiros `Ext2` interno.

---

## 2. Gestão de Volumes em Windows e Linux (`LVM`)

* **Windows**: *Windows Disk Management* (ferramenta gráfica nativa para discos básicos e dinâmicos / `LDM`).
* **Linux — `LVM` (*Logical Volume Manager*)**:
  * **Instalação CLI**:
    ```bash
    apt-get install lvm2
    ```
  * **Fluxo de comandos em 3 fases (+ expansão opcional)**:

| Fase | Comandos | Função |
| :--- | :--- | :--- |
| **Fase 1 — Physical Volumes (`PV`)** | `pvcreate`<br/>`pvscan`<br/>`pvdisplay` | Inicializa disco ou partição como PV; pesquisa PVs existentes; exibe atributos dos PVs. |
| **Fase 2 — Volume Groups (`VG`)** | `vgcreate`<br/>`vgdisplay` | Cria um volume agregado (*Volume Group*) a partir de PVs; exibe os atributos do VG. |
| **Fase 3 — Logical Volumes (`LV`)** | `lvcreate`<br/>`lvdisplay` | Cria um volume lógico dentro do VG; exibe os atributos do LV. |
| **Opcional — Redimensionamento** | `lvextend` | Altera (expande) o tamanho de um volume lógico existente. |

  * **Ferramentas Gráficas (GUI) para `LVM` em Linux**:
    * **`KVPM`** (interface KDE): `apt-get install kvpm`
    * **`system-config-lvm`** (interface Gnome): `apt-get install system-config-lvm`

---

## Perguntas de revisão

1. **Que sequência de três fases (e respetivos comandos principais `lvm2`) é utilizada para criar um volume lógico em Linux `LVM`?**

> [!success]- Ver Resposta
> **Fase 1 (Physical Volume)**: `pvcreate` (inicializar disco/partição), `pvscan`, `pvdisplay`; **Fase 2 (Volume Group)**: `vgcreate` (agregar PVs), `vgdisplay`; **Fase 3 (Logical Volume)**: `lvcreate` (criar o volume lógico), `lvdisplay` (e opcionalmente `lvextend` para expandir o tamanho).

2. **Ao executar `disktype gpt.image`, porque razão a saída mostra primeiro um mapa `DOS/MBR` com tipo `0xEE` antes de listar as 128 entradas `GPT`?**

> [!success]- Ver Resposta
> Porque qualquer disco `GPT` contém no setor `0` um **Protective MBR** (`0xEE — EFI GPT protective`) destinado a impedir que sistemas operativos incompatíveis com GPT considerem o disco vazio e o formatem.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]] | `muda para Bloco 03` |
| **Seguinte** | [[Exercício Prático - Identificação e Comparação de Tabelas de Partições (Lab 01)]] | `mesmo bloco` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 04` |

### Conceitos Relacionados

* [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]] · `AFD1 · Cap. 7`
* [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]] · `AFD1 · Cap. 7`

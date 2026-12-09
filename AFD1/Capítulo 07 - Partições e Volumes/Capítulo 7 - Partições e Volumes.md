---
title: Capítulo 7 - Partições e Volumes
tipo: indice
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
fonte_aula: "07-particoes-MCIF.pdf (49 slides / 76 páginas); 07-Lab01.txt; 07-Lab1_table.xls"
tags:
  - moc
  - afd1
  - forense
  - particoes
  - volumes
  - mbr
  - gpt
  - bsd
  - raid
  - lvm
aliases:
  - Capítulo 7 AFD1
  - Partições e Volumes
  - Volume Analysis AFD1
atualizado: 2026-12-09
---

# Capítulo 7 — Partições e Volumes (*Volume Analysis*)

Mapa de estudo do **Capítulo 7** de [[00 AFD1|AFD1]] (Docentes **Miguel Frade** e **Baltazar Rodrigues**), cobrindo o módulo **07 (*Partições e Volumes*, 49 slides / 76 páginas)** e o laboratório prático comparativo de ferramentas (`07-Lab01.txt`) em **6 notas temáticas**, **1 exercício prático** e **1 Cheat Sheet**.

> [!TIP] Guia de Consulta Rápida e Apoio Interativo
> * Para tabelas comparativas `MBR` vs. `GPT` vs. `APM` vs. `BSD`, níveis `RAID 0–6/10`, comandos `dd`/`xxd`/`mmls`/`disktype`/`gpart`/`lvm2` e nomenclatura BSD, consulta a **[[Cheat Sheet - Partições (MBR, GPT, BSD), RAID e Ferramentas CLI]]**.
> * Para treino interativo (descodificador de entradas `MBR` de 16 bytes em *little-endian*, calculadora de capacidade útil `RAID` e quiz de partições), abre a página offline [afd1_particoes_mbr_gpt.html](../../_assets/afd1_particoes_mbr_gpt.html).

```mermaid
flowchart LR
    B1["Bloco 01 - Volumes, LBA e Análise/Recuperação"] --> B2["Bloco 02 - PCs e Removíveis (MBR, Estendidas, Apple, Óticos)"]
    B2 --> B3["Bloco 03 - Servidores e Agregação (GPT, BSD, RAID HW/SW)"]
    B3 --> B4["Bloco 04 - Ferramentas CLI, LVM e Lab 01"]
```

---

## 1. Fundamentos de Partições, Volumes e Endereçamento (`01 - Fundamentos de Partições, Volumes e Endereçamento`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]] | Distinção entre *Volume* e *Partição*, motivos de utilização, dados essenciais vs. não essenciais nas tabelas de partições, 3 camadas de endereçamento, verificações de consistência e recuperação de partições (`0x55AA`, `gpart`, `testdisk`). |

---

## 2. Tabelas de Partições em PCs e Suportes Removíveis (`02 - Tabelas de Partições em PCs e Suportes Removíveis`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]] | Estrutura do `MBR` (512 B: 446 B *boot code*, 4 entradas primárias, `0xAA55`), diferença Windows vs. Linux no tipo de FS, partições estendidas (`0x05`) e múltiplas estendidas (`mmls`), vírus no MBR, `GRUB`/`LILO` e extração via `dd` + `xxd`. |
| [[Partições Apple (APM) e Suportes Removíveis]] | *Apple Partition Map* (`.dmg`, `mmls`, `diskutil list`), disquetes (`FAT12` sem tabela), cartões de memória (`FAT32` vs. `exFAT`), discos externos e discos óticos (`ISO 9660`, `Joliet`, `Rock Ridge`, CDs híbridos e sessões `CD-R`). |

---

## 3. Partições em Servidores e Agregação de Volumes (`03 - Partições em Servidores e Agregação de Volumes`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]] | `GPT` (UEFI, LBA 64 bits, *Protective MBR*, cabeçalho no setor 1 com *checksum*, até 128 partições, área de *backup*) e partições `BSD` (coexistência com DOS, *slices* `/dev/ad0s1a` no FreeBSD vs. `/dev/wd0a` no OpenBSD/NetBSD). |
| [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]] | *Spanning* vs. `RAID`, níveis `RAID 0, 1, 2, 3, 4, 5, 6` e híbridos (`RAID 10`), `RAID` por Hardware vs. Software (`Windows LDM` vs. `Linux LVM`), e implicações na aquisição forense (nível lógico vs. discos individuais). |

---

## 4. Ferramentas, LVM e Laboratório Prático (`04 - Ferramentas, LVM e Laboratório Prático`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] | `disktype` (exemplos reais de `ISO 9660 Joliet`, `DOS/MBR` e `GPT`), `Windows Disk Management`, e `Linux LVM` (`lvm2`: fases `pv*`, `vg*`, `lv*`, `lvextend`, GUIs `KVPM` e `system-config-lvm`). |
| [[Exercício Prático - Identificação e Comparação de Tabelas de Partições (Lab 01)]] | Guião estruturado de `07-Lab01.txt`: comparação prática de `file`, `fdisk -l`, `disktype` e `mmls` sobre `07-Lab01--imagens.bz2`, preenchimento de `07-Lab1_table.xls` e análise de `ext-part-test-2.dd`. |

* **[[Cheat Sheet - Partições (MBR, GPT, BSD), RAID e Ferramentas CLI]]** — Guia de bolso do Capítulo 7.

---

## Ligações Transversais
* **Anterior:** [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]]
* **Relacionado (Cap. 2):** [[Arranque Forense e Processo de Boot (BIOS e Código Máquina)]] · [[Processo de Arranque UEFI, Secure Boot e Fluxo do Windows]]
* **Relacionado (Cap. 3):** [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]] · [[Endianness e Ordem de Armazenamento]]
* **Relacionado (Cap. 4):** [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]]

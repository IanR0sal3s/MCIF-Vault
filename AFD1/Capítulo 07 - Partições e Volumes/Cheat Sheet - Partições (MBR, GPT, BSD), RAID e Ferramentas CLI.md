---
title: Cheat Sheet - Partições (MBR, GPT, BSD), RAID e Ferramentas CLI
tipo: cheatsheet
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 4
fonte_aula: "07-particoes-MCIF.pdf (49 slides); 07-Lab01.txt"
tags:
  - afd1
  - forense
  - cheatsheet
  - particoes
  - mbr
  - gpt
  - bsd
  - raid
  - lvm
aliases:
  - Cheat Sheet Partições e Volumes
  - Resumo Capítulo 7 AFD1
atualizado: 2026-12-09
---

# Cheat Sheet — Partições (`MBR`, `GPT`, `BSD`), `RAID` e Ferramentas CLI

Guia de consulta rápida do **[[Capítulo 7 - Partições e Volumes]]** (AFD1). Para treino interativo (descodificador de entradas MBR, calculadora RAID e quiz), abre [afd1_particoes_mbr_gpt.html](../../_assets/afd1_particoes_mbr_gpt.html).

---

## 1. Conceitos Base e Recuperação

* **Partição vs. Volume**: Partição = setores **fisicamente consecutivos**; Volume = setores consecutivos para o SO, mas fisicamente podem ser não consecutivos ou em vários discos.
* **Tabela de Partições**: Dados essenciais = **início e fim**; não essenciais = **tipo e descrição** (podem ser falsificados).
* **3 Camadas de Endereçamento**: Físico $\to$ Lógico de volume de disco (= físico) $\to$ Lógico de partição de volume (cada partição começa em `0`).
* **Verificações de Consistência**: 1) Última partição termina no fim do volume pai? 2) Partições consecutivas (lacunas)? 3) Sobreposição (*overlap*)?
* **Recuperação**: Assinatura `FAT` (`0x55 0xAA` nos bytes `510–511`); **`gpart -v disco.dd`** e **`testdisk`**.

---

## 2. Comparação de Tabelas de Partições

| Esquema | Localização / Estrutura | Pontos Críticos para Exame |
| :--- | :--- | :--- |
| **DOS / `MBR`** | Setor `0` (`512 B`): `446 B` *boot code* + `4 × 16 B` entradas primárias + `0xAA55` (`55 aa`). | Limite 4 primárias; estendida (`0x05`) para lógicas (múltiplas estendidas raramente suportadas). **Windows** usa tipo FS (pode ocultar partição); **Linux** ignora. Vírus podem instalar-se no MBR. Extrair: `dd if=disco.dd bs=512 skip=0 count=1 \| xxd`. |
| **Apple (`APM`)** | *Partition Map* (início, tamanho, tipo, nome). | Só Apple (OS X / iOS); *boot code* no **firmware** (não na tabela); contentores **`.dmg`** podem ter tabela própria. Comando macOS: `diskutil list`. |
| **Removíveis / Óticos** | Disquete = `FAT12` (sem tabela). Cartões = `MBR` (`FAT32`: max `32 GB` vol / `4 GB` fich; `exFAT`: `128 PB`). | CDs = `ISO 9660` (+ `Joliet` / `Rock Ridge`, híbridos). **`CD-R`** usa sessões: maioria dos SOs só mostra a **última sessão** (OS X vê todas; Linux monta manualmente; Windows usa `IsoBuster`). |
| **`GPT`** | Setor `0`: *Protective MBR* (`0xEE`). Setor `1`: *GPT Header* (+ *checksum*). Tabela até **128 partições** (GUID 128-bit, **LBA 64-bit**). Fim do disco: ***Backup Area***. | Parte do **UEFI** (obrigatório para *UEFI Secure Boot*); introduzido em Intel `IA64`; Windows Server 2008+. |
| **`BSD`** | Tabela BSD dentro de uma partição primária DOS. | **FreeBSD**: `/dev/ad0s1a` (usa *slices* `s1, s2...`; vê DOS). **OpenBSD/NetBSD**: `/dev/wd0a` (**sem *slices***; ignora tabela DOS após boot). Letras: `a`=root, `b`=swap, `c`=BSD completa, `d,e...`=restantes. |

---

## 3. Agregação de Volumes: *Spanning* vs. `RAID`

* ***Spanning***: Apenas soma espaço de volumes menores (sem redundância, sem ganho de desempenho).
* **Níveis `RAID`**:
  * `RAID-0`: *Striping*, **sem redundância**, mais desempenho.
  * `RAID-1`: *Mirror* (cópia exata em 2+ discos).
  * `RAID-2`: *Bit-level striping* + Hamming (raro).
  * `RAID-3`: *Byte-level striping* + disco de paridade dedicado (raro).
  * `RAID-4`: *Block-level striping* + disco de paridade dedicado (boa leitura).
  * `RAID-5`: *Block-level striping* + **paridade distribuída** (tolera 1 falha).
  * `RAID-6`: `RAID-5` + 2.º bloco de paridade (tolera **até 2 falhas**).
  * `RAID 10`: Híbrido (`RAID 1 + 0`).
* **Hardware vs. Software**:
  * **Hardware**: controlador dedicado, melhor desempenho, mais caro; aquisição individual exige reconstrução complexa.
  * **Software**: gerido pelo SO (usa CPU); **Windows `LDM`** (*dynamic volumes*, `RAID 0/1/5`, exige *write blocker*) vs. **Linux `LVM`** (`RAID 0/1/5/6`, *snapshots*, suporta `LDM`, montagem *read-only*).

---

## 4. Comandos CLI Essenciais

```bash
# Extrair e ver MBR em hexadecimal
dd if=disco.dd bs=512 skip=0 count=1 | xxd

# Identificar partições e sistemas de ficheiros
file *.dd
fdisk -l *.dd
disktype *.dd
mmls <image.dd>

# Recuperar tabela de partições
gpart -v disco.dd

# Linux LVM (apt-get install lvm2)
pvcreate / pvscan / pvdisplay    # Fase 1: Physical Volumes
vgcreate / vgdisplay             # Fase 2: Volume Group
lvcreate / lvdisplay / lvextend  # Fase 3: Logical Volume (+ expansão)
```

---

## Navegação
* [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]]

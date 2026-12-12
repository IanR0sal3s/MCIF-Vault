---
title: Partições DOS (MBR), Partições Estendidas e Código de Arranque
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 2
relevancia_exame: 5
fonte_aula: 07-particoes-MCIF.pdf (slides 15–21)
tags:
  - afd1
  - forense
  - mbr
  - dos-partitions
  - extended-partition
  - boot-code
  - mmls
  - dd
  - xxd
aliases:
  - Master Boot Record
  - DOS Partitions
  - Partições Estendidas MBR
atualizado: 2026-12-09
custom-width: 100
---

# Partições DOS (`MBR`), Partições Estendidas e Código de Arranque

As **partições DOS**, conhecidas como **Master Boot Record (`MBR`)** (designadas pela Microsoft desde o Windows 2000 como *basic disks*), constituem o esquema de particionamento mais difundido em sistemas PC (MS-DOS, Windows, Linux, FreeBSD e OpenBSD).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Armazena no primeiro setor do disco (setor `0`, `512` bytes) o código inicial de arranque, a tabela de até 4 partições primárias e a assinatura de validação `0xAA55`.
> * **Porque importa (Forense)**: O campo *tipo de sistema de ficheiros* pode ser adulterado para **esconder partições ao Windows**, alguns vírus instalam-se diretamente nos 446 bytes de *boot code*, e múltiplas partições estendidas enganam ferramentas forenses limitadas.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Windows vs. Linux no tipo de FS**: O **Windows depende** do byte de tipo de sistema de ficheiros na tabela MBR para montar a partição (logo, alterar esse byte esconde a partição no Windows); o **Linux ignora** esse valor e monta o sistema de ficheiros real.
>   * **Assinatura `0xAA55`**: Em *little-endian* nos bytes `510` e `511` (`0x1FE`–`0x1FF`) surge no *hexdump* como **`55 aa`**.
>   * **Partição Estendida**: Supera o limite de 4 partições primárias; ocupa sempre a última entrada relevante da MBR. Embora normalmente exista apenas uma, é possível criar **mais do que uma partição estendida** — cenário que **poucas ferramentas forenses suportam** corretamente.

---

## 1. Anatomia do Setor `MBR` (`512` Bytes)

O `MBR` localiza-se no **setor `0`** do disco (`512` bytes) e compreende três componentes:

1. **Código de arranque (*Boot code*)**: primeiros **`446` bytes** (`0x000`–`0x1BD`); contém instruções para processar a tabela de partições e localizar o SO;
2. **Tabela de partições (*Partition table*)**: **`64` bytes** (`0x1BE`–`0x1FD`), divididos em **4 entradas de 16 bytes** (limite máximo de **4 partições primárias**);
3. **Assinatura (*Pattern*)**: **`2` bytes** (`0x1FE`–`0x1FF`) com o valor **`0xAA55`** (`55 aa` em *little-endian*) para validar a tabela de partições.

### Campos de Cada Entrada da Tabela DOS (16 Bytes)
Cada uma das 4 entradas contém:
* **Flags**: permite marcar a partição como arrancável (*bootable*, `0x80`);
* **Endereço de início e fim em `CHS`**: usado apenas para discos antigos (`< 8 GB`);
* **Tipo de sistema de ficheiros** armazenado na partição (`FAT`, `NTFS`, `EXT4`, etc.):
  * **Windows** depende deste campo para montar a partição $\Rightarrow$ pode ser manipulado para **ocultar partições ao Windows**;
  * **Linux** ignora este campo e suporta um sistema de ficheiros diferente do declarado na tabela;
* **Endereço `LBA` inicial**: utilizado em discos grandes (vários TB);
* **Quantidade de setores** da partição.

---

## 2. Partições DOS Estendidas (*Extended DOS Partitions*)

* Criadas para contornar o limite de **4 partições primárias**, permitindo albergar diversas **partições lógicas** encadeadas.
* Ocupa tipicamente a última entrada na `MBR`.
* **Tipos de partições estendidas**: `DOS Extended` (`0x05`), `Windows 95 Extended` e `Linux Extended`.
* Habitualmente existe apenas uma partição estendida, mas é tecnicamente possível criar **mais do que uma** — contudo, **poucas ferramentas forenses suportam** múltiplas partições estendidas.

### Exemplo Oficial com 2 Partições Estendidas (`mmls ext-part-test-2.dd`)
```text
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

      Slot      Start        End          Length       Description
00:   Meta      0000000000   0000000000   0000000001   Primary Table (#0)
01:   -------   0000000000   0000000062   0000000063   Unallocated
02:   00:00     0000000063   0000052415   0000052353   DOS FAT16 (0x04)
03:   00:01     0000052416   0000104831   0000052416   DOS FAT16 (0x04)
04:   00:02     0000104832   0000157247   0000052416   DOS FAT16 (0x04)
05:   Meta      0000157248   0000312479   0000155232   DOS Extended (0x05)
06:   Meta      0000157248   0000157248   0000000001   Extended Table (#1)
07:   -------   0000157248   0000157310   0000000063   Unallocated
08:   01:00     0000157311   0000209663   0000052353   DOS FAT16 (0x04)
09:   -------   0000209664   0000209726   0000000063   Unallocated
10:   01:01     0000209727   0000262079   0000052353   DOS FAT16 (0x04)
11:   Meta      0000262080   0000312479   0000050400   DOS Extended (0x05)
12:   Meta      0000262080   0000262080   0000000001   Extended Table (#2)
13:   -------   0000262080   0000262142   0000000063   Unallocated
14:   02:00     0000262143   0000312479   0000050337   DOS FAT16 (0x06)
```

---

## 3. Código de Arranque (*Boot Code*) e Exame Hexadecimal do `MBR`

* Ocupa os primeiros **`446` bytes** do setor `0`.
* O *boot code* da Microsoft percorre a tabela de partições à procura da partição com a ***boot flag* ativa**; o código no interior de cada partição é específico de cada SO.
* **Risco de segurança**: existem **vírus** conhecidos que se instalam diretamente no `MBR`.
* **Múltiplos SOs**: recorre-se ao seletor de arranque do Windows ou substitui-se o `MBR` por gestores dedicados como **`GRUB`** ou **`LILO`**.

### Extração e Inspeção do `MBR` em Linux
```bash
dd if=disco.dd bs=512 skip=0 count=1 | xxd
```
No exemplo das aulas (um `MBR` com *boot loader* **`GRUB`** de Linux):
* Nos offsets `0x188`–`0x1A6` são legíveis em ASCII as strings `GRUB .Geom.Hard Disk.Read. Error`;
* A partir de `0x1BE` surgem as 4 entradas de 16 bytes (ex.: a segunda entrada começa em `0x1CE` com flag `0x80` e tipo `0x07` NTFS; a terceira em `0x1DE` tem tipo `0x05` DOS Extended);
* Nos dois últimos bytes (`0x1FE`–`0x1FF`) surge a assinatura **`55aa`**.

---

## Perguntas de revisão

1. **Porque é que alterar o byte de tipo de sistema de ficheiros numa entrada `MBR` pode esconder uma partição no Windows mas não no Linux?**

> [!success]- Ver Resposta
> Porque o **Windows depende** do valor do campo de tipo de sistema de ficheiros na tabela `MBR` para reconhecer e montar a partição, enquanto o **Linux ignora** esse campo e inspeciona diretamente o sistema de ficheiros real existente na partição.

2. **Que comando em Linux extrai e exibe em hexadecimal o setor `MBR` de uma imagem `disco.dd`, e que assinatura deve aparecer nos últimos 2 bytes?**

> [!success]- Ver Resposta
> O comando é `dd if=disco.dd bs=512 skip=0 count=1 | xxd`. Nos últimos dois bytes (`0x1FE`–`0x1FF`) deve aparecer a assinatura **`55aa`** (`0xAA55` em *little-endian*).

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]] | `muda para Bloco 01` |
| **Seguinte** | [[Partições Apple (APM) e Suportes Removíveis]] | `mesmo bloco` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Arranque Forense e Processo de Boot (BIOS e Código Máquina)]] · `AFD1 · Cap. 2`
* [[Endianness e Ordem de Armazenamento]] · `AFD1 · Cap. 3`
* [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]] · `AFD1 · Cap. 4`

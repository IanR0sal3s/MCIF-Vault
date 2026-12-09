---
title: Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 3
relevancia_exame: 5
fonte_aula: "07-particoes-MCIF.pdf (slides 28–34)"
tags:
  - afd1
  - forense
  - gpt
  - uefi
  - guid
  - bsd
  - freebsd
  - openbsd
  - netbsd
aliases:
  - GUID Partition Table
  - Partições GPT
  - Partições BSD
atualizado: 2026-12-09
---

# Partições `GPT` (*GUID Partition Table*) e Partições `BSD`

Nos ambientes de servidores (e hoje universalmente em PCs com `UEFI`), destacam-se a tabela **`GPT`** — que ultrapassa as limitações estruturais do `MBR` com endereçamento de 64 bits e redundância — e o esquema de partições **`BSD`** utilizado em sistemas FreeBSD, OpenBSD e NetBSD.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema)**: O `GPT` elimina o limite de 4 partições primárias e de 2 TiB do `MBR`, adicionando *checksums* e cópia de segurança no fim do disco; o `BSD` mantém a sua própria tabela interna que pode coexistir dentro de uma partição primária DOS.
> * **Porque importam (Forense)**: Em discos `GPT`, mesmo que o cabeçalho inicial seja corrompido, existe uma **área de *backup* nos últimos setores do disco**; em `OpenBSD`/`NetBSD`, o sistema **ignora a tabela DOS após o arranque**, podendo referenciar partições fora da sua área principal.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Protective MBR (`0xEE`)**: Existe no setor `0` de discos `GPT` para impedir que sistemas operativos incompatíveis julguem o disco vazio e o formatem.
>   * **FreeBSD vs. OpenBSD/NetBSD**: O FreeBSD usa dispositivos `/dev/ad0` com ***slices*** (`s1`, `s2`...) + letras (`a` = root, `b` = swap, `c` = partição FreeBSD completa, `d, e...` = restantes); o OpenBSD/NetBSD usam `/dev/wd0`, **não usam *slices*** e ignoram a tabela DOS após o *boot*.

---

## 1. Partições `GPT` (*GUID Partition Table*)

* **Origem e Adoção**:
  * `GUID` = *Globally Unique Identifiers* (128 bits);
  * Introduzido em sistemas com processadores **Intel Itanium de 64 bits (`IA64`)**;
  * Faz parte da norma **UEFI (*Unified Extensible Firmware Interface*)**, substituindo a BIOS tradicional (obrigatório para **UEFI Secure Boot** e também amplamente utilizado em PCs);
  * Identifica discos e partições com **GUIDs**;
  * Utiliza endereçamento **LBA de 64 bits**;
  * A Microsoft adicionou suporte a partir do **Windows Server 2008**.

### Estrutura de um Disco `GPT`
1. **Protective MBR** (setor `0`, tipo `0xEE`): protege o disco contra sistemas operativos antigos/incompatíveis que poderiam interpretá-lo como não particionado e formatá-lo;
2. **GPT Header** (começa no **setor `1`**): define o tamanho e a localização da tabela de partições e inclui um ***checksum*** de integridade;
3. **Partition Table**: suporta até **128 partições**; cada entrada contém setores de início e fim, tipo, nome, atributos e valores **GUID (128 bits)**;
4. **Partition Area**: área principal de dados das partições;
5. **Backup Area**: cópia de segurança do cabeçalho e da tabela de partições localizada nos **últimos setores do disco**.

---

## 2. Partições `BSD` (FreeBSD, OpenBSD e NetBSD)

* Utilizadas em sistemas Unix da família BSD: **FreeBSD**, **OpenBSD** e **NetBSD**.
* **Coexistência com DOS (`MBR`)**:
  * As partições BSD podem coexistir com partições DOS;
  * A tabela de partições BSD é armazenada **no interior de uma das partições primárias DOS**;
  * O **FreeBSD** permite aceder às partições DOS existentes no disco.

### Esquema de Nomenclatura: FreeBSD vs. OpenBSD / NetBSD

| Característica | FreeBSD | OpenBSD e NetBSD |
| :--- | :--- | :--- |
| **Nome base para discos ATA** | `/dev/ad0` | `/dev/wd0` |
| **Uso de *Slices*** | **Sim**: cada partição DOS é um *slice* (`s`) $\to$ `/dev/ad0s1`, `/dev/ad0s2`, ... | **Não existem *slices***. |
| **Tabela DOS após o arranque** | Respeita a tabela DOS e permite aceder a partições DOS. | **Ignora a tabela DOS** após o *boot*, podendo referenciar partições fora da sua área principal. |
| **Letras atribuídas às partições** | Dentro de cada *slice*: **`a`** = partição *root*, **`b`** = espaço *swap*, **`c`** = partição FreeBSD completa, **`d`, `e`, ...** = restantes partições. | Mesma convenção de letras diretamente no dispositivo: **`a`** (*root*), **`b`** (*swap*), etc. |

---

## Perguntas de revisão

1. **Qual é a função do *Protective MBR* e da *Backup Area* num disco particionado em `GPT`?**

> [!success]- Ver Resposta
> O **Protective MBR** (no setor `0`, tipo `0xEE`) impede que sistemas operativos incompatíveis com GPT considerem o disco vazio e o formatem inadvertidamente. A **Backup Area** (nos últimos setores do disco) guarda uma cópia redundante da tabela e do cabeçalho GPT, permitindo recuperação em caso de corrupção no início do disco.

2. **Indica três diferenças estruturais ou de nomenclatura entre partições FreeBSD e OpenBSD/NetBSD.**

> [!success]- Ver Resposta
> 1) O FreeBSD usa `/dev/ad0` para dispositivos ATA enquanto OpenBSD/NetBSD usam `/dev/wd0`; 2) o FreeBSD utiliza *slices* (`s1`, `s2`...) correspondentes às partições DOS, ao passo que OpenBSD/NetBSD não usam *slices*; 3) após o arranque, OpenBSD/NetBSD ignoram a tabela de partições DOS, podendo referenciar partições fora da sua área principal.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Partições Apple (APM) e Suportes Removíveis]] | `muda para Bloco 02` |
| **Seguinte** | [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]] | `mesmo bloco` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Processo de Arranque UEFI, Secure Boot e Fluxo do Windows]] · `AFD1 · Cap. 2`
* [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] · `AFD1 · Cap. 7`

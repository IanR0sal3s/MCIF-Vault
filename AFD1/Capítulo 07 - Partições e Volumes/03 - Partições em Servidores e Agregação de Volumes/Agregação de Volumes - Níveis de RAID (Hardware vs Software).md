---
title: Agregação de Volumes - Níveis de RAID (Hardware vs Software)
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 3
relevancia_exame: 5
fonte_aula: "07-particoes-MCIF.pdf (slides 35–40)"
tags:
  - afd1
  - forense
  - raid
  - spanning
  - ldm
  - lvm
  - aquisicao
aliases:
  - RAID Hardware vs Software
  - Níveis de RAID
  - Agregação de Volumes
atualizado: 2026-12-09
---

# Agregação de Volumes — Níveis de `RAID` (Hardware vs. Software)

A **agregação de volumes** combina múltiplos discos físicos num único volume lógico para **melhorar o desempenho**, **adicionar redundância contra falhas** ou **reunir espaço livre** de vários discos — recorrendo principalmente a **`RAID`** ou a ***Spanning***.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Servidores e sistemas de elevado desempenho exigem capacidade superior à de um único disco, tolerância a falhas de hardware e maiores taxas de leitura/escrita.
> * **Porque importa (Forense)**: A forma como o `RAID` está implementado (Hardware vs. Software) dita a estratégia de **aquisição forense**: adquirir a nível lógico como disco único é mais simples, enquanto a aquisição disco a disco exige reconstrução posterior do array (mais complexa em `RAID` de hardware).
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Spanning vs. RAID**: O *spanning* apenas **soma o espaço** de vários volumes menores num volume lógico — **não oferece redundância nem ganhos de desempenho**.
>   * **RAID-5 vs. RAID-6**: `RAID-5` usa *block-level striping* com paridade distribuída (tolera falha de 1 disco); `RAID-6` adiciona um segundo bloco de paridade, suportando falha simultânea de **até 2 discos**.
>   * **Windows `LDM` vs. Linux `LVM`**: O Windows `LDM` requer **volumes dinâmicos** e suporta `RAID 0, 1, 5` (e obriga a *write blocker* na aquisição); o Linux `LVM` suporta `RAID 0, 1, 5, 6`, **snapshots**, montagem *read-only* e até leitura de `LDM` do Windows.

---

## 1. Tipos de Agregação: `RAID` vs. *Spanning*

* **`RAID` (*Redundant Arrays of Inexpensive Disks*)**: Comum em sistemas de alto desempenho; possui diversas variantes (`RAID-0`, `RAID-1`, `RAID-5`, etc.) implementáveis por **hardware** ou por **software** (tipicamente ao nível do SO).
* ***Spanning***: Cria um volume lógico somando o espaço livre de vários volumes mais pequenos; **não oferece qualquer redundância nem ganhos de desempenho**.

---

## 2. Níveis de `RAID`

| Nível | Mecanismo Técnico | Redundância / Notas |
| :--- | :--- | :--- |
| **`RAID-0`** | *Striping* sem paridade nem espelhamento. | **Sem redundância**, mas pode aumentar o desempenho. |
| **`RAID-1`** | Cópia exata (*mirror*) do conjunto de dados em 2 ou mais discos. | Alta redundância (tolerância à falha de discos espelhados). |
| **`RAID-2`** | *Striping* ao nível do **bit** (não de bloco) com **código de Hamming** para correção de erros. | Raramente usado. |
| **`RAID-3`** | *Striping* ao nível do **byte** com um **disco de paridade dedicado**. | Raramente usado. |
| **`RAID-4`** | *Striping* ao nível do **bloco** com um **disco de paridade dedicado**. | Bom desempenho em leitura. |
| **`RAID-5`** | *Striping* ao nível do **bloco** com **paridade distribuída** entre todos os discos. | Equilíbrio entre capacidade, desempenho e tolerância a falha de 1 disco. |
| **`RAID-6`** | Estende o `RAID-5` adicionando um **segundo bloco de paridade**. | Suporta falha simultânea de **até 2 discos**. |
| **`RAID` Híbrido** | Combinação de mais do que um nível de RAID (ex.: **`RAID 10`**). | Combina espelhamento e *striping*. |

---

## 3. `RAID` por Hardware vs. `RAID` por Software e Aquisição Forense

| Dimensão | `RAID` por Hardware | `RAID` por Software |
| :--- | :--- | :--- |
| **Implementação** | Requer **controlador dedicado**; pode exigir instalação de *drivers*. | Implementado no **sistema operativo** (suportado pela maioria dos SOs modernos). |
| **Desempenho e Custo** | Garante o **melhor desempenho**, mas é **mais caro**. | **Menos eficiente**, pois depende da **CPU** para calcular bits de paridade e divisão de dados. |
| **Suporte Windows / Linux** | Transparente para o SO quando o *driver* do controlador está presente. | • **Windows (`LDM` — *Logical Disk Management*)**: requer *dynamic volumes*; configuração guardada em cada disco; suporta `RAID 0, 1, 5`.<br/>• **Linux (`LVM` — *Logical Volume Manager*)**: guarda metadados nos discos; usa volumes sobre partições DOS; suporta `RAID 0, 1, 5, 6`, suporta `LDM` do Windows (pode exigir recompilação do kernel) e permite criar ***snapshots*** (regista apenas alterações, permitindo reverter ao estado anterior). |
| **Aquisição a Nível Lógico** | **Mais fácil**: adquirir como se fosse um único disco (o SO de aquisição tem de suportar o controlador RAID). | **Mais fácil**: adquirir como se fosse um único disco. |
| **Aquisição Individual de Discos** | Usar **apenas** se o SO de aquisição não suportar o controlador RAID; análise **mais complexa**, pois o volume RAID tem de ser reconstruído manualmente. | **Mais fácil** do que em RAID de hardware (existem ferramentas que reconstroem automaticamente o volume RAID). Em **Windows** é obrigatório usar ***write blocker***; em **Linux** é possível fazer montagem ***read-only*** e ler `LDM` do Windows. |

---

## Perguntas de revisão

1. **Qual a diferença entre `RAID-4`, `RAID-5` e `RAID-6` ao nível da paridade e tolerância a falhas?**

> [!success]- Ver Resposta
> Todos usam *block-level striping*: o **`RAID-4`** concentra a paridade num único disco dedicado; o **`RAID-5`** distribui a paridade por todos os discos do conjunto (tolerando 1 falha); o **`RAID-6`** adiciona um segundo bloco de paridade distribuída, suportando a falha simultânea de até **2 discos**.

2. **Na aquisição forense de um sistema com `RAID` por hardware vs. software, qual é a abordagem mais simples e o que exige a aquisição individual de discos em Windows vs. Linux?**

> [!success]- Ver Resposta
> Em ambos os casos, o mais simples é adquirir a **nível lógico** (como um único disco), desde que o SO de aquisição suporte o controlador/volume. Na aquisição individual dos discos, a reconstrução é mais complexa no RAID de hardware (e mais simples no RAID de software, onde existem ferramentas de reconstrução automática); em RAID de software no **Windows** é obrigatório usar ***write blocker***, enquanto em **Linux** é possível montar em modo ***read-only*** (com suporte inclusive para `LDM` do Windows).

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]] | `mesmo bloco` |
| **Seguinte** | [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] | `muda para Bloco 04` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]] · `AFD1 · Cap. 2`
* [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]] · `AFD1 · Cap. 7`

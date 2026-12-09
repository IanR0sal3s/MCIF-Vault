---
title: Exercício Prático - Identificação e Comparação de Tabelas de Partições (Lab 01)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 4
fonte_aula: "07-particoes-MCIF.pdf (slide 49); 07-Lab01.txt; 07-Lab01--imagens.bz2; 07-Lab1_table.xls"
tags:
  - afd1
  - forense
  - exercicio
  - mmls
  - fdisk
  - disktype
  - particoes
aliases:
  - 07-Lab01 AFD1
  - Lab Identificação de Partições
atualizado: 2026-12-09
---

# Exercício Prático — Identificação e Comparação de Tabelas de Partições (`07-Lab01`)

Guião estruturado do exercício prático oficial do Capítulo 7 (`07-Lab01.txt`), concebido para **Linux** (com algumas ferramentas também disponíveis em Windows), cujo objetivo é testar e comparar utilitários de linha de comandos na identificação de tabelas de partições: **`mmls`**, **`fdisk`** e **`disktype`** (além de **`file`**).

---

## 1. Preparação dos Ficheiros

1. Descarregar e descomprimir o ficheiro **`07-Lab01--imagens.bz2`** (`23 MB`) disponível no Moodle.
2. Descarregar a folha de cálculo **`07-Lab1_table.xls`** para registar os resultados comparativos de cada ferramenta sobre cada imagem `.dd`.

---

## 2. Comandos de Teste sobre as Imagens de Disco

Executar sobre as imagens descomprimidas os comandos indicados no guião:

```bash
# Identificação genérica por assinaturas
file *.dd

# Listagem de tabelas de partições com fdisk
fdisk -l *.dd

# Inspeção detalhada de tabelas e sistemas de ficheiros com disktype
disktype *.dd

# Listagem de layout de volumes com The Sleuth Kit (substituir <image-dd>)
mmls <image-dd>
```

---

## 3. Questões de Análise do Enunciado

1. **Tabela comparativa (`07-Lab1_table.xls`)**:
   * **a)** Preencher a tabela com a informação obtida por cada uma das ferramentas listadas (`file`, `fdisk`, `disktype`, `mmls`).
   * **b)** Com base nos testes anteriores (e consultando `man <tool name>`), **quantos tipos de partições são suportados** por cada ferramenta?
2. **Análise da imagem `ext-part-test-2.dd`** *(caso de múltiplas partições estendidas — ver também [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]])*:
   * **a)** Quantas **partições estendidas** existem na imagem?
   * **b)** Todas as ferramentas reportam os **mesmos setores de início e fim** (*begin and end sectors*) para as partições?

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]] | `mesmo bloco` |
| **Seguinte** | [[Cheat Sheet - Partições (MBR, GPT, BSD), RAID e Ferramentas CLI]] | `Cheat Sheet do Capítulo` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 04` |

### Conceitos Relacionados

* [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]] · `AFD1 · Cap. 7`
* [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]] · `AFD1 · Cap. 7`

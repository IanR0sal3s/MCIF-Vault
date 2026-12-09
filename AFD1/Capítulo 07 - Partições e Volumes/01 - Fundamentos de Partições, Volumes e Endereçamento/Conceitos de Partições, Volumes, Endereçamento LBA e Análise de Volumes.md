---
title: Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 7
bloco: 1
relevancia_exame: 4
fonte_aula: "07-particoes-MCIF.pdf (slides 1–14)"
tags:
  - afd1
  - forense
  - particoes
  - volumes
  - lba
  - volume-analysis
  - gpart
  - testdisk
aliases:
  - Volume Analysis
  - Partições vs Volumes
  - Recuperação de Partições
atualizado: 2026-12-09
---

# Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes

Na análise forense de suportes de armazenamento, os **volumes** e as **partições** definem o espaço ocupado pelos sistemas de ficheiros; compreender as camadas de endereçamento e as verificações de consistência é indispensável para detetar ocultação de dados ou corrupção de tabelas.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema)**: Permitem dividir discos físicos em espaços isolados (separar SO de dados, *dual boot*, *swap*/hibernação, contornar limites de sistemas de ficheiros como `FAT16`) ou agregar vários discos para maior capacidade e redundância.
> * **Porque importam (Forense)**: Um suspeito pode apagar uma entrada na tabela de partições para ocultar dados, ou deixar evidências residuais em setores não alocados entre partições.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Volume vs. Partição**: Toda a **partição** é um caso particular de **volume** composto por setores **fisicamente consecutivos**; um **volume** apresenta setores consecutivos ao SO (*volume level*), mas a nível físico podem ser não consecutivos ou residir em discos diferentes.
>   * Na tabela de partições, apenas os **setores de início e fim** são dados essenciais; o **tipo de partição e a descrição são não essenciais e podem ser falsificados**.
>   * O **LBA** do disco começa sempre em `0`, mas não serve diretamente para endereçar setores internos de um volume agregado; existem **3 camadas de endereçamento**.

---

## 1. Volumes vs. Partições

* **Volume**:
  * Coleção de setores que pode juntar vários volumes pequenos num maior ou dividir o espaço físico em espaços menores;
  * Para o sistema operativo, os setores são consecutivos (*volume level*), mas a nível físico podem **não ser consecutivos** e até distribuir-se por **vários discos**;
  * Define o espaço ocupado pelo sistema de ficheiros — é necessário conhecer a estrutura do volume para analisar o seu conteúdo (se o disco estiver corrompido ou o volume tiver sido eliminado para esconder dados, a leitura automática falha).
* **Partição**:
  * É um **caso particular de volume** constituído por um conjunto de **setores consecutivos** num disco.
  * A confusão terminológica entre *partições* e *volumes* é frequente.

### Porquê Usar Volumes?
* Limite máximo do sistema de ficheiros inferior à capacidade do disco (ex.: `FAT16`);
* Armazenamento de dados da RAM durante hibernação em certos SOs (ex.: *swap* em Linux);
* Separar ficheiros do sistema operativo dos ficheiros de utilizadores;
* Permitir *dual boot* (ex.: Windows e Linux);
* Agregar volumes para obter mais espaço para o sistema de ficheiros ou redundância contra falhas de disco.

---

## 2. Tabelas de Partições e Camadas de Endereçamento

### Estrutura Conceptual da Tabela de Partições
* **Dados essenciais**: setores de **início (*Start*)** e **fim (*End*)**;
* **Dados não essenciais**: **tipo de partição** e **descrição** — **podem ser falsificados (*fake*)**;
* Os setores de início e fim são normalmente indistinguíveis do resto dos dados; em caso de corrupção da tabela, podem ser estimados com base em conhecimento prévio;
* Podem existir **setores não alocados entre partições** (ex.: partição 2 termina no setor `249` e partição 3 começa no setor `300`, deixando `250–299` livres).

### Camadas de Endereçamento de Setores
* Os endereços **LBA** mapeiam os setores físicos do disco, começando sempre no setor **`0`**; não podem ser usados diretamente para endereçar setores de um volume agregado (não consecutivo / multi-disco).
* Distinguem-se **3 camadas de endereçamento** (segundo Brian Carrier):
  1. **Endereço físico (*Physical address*)**;
  2. **Endereço lógico de volume de disco (*Logical disk volume address*)** — igual ao endereço físico;
  3. **Endereço lógico de partição de volume (*Logical volume partition address*)** — cada partição possui o seu próprio espaço de endereçamento interno a começar em `0`.

---

## 3. Análise de Volumes (*Volume Analysis*)

### Procedimento Base
Normalmente efetuado de forma automática pelas ferramentas, exceto quando há corrupção. Os passos fundamentais (por software ou manualmente) são:
1. Ler a tabela de partições;
2. Identificar o layout das partições (setores de início e fim);
3. Analisar o **espaço não alocado** — pode conter dados de um sistema operativo anterior ou dados ocultados;
4. Verificar se a partição integra um volume composto por múltiplas partições.

### Verificações de Consistência (*Consistency Checks*)
1. A última partição termina no fim do volume pai? *(Caso A)*
2. As partições são consecutivas (ou há lacunas não alocadas entre elas)? *(Casos B, C)*
3. Existe alguma **sobreposição (*overlap*)** entre partições? *(Casos D, E — indício típico de tabela corrompida).*

### Recuperação de Partições Eliminadas ou Corrompidas
Quando as partições foram apagadas para dificultar a investigação ou a tabela ficou corrompida, pode procurar-se pelos padrões/assinaturas dos sistemas de ficheiros no interior do disco:
* Exemplo: **`FAT`** apresenta os valores **`0x55`** e **`0xAA`** nos bytes **`510`** e **`511`** do seu primeiro setor;
* Ferramentas de recuperação referidas nas aulas:
  * **`gpart`**: tenta identificar partições com base em padrões de sistemas de ficheiros:
    ```bash
    gpart -v disco.dd
    ```
  * **`testdisk`**: outra ferramenta amplamente utilizada para recuperar tabelas de partições.

---

## 4. Tipos de Tabelas de Partições (PCs vs. Servidores)

* **Computadores Pessoais (PCs)**: `MBR`, `Apple`, suportes removíveis, `GPT`, etc. *(Nota: **`GPT`** é obrigatório para **UEFI Secure Boot**).*
* **Servidores**: `GPT`, `FreeBSD`, `Sun Solaris`, etc. *(As tabelas de PC também podem ser usadas em servidores; a principal diferença prática é o uso frequente de **volumes lógicos** em servidores).*

---

## Perguntas de revisão

1. **Qual a diferença rigorosa entre uma *partição* e um *volume*?**

> [!success]- Ver Resposta
> Uma **partição** é um caso particular de volume formado por um conjunto de setores fisicamente consecutivos. Um **volume** é uma coleção de setores que o sistema operativo vê como consecutivos (*volume level*), mas que fisicamente podem não ser consecutivos e podem mesmo abranger vários discos distintos.

2. **Que três verificações de consistência devem ser feitas na análise de volumes e que duas ferramentas CLI são usadas para recuperar tabelas de partições corrompidas ou apagadas?**

> [!success]- Ver Resposta
> Verificar se: 1) a última partição termina no fim do volume pai; 2) as partições são consecutivas (detetando espaços não alocados); 3) existe sobreposição (*overlap*) entre partições. Para recuperação utilizam-se **`gpart`** (ex.: `gpart -v disco.dd`) e **`testdisk`**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Capítulo 7 - Partições e Volumes]] | Início do capítulo |
| **Seguinte** | [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]] | `muda para Bloco 02` |
| **Índice** | [[Capítulo 7 - Partições e Volumes]] · [[00 AFD1]] | `Bloco 01` |

### Conceitos Relacionados

* [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]] · `AFD1 · Cap. 3`
* [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]] · `AFD1 · Cap. 4`

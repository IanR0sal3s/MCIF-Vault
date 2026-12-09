---
title: Camadas de Organização de Dados e Análise de Sistemas de Ficheiros
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 3
bloco: 1
relevancia_exame: 3
fonte_aula: MCIF – Digital Forensic Analysis 1 - Data Organization.pdf
tags:
  - afd1
  - forense
  - organizacao-dados
  - file-system
  - dados-essenciais
aliases:
  - Camadas de Organização de Dados
  - File System Analysis
  - Dados Essenciais vs Não Essenciais
atualizado: 2026-11-11
---

# Camadas de Organização de Dados e Análise de Sistemas de Ficheiros

O armazenamento organiza-se em quatro camadas de abstração, centrando-se AFD1 na análise de sistemas de ficheiros e na distinção entre dados essenciais e dados não essenciais.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: O sistema operativo empilha abstrações desde os sinais físicos e setores de disco até às aplicações, usando estruturas lógicas do sistema de ficheiros para mapear nomes a *clusters*.
> * **Porque importa (Forense)**: Isolar cada camada permite localizar ficheiros apagados, recuperar dados ocultos fora das partições e validar se metadados temporais foram adulterados (*timestomping*).
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Dados essenciais vs. não essenciais**: nomes e ponteiros de *clusters* são fiáveis porque o SO depende deles para ler o ficheiro; datas como o último acesso podem estar erradas sem invalidar o conteúdo.
>   * **Limitação da recuperação**: mesmo um ponteiro de *cluster* fidedigno num ficheiro apagado pode apontar para blocos entretanto sobrescritos por novos ficheiros.
>   * **Camada 2 (Volumes)**: analisar dados ao nível do volume revela dados ocultos entre partições ou além dos limites declarados pelo sistema de ficheiros.

---

## As 4 Camadas de Organização e Análise de Dados

Os sistemas de armazenamento de dados possuem várias camadas hierárquicas de análise:

```mermaid
flowchart BT
    subgraph L1 ["Layer 1"]
        PSM["Physical Storage Media Analysis"]
        NET["Network Analysis"]
    end

    subgraph L2 ["Layer 2"]
        VOL["Volume Analysis"]
        MEM["Memory Analysis"]
    end

    subgraph L3 ["Layer 3"]
        FS["File System Analysis"]
        SWAP["Swap Space Analysis"]
        DB["Database Analysis"]
    end

    subgraph L4 ["Layer 4"]
        APP["Application/OS Analysis"]
    end

    PSM --> VOL
    PSM --> MEM
    VOL --> FS
    VOL --> SWAP
    VOL --> DB
    FS --> APP
    APP --> NET
```

### Camada 1 — Meios Físicos e Comunicação

* Exige **laboratórios especializados**.
* **Dispositivos de comunicação**: Ethernet, 3G, UMTS, etc.
* **Suportes de armazenamento físico**: discos rígidos, chips de memória, CD-ROMs, etc.

### Camada 2 — Leitura de Dados Lógicos (Fluxos de `0`s e `1`s)

* **Memória volátil (RAM)**: dados tipicamente organizados por processos.
* **Armazenamento não volátil**: dados tipicamente organizados em **volumes** (partições, matrizes RAID, etc.).
  * Analisar dados ao nível do volume permite encontrar possíveis **dados ocultos** (por exemplo, entre partições ou fora dos limites declarados pelo sistema de ficheiros).

### Camada 3 — Estruturas de Armazenamento Lógico

* **Sistema de ficheiros (*File System*)**: o conteúdo mais comum e **foco central desta unidade curricular**.
* **Espaço temporário**: espaço de *swap* no Linux ou *pagefile* no Windows.
* **Bases de dados diretas**: armazenamento sem sistema de ficheiros tradicional (ex.: *Google File System*, etc.).

### Camada 4 — Sistema Operativo e Aplicações

* **Sistemas operativos**: Windows, Mac OSX, Linux, Android, iOS, etc.
* **Aplicações**: dependentes do sistema operativo.

---

## Análise de Sistemas de Ficheiros (*File System Analysis*)

Um sistema de ficheiros consiste numa **coleção de estruturas de dados** que permite a uma aplicação criar, ler e escrever ficheiros.

* **Objetivos da análise forense do sistema de ficheiros**:
  1. Encontrar ficheiros.
  2. Recuperar ficheiros apagados.
  3. Encontrar dados ocultos.
* **Resultados obtidos**:
  * Conteúdo de ficheiros.
  * Fragmentos de dados.
  * Metadados associados aos ficheiros.

---

## Dados Essenciais vs. Dados Não Essenciais no Sistema de Ficheiros

O sistema de ficheiros organiza os dados dentro de um volume, associando nomes de ficheiros ao respetivo conteúdo:

| Categoria | Exemplos | Fiabilidade e Implicações Forenses |
| :--- | :--- | :--- |
| **Dados Essenciais** | **Nomes de ficheiros** e **localização do conteúdo** (*cluster* inicial e tamanho) | **Dados fidedignos**, pois o sistema operativo depende deles para ler o ficheiro; contudo, o conteúdo apontado pode já ser inválido (ex.: ficheiros apagados cujos *clusters* foram reutilizados). |
| **Dados Não Essenciais** | **Data/hora do último acesso** | Mesmo que este dado esteja errado, **o conteúdo do ficheiro continua a ser válido**. Não podemos confiar cegamente em dados não essenciais (o relógio do sistema pode estar incorreto ou o utilizador pode ter alterado a hora), pelo que devemos procurar fontes de dados adicionais para suportar uma hipótese de incidente. |

### Exemplo de Mapeamento de Entrada de Diretório para Clusters

* **Registo de metadados**: `Filename: 01-Lab2.txt` | `Cluster: 345` | `Size: 56` | `Last accessed: 2015-01-03`
* **Clusters de dados no volume**:
  * `Cluster 343`: `"Instituto Politécnico de Leiria"`
  * `Cluster 344`: `"Fundamentos da Análise digital"`
  * `Cluster 345` (apontado pela entrada de `01-Lab2.txt`): `"Exercise: perform digital signatures with GnuPG"`

---

## Análise do Conteúdo de Ficheiros e Fluxo Completo

* A estrutura interna de dados depende da aplicação ou do SO que criou o ficheiro (ex.: a estrutura de dados de um ficheiro `HTML` difere completamente de um `.jpeg`).
* As ferramentas de análise variam consoante a aplicação criadora.
* A análise de **ficheiros de configuração** é crucial para determinar que programas estavam em execução.

```mermaid
flowchart LR
    HD[("HD")] --> PA(["Physical analysis"])
    PA --> SEC["Sectors of data"]
    SEC --> VA(["Volume analysis"])
    VA --> VOL["Volume"]
    VOL --> FSA(["File syst. analysis"])
    FSA --> FILE["File"]
    FILE --> AA(["App. analysis"])
```

---

## Implicações Forenses

* **Anti-Forense em Dados Essenciais vs. Não Essenciais**: Se um utilizador ou atacante corromper um *dado essencial* (como o ponteiro para o *cluster* `345`), o próprio sistema operativo deixa de conseguir abrir o ficheiro; porém, se adulterar um *dado não essencial* (*timestomping* sobre a data de último acesso), o ficheiro continua perfeitamente funcional enquanto engana uma análise superficial baseada apenas em datas.

---

## Além da aula

* **Mapeamento das 4 Camadas nos Artefactos do Windows ([[00 ASSI|ASSI]])**:
  * **Camada 2 (Análise de Volumes e Memória)**: O [[Volume Shadow Service (VSS) - Arquitetura e Funcionamento|Volume Shadow Service (VSS)]] opera ao nível dos blocos do volume em `System Volume Information`, permitindo recuperar estados anteriores do sistema de ficheiros através de [[Acesso Forense e Montagem de Shadow Copies]].
  * **Camada 3 (Sistema de Ficheiros, Swap e Bases de Dados)**:
    * **Recuperação de Ficheiros Apagados (*Carving*) e `$MFT`**: Quando um ficheiro é apagado do NTFS, é possível recuperar entradas de [[Jump Lists - Arquitetura, AppIDs e Carving|Jump Lists Customizadas]] no espaço não alocado através do trailer hexadecimal `AB FB BF BA`, ou extrair o número da entrada `$MFT Entry / Sequence Number` e datas MAC originais a partir de [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário|atalhos LNK]].
    * **Análise de Espaço de Troca (*Swap / Pagefile*)**: No Windows moderno, aplicações UWP suspensas descarregam páginas de memória para `C:\swapfile.sys` ([[UWP - Artefactos Forenses e Estrutura de Dados]]).
    * **Análise de Bases de Dados de Sistema**: O Windows recorre intensivamente aos motores **ESE** (`SRUDB.dat` em [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]], `Windows.edb` em [[Windows Search]] e `qmgr.db` em [[Serviço BITS]]) e **SQLite 3** (`ActivitiesCache.db` em [[Windows Activity Timeline - Arquitetura e Base SQLite]], `Windows.db` e `StateRepository-*.srd`).
  * **Camada 4 (Análise de SO e Aplicações)**: Inclui a análise dos ficheiros de configuração centralizados na [[Estrutura e Hives do Windows Registry]] e de artefactos específicos de aplicações como os ficheiros `TabState` do [[Artefacto Forense do Bloco de Notas (Notepad Windows 11)]].

---

## Perguntas de revisão

1. **Quais são as quatro camadas de organização de dados e que tipo de análise ocorre em cada uma?**

> [!success]- Ver Resposta
> * **Camada 1 (Meios Físicos e Comunicação)**: análise de suportes físicos em laboratório especializado (discos rígidos, chips, CD-ROMs) e dispositivos de comunicação/rede.
> * **Camada 2 (Dados Lógicos)**: análise de memória volátil (RAM organizada por processos) e análise de volumes não voláteis (partições, RAID), útil para detetar dados ocultos.
> * **Camada 3 (Armazenamento Lógico)**: análise de sistemas de ficheiros (foco central de AFD1), espaço temporário (*swap*/*pagefile*) e bases de dados diretas.
> * **Camada 4 (SO e Aplicações)**: análise do sistema operativo e dos formatos internos/ficheiros de configuração de cada aplicação.

2. **Quais são os três objetivos e os três resultados obtidos na análise forense de um sistema de ficheiros?**

> [!success]- Ver Resposta
> Os objetivos são **encontrar ficheiros**, **recuperar ficheiros apagados** e **encontrar dados ocultos**. Como resultados, a análise permite extrair o **conteúdo de ficheiros**, **fragmentos de dados** e **metadados associados**.

3. **Qual é a diferença entre dados essenciais e dados não essenciais num sistema de ficheiros e porque é que os dados essenciais nem sempre garantem conteúdo válido?**

> [!success]- Ver Resposta
> Os **dados essenciais** (nomes de ficheiros, *cluster* inicial e tamanho) são necessários para que o sistema operativo consiga localizar e ler o ficheiro; os **dados não essenciais** (como a data de último acesso) podem estar errados ou adulterados sem impedir a leitura nem invalidar o conteúdo. Ainda assim, nos ficheiros apagados o ponteiro do *cluster* pode já apontar para blocos reutilizados por novos dados.

4. **Qual é a sequência completa de análise desde o disco rígido físico (`HD`) até à análise aplicacional e que vantagem traz inspecionar a camada de volume?**

> [!success]- Ver Resposta
> A sequência segue: `HD` $\rightarrow$ **Physical analysis** $\rightarrow$ `Sectors of data` $\rightarrow$ **Volume analysis** $\rightarrow$ `Volume` $\rightarrow$ **File System analysis** $\rightarrow$ `File` $\rightarrow$ **Application analysis**. Analisar ao nível do **volume** permite identificar dados ocultos colocados entre partições ou fora dos limites declarados pelo sistema de ficheiros.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Capítulo 3 - Organização de Dados]] | Início do capítulo |
| **Seguinte** | [[Sistemas de Numeração e Conversão entre Bases]] | `muda para Bloco 02` |
| **Índice** | [[Capítulo 3 - Organização de Dados]] · [[00 AFD1]] | `Bloco 01` |

### Conceitos Relacionados

* [[Organização de Estruturas de Dados em Binário]] · `Bloco 03`
* [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]] · `Comum/`
* [[Volume Shadow Service (VSS) - Arquitetura e Funcionamento]] · `ASSI · Cap. 1`
* [[UWP - Artefactos Forenses e Estrutura de Dados]] · `ASSI · Cap. 1`
* [[Jump Lists - Arquitetura, AppIDs e Carving]] · `ASSI · Cap. 1`
* [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário]] · `ASSI · Cap. 1`
* [[Estrutura e Hives do Windows Registry]] · `ASSI · Cap. 1`
* [[Windows Search]] · `ASSI · Cap. 1`
* [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]] · `ASSI · Cap. 1`

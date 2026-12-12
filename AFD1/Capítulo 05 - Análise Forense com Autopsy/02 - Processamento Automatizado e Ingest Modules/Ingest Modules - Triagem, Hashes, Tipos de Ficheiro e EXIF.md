---
title: Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF
tipo: ferramenta
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 2
relevancia_exame: 5
fonte_aula: autopsy-MCIF.pdf (slides 10–19, 23–24)
tags:
  - afd1
  - forense
  - autopsy
  - ingest-modules
  - hash-lookup
  - nsrl
  - exif
  - tika
aliases:
  - Autopsy Ingest Modules Parte 1
  - Hash Lookup Autopsy
  - File Type Identification Autopsy
atualizado: 2026-12-09
custom-width: 100
---

# Ingest Modules — Triagem, Hashes, Tipos de Ficheiro e EXIF

Os **Ingest Modules** são os módulos de processamento automatizado do Autopsy que analisam em paralelo (*multi-thread*) os ficheiros e estruturas de uma fonte de dados para extrair artefactos, verificar integridade e classificar evidências.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema)**: Automatizam tarefas repetitivas de baixo nível (cálculo de hashes, leitura de cabeçalhos mágicos, extração de metadados EXIF e triagem do Registry) sobre dezenas ou centenas de milhares de ficheiros.
> * **Porque importam (Forense)**: Permitem descartar ficheiros legítimos conhecidos (*Known good*), sinalizar imediatamente ficheiros maliciosos ou ilícitos (*Known bad*), detetar camuflagem de extensões e validar a integridade de imagens `E01`.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * O módulo **File Type Identification** (baseado no *Apache Tika*) **não produz output próprio visível**: existe para alimentar outros módulos como o **Extension Mismatch Detector** e o **Keyword Search**.
>   * O **Extension Mismatch Detector** ajuda a detetar ficheiros camuflados, mas pode gerar **falsos positivos**.
>   * O **Hash Lookup** compara com bases de dados de hashes **MD5** e distingue três categorias: *Known bad*, *Known good* e *Known* (dependente do contexto).

---

## 1. Processamento Automatizado e Suporte *Multi-Core*

* O Autopsy suporta execução *multi-thread* da ingestão de ficheiros com o objetivo de reduzir o tempo total de processamento.
* O número de *threads* deve ser configurado manualmente em:
  `Tools -> Options -> Ingest -> Settings`
* Recordar que quanto maior o número de núcleos/threads configurados, maior deve ser a RAM alocada à JVM do Autopsy.

---

## 2. Módulos de Triagem, Hashes, Assinaturas e Metadados

### 2.1. Recent Activity
* Extrai informação de atividade recente (foco nos **últimos 7 dias**):
  * Utilização da Internet (incluindo pesquisas);
  * Programas instalados;
  * Dispositivos ligados (`USB`);
  * Processa os *hives* do Windows Registry.
* **Onde consultar**: `Results -> Extracted Content`.

### 2.2. Hash Lookup e Hash Sets
* Calcula os valores de *hash* de todos os ficheiros encontrados e compara-os com bases de dados existentes de hashes **MD5**.
* **Categorias de *Hash Sets***:
  * **Known bad hashsets**: Ficheiros suspeitos/ilícitos que **devem ser validados** pelo perito (ex.: conjuntos de hashes de pornografia infantil, tipicamente acessíveis apenas a forças policiais, ou malware conhecido).
  * **Known good hashsets**: Ficheiros conhecidos e benignos (ex.: binários padrão do SO) que **podem ser ignorados** para reduzir ruído.
  * **Known hashsets**: Ficheiros conhecidos cujo caráter benigno ou malicioso **depende do contexto** da investigação.
* **Fontes de referência mencionadas nas aulas**:
  * **NSRL (*National Software Reference Library*) — NIST**: `http://www.nsrl.nist.gov/` e pacotes pré-preparados para Autopsy em `http://sourceforge.net/projects/autopsy/files/NSRL/`.
  * **VirusShare**: `https://virusshare.com/hashes.4n6`.

### 2.3. File Type Identification
* Determina o tipo real do ficheiro de acordo com as suas características internas (assinatura/conteúdo) e recolhe metadados.
* Utiliza o motor **Apache Tika** (`http://tika.apache.org/`).
* É um módulo de indexação **sem saída própria direta**; gera a informação estrutural indispensável para outros módulos:
  * **Extension Mismatch Detector**;
  * **Keyword Search**.

### 2.4. Extension Mismatch Detector
* Identifica ficheiros cujo padrão interno (tipo real detetado pelo *File Type Identification*) **não corresponde à extensão** no nome do ficheiro.
* Procura detetar **ficheiros camuflados** (ex.: um executável ou arquivo ZIP renomeado para `.jpg`).
* **Limitação**: Pode gerar alguns **falsos positivos**, exigindo validação manual.

### 2.5. E01 Verifier
* Verifica o valor de *hash* dos dados armazenados em ficheiros **EWF (`E01`)**.
* Recalcula o *hash* da imagem e compara-o com os valores armazenados nos metadados do próprio ficheiro `E01`.
* **Objetivo**: Identificar ficheiros EWF corrompidos e impedir o processamento automatizado sobre evidência íntegra comprometida.

### 2.6. EXIF Parser
* Extrai metadados **EXIF (*Exchangeable Image File Format*)** armazenados em fotografias/imagens:
  * Geolocalização (coordenadas GPS), data e hora;
  * Modelo da câmara e parâmetros de captura (exposição, resolução, etc.).
* **Onde consultar**: `Extracted content -> EXIF Metadata`.

---

## Perguntas de revisão

1. **Porque é que o módulo *File Type Identification* deve estar ativo mesmo não gerando uma secção de resultados própria?**

> [!success]- Ver Resposta
> Porque identifica o tipo real dos ficheiros através do *Apache Tika* e fornece essa classificação a módulos dependentes, nomeadamente o **Extension Mismatch Detector** (para detetar ficheiros camuflados) e o **Keyword Search** (para escolher o extrator de texto adequado).

2. **Qual a diferença entre *Known good*, *Known bad* e *Known hashsets* no módulo *Hash Lookup*?**

> [!success]- Ver Resposta
> *Known good* identifica ficheiros benignos que podem ser ignorados na triagem (como ficheiros de sistema do NSRL); *Known bad* sinaliza ficheiros ilícitos ou maliciosos que exigem validação pericial prioritária; *Known* refere-se a ficheiros conhecidos cujo significado (benigno ou malicioso) depende do contexto específico do caso.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Introdução ao Autopsy, Arquitetura e Workflow de Caso]] | `muda para Bloco 01` |
| **Seguinte** | [[Ingest Modules - Extração, Pesquisa, Email, Carving e VMs]] | `mesmo bloco` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Funções de Hash Criptográficas e Integridade (MD5, SHA-1, SHA-2 e SHA-3)]] · `Comum/`
* [[Aquisição e Montagem em Linux - Formato EWF (ewf-tools, ewfmount e xmount)]] · `AFD1 · Cap. 2`
* [[Artefactos Forenses de Dispositivos USB]] · `ASSI · Cap. 1`

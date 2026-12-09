---
title: Ingest Modules - Extração, Pesquisa, Email, Carving e VMs
tipo: ferramenta
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 2
relevancia_exame: 4
fonte_aula: "autopsy-MCIF.pdf (slides 18, 20–22, 25–27)"
tags:
  - afd1
  - forense
  - autopsy
  - ingest-modules
  - keyword-search
  - solr
  - photorec
  - carving
  - vm-extractor
aliases:
  - Autopsy Ingest Modules Parte 2
  - Keyword Search Autopsy
  - PhotoRec Carver Autopsy
atualizado: 2026-12-09
---

# Ingest Modules — Extração, Pesquisa, Email, Carving e VMs

Segunda família de *Ingest Modules* do Autopsy, focada na descompressão recursiva de ficheiros, indexação textual via *Solr*, análise de caixas de correio, alertas por regras, recuperação em espaço não alocado (*carving*) e extração de discos de máquinas virtuais.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema)**: Evidências relevantes encontram-se frequentemente escondidas dentro de arquivos comprimidos, anexos de e-mail, espaço não alocado após eliminação ou discos virtuais (`vmdk`/`vhd`) guardados no sistema anfitrião.
> * **Porque importam (Forense)**: Garantem que o conteúdo aninhado ou apagado é reprocessado pelos restantes módulos de ingestão e indexado para pesquisa rápida.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * As listas predefinidas do **Keyword Search** (URLs, IPs, telefones, e-mails) geram uma **enorme quantidade de falsos positivos**.
>   * O **PhotoRec Carver** só recupera ficheiros de espaço não alocado se a opção **“Process Unallocated Space”** estiver explicitamente selecionada.
>   * O **Virtual Machine Extractor** adiciona discos `vmdk`/`vhd` como novas fontes de dados; em alternativa, o `FTK Imager` também consegue ler discos virtuais e convertê-los para `E01`.

---

## 1. Embedded File Extraction

* Descomprime arquivos (**`ZIP`**, **`RAR`**) e extrai ficheiros embebidos em documentos Office (**`DOC`**, **`DOCX`**, **`PPT`**, **`PPTX`**, **`XLS`**, **`XLSX`**).
* Os ficheiros extraídos são **reprocessados novamente** pelos módulos de ingestão ativos, permitindo analisar o conteúdo oculto no seu interior.
* **Onde consultar**: `File types -> Archives`.

---

## 2. Keyword Search

* Permite pesquisa por palavras-chave durante o processamento inicial ou *on-demand* (após a ingestão).
* **Mecanismo**:
  * Extrai texto dos ficheiros processados e indexa-o no serviço **Solr**;
  * Suporta nativamente vários formatos: **Texto, MS Office, PDF e E-mails**;
  * Para formatos não suportados, recorre a um algoritmo de **String Extraction**, sendo capaz de identificar codificações (*encodings*) e idiomas.
* **Listas Predefinidas (*Default lists*)**:
  * Inclui expressões regulares comuns para: endereços Web (**URLs**), endereços **IP**, **números de telefone** e endereços de **e-mail**.
  * **Armadilha**: geram uma **enorme quantidade de falsos positivos** (por exemplo, strings internas de binários ou ficheiros de sistema que coincidem com padrões de telefone ou IP).

---

## 3. Email Parser

* Identifica e processa ficheiros de clientes de correio eletrónico nos formatos **`MBOX`** e **`PST`**.
* Extrai as mensagens de e-mail contidas nos ficheiros de caixa de correio.
* Processa automaticamente os respetivos **anexos** (submetendo-os aos demais módulos).

---

## 4. Interesting Files Identifier

* Gera alertas automáticos sempre que deteta ficheiros ou pastas que cumpram critérios configurados pelo perito:
  * **Tipo** (ficheiro ou pasta);
  * **Tamanho** e **extensão**;
  * **Nome** e **caminho (*path*)**;
  * **MIME type**.

---

## 5. PhotoRec Carver

* Extrai ficheiros a partir de **espaços não alocados (*unallocated spaces*)** através de *file carving* (pesquisa por assinaturas de cabeçalho/rodapé).
* Suporta múltiplos tipos de ficheiros e permite adicionar **padrões personalizados** (*custom file patterns*).
* Permite descobrir **ficheiros apagados recentemente** cujos dados ainda não foram sobrescritos.

> [!WARNING] Requisito de Configuração do PhotoRec Carver
> Para que o módulo funcione sobre espaço não alocado, a opção **“Process Unallocated Space”** tem de estar obrigatoriamente selecionada na configuração da ingestão.

---

## 6. Virtual Machine Extractor

* Identifica ficheiros de disco de máquinas virtuais dentro da evidência e **adiciona-os diretamente como novas fontes de dados** (*data sources*) no caso do Autopsy.
* Formatos suportados:
  * **VMware (`vmdk`)**;
  * **Microsoft Virtual Hard Drives (`vhd`)**.
* **Alternativa referida nas aulas**: O **FTK Imager** também consegue ler ficheiros de discos virtuais e convertê-los para imagens **`E01`**.

---

## Perguntas de revisão

1. **Como trata o módulo *Keyword Search* os ficheiros cujo formato não é nativamente suportado (como texto, Office, PDF ou e-mail)?**

> [!success]- Ver Resposta
> Aplica um algoritmo de **String Extraction** (extração de cadeias de caracteres), sendo capaz de detetar diferentes codificações (*encodings*) e idiomas, e adiciona o texto extraído ao índice **Solr**.

2. **Que condição obrigatória deve ser verificada ao ativar o *PhotoRec Carver* e que tipo de evidência permite recuperar?**

> [!success]- Ver Resposta
> É obrigatório selecionar a opção **“Process Unallocated Space”**. O módulo faz *carving* no espaço não alocado para recuperar ficheiros apagados recentemente (suportando múltiplos formatos e padrões personalizados).

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]] | `mesmo bloco` |
| **Seguinte** | [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] | `muda para Bloco 03` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Ferramentas Gráficas de Aquisição Forense (Guymager, Paladin Toolbox, Tableau Imager e FTK Imager)]] · `AFD1 · Cap. 2`
* [[Codificação de Caracteres - ASCII, Latin-1 e Unicode]] · `AFD1 · Cap. 3`

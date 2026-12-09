---
title: Cheat Sheet - Autopsy, Ingest Modules e Fluxo de Investigação
tipo: cheatsheet
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 4
fonte_aula: "autopsy-MCIF.pdf (49 slides); 05-Lab01.txt; Autopsy-snap-instruções.txt"
tags:
  - afd1
  - forense
  - cheatsheet
  - autopsy
  - ingest-modules
  - stix
  - timeline
aliases:
  - Cheat Sheet Autopsy
  - Resumo Capítulo 5 AFD1
atualizado: 2026-12-09
---

# Cheat Sheet — Autopsy, Ingest Modules e Fluxo de Investigação

Guia de consulta rápida do **[[Capítulo 5 - Análise Forense com Autopsy]]** (AFD1).

---

## 1. Workflow e Otimização

* **5 Etapas**: `Create a Case` $\to$ `Add a Data Source` (`dd`, `E01`, `vmdk`, `vhd`, discos/pastas) $\to$ `Analyze with Ingest Modules` $\to$ `Manual Analysis` $\to$ `Report Generation`.
* **Fuso Horário (obter antes do Autopsy via Registry)**:
  $$\text{UTC} = \text{Hora Local} + \text{ActiveTimeBias}$$
  *(Ex.: `Central Standard Time`, Bias `360 min` $\to$ `UTC-6`.)*
* **Otimização**:
  * **Linux**: mais rápido (sem antivírus + menos processos), mas **sem OCR**.
  * **Autopsy JVM**: `4 GB` a `8 GB` (mais RAM quanto mais *cores*).
  * **Solr JVM**: `1 GB` a `2 GB` (**NUNCA > 2 GB**).
  * **Multi-thread**: `Tools -> Options -> Ingest -> Settings`.
* **Instalação Ubuntu (Snap)**: `sudo snap install autopsy` (ou pacote local com `sudo snap install --dangerous autopsy.snap` + ligar interfaces + `snap run autopsy --nosplash`).

---

## 2. Tabela Resumo dos *Ingest Modules*

| Módulo | O que faz | Onde aparece / Nota crítica |
| :--- | :--- | :--- |
| **Recent Activity** | Últimos 7 dias (Internet, pesquisas, programas instalados, USB, Registry). | `Results -> Extracted Content` |
| **Hash Lookup** | Compara hashes **MD5** com *Known bad* (validar), *Known good* (ignorar, ex.: `NSRL`) e *Known* (contexto); ex.: `VirusShare`. | `Results -> Hashset Hits` |
| **File Type Identification** | Identifica tipo real e metadados via **Apache Tika**. | **Sem output próprio**; alimenta *Extension Mismatch* e *Keyword Search*. |
| **Extension Mismatch Detector** | Deteta extensão incompatível com assinatura real (camuflagem). | Pode gerar **falsos positivos**. |
| **E01 Verifier** | Recalcula hash do `E01` e compara com metadados EWF. | Evita processar imagens `E01` corrompidas. |
| **EXIF Parser** | Extrai GPS, data/hora, modelo e definições da câmara. | `Extracted content -> EXIF Metadata` |
| **Embedded File Extraction** | Descomprime `ZIP`/`RAR` e extrai embebidos de Office (`DOC/X`, `PPT/X`, `XLS/X`) reprocessando-os. | `File types -> Archives` |
| **Keyword Search** | Indexa texto no **Solr** (Texto, Office, PDF, Email) + *String Extraction* (deteta encodings/idiomas). | Listas predefinidas (URL, IP, tel, email) geram **muitos falsos positivos**. |
| **Email Parser** | Processa `MBOX` e `PST`, extraindo mensagens e anexos. | Anexos são reprocessados. |
| **Interesting Files Identifier** | Alerta por tipo (ficheiro/pasta), tamanho, extensão, nome, *path* ou MIME. | Regras definidas pelo perito. |
| **PhotoRec Carver** | *Carving* de ficheiros apagados em espaço não alocado (suporta padrões custom). | Requer **“Process Unallocated Space”** ativo. |
| **Virtual Machine Extractor** | Deteta discos `vmdk`/`vhd` e adiciona-os como novas *data sources*. | `FTK Imager` também lê e converte para `E01`. |

---

## 3. Análise Manual, Timeline e Relatórios

* **Tree Viewer (4 áreas)**: `Data sources` (sistemas de ficheiros) · `Views` (*File type*, *Recent files [7d]*, *Deleted files*, *File size* — o mesmo ficheiro pode repetir-se) · `Results` (inclui *Tags*) · `Reports`.
* **Tools**: `Image Gallery` (agrupamento e catalogação de imagens) · `File Search` (por *Name*, *Size*, *MIME type*, *Date*, *Good/Bad*).
* **Timeline**:
  * **Eventos**: Ficheiros (`MACB`), Internet (*downloads*, *cookies*, *bookmarks*, *searches*, histórico), Outros (mensagens, chamadas, e-mails, GPS).
  * **Vistas**: *Histogram* e *Detailed view*.
  * **Filtros**: *Filter known files*, *Filter by text*, *Event type*, *Time windows*.
* **Relatórios (6 tipos)**:
  * `Results` (filtrável) · `Tagged` (itens etiquetados) · `Files` (lista de ficheiros) · `KML` (GPS / Google Earth) · `TSK` (MAC timeline) · `STIX` (cruzamento XML com IoCs: IP, URL, nomes, TCP/UDP, ficheiros, hashes).
* **Exportação**: para analisar com outras ferramentas, comparar ou arquivar.

---

## Navegação
* [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]]

---
title: Capítulo 5 - Análise Forense com Autopsy
tipo: indice
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
fonte_aula: "autopsy-MCIF.pdf (49 slides / 91 páginas); 05-Lab01.txt; Autopsy-snap-instruções.txt; STIX-Known-IP-address.xml"
tags:
  - moc
  - afd1
  - forense
  - autopsy
  - sleuthkit
  - ingest-modules
  - timeline
  - stix
aliases:
  - Capítulo 5 AFD1
  - Autopsy
  - Análise Forense com Autopsy
atualizado: 2026-12-09
---

# Capítulo 5 — Análise Forense com Autopsy

Mapa de estudo do **Capítulo 5** de [[00 AFD1|AFD1]] (Docentes **Miguel Frade** e **Baltazar Rodrigues**; slides originais de António Pinto, traduzidos e adaptados por Miguel Frade), cobrindo o módulo **Autopsy (49 slides / 91 páginas)** e o laboratório prático **Case 1: Hacking (CFReDS — NIST)** em **6 notas temáticas**, **1 exercício prático** e **1 Cheat Sheet**.

> [!TIP] Guia de Consulta Rápida para Exame
> Para o fluxo de trabalho do Autopsy, tabela completa de *Ingest Modules*, otimização JVM/Solr, filtros de *Timeline*, formatos de relatório (`TSK`, `KML`, `STIX`) e fórmula de fuso horário (`ActiveTimeBias`), consulta a **[[Cheat Sheet - Autopsy, Ingest Modules e Fluxo de Investigação]]**.

```mermaid
flowchart LR
    B1["Bloco 01 - Fundamentos, Instalação e Workflow"] --> B2["Bloco 02 - Ingest Modules (Processamento Automático)"]
    B2 --> B3["Bloco 03 - Análise Manual, Timeline, Tags e Relatórios (STIX)"]
    B3 --> B4["Bloco 04 - Lab 01 (Caso Hacking - CFReDS)"]
```

---

## 1. Fundamentos, Instalação e Fluxo de Trabalho (`01 - Fundamentos, Instalação e Fluxo de Trabalho`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Introdução ao Autopsy, Arquitetura e Workflow de Caso]] | Conceitos do Autopsy (Java, extensões Python/Jython, suporte Android), workflow em 5 etapas, fontes de dados (`dd`, `E01`, `vmdk`, `vhd`), configuração de fuso horário via Registry, otimização de desempenho (Linux, JVM, Solr) e instalação via `snap`. |

---

## 2. Processamento Automatizado e Ingest Modules (`02 - Processamento Automatizado e Ingest Modules`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]] | Execução *multi-thread*, *Recent Activity*, *Hash Lookup* (*Known bad*, *Known good*, *Known*, `NSRL`, `VirusShare`), *File Type Identification* (Apache Tika), *Extension Mismatch Detector*, *E01 Verifier* e *EXIF Parser*. |
| [[Ingest Modules - Extração, Pesquisa, Email, Carving e VMs]] | *Embedded File Extraction*, *Keyword Search* (índice `Solr`, extração de strings e falsos positivos em listas predefinidas), *Email Parser* (`MBOX`/`PST`), *Interesting Files Identifier*, *PhotoRec Carver* (*unallocated space*) e *Virtual Machine Extractor* (`vmdk`/`vhd`). |

---

## 3. Análise Manual, Timeline, Etiquetagem e Relatórios (`03 - Análise Manual, Timeline, Etiquetagem e Relatórios`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] | As 4 áreas do *Tree Viewer* (*Data sources*, *Views*, *Results*, *Reports*), subáreas de *Views*, *Image Gallery* (catalogação) e *File Search* por critérios combinados. |
| [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]] | Indexação de eventos (MACB de ficheiros, navegação, mensagens/GPS), vistas *Histogram* e *Detailed view*, e filtragem (*known files*, texto, tipo de evento e janelas temporais). |
| [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]] | Etiquetagem (*Labeling / Tags*), tipos de relatórios (*Results*, *Tagged*, *Files*, `KML`, `TSK`, `STIX`), estrutura XML de indicadores `STIX` e exportação de evidências. |

---

## 4. Laboratório Prático e Consulta Rápida (`04 - Laboratório Prático`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Exercício Prático - Investigação do Caso Hacking (FTK Imager, RegistryReport e Autopsy)]] | Guião estruturado do caso *CFReDS Lost PC (Greg Schardt / "Mr. Evil")*: verificação de hash em `FTK Imager`, extração de hives (`SYSTEM`, `SOFTWARE`, `SECURITY`, `SAM`), análise em `RegistryReport`, cálculo de `ActiveTimeBias` e investigação de 31 questões em Autopsy. |

* **[[Cheat Sheet - Autopsy, Ingest Modules e Fluxo de Investigação]]** — Resumo operacional de bolso para módulos, menus, otimização e relatórios.

---

## Ligações Transversais
* **Anterior:** [[Capítulo 4 - Dispositivos de Armazenamento]]
* **Seguinte:** [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]]
* **Relacionado (Cap. 2):** [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]] · [[Ferramentas Gráficas de Aquisição Forense (Guymager, Paladin Toolbox, Tableau Imager e FTK Imager)]]
* **Relacionado (Comum):** [[Funções de Hash Criptográficas e Integridade (MD5, SHA-1, SHA-2 e SHA-3)]] · [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]

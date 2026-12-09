---
title: Capítulo 6 - Diretrizes de Exame e Relatórios Forenses
tipo: indice
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
fonte_aula: "06-reports-v2.pdf (31 slides / 40 páginas); 06-Lab01-v4.txt; MiguelFrade--PartialRealReport(PT).pdf; BaltazarRodrigues--ExemplosRelatorio.zip"
tags:
  - moc
  - afd1
  - forense
  - relatorios
  - guidelines
  - windows
  - recycle-bin
  - appdata
  - registry
aliases:
  - Capítulo 6 AFD1
  - Reports AFD1
  - Diretrizes de Exame e Relatórios Forenses
atualizado: 2026-12-09
---

# Capítulo 6 — Diretrizes de Exame e Relatórios Forenses (*Reports*)

Mapa de estudo do **Capítulo 6** de [[00 AFD1|AFD1]] (Docentes **Miguel Frade** e **Baltazar Rodrigues**), cobrindo o módulo **06 (*Reports*, 31 slides / 40 páginas)** e o laboratório prático de investigação de *data hiding* (`06-Lab01-v4.txt`) em **4 notas temáticas**, **1 exercício prático** e **1 Cheat Sheet**.

> [!TIP] Guia de Consulta Rápida para Exame
> Para a *checklist* de exame físico/BIOS/media, anatomia do `$Recycle.Bin` (`$I` vs. `$R` e `SID`/`RID`), diferenças entre `AppData\Local`, `LocalLow` e `Roaming`, mapa de *hives* do Registry e estrutura canónica do relatório pericial (Preâmbulo / Corpo / Epílogo), consulta a **[[Cheat Sheet - Diretrizes de Exame, Artefactos Windows e Relatório Forense]]**.

```mermaid
flowchart LR
    B1["Bloco 01 - Diretrizes Gerais de Exame (Físico, BIOS e Media)"] --> B2["Bloco 02 - Artefactos Windows (Users, Recycle Bin, AppData, Registry)"]
    B2 --> B3["Bloco 03 - Estrutura do Relatório Forense e Lab 01 (Data Hiding)"]
```

---

## 1. Diretrizes Gerais de Exame Forense (`01 - Diretrizes Gerais de Exame Forense`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]] | Princípios gerais (exames sem fronteiras/múltiplas jurisdições), definição de *electronic devices*, inspeção física e etiquetagem, relógio BIOS (`Windows` local vs. `Linux`/`macOS` UTC), aviso crítico antes de entrar na BIOS, ambiente forensicamente íntegro e itens obrigatórios a reportar. |

---

## 2. Artefactos Base do Windows no Exame Forense (`02 - Artefactos Base do Windows no Exame Forense`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]] | Diretório `Users` (`Documents and Settings` vs. `C:\Users`), estrutura do `C:\$Recycle.Bin` (`SID`, `RID`, `500` para Administrator, pares `$Ixxxxxx.yyy` / `$Rxxxxxx.yyy`) e `AppData` (`Local`, `LocalLow`, `Roaming`, `Packages`). |
| [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]] | Evolução `95/98/ME` (`SYSTEM.DAT`/`USER.DAT`) vs. família `NT`, 3 categorias forenses, 5 chaves raiz (`HKLM`, `HKU`, aliases `HKCR`/`HKCU`/`HKCC`), 6 contas típicas em sistemas single-user e ferramentas (`regedit`, `Registry Browser`, `RegistryReport`, `RegRipper`) com ligações para [[00 ASSI|ASSI]]. |

---

## 3. Estrutura do Relatório Forense e Laboratório (`03 - Estrutura do Relatório Forense e Laboratório`)

| Nota | O que vais estudar |
| :--- | :--- |
| [[Estrutura e Boas Práticas do Relatório Forense Pericial]] | Estrutura em Preâmbulo (numeração romana), Corpo (numeração árabe) e Epílogo: Declaração de Honra, Introdução (`NUIPC`), Capítulos de Análise, Conclusões (incriminatórias e ilibatórias), Bibliografia, Anexos e Glossário. |
| [[Exercício Prático - Data Hiding, Esteganografia e Volumes TrueCrypt (Lab 01)]] | Guião estruturado de `06-Lab01-v4.txt` (exfiltração por *insider*): `pdf-parser.py`, EXIF, Apache Tika, `TCHunt-ng`, descompilador SWF, esteganografia, quebra de password, VeraCrypt (modo TrueCrypt) e análise de DLLs no VirusTotal (`Tencent HABO`). |

* **[[Cheat Sheet - Diretrizes de Exame, Artefactos Windows e Relatório Forense]]** — Guia de bolso do Capítulo 6.

---

## Ligações Transversais
* **Anterior:** [[Capítulo 5 - Análise Forense com Autopsy]]
* **Seguinte:** [[Capítulo 7 - Partições e Volumes]]
* **Relacionado (AFD1 Cap. 1):** [[Registo, Etiquetagem e Fotografia Pericial (Regras LabCIF)]] · [[Código de Ética na Investigação Forense Digital (ISFCE)]]
* **Relacionado (ASSI Cap. 1):** [[Estrutura e Hives do Windows Registry]] · [[Ferramentas de Análise e Extração do Registry]]

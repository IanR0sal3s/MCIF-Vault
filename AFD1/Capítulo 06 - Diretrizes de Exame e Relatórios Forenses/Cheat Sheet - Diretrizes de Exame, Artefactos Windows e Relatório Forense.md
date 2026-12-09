---
title: Cheat Sheet - Diretrizes de Exame, Artefactos Windows e Relatório Forense
tipo: cheatsheet
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 3
fonte_aula: "06-reports-v2.pdf (31 slides); 06-Lab01-v4.txt"
tags:
  - afd1
  - forense
  - cheatsheet
  - relatorios
  - windows
  - recycle-bin
  - appdata
  - registry
aliases:
  - Cheat Sheet Relatórios AFD1
  - Resumo Capítulo 6 AFD1
atualizado: 2026-12-09
---

# Cheat Sheet — Diretrizes de Exame, Artefactos Windows e Relatório Forense

Guia de consulta rápida do **[[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]]** (AFD1).

---

## 1. Diretrizes de Exame (Físico, BIOS e Media)

* **Exame Físico**: descrever irregularidades/marcas/números de série, fotografar para identificação unívoca, listar em inventário e aplicar sistema de etiquetas (Módulo 1).
* **BIOS — Regra de Ouro**: **Desligar fisicamente todos os suportes de armazenamento** (`SSD`, `HDD`, cartões) **antes** de aceder à BIOS.
* **Relógio da BIOS**:
  * **Windows** $\to$ **Hora local** (*local time*);
  * **Linux / macOS** $\to$ **UTC**.
  * Comparar sempre com fonte de tempo fiável e registar desvios, *boot order*, parâmetros de discos e números de série.
* **Ambiente Forense**: sob controlo total do perito, sem ações não autorizadas e com resultados previsíveis; usar **SO forensicamente íntegro**, **write blockers** obrigatórios em SO não íntegros e **nunca** trabalhar no original (sempre cópias forenses).
* **Itens a Reportar**: partições/volumes, sessões óticas, sistemas de ficheiros, SOs, ficheiros do SO (*boot*, *registry*, *swap*, *temp*, *cache*, *logs*), apps instaladas, ficheiros de utilizador, *unallocated* e *slack space*, anomalias em `FAT`/`MFT`, áreas escondidas (`HPA`, pistas extra), dados recuperados + processo, **nome/versão e validação das ferramentas**, e hashes (`MD5` + `SHA256`) em casos críticos.

---

## 2. Artefactos Windows (`Users`, `$Recycle.Bin`, `AppData`, Registry)

* **Users**: `C:\Documents and Settings` (XP) $\to$ `C:\Users` (Win 7+).
* **`C:\$Recycle.Bin` (Vista+)**:
  * Subpasta por `SID` (ex.: `S-1-5-21-<domínio>-<RID>`): `S`=SID, `1`=versão, `5`=authority, último bloco=`RID`.
  * `Administrator` tem **`RID = 500`**; `RID` ausente em `HKLM\SAM\Domains\Account\Users` $\Rightarrow$ **conta apagada**.
  * **2 ficheiros por item**: **`$Ixxxxxx.yyy`** (nome/caminho original + data/hora de eliminação) e **`$Rxxxxxx.yyy`** (conteúdo real + data/hora original).
* **`AppData`** (substitui `Application Data` do XP):
  * `Local` (específico da máquina: caches, temporários, browsers, `Packages` em Win 8/10);
  * `LocalLow` (dados de **baixa integridade**, ex.: add-ons do IE);
  * `Roaming` (independente do PC, acompanha o perfil em rede).
* **Windows Registry**:
  * **95/98/ME**: `<windir>/SYSTEM.DAT`, `USER.DAT`.
  * **NT/2000/XP/Vista/7/8/10**: `system32/config/{SYSTEM, SOFTWARE, SECURITY, SAM}` + `NTUSER.DAT` por utilizador + `UsrClass.DAT` em `<local appdata>\Microsoft\Windows\`.
  * **5 Chaves Raiz**: `HKLM` (mais importante) e `HKU` (primárias); **`HKCR`** (`HKLM\Software\Classes`), **`HKCU`** (ramo ativo de `HKU`) e **`HKCC`** (perfil de hardware atual) são **aliases**.
  * Sistema *single-user* tem tipicamente **6 contas** (`Administrator`, `Default User`, `All Users`, `LocalService`, `NetworkService` + utilizador).
  * **Ferramentas**: `regedit` (oculta entradas), `Registry Browser` (mostra tudo + vista Device Manager + relatórios), `RegistryReport` (GUI + relatórios detalhados), `RegRipper` (CLI para automatização).

---

## 3. Estrutura do Relatório Forense

| Bloco | Numeração | Secções |
| :--- | :--- | :--- |
| **Preâmbulo** | **Romana** (`i, ii...`) | Declaração de Honra (ou doc. separado), Lista de Acrónimos (alfabética), Índice. |
| **Corpo (*Body*)** | **Árabe** (`1, 2...`) | **Introdução** (objetivo, `NUIPC`, tabela de dispositivos/IDs, estrutura), **Capítulos de Análise** (1 por dispositivo/tema: ID, procedimentos, achados, AV), **Conclusões** (reconstrução com remissão a cap./secção, evidências **incriminatórias e ilibatórias**, lista de IDs com e sem informação relevante, texto claro). |
| **Epílogo** | Árabe | **Bibliografia** (opcional; estilo consistente `APA`/`IEEE`/`Chicago`/`Harvard`, ex.: RFCs; `JabRef`/`Mendeley`), **Anexos** (opcional; outputs de ferramentas, specs), **Glossário** (recomendado; linguagem leiga). |

---

## Navegação
* [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]]

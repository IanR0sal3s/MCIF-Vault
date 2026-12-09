---
title: Exercício Prático - Data Hiding, Esteganografia e Volumes TrueCrypt (Lab 01)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 3
fonte_aula: "06-Lab01-v4.txt; 06-Lab01--USB CONTENT.zip; Ferramentas/ (Camou121.exe, Camouflage_Password_Finder_02.zip)"
tags:
  - afd1
  - forense
  - exercicio
  - data-hiding
  - esteganografia
  - truecrypt
  - veracrypt
  - virustotal
aliases:
  - 06-Lab01 AFD1
  - Lab Data Hiding e Esteganografia
atualizado: 2026-12-09
---

# Exercício Prático — *Data Hiding*, Esteganografia e Volumes TrueCrypt (`06-Lab01`)

Guião estruturado do laboratório prático do Capítulo 6 (`06-Lab01-v4.txt`), focado na deteção de canais encobertos (*covert channels*), técnicas de ocultação de dados, ficheiros cifrados e análise de malware num dispositivo de armazenamento externo apreendido a um colaborador suspeito de exfiltração (*insider*).

> [!TIP] Cenário e Objetivo
> O departamento de IT detetou tráfego suspeito entre o servidor de ficheiros da empresa e a estação de trabalho de um colaborador. Na investigação, analisa-se o conteúdo da sua unidade externa (`06-Lab01--USB CONTENT.zip`) para identificar técnicas de ocultação de dados, recuperar documentos confidenciais exfiltrados e identificar ficheiros associados a comportamento malicioso.

---

## Guião de Investigação e Ferramentas Recomendadas

| # | Questão do Enunciado | Técnica / Ferramenta Indicada nas Dicas |
| :---: | :--- | :--- |
| **1** | Qual é a palavra-passe oculta que pode ser recuperada da análise do ficheiro `.pdf`? | **`pdf-parser.py`** |
| **2** | Quantas das quatro imagens de cães (`.jpg`) contêm informação sensível? | Ferramenta de análise **EXIF** (*EXIF parser*) |
| **3** | Identificar o tipo de ficheiro de `mypictures` *(as questões seguintes dependem desta identificação)*. | **Apache Tika** e **`TCHunt-ng`** (deteção de volumes cifrados TrueCrypt) |
| **4** | Que informação útil está oculta em `SomethingIsmissing.jpg`? | Inspeção de metadados / conteúdo oculto na imagem |
| **5** | Qual é a palavra-passe recuperável da análise de `Candle light.swf`? | **SWF Decompiler** (`https://www.free-decompiler.com/flash/`, com versão Linux) |
| **6** | Quantos ficheiros confidenciais tentou o *insider* exfiltrar? | Contagem após extração dos ficheiros ocultos/cifrados |
| **7** | Indicar os nomes dos documentos confidenciais roubados (`filename.ext;filename.ext;...`). | Inventário dos documentos recuperados |
| **8** | Em que parte de `stickman.swf` existe informação oculta? | Inspeção estrutural do ficheiro `.swf` |
| **9** | Que ferramenta de esteganografia foi usada para ocultar informação dentro de `stickman.swf`? | Tentativa e erro (*trial and error*) — nos recursos da pasta `Ferramentas/` encontra-se **`Camou121.exe`** (*Camouflage*) |
| **10** | Qual é a palavra-passe usada para proteger o ficheiro portador (*stego carrier*)? | Ferramenta de quebra de password — nos recursos consta **`Camouflage_Password_Finder_02.zip`** |
| **11** | Qual é a palavra-passe que desbloqueia o volume oculto **TrueCrypt**? | Usar a ferramenta de esteganografia por **linha de comandos** com `-h` (GUI obsoleta) e montar o volume com **VeraCrypt** com **modo TrueCrypt ativo** |
| **12** | Indicar os nomes dos ficheiros `.dll` ligados a malware (`filename.ext;filename.ext;...`). | Submissão/consulta de hashes no **VirusTotal** (`https://www.virustotal.com`) |
| **13** | No VirusTotal, clicar em **Behavior**, mudar para **Tencent HABO** e ler **Highlighted Actions**: que ferramenta está embebida num dos ficheiros e qual o seu propósito? | Análise comportamental (*Behavior* $\to$ `Tencent HABO` $\to$ `Highlighted Actions`) no VirusTotal |

---

## Notas Operacionais do Enunciado

* A ferramenta de esteganografia legada referida nas dicas (`Camouflage`) é antiga e já não tem suporte oficial, podendo a sua interface gráfica falhar em sistemas modernos — deve ser invocada pela **linha de comandos** usando `-h` para consultar a ajuda.
* Para abrir o volume oculto TrueCrypt, utilizar o **VeraCrypt** ativando explicitamente a opção **TrueCrypt Mode**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Estrutura e Boas Práticas do Relatório Forense Pericial]] | `mesmo bloco` |
| **Seguinte** | [[Cheat Sheet - Diretrizes de Exame, Artefactos Windows e Relatório Forense]] | `Cheat Sheet do Capítulo` |
| **Índice** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]] · `AFD1 · Cap. 5`
* [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]] · `AFD1 · Cap. 6`

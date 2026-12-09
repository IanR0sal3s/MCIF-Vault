---
title: Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search
tipo: procedimento
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 3
relevancia_exame: 2
fonte_aula: "autopsy-MCIF.pdf (slides 29–34)"
tags:
  - afd1
  - forense
  - autopsy
  - tree-viewer
  - image-gallery
  - file-search
aliases:
  - Autopsy Tree Viewer
  - Autopsy Image Gallery
  - Autopsy File Search
atualizado: 2026-12-09
---

# Análise Manual no Autopsy — Tree Viewer, Image Gallery e File Search

Após o processamento automatizado pelos *Ingest Modules*, a investigação prossegue na interface gráfica do Autopsy através da navegação estruturada no **Tree Viewer** e de ferramentas dedicadas como o **Image Gallery** e o **File Search**.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Organiza milhões de artefactos indexados em vistas complementares (hierarquia real do sistema de ficheiros, agrupamentos lógicos, resultados de módulos e relatórios), evitando que o perito se perca em diretórios extensos.
> * **Porque importa (Forense)**: Permite inspecionar rapidamente ficheiros apagados, filtrar por tamanho ou tipo MIME, catalogar grandes volumes de imagens e executar pesquisas cirúrgicas por atributos combinados.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Na área **Views**, o **mesmo ficheiro pode aparecer várias vezes** (em vistas distintas, como *File type*, *Recent files* e *File size*) — não confundir múltiplas entradas com ficheiros duplicados no disco.

---

## 1. Tree Viewer (As 4 Grandes Áreas)

O **Tree Viewer** indexa toda a informação produzida pelo processamento automatizado e organiza o acesso em **quatro áreas principais**:

| Área | Função Principal |
| :--- | :--- |
| **Data sources** | Lista cada fonte de dados adicionada ao caso e permite navegar diretamente na hierarquia dos respetivos sistemas de ficheiros. |
| **Views** | Agrupa os ficheiros encontrados segundo múltiplas perspetivas (tipo, tamanho, estado). Um mesmo ficheiro pode surgir em várias vistas simultaneamente. |
| **Results** | Apresenta os artefactos e alertas extraídos pelos diversos *Ingest Modules* (incluindo *Extracted Content*, *Keyword Hits*, *Hashset Hits*, *Tags*, etc.). |
| **Reports** | Lista os relatórios produzidos no caso, quer gerados manualmente pelo perito quer automaticamente pelos módulos. |

---

## 2. Subáreas de *Views*

Dentro da secção **Views**, o Autopsy disponibiliza quatro agrupamentos essenciais:

* **File type**: Ordena e agrupa os ficheiros por **extensão** ou por **MIME type**.
* **Recent files**: Lista ficheiros acedidos nos **últimos 7 dias**.
* **Deleted files**: Apresenta ficheiros apagados, tentando recuperar o seu nome original a partir dos metadados do sistema de ficheiros.
* **File size**: Ordena/agrupa ficheiros por faixas de tamanho.

---

## 3. Image Gallery

Disponível através do menu **`Tools`** (funcionalidade ativável/desativável nas opções do Autopsy):

* Indicada quando a **análise de imagens** é central para o caso em investigação.
* Agrupa imagens por **pasta** ou **ficheiro comprimido** de origem.
* Permite a visualização rápida das imagens à medida que são detetadas.
* Suporta **catalogação/classificação de imagens** (referida nas aulas como particularmente útil em casos de pornografia infantil e investigações semelhantes).

---

## 4. File Search (Pesquisa por Atributos)

Disponível no menu **`Tools`**, permite pesquisar ficheiros que correspondam a combinações específicas de atributos:

* **Name** (nome do ficheiro);
* **Size** (tamanho);
* **MIME type**;
* **Date** (datas associadas);
* **Good/Bad** (classificação resultante da comparação de *hashes*).

---

## Perguntas de revisão

1. **Quais são as quatro grandes áreas do *Tree Viewer* no Autopsy e qual a diferença entre *Data sources* e *Views*?**

> [!success]- Ver Resposta
> As quatro áreas são **Data sources**, **Views**, **Results** e **Reports**. *Data sources* permite navegar na estrutura real dos sistemas de ficheiros de cada fonte adicionada, enquanto *Views* reorganiza os ficheiros por perspetivas lógicas (tipo, tamanho, recentes, apagados), podendo o mesmo ficheiro aparecer repetido em diferentes vistas.

2. **Em que menu se encontram o *Image Gallery* e o *File Search*, e que critérios de pesquisa suporta o *File Search*?**

> [!success]- Ver Resposta
> Ambos estão disponíveis no menu **Tools**. O *File Search* permite pesquisar por **Name**, **Size**, **MIME type**, **Date** e classificação **Good/Bad** (hashes).

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Ingest Modules - Extração, Pesquisa, Email, Carving e VMs]] | `muda para Bloco 02` |
| **Seguinte** | [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]] | `mesmo bloco` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Pesquisa de Evidências e Reconstrução de Eventos]] · `AFD1 · Cap. 1`

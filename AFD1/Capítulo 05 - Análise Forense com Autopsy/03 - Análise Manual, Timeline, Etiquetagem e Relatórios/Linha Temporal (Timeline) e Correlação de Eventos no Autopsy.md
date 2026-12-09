---
title: Linha Temporal (Timeline) e Correlação de Eventos no Autopsy
tipo: analise
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 3
relevancia_exame: 3
fonte_aula: "autopsy-MCIF.pdf (slides 35–40)"
tags:
  - afd1
  - forense
  - autopsy
  - timeline
  - macb
  - correlacao
aliases:
  - Autopsy Timeline
  - Linha Temporal Autopsy
atualizado: 2026-12-09
---

# Linha Temporal (Timeline) e Correlação de Eventos no Autopsy

Após a indexação de eventos, o Autopsy permite construir e explorar linhas temporais (*Timelines*) baseadas nas datas em que cada evento ocorreu, facilitando a reconstrução cronológica de incidentes.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Reúne *timestamps* dispersos por metadados de sistemas de ficheiros, históricos de navegação, mensagens e registos de geolocalização numa única linha cronológica interativa.
> * **Porque importa (Forense)**: Permite identificar picos de atividade suspeita, estabelecer a sequência exata de ações do utilizador (ex.: *download* de ferramenta $\to$ execução $\to$ eliminação) e isolar janelas temporais críticas.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * A fiabilidade da *Timeline* depende diretamente da correta configuração do **fuso horário (*Time Zone*)** ao adicionar a fonte de dados.
>   * Sem filtragem (especialmente **Filter known files**), o volume de eventos de ficheiros do sistema operativo obscurece rapidamente os eventos relevantes do utilizador.

---

## 1. Tipos de Eventos Reconhecidos

O Autopsy indexa e classifica três grandes categorias de eventos:

1. **Ficheiros (*Files*)**:
   * **Modificação** (*modification*), **acesso** (*access*), **criação** (*creation*) e **alteração de metadados** (*change*) — eventos MACB.
2. **Acesso à Internet (*Internet access*)**:
   * *Downloads*, *cookies*, favoritos (*bookmarks*), pesquisas (*searches*) e histórico de navegação (*browser history*).
3. **Outros (*Others*)**:
   * Mensagens, chamadas telefónicas, e-mails, trilhos GPS (*GPS tracks*), entre outros artefactos extraídos pelos módulos.

---

## 2. Modos de Visualização (*Timeline Visualization*)

O Autopsy oferece duas vistas complementares para explorar a cronologia:

* **Histogram (*Histograma*)**: Vista agregada por volume de eventos ao longo do tempo, útil para detetar rapidamente períodos de atividade anómala ou picos de criação/modificação de ficheiros.
* **Detailed view (*Vista Detalhada*)**: Apresenta os eventos individuais numa linha temporal granular, permitindo inspecionar cada ocorrência e os seus artefactos associados.

---

## 3. Filtros de Redução de Ruído

Para reduzir o número de elementos apresentados e focar a análise no período de interesse, o Autopsy disponibiliza quatro filtros principais:

* **Filter known files**: Exclui eventos gerados por ficheiros conhecidos (classificados via *Hash Lookup*, ex.: NSRL).
* **Filter by text**: Filtra eventos contendo uma cadeia de texto específica.
* **Event type**: Seleciona ou oculta categorias específicas de eventos (ex.: mostrar apenas atividade Web ou apenas criação de ficheiros).
* **Time windows**: Restringe a visualização a janelas temporais específicas (intervalo de datas/horas).

---

## Perguntas de revisão

1. **Que três grandes categorias de eventos são reconhecidas pelo Autopsy na construção da *Timeline*?**

> [!success]- Ver Resposta
> 1) **Ficheiros** (*modification*, *access*, *creation*, *change*); 2) **Acesso à Internet** (*downloads*, *cookies*, *bookmarks*, *searches*, *browser history*); 3) **Outros** (mensagens, chamadas telefónicas, e-mails, trilhos GPS, etc.).

2. **Que quatro tipos de filtros podem ser aplicados para reduzir o ruído numa *Timeline* do Autopsy?**

> [!success]- Ver Resposta
> **Filter known files** (ocultar ficheiros conhecidos), **Filter by text**, **Event type** (tipo de evento) e **Time windows** (janelas temporais).

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Análise Manual no Autopsy - Tree Viewer, Image Gallery e File Search]] | `mesmo bloco` |
| **Seguinte** | [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]] | `mesmo bloco` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Pesquisa de Evidências e Reconstrução de Eventos]] · `AFD1 · Cap. 1`
* [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]] · `Comum/`

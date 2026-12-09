---
title: Estrutura e Boas Práticas do Relatório Forense Pericial
tipo: procedimento
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 3
relevancia_exame: 4
fonte_aula: "06-reports-v2.pdf (slides 23–31); MiguelFrade--PartialRealReport(PT).pdf; BaltazarRodrigues--ExemplosRelatorio.zip"
tags:
  - afd1
  - forense
  - relatorios
  - pericia
  - estrutura
  - nuipc
  - bibliografia
  - glossario
aliases:
  - Forensic Report Structure
  - Relatório Forense Pericial
atualizado: 2026-12-09
---

# Estrutura e Boas Práticas do Relatório Forense Pericial

O relatório forense pericial é o documento formal que apresenta os procedimentos executados, as evidências recolhidas e as conclusões técnicas a destinatários judiciais e não técnicos (magistrados, advogados, órgãos de polícia criminal).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Processo Judicial)**: Traduz operações técnicas complexas em factos verificáveis, rastreáveis e compreensíveis em tribunal, ligando cada conclusão ao respetivo capítulo/secção de prova.
> * **Porque importa (Forense)**: Um exame tecnicamente perfeito perde valor probatório se o relatório omitir a identificação dos equipamentos, não distinguir factos de interpretações ou esconder evidência ilibatória.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Numeração de páginas**: O **Preâmbulo** usa **numeração romana** (`i, ii, iii...`); o **Corpo (*Body*)** inicia a **numeração árabe** (`1, 2, 3...`).
>   * **Imparcialidade obrigatória nas Conclusões**: Reportar **todas** as evidências encontradas, sejam **incriminatórias ou ilibatórias (*exculpatory*)**, discriminando também os dispositivos onde **não** foi encontrada informação relevante.

---

## 1. Estrutura Canónica do Relatório Forense

O relatório divide-se em três grandes blocos: **Preâmbulo**, **Corpo** e **Epílogo**.

```mermaid
flowchart TD
    P["PREÂMBULO (Numeração Romana)"] --> P1["Declaração de Honra (opcionalmente documento separado)"]
    P --> P2["Lista de Acrónimos (ordem alfabética)"]
    P --> P3["Índice (List of contents)"]
    P --> B["CORPO / BODY (Numeração Árabe)"]
    B --> B1["Introdução (objetivo, lista de dispositivos/IDs, diligências)"]
    B --> B2["Capítulos de Análise (tipicamente 1 por dispositivo ou tema)"]
    B --> B3["Conclusões (reconstrução, incriminatórias e ilibatórias)"]
    B --> E["EPÍLOGO"]
    E --> E1["Bibliografia (nem sempre obrigatória)"]
    E --> E2["Anexos / Appendices (nem sempre obrigatórios)"]
    E --> E3["Glossário (recomendado)"]
```

---

## 2. Detalhe de Cada Secção

### 2.1. Preâmbulo (*Preamble* — Numeração Romana)
* **Declaração de Honra (*Declaration of Honor*)**: Frequentemente emitida como documento separado, mas pode ser integrada no relatório. Identifica o perito (nome completo, cartão de cidadão e validade, domicílio profissional — ex.: ESTG / Politécnico de Leiria) e declara sob compromisso de honra a veracidade da informação prestada.
* **Lista de Acrónimos**: Ordenada **alfabeticamente**.
* **Índice (*List of Contents*)**.

### 2.2. Corpo (*Body* — Numeração Árabe)
1. **Introdução**:
   * Explica **o que se procura e porquê** (enquadramento do processo, ex.: `NUIPC XXXXXXXX`, protocolo IPL / Gabinete Cibercrime da PGR, e diligências solicitadas);
   * Apresenta a **lista dos dispositivos em análise e os respetivos códigos identificadores (`ID`)** (em tabela);
   * Explica a **estrutura do relatório**.
2. **Análise (*Analysis*)**:
   * Organizada em vários capítulos — normalmente **um capítulo por análise** (ex.: um por dispositivo, ou um capítulo dedicado a análise de DNS, etc.).
   * Em cada capítulo deve constar:
     * Características detalhadas do dispositivo e respetivo `ID`;
     * Procedimentos executados sobre o dispositivo (ex.: cópia forense, verificação antivírus, ferramentas usadas);
     * Explicação clara do que foi encontrado (incluindo resultados do antivírus e artefactos relevantes).
3. **Conclusões (*Conclusions*)**:
   * **Reconstruir os eventos** com base nas evidências encontradas;
   * Incluir **referência explícita ao capítulo e secção** do relatório onde foi detalhado como cada evidência foi obtida;
   * Reportar **todas** as evidências encontradas, tanto **incriminatórias** como **ilibatórias (*exculpatory*)**;
   * Enumerar explicitamente quantos dispositivos foram submetidos, em quais **não foi encontrada informação relevante** (com lista de IDs) e quais **contêm informação relevante** (com lista de IDs);
   * Usar **linguagem clara**, evitando termos técnicos complexos sempre que possível — e, quando indispensáveis, remeter para o **Glossário**.

### 2.3. Epílogo (*Epilogue*)
* **Bibliografia** *(nem sempre obrigatória)*:
  * Citações aumentam a credibilidade do relatório e do perito;
  * Citar livros de referência na área ou fontes de elevada reputação técnica (ex.: **RFCs** como `RFC 1918` ou `RFC 821`);
  * Escolher um estilo bibliográfico (`APA`, `Chicago`, `IEEE`, `Harvard`, etc.) e mantê-lo **consistente** ao longo do documento;
  * Apoiar-se em gestores de referências (`JabRef`, `Mendeley`, ferramenta de referências do MS Word).
* **Anexos (*Appendices*)** *(nem sempre obrigatórios)*:
  * Informação complementar que ajuda a demonstrar ou suportar as conclusões do perito: relatórios gerados pelas ferramentas utilizadas, especificações técnicas de fabricantes de hardware, relatórios (ou excertos) produzidos por terceiros.
* **Glossário (*Glossary*)** *(recomendado)*:
  * Explica termos técnicos em **linguagem acessível (*lay language*)**;
  * Essencial para os leitores não técnicos do processo (ex.: definição clara de *Phishing*).

---

## 3. Exemplos Oficiais Disponibilizados no Moodle (LabCIF)

Nos recursos do Módulo 6 são disponibilizados exemplos reais e modelos produzidos pelos docentes para referência de estrutura e redação:
* `MiguelFrade--PartialRealReport(PT).pdf` (excerto de relatório pericial real em português);
* `BaltazarRodrigues--ExemplosRelatorio.zip` (`RelatorioDigital_abusoSex_01.docx`, `RelatorioDigital_abusoSex_02.docx`, `RelatorioDigital_OutroCrime_01.docx`, `RelatorioDigital_OutroCrime_02.docx`).

---

## Perguntas de revisão

1. **Como é estruturada a numeração de páginas de um relatório forense segundo as diretrizes de AFD1 e o que contém o Preâmbulo?**

> [!success]- Ver Resposta
> O **Preâmbulo** utiliza **numeração romana** e contém a Declaração de Honra (quando integrada), a Lista de Acrónimos por ordem alfabética e o Índice. A **numeração árabe** inicia-se no **Corpo (*Body*)** do relatório (Introdução, Capítulos de Análise e Conclusões).

2. **Que quatro requisitos fundamentais devem ser cumpridos na redação das *Conclusões* de um relatório pericial?**

> [!success]- Ver Resposta
> 1) Reconstruir os eventos com base nas evidências encontradas; 2) referenciar o capítulo e a secção exatos onde cada evidência foi demonstrada; 3) reportar **todas** as evidências, quer incriminatórias quer ilibatórias (incluindo listar os IDs dos dispositivos sem informação relevante); 4) redigir em linguagem clara para leitores não técnicos, remetendo termos técnicos inevitáveis para o Glossário.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]] | `muda para Bloco 02` |
| **Seguinte** | [[Exercício Prático - Data Hiding, Esteganografia e Volumes TrueCrypt (Lab 01)]] | `mesmo bloco` |
| **Índice** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Código de Ética na Investigação Forense Digital (ISFCE)]] · `AFD1 · Cap. 1`
* [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]] · `AFD1 · Cap. 5`

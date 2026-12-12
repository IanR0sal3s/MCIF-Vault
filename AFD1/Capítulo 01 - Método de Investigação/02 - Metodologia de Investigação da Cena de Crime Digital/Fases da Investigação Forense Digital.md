---
title: Fases da Investigação Forense Digital
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 1
bloco: 2
relevancia_exame: 5
fonte_aula: MCIF – Digital Forensic Analysis 1 - Investigation Method.pdf; Extras Moodle (Matriz Operacional)
tags:
  - afd1
  - forense
  - metodologia
  - cena-crime-digital
  - first-responding
  - reporting
aliases:
  - Metodologia de Investigação Forense
  - 4 Fases da Investigação Digital
  - Digital Crime Scene Investigation Methodology
  - Matriz Operacional Forense
atualizado: 2026-11-29
custom-width: 100
---

# Fases da Investigação Forense Digital

A investigação da cena de crime digital segue **quatro fases iterativas e bidirecionais**: identificação da fonte, preservação do sistema, pesquisa de evidências e reconstrução de eventos com relatório.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Método / Sistema)**: Inspirada no exame físico da cena do crime, esta estrutura organiza a investigação num fluxo bidirecional onde descobertas posteriores podem exigir recuar para identificar novas fontes ou preservar suportes adicionais.
> * **Porque importa (Forense / Tribunal)**: Adapta o nível de intervenção ao enquadramento do caso (processo judicial vs. incidente interno) mantendo duas condições invariáveis: encontrar o responsável correto e não violar a lei.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Bidirecionalidade das fases**: identificar uma pen USB durante a Fase 3 (Pesquisa) obriga a regressar à Fase 1 e Fase 2 para localizar e preservar esse suporte.
>   * **Preservação proporcional ao contexto**: processos judiciais exigem desligar e copiar tudo integralmente; infeções por *spyware* ou *honeypots* podem dispensar preservação formal.
>   * **Escolha da abordagem na Fase 1**: é logo na preparação inicial que se decide entre análise *live* ou *post-mortem*.

---

## O Processo de Investigação

* Não existe uma forma única de conduzir uma investigação.
* O processo específico adotado é flexível, **desde que se encontre a pessoa certa e não se infrinja nenhuma lei durante o processo**.
* Contudo, alguns processos são substancialmente mais eficientes do que outros.

---

## As Quatro Fases Principais

Baseadas no processo de investigação da cena de crime físico, as quatro fases relacionam-se de forma iterativa (permitindo recuar à fase anterior sempre que novas descobertas o exijam):

```mermaid
flowchart LR
    P1["1. Identify the source of the digital evidence"] <--> P2["2. System preservation (software and hardware)"]
    P2 <--> P3["3. Evidence searching (log, files, vulnerabilities, ...)"]
    P3 <--> P4["4. Event reconstruction (test hypothesis) and report"]
```

| Fase | Designação | Objetivo Central e Ações-Chave |
| :---: | :--- | :--- |
| **1** | **Identificar a Fonte (Preparação)** | Identificar fisicamente a origem da evidência digital, escolher a abordagem (*live* vs. *post-mortem*) e apreender o equipamento |
| **2** | **Preservação do Sistema** | Preservar o estado da cena de crime digital e minimizar a perda de evidência consoante requisitos legais, de negócio ou operacionais |
| **3** | **Pesquisa de Evidências** | Localizar dados que suportem ou refutem hipóteses sobre o incidente (*logs*, ficheiros, vulnerabilidades, tráfego de rede) |
| **4** | **Reconstrução de Eventos e Relatório** | Testar hipóteses respondendo às questões sobre eventos digitais, correlacioná-los com eventos físicos e redigir o relatório pericial |

### Fase 1 — Identificar a Fonte da Evidência Digital (Preparação)

* **Identificar fisicamente a origem** da evidência digital.
* **Escolher a melhor abordagem** para a analisar (ex.: *live* vs. *post-mortem*).
* **Apreensão de equipamento**.

### Fase 2 — Preservação do Sistema

* **Objetivos**:
  * Preservar o estado da cena de crime digital.
  * Reduzir a quantidade de evidência que possa ser perdida.
* **Adequação ao contexto**: As ações variam consoante os requisitos **legais, de negócio ou operacionais** da investigação:
  * *Requisitos legais*: podem exigir desligar o sistema da tomada e efetuar uma cópia integral de todos os dados.
  * *Infeção por spyware ou honeypot*: pode não ser realizada qualquer preservação formal.
  * *Casos que não seguem para tribunal*: podem ser aplicadas técnicas intermédias.

### Fase 3 — Pesquisa de Evidências

* **Objetivo**: Encontrar dados que suportem ou refutem hipóteses sobre o incidente (ex.: logs, ficheiros, vulnerabilidades, tráfego de rede).

### Fase 4 — Reconstrução de Eventos e Relatório

* **Objetivo**: Tentar responder às questões sobre os eventos digitais ocorridos no sistema (testar as hipóteses formuladas), correlacionando-os com eventos físicos e elaborando o relatório pericial final.

---

## Matriz Operacional: *First Responding*, Análise e *Reporting* (Extras Moodle)

O quadro operacional disponibilizado na pasta *Extras* do Moodle traduz as quatro fases teóricas numa **checklist prática de execução** (útil sobretudo para o projeto de análise forense digital), agrupada em três papéis/etapas:

| Fase | Etapa Operacional | Checklist de Execução Prática |
| :---: | :---: | :--- |
| **1. Identificar a origem da prova digital** | ***First Responding*** | • **Elaboração de fluxograma de decisão** (ver [[Princípios de Aquisição Forense, Resposta Inicial e Camadas de Abstração]]). |
| **2. Preservar a prova** *(duplicação segundo processos técnico-legais)* | ***First Responding*** | • **`MemDump`** acompanhado de `pagefile.sys` e `hiberfil.sys` *(no PDF: `hiberfile.sys`)*.<br>• **Recuperação de *hives* do Windows Registry** (ver tabela abaixo e [[Estrutura e Hives do Windows Registry]]).<br>• **Pesquisa inicial** apenas caso esteja **legalmente autorizada** e recorrendo a **ferramentas *portable*** (ver [[Ferramentas Portáteis de Triagem, Pesquisa e FTK Imager Lite]]).<br>• **Cópia Binária Forense (*Imaging*)**: disco físico (disco integral), lógico (partições) ou de dados (pastas).<br>• **Validação (*checksum* / *hashing*)**. |
| **3. Análise e investigação das provas** | ***Análise*** | 1. **Validação inicial** (verificar *hash* da imagem antes de iniciar a análise);<br>2. **Análise prévia do Registry**;<br>3. **Verificação de Antivírus e *Firewall* instalados**;<br>4. **Indexação e recuperação de dados apagados** com ferramenta de análise/recuperação (ex.: `Autopsy`);<br>5. **Identificação de cifragem e/ou esteganografia**;<br>6. **Identificação de dados ou ficheiros relevantes**;<br>7. **Análise de metadados** e **análise de conteúdos**;<br>8. **Produção de relatório na ferramenta** e **interpretação do relatório produzido**;<br>9. **Extração de dados ou ficheiros relevantes** para o relatório digital;<br>10. **Validação final** (*hashing* dos artefactos extraídos). |
| **4. Apresentação de relatórios ou resultados** | ***Reporting*** | • **Relatório escrito em 3 partes compreensíveis**: **Introdução**, **Desenvolvimento** e **Conclusão**.<br>• **Relatório digital organizado** para fácil consulta (anexos, artefactos extraídos e *hashes*). |

### Ficheiros de *Registry* (*Hives*) Indicados para Preservação na Fase 2

| *Hive* Lógico | Caminho Físico no Windows |
| :--- | :--- |
| `HKEY_USERS` (perfil do utilizador) | `C:\Users\<utilizador>\NTUSER.DAT` *(em Windows XP/2003, como no PDF: `\Documents and Settings\<User Profile>\NTUSER.DAT`)* |
| `HKEY_USERS\.DEFAULT` | `C:\Windows\System32\config\DEFAULT` |
| `HKEY_LOCAL_MACHINE\SAM` | `C:\Windows\System32\config\SAM` |
| `HKEY_LOCAL_MACHINE\SECURITY` | `C:\Windows\System32\config\SECURITY` |
| `HKEY_LOCAL_MACHINE\SOFTWARE` | `C:\Windows\System32\config\SOFTWARE` |
| `HKEY_LOCAL_MACHINE\SYSTEM` | `C:\Windows\System32\config\SYSTEM` |

---

## Implicações Forenses

* **Iteratividade do Processo**: As setas bidirecionais entre as 4 fases demonstram que a descoberta de um novo artefacto durante a *Pesquisa de Evidências* (Fase 3) ou *Reconstrução de Eventos* (Fase 4) pode obrigar o investigador a voltar à *Preservação* (Fase 2) ou a *Identificar novas fontes de evidência* (Fase 1), como um segundo servidor ou dispositivo móvel.
* **Exemplo Prático de Descoberta Iterativa em Windows ([[00 ASSI|ASSI]])**: Se durante a Fase 3 (Pesquisa) o exame à chave `USBSTOR` ([[Artefactos Forenses de Dispositivos USB]]) ou aos metadados de [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário|atalhos LNK]] revelar que documentos críticos foram abertos a partir de uma pen USB externa não recolhida inicialmente, o perito tem de regressar à Fase 1 e Fase 2 para localizar, apreender e preservar esse novo suporte físico. De igual modo, a Fase 4 apoia-se diretamente na [[Matriz de Correlação Forense e Cronologia de Ativação dos Artefactos]] para testar hipóteses temporais.

---

## Perguntas de revisão

1. **Quais são as duas condições essenciais que qualquer processo de investigação tem de respeitar?**

> [!success]- Ver Resposta
> O processo adotado é flexível, mas tem obrigatoriamente de **encontrar a pessoa certa** e **não infringir nenhuma lei durante a investigação**.

2. **Quais são as quatro fases principais da metodologia de investigação da cena de crime digital e porque têm ligações bidirecionais?**

> [!success]- Ver Resposta
> São: **1. Identificação da fonte da evidência (Preparação)**, **2. Preservação do sistema**, **3. Pesquisa de evidências** e **4. Reconstrução de eventos e relatório**. São bidirecionais porque novas descobertas na pesquisa ou reconstrução (ex.: outro servidor ou dispositivo USB) obrigam a recuar para identificar e preservar essas novas fontes.

3. **Que tarefas compõem a Fase 1 (Preparação / Identificação da fonte)?**

> [!success]- Ver Resposta
> Identificar fisicamente a origem da evidência digital, escolher a melhor abordagem de análise (*live* vs. *post-mortem*) e proceder à apreensão do equipamento.

4. **De que forma os requisitos legais, de negócio ou operacionais alteram as ações tomadas na Fase 2 (Preservação)?**

> [!success]- Ver Resposta
> Casos com **requisitos legais** podem exigir desligar o sistema da tomada e copiar integralmente todos os dados; numa infeção por *spyware* ou em *honeypots* pode não haver preservação formal; e em casos que não seguem para tribunal aplicam-se técnicas intermédias.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Investigação Forense Digital - Análise Live vs Post-Mortem]] | `Bloco 01` |
| **Seguinte** | [[Preservação do Sistema e Integridade de Dados]] | `mesmo bloco` |
| **Índice** | [[Capítulo 1 - Método de Investigação]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Investigação Digital e Evidência Digital]] · `Bloco 01`
* [[Pesquisa de Evidências e Reconstrução de Eventos]] · `mesmo bloco`
* [[Artefactos Forenses de Dispositivos USB]] · `ASSI · Cap. 1`
* [[Matriz de Correlação Forense e Cronologia de Ativação dos Artefactos]] · `ASSI · Cap. 1`

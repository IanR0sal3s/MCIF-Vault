---
title: Etiquetagem, Relatórios, STIX e Exportação de Evidências
tipo: procedimento
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 3
relevancia_exame: 3
fonte_aula: "autopsy-MCIF.pdf (slides 41–48); STIX-Known-IP-address.xml"
tags:
  - afd1
  - forense
  - autopsy
  - tags
  - relatorios
  - stix
  - kml
  - tsk
aliases:
  - Autopsy Reports
  - STIX Autopsy
  - Exportação de Evidências Autopsy
atualizado: 2026-12-09
---

# Etiquetagem, Relatórios, STIX e Exportação de Evidências

Na fase final do fluxo de trabalho no Autopsy, o perito marca artefactos relevantes com etiquetas (*tags*), gera relatórios estruturados (incluindo correlação com indicadores de ameaça em formato **STIX**) e exporta evidências para análise externa, comparação ou arquivo.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Permite consolidar descobertas manuais e automatizadas em formatos portáveis e partilháveis (HTML/Excel/CSV, `KML` para Google Earth, `TSK` para timelines MAC e `STIX` para inteligência de ameaças).
> * **Porque importa (Forense)**: A etiquetagem consistente garante rastreabilidade entre os artefactos encontrados e o relatório pericial final, enquanto o `STIX` automatiza o cruzamento da imagem forense com *Indicators of Compromise* (IoCs).
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Saber distinguir os **6 tipos de relatórios** do Autopsy (`Results`, `Tagged`, `Files`, `KML`, `TSK`, `STIX`).
>   * O formato **STIX** apresentado nas aulas utiliza **XML** (STIX 1.2 / CybOX) com elementos `<stix:Indicators>` e `<stix:TTPs>`.

---

## 1. Etiquetagem (*Labeling / Tags*)

* Permite marcar **ficheiros** ou **resultados** de módulos com etiquetas (*tags*) para referência futura e inclusão seletiva em relatórios.
* O nome da etiqueta é definido livremente pelo investigador.
* As etiquetas criadas surgem organizadas como uma subárea dentro de **`Results`** no *Tree Viewer*.

---

## 2. Geração de Relatórios (*Report Generation*)

O Autopsy disponibiliza diversos tipos de relatórios consoante o objetivo da análise:

| Tipo de Relatório | Âmbito / Descrição |
| :--- | :--- |
| **Results** | Aplica-se aos itens da vista de resultados (*Results*), podendo ser filtrado. |
| **Tagged** | Aplica-se exclusivamente aos itens etiquetados (*tags*) pelo investigador. |
| **Files** | Lista de ficheiros em análise no caso. |
| **KML** | Lista de coordenadas GPS (ex.: extraídas via EXIF) em formato compatível com o **Google Earth**. |
| **TSK** | Lista de linha temporal **MAC** (*Modification, Access, Change*) de todos os ficheiros no formato *The Sleuth Kit*. |
| **STIX** | Compara os resultados obtidos na investigação com um ficheiro de ameaças (*threat file*) em formato **STIX**. |

---

## 3. Structured Threat Information Exchange (STIX)

O **STIX** (`https://stix.mitre.org/`) é uma linguagem estruturada (em **XML**, na versão 1.2 lecionada) para descrever informação sobre ciberameaças de forma padronizada e partilhável.

### Indicadores Aceites
* Endereços **IP**, **URLs**, **Nomes**;
* Ligações **TCP** e **UDP**;
* Nomes de ficheiros (**Filenames**) e **hashes**, entre outros.

### Exemplo Oficial de Ficheiro STIX (`STIX-Known-IP-address.xml`)
No laboratório do capítulo, é fornecido um ficheiro STIX 1.2 de exemplo que define um indicador de endereço IP (`192.168.1.11`, ou `192.168.1.111` no slide) associado a uma TTP (*Tactics, Techniques, and Procedures*):

```xml
<stix:Indicators>
  <stix:Indicator xsi:type="indicator:IndicatorType" id="example:Indicator-..." timestamp="2014-05-08T09:00:00.000000Z">
    <indicator:Title>Known IP address</indicator:Title>
    <indicator:Type xsi:type="stixVocabs:IndicatorTypeVocab-1.1">IP Watchlist</indicator:Type>
    <indicator:Observable id="example:Observable-...">
      <cybox:Object id="example:Object-...">
        <cybox:Properties xsi:type="AddressObject:AddressObjectType" category="ipv4-addr">
          <AddressObject:Address_Value condition="Equals">192.168.1.11</AddressObject:Address_Value>
        </cybox:Properties>
      </cybox:Object>
    </indicator:Observable>
    <indicator:Indicated_TTP>
      <stixCommon:TTP idref="example:TTP-..."/>
    </indicator:Indicated_TTP>
  </stix:Indicator>
</stix:Indicators>
<stix:TTPs>
  <stix:TTP xsi:type="ttp:TTPType" id="example:TTP-..." timestamp="2014-05-08T09:00:00.000000Z">
    <ttp:Title>Potentially dangerous equipment!</ttp:Title>
  </stix:TTP>
</stix:TTPs>
```

---

## 4. Exportação de Evidências (*Exporting Evidences*)

O Autopsy permite exportar ficheiros individuais ou conjuntos de ficheiros a partir do caso para três finalidades principais:

* **Analisar com outras ferramentas** (ex.: enviar um executável suspeito para análise em *sandbox*/antivírus ou um hive para ferramentas dedicadas);
* **Comparar** (ex.: verificação externa de conteúdo ou *hashes*);
* **Arquivar** (preservação selecionada para o dossier do caso).

---

## Perguntas de revisão

1. **Qual a diferença entre os relatórios `KML`, `TSK` e `STIX` gerados pelo Autopsy?**

> [!success]- Ver Resposta
> O relatório **KML** exporta coordenadas GPS para visualização no Google Earth; o **TSK** gera uma lista temporal MAC (*bodyfile*) de todos os ficheiros no formato *The Sleuth Kit*; o **STIX** cruza os resultados do caso com um ficheiro XML de indicadores de ciberameaça (IPs, URLs, hashes, nomes de ficheiros, etc.).

2. **Onde ficam acessíveis as etiquetas (*Tags*) atribuídas pelo investigador no *Tree Viewer* do Autopsy?**

> [!success]- Ver Resposta
> Aparecem como uma subárea dentro de **Results** no *Tree Viewer*, podendo depois ser incluídas seletivamente num relatório do tipo **Tagged**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Linha Temporal (Timeline) e Correlação de Eventos no Autopsy]] | `mesmo bloco` |
| **Seguinte** | [[Exercício Prático - Investigação do Caso Hacking (FTK Imager, RegistryReport e Autopsy)]] | `muda para Bloco 04` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Estrutura e Boas Práticas do Relatório Forense Pericial]] · `AFD1 · Cap. 6`

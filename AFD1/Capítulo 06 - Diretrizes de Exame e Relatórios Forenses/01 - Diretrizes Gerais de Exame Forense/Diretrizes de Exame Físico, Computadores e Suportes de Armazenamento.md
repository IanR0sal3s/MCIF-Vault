---
title: Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento
tipo: procedimento
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 1
relevancia_exame: 4
fonte_aula: "06-reports-v2.pdf (slides 2–10)"
tags:
  - afd1
  - forense
  - guidelines
  - exame-fisico
  - bios
  - write-blocker
  - relatorios
aliases:
  - Diretrizes de Exame Forense
  - Exame Físico e BIOS AFD1
atualizado: 2026-12-09
---

# Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento

Conjunto de diretrizes gerais que orientam a inspeção física de equipamentos, a verificação de relógio/BIOS, a análise de suportes de armazenamento em ambiente forense controlado e os elementos técnicos a documentar no relatório pericial.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Metodologia)**: Cada exame digital é único e pode envolver múltiplas jurisdições/entidades; estas diretrizes estabelecem princípios base adaptáveis a condições inesperadas no terreno.
> * **Porque importam (Forense)**: Garantem reprodutibilidade, preservação da integridade da evidência (cópia forense + ambiente controlado) e rastreabilidade completa dos suportes, sistemas, áreas escondidas e ferramentas validadas.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Aviso crítico de acesso à BIOS**: Antes de aceder à BIOS de um computador apreendido, **desligar fisicamente todos os suportes de armazenamento** (`SSD`, `HDD`, cartões de memória, etc.).
>   * **Relógio da BIOS por SO**: Por omissão, o **Windows** configura o relógio da BIOS em **hora local**, enquanto **Linux e macOS** configuram o relógio da BIOS em **UTC**.

---

## 1. Contexto e Definição de *Electronic Devices*

* Todos os exames a computadores e suportes digitais são diferentes: o perito deve avaliar as circunstâncias caso a caso e adaptar-se a condições imprevistas.
* Computadores e dispositivos eletrónicos não respeitam fronteiras geográficas (*borderless*), podendo envolver **múltiplas jurisdições e agências**.
* **Electronic devices**: No contexto destas diretrizes, abrange todos os componentes de sistemas informáticos e outros dispositivos eletrónicos, incluindo suportes digitais e eletrónicos (*digital and electronic media*).

---

## 2. Exame Físico (*Physical Examination*)

Todos os dispositivos eletrónicos submetidos a perícia devem ser:

1. **Examinados fisicamente**, incluindo descrição física e registo detalhado de quaisquer irregularidades, peculiaridades, marcas identificadoras e numerações.
2. **Catalogados com fotografias** e todos os detalhes que permitam a sua **identificação unívoca** (ver [[Registo, Etiquetagem e Fotografia Pericial (Regras LabCIF)]]).
3. **Listados num inventário**.
4. **Etiquetados** segundo o sistema de etiquetagem definido no Módulo 1.

---

## 3. Exame de um Computador (*Examining a Computer*)

### Relógio e Fuso Horário (*Clock and Time Zone*)
* A data e hora do sistema devem ser recolhidas preferencialmente a partir da **BIOS**.
* Comparar a data/hora da BIOS com uma **fonte de tempo fiável e conhecida**, registando qualquer diferença (*drift* / desvio).
* Na fase de triagem, ler o **fuso horário configurado no sistema operativo**. Por omissão:
  * **Windows**: configura o relógio da BIOS para **hora local** (*local time*);
  * **Linux e macOS**: configuram o relógio da BIOS para **UTC**.

### Informação Adicional na BIOS
* Se a BIOS estiver acessível, registar:
  * Parâmetros dos discos e **ordem de arranque (*boot order*)**;
  * Se presentes: números de série do sistema, números de série de componentes, *hashes* de componentes de hardware, etc.

> [!CAUTION] Aviso Crítico — Acesso à BIOS
> Antes de tentar aceder à BIOS de um equipamento apreendido, **desligue primeiro fisicamente todos os suportes de armazenamento** (`SSD`, `HDD`, cartões de memória, etc.) do computador, para eliminar o risco de arranque inadvertido do SO e consequente alteração de evidência.

---

## 4. Exame de Suportes de Armazenamento (*Media Examination*)

* Deve decorrer num **ambiente forense**, definido como um ambiente:
  * Completamente sob o **controlo do perito**;
  * Onde **nenhuma ação ocorre sem permissão** do perito;
  * Onde, quando o perito permite ou provoca uma ação, consegue **prever com razoável certeza o seu resultado**.
* Utilizar um **sistema operativo forensicamente íntegro** (*forensically sound OS*).
* Dispositivos físicos de bloqueio de escrita (**write blockers**) são **obrigatórios** em sistemas operativos que não sejam forensicamente íntegros.
* **Nunca** conduzir o exame diretamente sobre o suporte original da evidência: utilizar sempre **cópias forenses**.

---

## 5. Exemplos de Elementos a Incluir no Relatório

### Estrutura dos Suportes e Sistemas
* Número e tipo de **partições ou volumes** (em `SSD`, `HDD` ou outros suportes graváveis de grande capacidade);
* Número de **sessões** em discos óticos;
* Tipo de **sistema de ficheiros**;
* **Sistemas operativos** instalados;
* Em casos específicos (ex.: conteúdo ilegal, imagens de abuso sexual de menores), incluir: estrutura de pastas, nomes de ficheiros, *timestamps* (data/hora), tamanhos lógicos e **valores de hash (`MD5` e `SHA256`)**.

### Ficheiros do SO, Aplicações e Utilizador
* Ficheiros criados pelo SO (incluindo, sem limitação): ficheiros de arranque (*boot*), *registry*, *swap*, temporários, *cache*, histórico e *logs*;
* Lista de **aplicações instaladas**;
* Ficheiros criados pelo utilizador (documentos de texto, folhas de cálculo, bases de dados, dados financeiros, e-mail, fotografias digitais, áudio e outros multimédia), examinados com aplicações nativas, visualizadores de ficheiros ou editores hexadecimais.

### Espaço Não Alocado, Áreas Escondidas e Ferramentas
* Reportar **espaço não usado e não alocado** em cada volume;
* Pesquisar dados apagados anteriormente, pastas apagadas, dados em ***slack space*** e dados ocultados intencionalmente pelo utilizador;
* Registar nomes de ficheiros apagados com aparente valor probatório;
* Reportar irregularidades ou peculiaridades na área de sistema do volume (ex.: `FAT`, `MFT`);
* Reportar **áreas escondidas** do suporte, como pistas/setores extra numa disquete ou **`HPA`** (*Host Protected Area*);
* Reportar quaisquer dados recuperados e o **processo utilizado**;
* Documentar as **ferramentas forenses utilizadas**:
  * **Nome e versão** exata da ferramenta;
  * Referência a qualquer **teste de validação** efetuado pelo perito, pela sua entidade ou por organização reputada (ex.: CFTT/NIST).

---

## Perguntas de revisão

1. **Qual é o procedimento obrigatório antes de tentar aceder à BIOS de um computador apreendido e porquê?**

> [!success]- Ver Resposta
> Deve-se **desligar fisicamente todos os suportes de armazenamento** (`SSD`, `HDD`, cartões de memória, etc.) antes de ligar o computador para aceder à BIOS, evitando que um arranque acidental do sistema operativo modifique dados ou metadados na evidência original.

2. **Que diferença existe por omissão na configuração do relógio da BIOS entre Windows e Linux/macOS?**

> [!success]- Ver Resposta
> Por omissão, o **Windows** configura o relógio da BIOS em **hora local**, enquanto o **Linux** e o **macOS** configuram o relógio da BIOS em **UTC**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] | Início do capítulo |
| **Seguinte** | [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]] | `muda para Bloco 02` |
| **Índice** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]] | `Bloco 01` |

### Conceitos Relacionados

* [[Registo, Etiquetagem e Fotografia Pericial (Regras LabCIF)]] · `AFD1 · Cap. 1`
* [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]] · `AFD1 · Cap. 2`
* [[Interfaces de Disco - ATA (IDE-PATA-SATA) e Áreas Protegidas (HPA e DCO)]] · `AFD1 · Cap. 4`

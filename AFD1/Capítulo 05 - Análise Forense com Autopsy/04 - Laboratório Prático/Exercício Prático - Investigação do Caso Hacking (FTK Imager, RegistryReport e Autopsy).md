---
title: Exercício Prático - Investigação do Caso Hacking (FTK Imager, RegistryReport e Autopsy)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 4
fonte_aula: "autopsy-MCIF.pdf (slides 12, 28, 46); 05-Lab01.txt; STIX-Known-IP-address.xml"
tags:
  - afd1
  - forense
  - exercicio
  - autopsy
  - ftk-imager
  - registryreport
  - cfreds
aliases:
  - 05-Lab01 AFD1
  - Case 1 Hacking CFReDS
  - DellLatitudeCPi Lab
atualizado: 2026-12-09
---

# Exercício Prático — Investigação do Caso Hacking (`05-Lab01`)

Guião estruturado do exercício prático oficial do Capítulo 5 baseado no conjunto de referência **CFReDS (*Computer Forensic Reference Data Sets*) — NIST**, caso **Lost PC / Hacking (`DellLatitudeCPi.E01` / `.E02`)**.

> [!TIP] Cenário do Caso (CFReDS — NIST)
> Em `20-09-2004` foi encontrado um computador abandonado suspeito de ter sido usado para atividades de *hacking*. O suspeito, **Greg Schardt** (alcunha **“Mr. Evil”**), estacionaria o veículo ao alcance de pontos de acesso *wireless* para intercetar tráfego Internet com o objetivo de capturar números de cartão de crédito, nomes de utilizador e palavras-passe.

---

## Fase 1 — Verificação da Imagem e Extração de Hives (`FTK Imager`)

1. Abrir a imagem forense **`DellLatitudeCPi.E*`** no **FTK Imager** e verificar:
   * **Q1**: Qual é o *hash* da imagem? O *hash* de aquisição e o *hash* de verificação coincidem?
2. Extrair os ficheiros de *hive* do Windows Registry localizados em `C:\Windows\system32\config\`:
   * `SYSTEM`
   * `SOFTWARE`
   * `SECURITY`
   * `SAM`

---

## Fase 2 — Análise do Windows Registry e Fuso Horário (`RegistryReport`)

Analisar os quatro *hives* extraídos com o **RegReport / RegistryReport** (`https://www.gaijin.at/en/software/registryreport`) para obter o fuso horário **antes** de criar o caso no Autopsy:

* **Q2**: Que sistema operativo estava instalado no computador?
* **Q3**: Qual a data de instalação do sistema operativo?
* **Q4**: Configuração de fuso horário (*timezone*):
  * **a)** Qual é o `ActiveTimeBias` atual?
  * **b)** Que fuso horário deve ser configurado no Autopsy antes de iniciar a análise?
  * Fórmula oficial fornecida no enunciado:
    $$\text{UTC} = \text{Current Time} + \text{ActiveTimeBias}$$

Enquanto o Autopsy executa a análise automática, responder com base no relatório do Registry:

* **Q5**: Quem é o proprietário registado (*registered owner*)?
* **Q6**: Qual é o nome da conta do computador (*computer account name*)?
* **Q7**: Qual é o nome do domínio primário (*primary domain name*)?
* **Q8**: Qual foi a última data/hora registada de encerramento (*shutdown*) do computador?
* **Q9**: Quantas contas de utilizador estão registadas no total?
* **Q10**: Qual é o nome da conta do utilizador que mais utiliza o computador?
* **Q11**: Quem foi o último utilizador a iniciar sessão (*logon*)?

---

## Fase 3 — Investigação Completa em Autopsy

Após configurar o fuso horário correto e concluir o processamento dos *Ingest Modules* no Autopsy, responder às restantes questões do guião:

### Identificação do Suspeito, Rede e Software de Hacking
* **Q12**: Uma pesquisa pelo nome **“Greg Schardt”** devolve múltiplas ocorrências; uma delas prova que Greg Schardt é *Mr. Evil* e administrador do computador. Que ficheiro é esse e a que programa pertence?
* **Q13**: Listar as placas de rede (*NICs*) usadas neste computador.
* **Q14**: Esse mesmo ficheiro reporta o endereço **IP** e o endereço **MAC** do computador. Quais são?
* **Q15**: Usando os primeiros 3 bytes (6 caracteres hex) do endereço MAC (OUI do fabricante), qual a placa de rede utilizada durante a instalação e configuração do **LOOK@LAN**?
* **Q16**: Identificar **6 programas instalados** que podem ser utilizados para *hacking*.

### Comunicações (Email, Newsgroups e IRC)
* **Q17**: Qual é o endereço de e-mail **SMTP** de *Mr. Evil*?
* **Q18**: Quais são as definições de **NNTP** (*news server*) de *Mr. Evil*?
* **Q19**: Que dois programas instalados apresentam essa informação?
* **Q20**: Listar **5 newsgroups** subscritos por *Mr. Evil*.
* **Q21**: No cliente de IRC **mIRC**, quais são as definições de utilizador exibidas quando está *online* num canal de chat?
* **Q22**: Listar **3 canais IRC** acedidos pelo utilizador (a partir dos registos de sessão do mIRC).

### Interceção de Tráfego (*Sniffing*) e Webmail
* **Q23**: O programa **Ethereal** (sniffer de pacotes) estava instalado; por omissão guarda os pacotes TCP capturados/reconstruídos em `\My Documents`. Qual é o nome do ficheiro que contém os dados intercetados?
* **Q24**: Ao inspecionar o ficheiro em formato de texto, que tipo de computador *wireless* estava a vítima a utilizar?
* **Q25**: Que *websites* estava a vítima a aceder?
* **Q26**: Qual é o endereço de *webmail* do utilizador principal?
* **Q27**: Sob que nome de ficheiro o *Yahoo Mail* guarda cópias das mensagens de e-mail?

### Reciclagem, Ficheiros Apagados, Antivírus e STIX
* **Q28**: Quantos ficheiros executáveis estão na Reciclagem (*Recycle Bin*)?
* **Q29**: Esses ficheiros foram realmente apagados?
* **Q30**: Quantos ficheiros são efetivamente reportados como apagados pelo sistema de ficheiros?
* **Q31**: Efetuar uma verificação antivírus — existem vírus no computador?
* **Extensão STIX (Slide 46)**: Testar o módulo de relatório **STIX** no Autopsy com o ficheiro de exemplo `STIX-Known-IP-address.xml` fornecido no Moodle.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Etiquetagem, Relatórios, STIX e Exportação de Evidências]] | `muda para Bloco 03` |
| **Seguinte** | [[Cheat Sheet - Autopsy, Ingest Modules e Fluxo de Investigação]] | `Cheat Sheet do Capítulo` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 04` |

### Conceitos Relacionados

* [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]] · `AFD1 · Cap. 2`
* [[Ferramentas Gráficas de Aquisição Forense (Guymager, Paladin Toolbox, Tableau Imager e FTK Imager)]] · `AFD1 · Cap. 2`
* [[Estrutura e Hives do Windows Registry]] · `ASSI · Cap. 1`

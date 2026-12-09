---
title: Introdução ao Autopsy, Arquitetura e Workflow de Caso
tipo: ferramenta
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 5
bloco: 1
relevancia_exame: 4
fonte_aula: "autopsy-MCIF.pdf (slides 1–8); Autopsy-snap-instruções.txt"
tags:
  - afd1
  - forense
  - autopsy
  - sleuthkit
  - workflow
  - solr
  - timezone
aliases:
  - Autopsy Workflow
  - Instalação Autopsy
  - Autopsy JVM Solr
atualizado: 2026-12-09
---

# Introdução ao Autopsy, Arquitetura e Workflow de Caso

O **Autopsy** (`http://www.sleuthkit.org/autopsy/`) é uma ferramenta gráfica de código aberto destinada à investigação digital de imagens de suportes de armazenamento, construída sobre *The Sleuth Kit (TSK)*.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Arquitetura)**: Centraliza num fluxo integrado a ingestão de imagens forenses, processamento automatizado por módulos (*Ingest Modules*), análise manual, reconstrução temporal e geração de relatórios.
> * **Porque importa (Forense)**: Reduz o tempo de triagem e análise de suportes complexos preservando a integridade da evidência (leitura sobre imagens forenses) e permitindo correlacionar artefactos heterogéneos.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Configurar o **fuso horário (*Time Zone*)** incorreto ao adicionar a fonte de dados distorce a interpretação de *timestamps* (especialmente sistemas de ficheiros com hora local). Deve obter-se primeiro o *Standard Time Bias* a partir do Windows Registry.
>   * Em Linux o Autopsy corre mais depressa (sem antivírus a consumir CPU a cada ficheiro), mas certas funcionalidades como **OCR (*Optical Character Recognition*)** não funcionam em Linux.
>   * **Nunca** atribuir mais de **2 GB** de RAM à JVM do serviço de indexação **Solr**.

---

## 1. Características Técnicas Principais

* **Desenvolvimento**: Desenvolvido em **Java**, vocacionado sobretudo para **Windows** (mas executável em Linux).
* **Extensibilidade**: Suporta módulos desenvolvidos em **Python para Java** (Jython), permitindo criar *Ingest Modules* ou módulos de relatório personalizados.
* **Suporte móvel**: Possui suporte limitado para dispositivos **Android**.

---

## 2. Workflow do Autopsy

O ciclo de trabalho segue **5 etapas sequenciais**:

```mermaid
flowchart LR
    E1["1. Create a Case"] --> E2["2. Add a Data Source"]
    E2 --> E3["3. Analyze with Ingest Modules"]
    E3 --> E4["4. Manual Analysis"]
    E4 --> E5["5. Report Generation"]
```

### Detalhe das Etapas Iniciais (Criação de Caso e Fonte de Dados)
1. **Create a Case**: Definir metadados administrativos do caso — nome do caso, número do caso (*Case number*) e dados do perito (*examiner*).
2. **Add a Data Source**: Tipos de fontes suportados:
   * Imagens forenses **Raw (`dd`)** ou **EnCase (`E01`)**;
   * Discos locais (*Drives*), ficheiros ou pastas locais;
   * Discos de máquinas virtuais (**`vmdk`**, **`vhd`**).
3. **Time Zone**: Selecionar o fuso horário correto do sistema alvo antes de iniciar a análise, consultando os dados do Windows Registry (ex.: *Name of standard time*: `Central Standard Time`, *Standard time Bias*: `360 min. from UTC`).

> [!IMPORTANT] Cálculo do Desvio de Fuso Horário (*ActiveTimeBias*)
> Conforme o guião prático (`05-Lab01.txt`), a relação entre hora UTC e hora local é:
> $$\text{UTC} = \text{Hora Atual (Local)} + \text{ActiveTimeBias}$$
> Um *bias* positivo de `360` minutos corresponde a `UTC-6` (*Central Standard Time*).

---

## 3. Otimização de Desempenho (*Tips*)

Para acelerar o processamento de imagens volumosas:

1. **Executar em Linux**:
   * Ausência de antivírus em tempo real a consumir CPU em cada ficheiro extraído/analisado;
   * Menos processos concorrentes em segundo plano, libertando mais ciclos de CPU para o Autopsy.
   * *Limitação*: algumas ferramentas auxiliares, como **OCR (*Optical Character Recognition*)**, não funcionam em Linux.
2. **Atribuir mais memória à JVM do Autopsy**:
   * No Windows, o valor é ajustável diretamente na interface gráfica (GUI) do Autopsy;
   * **4 GB a 8 GB** é suficiente para a maioria dos casos; quanto mais núcleos de CPU (*cores*) forem usados no *ingest*, mais RAM será necessária.
3. **Atribuir mais memória ao Solr** (serviço de indexação que suporta pesquisa por palavras-chave):
   * Intervalo recomendado: **1 GB a 2 GB**;
   * **Regra crítica**: **nunca** atribuir mais de **2 GB** à JVM do Solr.

---

## 4. Instalação no Ubuntu (Snap)

Nos slides é apresentada a instalação direta via Snap Store (nota dos slides: não é necessariamente a versão mais recente, mas é funcional):

```bash
sudo snap install autopsy
```

No ficheiro auxiliar oficial (`Autopsy-snap-instruções.txt`, baseado no repositório do Sleuth Kit para o pacote `autopsy_4.21.0_amd64.snap`), o procedimento para instalação manual de um ficheiro `.snap` descarregado e ligação automática das permissões (*interfaces*) é:

```bash
# Instalar pacote .snap local
sudo snap install --dangerous autopsy.snap

# Ligar todas as interfaces/permissões desconectadas do snap
snap connections autopsy | sed -nE 's/^[^ ]* *([^ ]*) *- *- *$/\1/p' | xargs -I{} sudo snap connect {}

# Executar o Autopsy sem ecrã inicial (splash)
snap run autopsy --nosplash
```

---

## Perguntas de revisão

1. **Quais são as vantagens e a principal limitação apontada nas aulas para executar o Autopsy em Linux face ao Windows?**

> [!success]- Ver Resposta
> Em Linux o Autopsy tende a ser mais rápido porque não existe um antivírus a consumir CPU a cada ficheiro analisado e há menos processos em execução simultânea. Em contrapartida, certas funcionalidades integradas, como o reconhecimento ótico de caracteres (OCR), não funcionam em Linux.

2. **Que limites de memória RAM devem ser respeitados para a JVM do Autopsy e para a JVM do Solr?**

> [!success]- Ver Resposta
> Para a JVM principal do Autopsy recomenda-se entre **4 GB e 8 GB** (ajustando em função do número de núcleos de CPU utilizados). Para o serviço de indexação **Solr** recomenda-se **1 GB a 2 GB**, nunca ultrapassando o limite de **2 GB**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Capítulo 5 - Análise Forense com Autopsy]] | Início do capítulo |
| **Seguinte** | [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]] | `muda para Bloco 02` |
| **Índice** | [[Capítulo 5 - Análise Forense com Autopsy]] · [[00 AFD1]] | `Bloco 01` |

### Conceitos Relacionados

* [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]] · `AFD1 · Cap. 2`
* [[Armazenamento da Aquisição - Clonagem vs Imagem, Formatos, Aquisição Remota e Assinatura de Hashes]] · `AFD1 · Cap. 2`
* [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]] · `Comum/`

---
title: Simulado 1 - Exame AFD1 (Capítulos 1-7)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
tags:
  - afd1
  - exame
  - simulado
  - revisao
aliases:
  - Simulado 1 AFD1
  - Prova Modelo 1 AFD1
fonte_aula: "Capítulos 1 a 7 de AFD1 (Estrutura: 15×6% + Q9 a 10% = 100%)"
atualizado: 2026-12-11
custom-width: 100
---

# Simulado 1 — Exame AFD1 (Capítulos 1 a 7)

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: Dissecação Hexadecimal de `MBR`

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * A **resolução detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4 (12%) | Q5, Q6 (12%) | Q7, Q8 (12%) | Q10, Q11 (12%) | Q12, Q13 (12%) | Q9 [10%], Q14, Q15, Q16 (28%) |

---

## Enunciado

1. **[6% · Cap. 1]** Enumera as **4 fases** da metodologia de investigação da cena de crime digital e indica em qual delas se garante primariamente a **cadeia de custódia** e a **integridade por *hashes***.

2. **[6% · Cap. 1]** Ordena os seguintes artefactos do **mais volátil para o menos volátil** segundo a Ordem de Volatilidade (`RFC 3227`) e justifica brevemente o critério:
   `(a) Conteúdo de um HDD` · `(b) Registos da CPU e cache` · `(c) Memória RAM e tabelas de rede` · `(d) Ficheiros temporários / swap em disco`.

3. **[6% · Cap. 2]** Explica a diferença fundamental entre **clonagem (*cloning*)** e **criação de imagem forense (*imaging*)**. Indica **duas vantagens** do formato `EWF` (`E01`) face ao formato `RAW` (`dd`).

4. **[6% · Cap. 2]** Observa o comando Linux abaixo:
   ```bash
   dcfldd if=/dev/sdb of=/mnt/evidencia/disco.dd bs=4096 hash=sha256 hashlog=disco.sha256 conv=noerror,sync
   ```
   Qual é a função exata da opção **`conv=noerror,sync`** num disco com setores danificados (*bad sectors*) e porque é crítica para a análise forense posterior?

5. **[6% · Cap. 3]** Num *hexdump* de um sistema **little-endian**, um inteiro sem sinal de 32 bits surge representado pela sequência de bytes:
   `40 06 00 00`
   Qual é o valor desse inteiro em **hexadecimal** (ordem lógica) e em **decimal**?

6. **[6% · Cap. 3]** Distingue **UTF-8** de **UTF-16** quanto ao número de bytes por carácter e explica porque é que a codificação **Base58** remove certos caracteres relativamente à **Base64**.

7. **[6% · Cap. 4]** Um disco rígido legado possui geometria $\max_H = 16$ e $\max_S = 63$. Calcula o endereço **LBA** correspondente ao terno **CHS** $(C = 10,\; H = 2,\; S = 15)$, explicando o motivo do termo $(S - 1)$ na fórmula.

8. **[6% · Cap. 4]** Distingue **`HPA` (*Host Protected Area*)** de **`DCO` (*Device Configuration Overlay*)**. Porque é que um *write blocker* de hardware ou um `dd` simples pode não copiar estas áreas?

9. **[10% · Cap. 7 — Questão Prática Integradora]** Após executar `dd if=disco.dd bs=512 skip=0 count=1 | xxd`, obténs a seguinte entrada de 16 bytes (offset `0x1BE`) da tabela de partições `DOS/MBR`:
   ```text
   80 20 21 00 07 fe ff ff 00 08 00 00 00 20 00 00
   ```
   Responde detalhadamente:
   * **a)** Indica o significado do byte `0` (`0x80`) e do byte `4` (`0x07`).
   * **b)** Calcula, a partir dos bytes `8–11` e `12–15` (em *little-endian*), o **LBA inicial**, o **número total de setores**, o **LBA final** e o **tamanho em MiB** da partição (assumindo setores de `512` bytes).
   * **c)** Que assinatura de 2 bytes deve surgir nos offsets `0x1FE–0x1FF` do setor `0`?
   * **d)** O que aconteceria se um suspeito alterasse o byte `4` (`0x07`) para um código inválido/oculto, comparando o comportamento do **Windows** e do **Linux**?

10. **[6% · Cap. 5]** No **Autopsy**, explica o papel do *Ingest Module* **File Type Identification** (incluindo o motor que utiliza) e porque deve ser ativado mesmo não produzindo uma secção própria de resultados.

11. **[6% · Cap. 5]** Indica **dois cuidados de otimização** ao executar o Autopsy em máquinas de perícia (incluindo o **limite máximo de RAM para o Solr** e a principal **limitação de correr o Autopsy em Linux**).

12. **[6% · Cap. 6]** Antes de aceder à **BIOS** de um computador apreendido para verificar o relógio do sistema e a *boot order*, que ação física obrigatória deve o perito executar? Além disso, qual é a diferença por omissão do relógio da BIOS entre **Windows** e **Linux/macOS**?

13. **[6% · Cap. 6]** Explica a estrutura interna da Reciclagem a partir do Windows Vista (`C:\$Recycle.Bin`), detalhando a diferença entre os ficheiros **`$Ixxxxxx.yyy`** e **`$Rxxxxxx.yyy`**.

14. **[6% · Cap. 7]** Qual é a diferença técnica entre um **volume** e uma **partição**? Indica dois motivos pelos quais se utilizam volumes.

15. **[6% · Cap. 7]** Num disco particionado com **`GPT`**, qual é a função do **Protective MBR** (setor `0`) e onde se encontra a **Backup Area**?

16. **[6% · Cap. 7]** Em sistemas Unix **BSD**, distingue a nomenclatura e o comportamento face à tabela DOS do **FreeBSD** (`/dev/ad0s1a`) versus **OpenBSD/NetBSD** (`/dev/wd0a`).

---

## Correção e Notas de Referência

> [!success]- Ver Resolução Completa
> 1. **4 Fases**: 1) *Preparação / Identificação e Preservação*, 2) *Recolha / Aquisição*, 3) *Exame e Análise*, 4) *Apresentação / Relatório*. A cadeia de custódia acompanha todo o ciclo, mas é estabelecida e blindada desde a **Preservação / Aquisição** (documentação, selagem, hashes criptográficos de aquisição e verificação). Refs.: [[Fases da Investigação Forense Digital]] · [[Preservação do Sistema e Integridade de Dados]]
> 2. **Ordem de Volatilidade**: `(b)` Registos da CPU e cache $\to$ `(c)` Memória RAM e tabelas de rede $\to$ `(d)` Ficheiros temporários / swap $\to$ `(a)` Conteúdo de um HDD. Critério: recolher primeiro os dados que se perdem mais rapidamente (em nanossegundos ou ao desligar energia) antes dos persistentes. Ref.: [[Diretrizes de Manuseamento - Identificação, Preservação, Isolamento e Correlação]]
> 3. **Clonagem vs. Imagem**: Clonagem cria uma réplica física direta de disco para disco (exige disco destino igual/maior); Imagem guarda os dados do suporte num ou mais ficheiros (imagem) num sistema de ficheiros de destino. **Vantagens do `E01` (`EWF`) sobre `RAW`**: armazena metadados do caso/perito e *hashes* integrados no ficheiro, suporta compressão, divisão em segmentos e verificação automática de integridade. Ref.: [[Armazenamento da Aquisição - Clonagem vs Imagem, Formatos, Aquisição Remota e Assinatura de Hashes]]
> 4. **`conv=noerror,sync`**: `noerror` instrui a ferramenta a não abortar a aquisição quando encontra erros de leitura (*bad sectors*); `sync` preenche os blocos não lidos com zeros (`null bytes`) para manter o **alinhamento exato dos setores/offsets** na imagem resultante (essencial para montar partições e sistemas de ficheiros corretamente). Refs.: [[Aquisição em Linha de Comandos no Linux - dcfldd e Derivados do dd]] · [[Procedimentos de Aquisição - Post-Mortem vs Live, Erros de Disco, HPA-DCO e Write Blockers]]
> 5. **Endianness**: `40 06 00 00` em *little-endian* inverte-se para `0x00000640` $= 6 \times 256 + 4 \times 16 = 1536 + 64 =$ **`1600`** em decimal. Refs.: [[Endianness e Ordem de Armazenamento]] · [[Sistemas de Numeração e Conversão entre Bases]]
> 6. **UTF-8 vs. UTF-16 e Base58**: `UTF-8` usa tamanho variável de **1 a 4 bytes** por carácter (compatível com ASCII nos 128 primeiros códigos); `UTF-16` usa **2 ou 4 bytes**. A **Base58** remove caracteres visualmente ambíguos (`0`, `O`, `I`, `l`) e símbolos (`+`, `/`) para evitar erros de transcrição humana. Refs.: [[Codificação de Caracteres - ASCII, Latin-1 e Unicode]] · [[Codificação Binário-para-Texto (Base16, Base64 e Base58)]]
> 7. **CHS $\to$ LBA**: $\text{LBA} = (10 \times 16 + 2) \times 63 + (15 - 1) = 162 \times 63 + 14 = 10206 + 14 =$ **`10220`**. O termo $(S - 1)$ existe porque cilindros ($C$) e cabeças ($H$) começam em `0`, mas os setores ($S$) começam em `1`. Ref.: [[Acesso a Discos (BIOS vs Direto) e Geometria de Discos Rígidos (CHS vs LBA)]]
> 8. **`HPA` vs. `DCO`**: `HPA` (*Host Protected Area*) reserva setores no fim do disco escondidos do SO pelo comando ATA `SET MAX ADDRESS`; `DCO` (*Device Configuration Overlay*) permite ao fabricante/utilizador ocultar capacidades e setores adicionais (inclusive mascarar a própria existência de HPA). Um `dd` normal só lê até ao limite reportado pelo controlador ao SO, ignorando os setores escondidos em HPA/DCO. Ref.: [[Interfaces de Disco - ATA (IDE-PATA-SATA) e Áreas Protegidas (HPA e DCO)]]
> 9. **Dissecação MBR [10%]**:
>    * **a)** `0x80` = partição **bootable / ativa**; `0x07` = tipo **NTFS / exFAT / HPFS**.
>    * **b)** LBA inicial (`00 08 00 00` LE $\to$ `0x00000800`) = **`2048`**; Total de setores (`00 20 00 00` LE $\to$ `0x00002000`) = **`8192`**; LBA final = $2048 + 8192 - 1 =$ **`10239`**; Tamanho = $8192 \times 512 = 4\,194\,304\text{ B} =$ **`4 MiB`**.
>    * **c)** Assinatura **`55 aa`** (`0xAA55` em *little-endian*).
>    * **d)** O **Windows** depende do byte de tipo na tabela MBR para montar a partição (a partição fica oculta/inacessível); o **Linux** ignora esse byte e consegue montar o sistema de ficheiros real.
>    * Ref.: [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]]
> 10. **File Type Identification**: Utiliza o **Apache Tika** para detetar o tipo real dos ficheiros pelas suas assinaturas internas e metadados. Não produz saída própria direta porque serve de base estrutural para módulos dependentes: **Extension Mismatch Detector** e **Keyword Search**. Ref.: [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]]
> 11. **Otimização Autopsy**: JVM do Autopsy entre `4 GB` e `8 GB`; JVM do **Solr** entre `1 GB` e **`2 GB` (nunca ultrapassar 2 GB)**; correr em **Linux** acelera (sem antivírus + menos processos), mas certas ferramentas como **OCR** não funcionam em Linux. Ref.: [[Introdução ao Autopsy, Arquitetura e Workflow de Caso]]
> 12. **BIOS**: Desligar fisicamente **todos os suportes de armazenamento** (`SSD`, `HDD`, cartões) antes de aceder à BIOS. Relógio da BIOS por omissão: **Windows** = hora local; **Linux e macOS** = **UTC**. Ref.: [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]]
> 13. **`$Recycle.Bin`**: `$Ixxxxxx.yyy` é o ficheiro de **índice** (guarda nome/caminho original e **data/hora de eliminação**); `$Rxxxxxx.yyy` contém o **conteúdo real** do ficheiro com a sua data/hora original. Ref.: [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]]
> 14. **Volume vs. Partição**: Uma **partição** é um caso particular de volume formado por setores **fisicamente consecutivos**. Um **volume** é uma coleção de setores vistos como consecutivos pelo SO, mas fisicamente podem ser não consecutivos ou residir em vários discos. Motivos: separar SO de dados, *dual boot*, *swap*/hibernação, superar limite do FS (ex.: FAT16), agregar espaço ou obter redundância. Ref.: [[Conceitos de Partições, Volumes, Endereçamento LBA e Análise de Volumes]]
> 15. **`GPT`**: O **Protective MBR** (`0xEE`) no setor `0` impede que SOs incompatíveis com GPT julguem o disco vazio e o formatem. A **Backup Area** situa-se nos **últimos setores do disco**. Ref.: [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]]
> 16. **BSD**: O **FreeBSD** usa `/dev/ad0` com ***slices*** (`s1`, `s2`... correspondentes a partições DOS) e permite aceder a partições DOS; o **OpenBSD/NetBSD** usam `/dev/wd0`, **não têm *slices*** e **ignoram a tabela DOS após o arranque**. Em ambos, `a` = root, `b` = swap, `c` = partição completa. Ref.: [[Partições GPT (GUID Partition Table) e Partições BSD (FreeBSD, OpenBSD e NetBSD)]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 2 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 3 - Exame AFD1 (Capítulos 1-7)]]

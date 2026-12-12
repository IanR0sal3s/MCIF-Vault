---
title: Simulado 2 - Exame AFD1 (Capítulos 1-7)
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
  - Simulado 2 AFD1
  - Prova Modelo 2 AFD1
fonte_aula: "Capítulos 1 a 7 de AFD1 (Estrutura: 15×6% + Q9 a 10% = 100%)"
atualizado: 2026-12-11
custom-width: 95
---

# Simulado 2 — Exame AFD1 (Capítulos 1 a 7)

**Duração sugerida**: 90–120 min · **Âmbito**: Capítulos 1 a 7 · **Foco da Q9 (10%)**: `ActiveTimeBias` (Autopsy) + `RAID-5`/`RAID-6`

> [!NOTE] Estrutura da Prova
> * **16 perguntas**: Perguntas **1–8** e **10–16** valem **6% cada** (`1,2 valores`); Pergunta **9** vale **10%** (`2,0 valores`). Total: **100%** (`20,0 valores`).
> * A **resolução detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

### Distribuição por Capítulo

| Cap. 1 | Cap. 2 | Cap. 3 | Cap. 4 | Cap. 5 | Cap. 6 | Cap. 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Q1, Q2 (12%) | Q3, Q4 (12%) | Q5, Q6 (12%) | Q7, Q8 (12%) | Q9a [5%], Q10, Q11 (17%) | Q12, Q13 (12%) | Q9b [5%], Q14, Q15, Q16 (23%) |

---

## Enunciado

1. **[6% · Cap. 1]** Compara a análise forense **Live** com a análise **Post-Mortem**, indicando um cenário em que a análise *live* é indispensável e o principal risco pericial que ela acarreta.

2. **[6% · Cap. 1]** Porque é que o algoritmo **MD5** já não deve ser usado isoladamente como garantia única de integridade criptográfica em perícias forenses, sendo recomendado combiná-lo com **SHA-256**?

3. **[6% · Cap. 2]** Compara o processo de arranque **BIOS/MBR** com **UEFI/GPT**, mencionando o papel da partição **`ESP`** e do **Secure Boot**.

4. **[6% · Cap. 2]** Indica a diferença funcional entre um **Live CD Linux forense** (ex.: `Paladin` / `DEFT`) e o **`WinFE`**, e explica porque não se deve arrancar o sistema operativo instalado no computador suspeito.

5. **[6% · Cap. 3]** Converte para valor decimal o número em vírgula flutuante **IEEE 754 (precisão simples, 32 bits)** representado em hexadecimal (big-endian) por:
   `0xC1480000`
   *(Apresenta explicitamente o bit de sinal, o expoente sem bias e a mantissa.)*

6. **[6% · Cap. 3]** Explica a diferença entre a época temporal **UNIX Epoch** e o **Windows FILETIME** (data de origem e granularidade/unidade de tempo).

7. **[6% · Cap. 4]** Explica o que são ***Wear Leveling*** e ***Garbage Collection*** num **SSD (memória NAND)** e porque representam uma ameaça grave à preservação forense **mesmo quando o SSD está ligado a um *write blocker* de hardware**.

8. **[6% · Cap. 4]** Qual a diferença arquitetural principal entre uma **Pen USB** comum e um **SSD** ao nível do processamento interno?

9. **[10% · Cap. 5 + Cap. 7 — Questão Prática Integradora]** Estás a iniciar a perícia de um servidor comprometido e de uma estação Windows associada:
   * **a) [5%]** Ao extrair o hive `SYSTEM` da estação Windows com o `FTK Imager` e analisá-lo no `RegistryReport`, encontras `ActiveTimeBias = 360` minutos (`Central Standard Time`). Se um registo local marca `14:30`, qual é a hora **UTC** correspondente (usando a fórmula oficial de AFD1)? Qual o fuso horário (`UTC±X`) a configurar no **Autopsy** antes de iniciar os *Ingest Modules* e o que acontece se o omitires?
   * **b) [5%]** O servidor possui **5 discos de `2 TB`** configurados em RAID. Calcula a **capacidade útil** e a **tolerância a falhas** para **`RAID-5`** e para **`RAID-6`**. Indica ainda qual dos dois é suportado pelo **Windows `LDM`** vs. **Linux `LVM`** e qual é a estratégia de aquisição mais simples (nível lógico vs. disco a disco).

10. **[6% · Cap. 5]** No **Autopsy**, explica a diferença entre os três tipos de *hash sets* no módulo **Hash Lookup** (*Known bad*, *Known good* e *Known*) e indica dois repositórios de referência mencionados nas aulas.

11. **[6% · Cap. 5]** Qual é a principal armadilha das listas predefinidas do módulo **Keyword Search** no Autopsy? E que opção obrigatória tem de estar ativa para que o **PhotoRec Carver** recupere ficheiros apagados?

12. **[6% · Cap. 6]** Distingue os três subdiretórios de **`AppData`** no Windows (`Local`, `LocalLow` e `Roaming`), dando um exemplo de conteúdo típico para cada um.

13. **[6% · Cap. 6]** Das **5 chaves raiz** do Windows Registry (`HKLM`, `HKU`, `HKCR`, `HKCU`, `HKCC`), quais são armazenamento primário e quais são meros **aliases** (indicando para onde apontam)?

14. **[6% · Cap. 7]** Explica o problema forense associado a **múltiplas partições estendidas** em discos `DOS/MBR` e indica que ferramenta de *The Sleuth Kit* foi usada nas aulas para inspecionar `ext-part-test-2.dd`.

15. **[6% · Cap. 7]** Qual é a armadilha forense típica na análise de **discos óticos `CD-R` multisessão** e como se acede a sessões anteriores em **macOS**, **Linux** e **Windows**?

16. **[6% · Cap. 7]** Descreve as **3 fases** (e respetivos comandos `lvm2`) para configurar volumes lógicos em **Linux `LVM`**, e indica o comando para expandir um volume lógico existente.

---

## Correção e Notas de Referência

> [!success]- Ver Resolução Completa
> 1. **Live vs. Post-Mortem**: A análise *live* ocorre com o sistema ligado (indispensável perante **cifragem de disco ativa**, malware em RAM ou servidores críticos que não podem parar). Risco principal: qualquer comando executado **altera o estado do sistema** (RAM, ficheiros temporários, *timestamps*), violando a imutabilidade absoluta (deve ser documentado e justificado). Ref.: [[Investigação Forense Digital - Análise Live vs Post-Mortem]]
> 2. **MD5 vs. SHA-256**: O `MD5` é vulnerável a **colisões** (dois ficheiros diferentes podem gerar o mesmo hash MD5), comprometendo a garantia contra falsificação deliberada; o `SHA-256` oferece resistência muito superior a colisões (usando-se frequentemente ambos para compatibilidade com *hash sets* legados em MD5 e prova robusta em SHA-256). Ref.: [[Funções de Hash Criptográficas e Integridade (MD5, SHA-1, SHA-2 e SHA-3)]]
> 3. **BIOS/MBR vs. UEFI/GPT**: A BIOS tradicional executa código de 16 bits e lê o setor `0` (`MBR`, limite 4 primárias / 2 TiB). O `UEFI` trabalha nativamente com `GPT` (64-bit LBA, até 128 partições), carrega executáveis `.efi` a partir da **ESP (*EFI System Partition*)** em `FAT32`, e suporta **Secure Boot** (verifica assinaturas digitais do *bootloader* e kernel contra chaves de confiança no firmware). Refs.: [[Arranque Forense e Processo de Boot (BIOS e Código Máquina)]] · [[Processo de Arranque UEFI, Secure Boot e Fluxo do Windows]]
> 4. **Live CD Linux vs. WinFE**: Ambos permitem arrancar a máquina sem montar/alterar o disco local; o Live CD Linux (`Paladin`/`DEFT`) corre um ambiente Linux forense em modo *read-only*, enquanto o `WinFE` (*Windows Forensic Environment*) é um ambiente leve baseado em Windows PE modificado para não montar automaticamente discos em modo de escrita, útil quando o perito prefere ferramentas Windows (ex.: `FTK Imager`). Nunca arrancar o SO suspeito porque o arranque modifica centenas de ficheiros, *logs*, Registry e *timestamps*. Ref.: [[Dispositivos de Arranque Forense - Disquetes DOS, Live CDs Linux, WinFE e USB]]
> 5. **IEEE 754 (`0xC1480000`)**:
>    * Binário: `1 10000010 10010000000000000000000`
>    * **Sinal**: $S = 1$ (negativo)
>    * **Expoente**: $E = \texttt{10000010}_2 = 130 \Rightarrow e = 130 - 127 = 3$
>    * **Mantissa**: $1 + 2^{-1} + 2^{-4} = 1 + 0{,}5 + 0{,}0625 = 1{,}5625$
>    * **Valor**: $-1{,}5625 \times 2^3 =$ **`-12,5`**.
>    * Ref.: [[Números em Vírgula Flutuante (IEEE 754)]]
> 6. **UNIX Epoch vs. Windows FILETIME**: **UNIX Epoch** conta segundos (ou milissegundos/microssegundos em variantes) desde `1970-01-01 00:00:00 UTC`; **Windows FILETIME** é um inteiro de 64 bits que conta intervalos de **100 nanossegundos** ($10^{-7}\text{ s}$) desde `1601-01-01 00:00:00 UTC`. Ref.: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]
> 7. **SSD (*Wear Leveling* e *Garbage Collection*)**: *Wear Leveling* redistribui escritas pelas células NAND para equilibrar desgaste; *Garbage Collection* apaga blocos marcados como livres/inválidos em segundo plano (junto com `TRIM`). Como são executados autonomamente pelo **controlador interno do SSD** assim que recebe alimentação elétrica, podem **destruir irreversivelmente dados apagados** mesmo com um *write blocker* de hardware ligado. Ref.: [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]]
> 8. **Pen USB vs. SSD**: Uma Pen USB depende da **CPU do computador** para gerir operações básicas, enquanto um **SSD** possui um **processador/controlador próprio** (além de cache DRAM) que executa algoritmos complexos autonomamente. Ref.: [[Arquitetura SSD vs Pen USB, Conetores M.2, PCIe e Apple SSD]]
> 9. **Questão Integradora [10%]**:
>    * **a)** Fórmula: $\text{UTC} = \text{Hora Local} + \text{ActiveTimeBias} = 14:30 + 360\text{ min} (6\text{h}) =$ **`20:30 UTC`**. Fuso a configurar no Autopsy: **`UTC-6`** (*Central Standard Time*). Omitir ou errar o fuso horário distorce todos os *timestamps* locais na *Timeline* e correlação de eventos. Ref.: [[Introdução ao Autopsy, Arquitetura e Workflow de Caso]]
>    * **b)** Com 5 discos de `2 TB`:
>      * **`RAID-5`**: capacidade útil $= (5 - 1) \times 2 =$ **`8 TB`**, tolera **1 disco** em falha; suportado por Windows `LDM` e Linux `LVM`.
>      * **`RAID-6`**: capacidade útil $= (5 - 2) \times 2 =$ **`6 TB`**, tolera **2 discos** em falha simultânea; suportado por **Linux `LVM`** (não por Windows `LDM`, que só suporta `0, 1, 5`).
>      * **Aquisição**: É mais simples adquirir a **nível lógico** (como um único disco), evitando reconstrução posterior do array.
>      * Ref.: [[Agregação de Volumes - Níveis de RAID (Hardware vs Software)]]
> 10. **Hash Lookup**: *Known bad* = ficheiros maliciosos/ilícitos que **devem ser validados**; *Known good* = ficheiros benignos conhecidos que **podem ser ignorados**; *Known* = ficheiros cuja relevância depende do **contexto**. Repositórios: **NSRL (NIST)** e **VirusShare**. Ref.: [[Ingest Modules - Triagem, Hashes, Tipos de Ficheiro e EXIF]]
> 11. **Keyword Search & PhotoRec**: As listas predefinidas (URLs, IPs, telefones, e-mails) geram uma **enorme quantidade de falsos positivos**. O **PhotoRec Carver** exige a opção **“Process Unallocated Space”** explicitamente selecionada. Ref.: [[Ingest Modules - Extração, Pesquisa, Email, Carving e VMs]]
> 12. **`AppData`**: `Local` = dados específicos da máquina (caches, temporários, browsers, `Packages` Win 8/10); `LocalLow` = dados de **baixa integridade** (ex.: add-ons do IE); `Roaming` = dados independentes do PC que acompanham o perfil do utilizador na rede. Ref.: [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]]
> 13. **5 Chaves Raiz Registry**: Primárias = **`HKLM`** e **`HKU`**. Aliases: **`HKCR`** (`HKLM\Software\Classes`), **`HKCU`** (ramo do utilizador ativo em `HKU`) e **`HKCC`** (`HKLM\System\CurrentControlSet\Hardware Profiles\Current`). Ref.: [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]]
> 14. **Múltiplas Partições Estendidas**: Embora tecnicamente possível criar mais do que uma partição estendida na MBR, **poucas ferramentas forenses suportam** corretamente essa configuração (podendo omitir partições ou reportar setores divergentes). Ferramenta usada: **`mmls`** (*The Sleuth Kit*). Ref.: [[Partições DOS (MBR), Partições Estendidas e Código de Arranque]]
> 15. **`CD-R` Multisessão**: A maioria dos SOs mostra **apenas a última sessão criada**, ocultando dados de sessões anteriores. Acesso: **macOS (OS X)** vê todas nativamente; **Linux** permite montar manualmente sessões anteriores; **Windows** requer software específico como **`IsoBuster`**. Ref.: [[Partições Apple (APM) e Suportes Removíveis]]
> 16. **Linux `LVM`**: Fase 1 (Physical Volumes): `pvcreate`, `pvscan`, `pvdisplay`; Fase 2 (Volume Group): `vgcreate`, `vgdisplay`; Fase 3 (Logical Volume): `lvcreate`, `lvdisplay`. Expansão: **`lvextend`**. Ref.: [[Ferramentas de Análise de Volumes e Partições (disktype, fdisk, mmls e LVM)]]

---

## Navegação

* [[00 AFD1]] · [[Simulado 1 - Exame AFD1 (Capítulos 1-7)]] · [[Simulado 3 - Exame AFD1 (Capítulos 1-7)]]

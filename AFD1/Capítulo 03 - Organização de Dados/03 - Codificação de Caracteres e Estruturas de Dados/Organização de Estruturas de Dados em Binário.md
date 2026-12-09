---
title: Organização de Estruturas de Dados em Binário
tipo: analise
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 3
bloco: 3
relevancia_exame: 4
fonte_aula: MCIF – Digital Forensic Analysis 1 - Data Organization.pdf
tags:
  - afd1
  - forense
  - estruturas-dados
  - struct
  - hex-dump
  - endianness
aliases:
  - Data Structures Organization
  - Análise de Struct em Hexadecimal
atualizado: 2026-11-11
---

# Organização de Estruturas de Dados em Binário

Uma estrutura de dados funciona como mapa interpretativo dos bytes em disco ou memória, pois a definição de campos e tipos não é gravada no ficheiro, exigindo análise de offsets, padding e endianness.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Para poupar espaço e acelerar o acesso em memória, os compiladores gravam apenas os valores brutos da `struct` em posições sequenciais (alinhadas com *padding*), omitindo os nomes e tipos dos campos.
> * **Porque importa (Forense)**: Sem a definição da estrutura ou engenharia inversa, um *hex dump* é apenas uma massa opaca de bytes; cruzar *offsets* com a plausibilidade semântica dos valores revela tanto o layout como o *endianness* do sistema de origem.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Strings vs. Inteiros/Floats na mesma `struct`**: `char name[32]` (`4d 69 67 75...`) lê-se sempre da esquerda para a direita sem inversão; apenas campos numéricos multi-byte (`uint32_t`, `float`) sofrem inversão em Little-endian.
>   * **Prova do *endianness* pela plausibilidade**: interpretar `c9 76 9e 3f` como Big-endian dá um valor negativo absurdo (`-1 010 147,94`), ao passo que invertido para Little-endian (`0x3f9e76c9`) produz `1,238`.
>   * **Alinhamento (*padding*)**: o campo `char empty[8]` preenche a `struct` até 64 bytes (`0x40`), múltiplo de 16 bytes.

---

## Conceito de Estrutura de Dados

* Especifica a forma como os dados são posicionados em memória ou armazenamento.
* Funciona exatamente como um **mapa**.
* **A estrutura de dados em si não é gravada** no suporte — apenas os bytes brutos dos valores são armazenados sequencialmente.

---

## Caso de Estudo: `struct` em Linguagem C e Análise em Hexadecimal

### 1. Definição da Estrutura (64 Bytes)

```c
typedef struct {
    char name[32];         // 32 bytes (Offsets 0x00 a 0x1F)
    char postalcode[16];   // 16 bytes (Offsets 0x20 a 0x2F)
    uint32_t partner_num;  // 4 bytes  (Offsets 0x30 a 0x33)
    float quota;           // 4 bytes  (Offsets 0x34 a 0x37)
    char empty[8];         // 8 bytes to lineup the structure to multiples of 16 bytes (0x38 a 0x3F)
};                         // Total = 64 bytes (0x40 bytes)
```

### 2. Dados Registados em Hexadecimal (*Hex Dump*)

```text
0000000: 4d69 6775 656c 2046 7261 6465 0000 0000  Miguel Frade....
0000010: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000020: 3234 3131 2d39 3031 0000 0000 0000 0000  2411-901........
0000030: b300 0d00 c976 9e3f 0000 0000 0000 0000  .....v.?........
```

---

## Resolução e Mapeamento Campo a Campo

| Campo da `struct` | Offset Hexadecimal | Tamanho | Bytes Extraídos do *Hex Dump* | Interpretação |
| :--- | :---: | :---: | :--- | :--- |
| `char name[32]` | `0x00` – `0x1F` | 32 B | `4d 69 67 75 65 6c 20 46 72 61 64 65 00...` | String ASCII terminada em nulo: `"Miguel Frade"` |
| `char postalcode[16]` | `0x20` – `0x2F` | 16 B | `32 34 31 31 2d 39 30 31 00...` | String ASCII terminada em nulo: `"2411-901"` |
| `uint32_t partner_num` | `0x30` – `0x33` | 4 B | `b3 00 0d 00` | Inteiro sem sinal de 32 bits (depende do *endianness*) |
| `float quota` | `0x34` – `0x37` | 4 B | `c9 76 9e 3f` | Vírgula flutuante IEEE 754 de 32 bits (depende do *endianness*) |
| `char empty[8]` | `0x38` – `0x3F` | 8 B | `00 00 00 00 00 00 00 00` | *Padding* para alinhar a estrutura a múltiplos de 16 bytes |

### Questões de Análise Forense

1. **Qual é o número de sócio (`partner_num`) em hexadecimal?** É `0xb300 0d00` ou `0x000d 00b3`?
2. **Qual é o valor da quota (`quota`) em hexadecimal?** É `0xc976 9e3f` ou `0x3f9e 76c9`?
3. **Este sistema é *Little-endian* ou *Big-endian*?**

### Comparação das Duas Hipóteses de Endianness

* **Hipótese 1 — Se o sistema fosse *Big-endian***:
  * `partner_num`: `0xb3000d00` $= 3\,003\,124\,992_d$
  * `quota`: `0xc9769e3f` $= -1\,010\,147{,}94_d$ (valor negativo absurdo para uma quota de sócio)
* **Hipótese 2 — Se o sistema for *Little-endian*** (invertendo a ordem dos 4 bytes de cada campo numérico):
  * `partner_num`: `b3 00 0d 00` $\rightarrow$ **`0x000d00b3`** $= 852\,147_d$
  * `quota`: `c9 76 9e 3f` $\rightarrow$ **`0x3f9e76c9`** $= 1{,}238_d$

### Confirmação pelo Código-Fonte Original

```c
strcpy(partners[0].name, "Miguel Frade");
strcpy(partners[0].postalcode, "2411-901");
partners[0].partner_num=852147;
partners[0].quota=1.238;
```

* **Conclusão**: O sistema onde a estrutura foi gravada é **Little-endian**. Note-se que os arrays de caracteres (`name` e `postalcode`) mantêm sempre a ordem normal de leitura byte a byte (`4d 69...` = `'M'`, `'i'`, ...), enquanto os campos numéricos multi-byte (`uint32_t` e `float` de 4 bytes) têm os seus bytes invertidos em memória.

---

## Implicações Forenses

* **Engenharia Reversa de Formatos Proprietários**: Mesmo sem acesso ao código-fonte original, um perito forense consegue deduzir o *endianness* de um ficheiro binário observando a plausibilidade semântica dos valores descodificados (por exemplo, um número de sócio de 6 dígitos versus 3 mil milhões, ou uma quota positiva pequena `1,238` versus um número negativo na ordem do milhão).

---

## Além da aula

* **Exemplos Reais de Estruturas Binárias (`struct`) Analisadas em [[00 ASSI|ASSI]]**:
  * **Estrutura `SYSTEMTIME` (16 bytes)**: Definida na API Win32 como `typedef struct _SYSTEMTIME` com 8 campos `WORD` (2 bytes em Little-endian cada), estudada e descodificada manualmente em [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]].
  * **Estrutura Binária `Count` do UserAssist (72 bytes)**: Armazenada em `REG_BINARY` no Windows 7/10/11, mapeia por *offsets* fixos o *Session ID* (`0–3`), *Run Counter* (`4–7`), *Focus Count* (`8–11`), *Focus Time* (`12–15`), 44 bytes reservados (`16–59`), o timestamp `FILETIME64` (`60–67`) e 4 bytes de *padding* `0x00000000` (`68–71`) — ver [[Artefacto Forense UserAssist]].
  * **Cabeçalho `SHELL_LINK_HEADER` (76 bytes)**: Estrutura inicial dos [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário|atalhos LNK]] (`4C 00 00 00`, CLSID, flags, timestamps MAC e tamanho do alvo).
  * **Cabeçalho `IconCache.db` (16 bytes)**: Estrutura com tamanho do cabeçalho (`0x00`), assinatura `Win4` (`0x04`), versão (`0x08`) e *build* (`0x0C`) em [[Caches de Ícones e Miniaturas (IconCache e Thumbcache)]].
  * **Estruturas com Campos de Tamanho Variável (`TabState`)**: Ao contrário das `struct` C com *offsets* estáticos e *padding*, os ficheiros `.bin` do [[Artefacto Forense do Bloco de Notas (Notepad Windows 11)]] utilizam inteiros comprimidos em [[Codificação uLEB128 em Estruturas de Dados do Windows|uLEB128]], onde os *offsets* seguintes se deslocam dinamicamente consoante o tamanho do caminho e do texto.

---

## Perguntas de revisão

1. **Porque é que os nomes e os tipos dos campos de uma `struct` em C não surgem gravados no ficheiro binário?**

> [!success]- Ver Resposta
> Porque a definição da estrutura funciona apenas como um **mapa interpretativo** em tempo de compilação: em memória e em disco são armazenados apenas os bytes brutos dos valores em sequência nos respetivos *offsets*.

2. **Porque é que na análise do *hex dump* as strings `"Miguel Frade"` e `"2411-901"` se leem da esquerda para a direita sem inversão, mas os campos `partner_num` e `quota` têm os bytes invertidos?**

> [!success]- Ver Resposta
> Porque `name` e `postalcode` são arrays de caracteres (`char`, 1 byte por elemento em ASCII), lidos sequencialmente byte a byte sem dependência de *endianness*. Já `partner_num` (`uint32_t`) e `quota` (`float`) são tipos numéricos multi-byte de 4 bytes, cujos bytes são invertidos em sistemas **Little-endian**.

3. **Qual é a finalidade do campo `char empty[8]` nos offsets `0x38` a `0x3F` da estrutura apresentada?**

> [!success]- Ver Resposta
> Serve como **alinhamento (*padding*)** de 8 bytes para ajustar o tamanho total da `struct` de 56 para **64 bytes (`0x40`)**, garantindo que a estrutura fica alinhada a múltiplos de 16 bytes.

4. **Como é que a análise dos bytes `b3 00 0d 00` (`partner_num`) e `c9 76 9e 3f` (`quota`) permite concluir o *endianness* do sistema mesmo sem conhecer o código-fonte?**

> [!success]- Ver Resposta
> Interpretando diretamente em Big-endian (`0xb3000d00` e `0xc9769e3f`), obtêm-se valores implausíveis para um registo de sócio: `3 003 124 992` e `-1 010 147,94`. Invertendo os 4 bytes de cada campo para **Little-endian**, obtêm-se **`0x000d00b3` (`852 147`)** e **`0x3f9e76c9` (`1,238`)**, valores semanticamente coerentes.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Codificação de Caracteres - ASCII, Latin-1 e Unicode]] | `mesmo bloco` |
| **Seguinte** | [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]] | `Comum/` · `muda para Bloco 04` |
| **Índice** | [[Capítulo 3 - Organização de Dados]] · [[00 AFD1]] | `Bloco 03` |

### Conceitos Relacionados

* [[Endianness e Ordem de Armazenamento]] · `Bloco 02`
* [[Números em Vírgula Flutuante (IEEE 754)]] · `Bloco 02`
* [[Camadas de Organização de Dados e Análise de Sistemas de Ficheiros]] · `Bloco 01`
* [[Artefacto Forense UserAssist]] · `ASSI · Cap. 1`
* [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário]] · `ASSI · Cap. 1`
* [[Caches de Ícones e Miniaturas (IconCache e Thumbcache)]] · `ASSI · Cap. 1`
* [[Artefacto Forense do Bloco de Notas (Notepad Windows 11)]] · `ASSI · Cap. 1`
* [[Codificação uLEB128 em Estruturas de Dados do Windows]] · `ASSI · Cap. 1`

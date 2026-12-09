---
title: Diretórios Forenses do Windows - Users, Recycle Bin e AppData
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 2
relevancia_exame: 5
fonte_aula: "06-reports-v2.pdf (slides 11–16)"
tags:
  - afd1
  - forense
  - windows
  - recycle-bin
  - sid
  - rid
  - appdata
  - users
aliases:
  - Recycle Bin Forensics
  - AppData Local LocalLow Roaming
  - Diretórios Windows AFD1
atualizado: 2026-12-09
---

# Diretórios Forenses do Windows — `Users`, `$Recycle.Bin` e `AppData`

Em sistemas Microsoft Windows, três estruturas de diretórios concentram grande parte da atividade do utilizador e das aplicações relevantes para um relatório forense: o perfil de utilizador (`Users`), a Reciclagem (`$Recycle.Bin`) e os dados de aplicações (`AppData`).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existem (Sistema)**: O Windows separa os ficheiros pessoais de cada utilizador, protege ficheiros eliminados temporariamente numa pasta oculta indexada por `SID` e isola dados de aplicações em `AppData` porque as aplicações não têm permissões para escrever diretamente nas pastas primárias do utilizador.
> * **Porque importam (Forense)**: Permitem atribuir ficheiros apagados a uma conta exata (via `SID`/`RID`), determinar a **data/hora de eliminação** e o **caminho original** (via `$Ixxxxxx.yyy`) e localizar *caches*, perfis de navegadores e dados de aplicações UWP (`Packages`).
> * **Pontos Críticos e Armadilhas para Exame**:
>   * No `$Recycle.Bin`, cada ficheiro apagado gera **dois ficheiros**: **`$Ixxxxxx.yyy`** (índice: nome/caminho original e data/hora de eliminação) e **`$Rxxxxxx.yyy`** (conteúdo real do ficheiro com a sua data/hora original).
>   * O **`RID`** do `Administrator` é **`500`** por omissão; se um `RID` presente em `$Recycle.Bin` **não existir no Registry**, isso indica que a conta de utilizador foi **eliminada**.

---

## 1. Diretório de Utilizadores (*Users Directory*)

* **Windows XP**: `C:\Documents and Settings`
* **Windows 7 e versões posteriores**: `C:\Users`
* Pastas habituais no interior do perfil (alguns nomes podem aparecer traduzidos consoante o idioma/localização configurada):
  * `Desktop`
  * `AppData` (ou `Application Data` no XP)
  * `Contacts`, `Favorites`, `Downloads`
  * `Documents`, `Pictures`, `Music`, `Videos`
  * `Virtual Machines`, etc.

---

## 2. Reciclagem (`C:\$Recycle.Bin`)

A partir do **Windows Vista** até às versões atuais, a Reciclagem reside em **`C:\$Recycle.Bin`** — um diretório especial, oculto e protegido pelo sistema operativo, onde são guardados ficheiros antes da eliminação definitiva.

### Estrutura por Utilizador (`SID` e `RID`)
Contém uma subpasta por cada utilizador identificada pelo respetivo **SID (*Security Identifier*)**, por exemplo:
`S-1-5-21-743533327-1274932866-229777416-1000`

Decomposição de um SID no Windows (começa sempre por `S-1-5-21`):

| Componente | Exemplo | Significado |
| :--- | :--- | :--- |
| **`S`** | `S` | Prefixo identificador de *SID* |
| **Versão** | `1` | Revisão/versão da estrutura SID |
| **Identifier Authority** | `5` | Autoridade identificadora (`NT Authority`) |
| **Domain Identifier** | `21-743533327-1274932866-229777416` | Identificador único do domínio/máquina |
| **RID (*Relative Identifier*)** | `1000` | Identificador relativo da conta de utilizador |

* **Correlação `RID` $\leftrightarrow$ Conta**: O `RID` pode ser emparelhado com o nome da conta no Registry em `HKLM\SAM\Domains\Account\Users` (chave **não acessível** através da vista normal do Registry num sistema *live*).
* O `RID` da conta **`Administrator`** é **`500`** por omissão.
* Se um `RID` encontrado em `$Recycle.Bin` estiver **ausente no Registry**, significa que a respetiva **conta foi apagada**.

### Pares de Ficheiros por Item Eliminado (`$I` e `$R`)
Dentro de `C:\$Recycle.Bin\<SID>\`, cada ficheiro enviado para a Reciclagem origina **2 ficheiros**:

| Ficheiro | Função | Conteúdo / Metadados |
| :--- | :--- | :--- |
| **`$Ixxxxxx.yyy`** | Ficheiro de índice (*Index*) | Nome e caminho original do ficheiro + **data e hora de eliminação** |
| **`$Rxxxxxx.yyy`** | Ficheiro de dados (*Recovery*) | **Conteúdo real** do ficheiro, preservando a sua data e hora originais |

* `xxxxxx`: sequência alfanumérica gerada aleatoriamente (idêntica no par `$I` / `$R`);
* `yyy`: extensão original do ficheiro.
* *Exemplo dos slides*: `$IDJ4D0k.exe` (índice) e `$RDJ4D0k.exe` (executável original).

---

## 3. Diretório `AppData`

O diretório **`AppData`** substitui o antigo `Application Data` do Windows XP e armazena dados gerados por aplicações (que não têm permissões de segurança para escrever diretamente nas pastas primárias do utilizador). Divide-se em **3 subdiretórios**:

| Subdiretório | Finalidade | Exemplos / Caminhos Citados nas Aulas |
| :--- | :--- | :--- |
| **`AppData\Local`** | Dados de aplicações específicos do utilizador e da máquina local (ex.: temporários, *cache*, perfis de browsers). | • IE: `C:\Users\<User>\AppData\Local\Microsoft\Windows`<br/>• Firefox: `C:\Users\<User>\AppData\Local\Mozilla\Firefox`<br/>• Chrome: `C:\Users\<User>\AppData\Local\Google\Chrome`<br/>• Windows 8 e 10 (apps modernas): `C:\Users\<User>\AppData\Local\Packages` |
| **`AppData\LocalLow`** | Semelhante a `Local`, mas destinado exclusivamente a dados de **baixa integridade (*low integrity*)**. | Add-ons do Internet Explorer (e outros processos em nível de integridade baixo). |
| **`AppData\Roaming`** | Dados específicos do utilizador **independentes do computador**, concebidos para acompanhar o perfil do utilizador (*roaming profile*) quando inicia sessão noutro computador da mesma rede. | Subpastas de diversas aplicações instaladas que sincronizam configurações do perfil. |

---

## Perguntas de revisão

1. **Que informação distingue o ficheiro `$Ixxxxxx.yyy` do ficheiro `$Rxxxxxx.yyy` dentro de `C:\$Recycle.Bin\<SID>\`?**

> [!success]- Ver Resposta
> O ficheiro **`$Ixxxxxx.yyy`** é um ficheiro de índice que guarda o nome/caminho original do ficheiro e a data/hora em que foi enviado para a Reciclagem; o ficheiro **`$Rxxxxxx.yyy`** contém o conteúdo real do ficheiro eliminado com a sua data/hora original.

2. **Qual a diferença fundamental entre `AppData\Local`, `AppData\LocalLow` e `AppData\Roaming`?**

> [!success]- Ver Resposta
> `AppData\Local` guarda dados específicos da máquina local (como caches e temporários, além de `Packages` no Windows 8/10); `AppData\LocalLow` é semelhante ao `Local` mas reservado a processos/dados de baixa integridade (*low integrity*, como add-ons do IE); `AppData\Roaming` guarda dados independentes do computador que acompanham o perfil do utilizador noutros equipamentos da mesma rede.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Diretrizes de Exame Físico, Computadores e Suportes de Armazenamento]] | `muda para Bloco 01` |
| **Seguinte** | [[Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)]] | `mesmo bloco` |
| **Índice** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Estrutura e Hives do Windows Registry]] · `ASSI · Cap. 1`
* [[Exercício Prático - Investigação do Caso Hacking (FTK Imager, RegistryReport e Autopsy)]] · `AFD1 · Cap. 5`

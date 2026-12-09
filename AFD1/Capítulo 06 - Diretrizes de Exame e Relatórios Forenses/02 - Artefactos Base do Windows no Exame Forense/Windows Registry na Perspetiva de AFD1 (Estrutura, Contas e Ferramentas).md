---
title: Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Análise Forense Digital I
sigla_uc: AFD1
capitulo: 6
bloco: 2
relevancia_exame: 3
fonte_aula: "06-reports-v2.pdf (slides 17–22)"
tags:
  - afd1
  - forense
  - windows
  - registry
  - hives
  - regedit
  - regripper
  - registryreport
aliases:
  - Windows Registry AFD1
  - Hives Windows 95 vs NT
atualizado: 2026-12-09
---

# Windows Registry na Perspetiva de AFD1 (Estrutura, Contas e Ferramentas)

O **Windows Registry** é a base de dados hierárquica central que armazena informação necessária para configurar o sistema para um ou mais utilizadores, aplicações e dispositivos de hardware, constituindo uma das fontes mais ricas de evidência digital em exames a sistemas Windows.

> [!NOTE] Articulação com `ASSI`
> Esta nota cobre estritamente a perspetiva e os detalhes lecionados no Módulo 6 de `AFD1`. Para aprofundamento sobre tipos de dados, redirecionamento WOW64 e artefactos específicos (`UserAssist`, `ShellBags`, `USBSTOR`, `MRU`), consultar [[Estrutura e Hives do Windows Registry]], [[Ferramentas de Análise e Extração do Registry]] e [[Cheat Sheet - Registry e Forense]] em [[00 ASSI|ASSI]].

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque importa (Forense)**: Centraliza evidência em três grandes dimensões — **Utilizador**, **Sistema** e **Aplicações** — incluindo fuso horário, último *shutdown*, proprietário registado, URLs digitados e associações de ficheiros.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Das 5 chaves raiz do Registry, apenas **`HKEY_LOCAL_MACHINE`** e **`HKEY_USERS`** representam armazenamento primário; **`HKCR`**, **`HKCU`** e **`HKCC`** são **aliases**.
>   * Mesmo um computador Windows com um único utilizador tem tipicamente **6 contas** (`Administrator`, `Default User`, `All Users`, `LocalService`, `NetworkService` + utilizador), cada uma com o seu `NTUSER.DAT`.
>   * O **`regedit`** nativo do Windows **oculta algumas entradas** do Registry (como `SAM`/`SECURITY`), não sendo adequado isoladamente para exame forense completo.

---

## 1. Layout Físico por Família de Windows

Existem dois grandes tipos históricos de Registry com localização física distinta:

### Windows 95 / 98 / 98SE / ME
* `<windir>/SYSTEM.DAT`
* `<windir>/USER.DAT`
* `<profiles>/<username>/USER.DAT` — zero ou mais ficheiros de utilizador.

### Windows NT / 2000 / XP / Vista / 7 / 8 / 10
* `<windir>/system32/config/SYSTEM`
* `<windir>/system32/config/SOFTWARE`
* `<windir>/system32/config/SECURITY`
* `<windir>/system32/config/SAM`
* `<windir>/system32/config/systemprofile/NTUSER.DAT`
* `<profiles>/<username>/NTUSER.DAT` — um ou mais ficheiros de utilizador.
* `<profiles>/<username>/<local appdata>/Microsoft/Windows/UsrClass.DAT` — ficheiro de classes do utilizador (*User's Class File*).

---

## 2. Três Grandes Categorias Forenses no Registry

1. **User Specific Information (*Informação específica do utilizador*)**:
   * Preferências do ambiente de trabalho (*Desktop Preferences*), URLs digitados (*Typed URLs*), contactos de *Messenger*, listas *Most Recently Used* (**MRU**) e palavras-passe.
2. **System Specific Information (*Informação específica do sistema*)**:
   * Definições de rede, fuso horário (*Time Zone*), proprietário registado (*Registered Owner*), data/hora do último encerramento (*Last Shutdown Date/Time*) e informação de hardware.
3. **Application Specific Information (*Informação específica de aplicações*)**:
   * Associações de ficheiros (*File Associations*), informação de registo de aplicações, etc.

---

## 3. Organização das 5 Chaves Raiz (*Root Keys*)

| Chave Raiz | Natureza / Armazenamento | Notas Forenses |
| :--- | :--- | :--- |
| **`HKEY_LOCAL_MACHINE` (`HKLM`)** | Subchaves `Software`, `System`, `Security`, `Sam` e `Hardware` (as 4 primeiras em ficheiros separados: `SOFTWARE`, `SYSTEM`, `SECURITY`, `SAM`). | De longe a chave **mais significativa** do Registry. |
| **`HKEY_USERS` (`HKU`)** | Armazenada num ficheiro **`NTUSER.DAT`** por utilizador. | Contém os perfis individuais de cada conta. |
| **`HKEY_CLASSES_ROOT` (`HKCR`)** | **Alias** para `HKLM\Software\Classes`. | Pode ser ignorada em análise *offline* por ser apenas um apontador. |
| **`HKEY_CURRENT_USER` (`HKCU`)** | **Alias** para o ramo de `HKEY_USERS` correspondente ao utilizador com sessão ativa. | Apenas relevante como atalho em análise *live*. |
| **`HKEY_CURRENT_CONFIG` (`HKCC`)** | **Alias** para o perfil de hardware atual em `HKLM\System\CurrentControlSet\Hardware Profiles\Current`. | Apontador para a configuração de hardware ativa. |

### Contas de Utilizador em Windows NT/2000/XP/Vista/7
* Requer obrigatoriamente pelo menos um utilizador: o **`Administrator`**.
* Mesmo um sistema de utilizador único possui tipicamente **6 contas de utilizador** (incluindo `Administrator`, `Default User`, `All Users`, `LocalService`, `NetworkService`), cada uma associada a um ficheiro **`NTUSER.DAT`**.

---

## 4. Ferramentas de Análise do Windows Registry (AFD1)

| Ferramenta | Características e Limitações |
| :--- | :--- |
| **`regedit`** | Incluído em todas as instalações Windows; **oculta algumas entradas** do Registry (ex.: chaves protegidas como `SAM`). |
| **Registry Browser** | Interface gráfica (*GUI*) agradável com estrutura semelhante ao `regedit`, mas **mostra todas as entradas**; inclui vista tipo *Device Manager* e boa ferramenta de geração de relatórios. |
| **`RegistryReport`** | GUI fácil de usar (requer algum conhecimento da estrutura do Registry); produz **relatórios detalhados** (usado no Lab 01 do Cap. 5). |
| **`RegRipper`** | Ferramenta poderosa de **linha de comandos**, excelente para **automatizar tarefas**; exige bom domínio da estrutura do Registry. |

---

## Perguntas de revisão

1. **Quais das 5 chaves raiz do Windows Registry são meros *aliases* e para onde apontam?**

> [!success]- Ver Resposta
> São aliases: **`HKEY_CLASSES_ROOT`** (aponta para `HKLM\Software\Classes`), **`HKEY_CURRENT_USER`** (aponta para o utilizador ativo em `HKEY_USERS`) e **`HKEY_CURRENT_CONFIG`** (aponta para `HKLM\System\CurrentControlSet\Hardware Profiles\Current`).

2. **Qual a diferença prática entre usar `regedit`, `Registry Browser`, `RegistryReport` e `RegRipper` numa análise forense?**

> [!success]- Ver Resposta
> O `regedit` é nativo mas oculta certas entradas; o `Registry Browser` exibe todas as entradas em GUI (incluindo vista tipo *Device Manager* e relatórios); o `RegistryReport` gera relatórios detalhados via GUI; o `RegRipper` opera em linha de comandos para automatização intensiva, exigindo maior conhecimento prévio da estrutura do Registry.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Diretórios Forenses do Windows - Users, Recycle Bin e AppData]] | `mesmo bloco` |
| **Seguinte** | [[Estrutura e Boas Práticas do Relatório Forense Pericial]] | `muda para Bloco 03` |
| **Índice** | [[Capítulo 6 - Diretrizes de Exame e Relatórios Forenses]] · [[00 AFD1]] | `Bloco 02` |

### Conceitos Relacionados

* [[Estrutura e Hives do Windows Registry]] · `ASSI · Cap. 1`
* [[Ferramentas de Análise e Extração do Registry]] · `ASSI · Cap. 1`
* [[Ferramentas de Triagem Forense no Windows Registry (RegistryReport, ForensicUserInfo e WRR)]] · `AFD1 · Cap. 2`

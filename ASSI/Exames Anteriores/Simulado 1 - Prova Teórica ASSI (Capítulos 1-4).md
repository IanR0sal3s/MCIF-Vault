---
title: Simulado 1 - Prova Teórica ASSI (Capítulos 1-4)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
tags:
  - assi
  - exame
  - simulado
  - revisao
aliases:
  - Simulado 1 ASSI
  - Prova Modelo 1 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-05
---

# Simulado 1 — Prova Escrita (sem consulta) — Enunciado Modelo A

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Selecione a resposta mais completa.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] Num sistema Windows 11, qual das seguintes afirmações sobre a *ShimCache* (*AppCompatCache*) é verdadeira?**
a) Prova inequivocamente que o executável foi executado e identifica o utilizador que o lançou
b) É armazenada no hive `NTUSER.DAT` de cada utilizador
c) Regista a presença/existência de executáveis no sistema, mas no Windows 10/11 não permite por si só provar execução efetiva
d) Nenhuma das outras

**2. [1 valor] No Windows, qual é o ficheiro de base de dados SQLite utilizado pelo serviço *Windows Activity Timeline*?**
a) `SRUDB.dat`
b) `ActivitiesCache.db`
c) `Windows.edb`
d) `Amcache.hve`

**3. [1 valor] Em análise forense do Windows Registry, a chave `USBSTOR` (no hive `SYSTEM`) permite obter informação sobre…**
a) Apenas o conteúdo dos ficheiros copiados para pens USB
b) Dispositivos de armazenamento USB ligados ao sistema (fabricante, modelo, número de série)
c) As palavras-passe armazenadas em dispositivos USB cifrados com BitLocker
d) Nenhuma das outras

**4. [1 valor] Qual das seguintes ferramentas da suite *Volume Shadow Copy Service* permite listar, redimensionar ou apagar *Shadow Copies* a partir da linha de comandos com privilégios de Administrador?**
a) `tasklist`
b) `psloglist`
c) `wevtutil`
d) `vssadmin`

**5. [1 valor] Considere a marca temporal `1733097600` encontrada num artefacto forense. Este valor…**
a) Deve muito provavelmente estar em formato Microsoft `FILETIME64`
b) Deve muito provavelmente estar em formato `ISO 8601`
c) Deve muito provavelmente estar em formato `UNIX Timestamp` (Epoch Time)
d) Nenhuma das outras

**6. [1 valor] Qual das seguintes afirmações sobre o *AmCache* (`Amcache.hve`) está correta?**
a) É um artefacto de compatibilidade de aplicações que guarda metadados de ficheiros/programas, incluindo o seu *hash* SHA-1
b) Substitui completamente o Windows Event Log no Windows 11
c) Guarda exclusivamente os ficheiros recentes abertos no Microsoft Word
d) Nenhuma das outras

**7. [1 valor] Através do utilitário `ent` do Linux calculou-se a entropia de um ficheiro `dados.bin`, obtendo-se: `Entropy = 7.991204 bits per byte`. Pode concluir-se que…**
a) O ficheiro é quase certamente um ficheiro de texto ASCII simples sem compressão
b) O ficheiro apresenta uma entropia muito baixa
c) O ficheiro apresenta elevada entropia, podendo tratar-se de um ficheiro cifrado ou compactado
d) Nenhuma das outras

**8. [1 valor] De acordo com as diretrizes modernas do NIST (*SP 800-63-4*) para criação e gestão de palavras-passe…**
a) Deve privilegiar-se o comprimento da palavra-passe e verificar contra listas de senhas comprometidas, evitando obrigar a trocas periódicas arbitrárias sem indício de fuga
b) Deve obrigar-se os utilizadores a alterar a palavra-passe a cada 30 dias e impor regras rígidas de composição com símbolos obrigatórios
c) As perguntas de segurança baseadas em dados biográficos são recomendadas como principal fator de recuperação
d) Todas as anteriores

**9. [1 valor] No contexto da cibersegurança, o que é o `bcrypt`?**
a) Um protocolo de autenticação multifator por SMS
b) Uma ferramenta de extração de strings em ficheiros binários
c) Um algoritmo de *hashing* lento (*key stretching*) concebido para armazenamento seguro de palavras-passe
d) Um sistema de ficheiros cifrado para discos SSD

**10. [1 valor] No contexto do padrão FIDO2 / Passkeys, qual é o papel do `WebAuthn`?**
a) É uma API web que permite aos browsers e sites autenticar utilizadores com criptografia de chave pública, sem envio de palavras-passe
b) É um protocolo de rede obsoleto usado para redirecionar chamadas e SMS (equivalente ao SS7)
c) É um algoritmo de compressão de logs `.evtx`
d) Nenhuma das outras

**11. [1 valor] Um atacante envia um email falsificado fazendo-se passar pelo CEO de uma empresa, instruindo o departamento financeiro a efetuar uma transferência bancária urgente. Este ataque designa-se por…**
a) *Quishing*
b) *SIM-Jacking*
c) *Wear Leveling*
d) *Business Email Compromise (BEC)*

**12. [1 valor] Considere a seguinte regra YARA:**
```yara
rule deteta_teste {
  strings:
    $a = "powershell" nocase
    $b = { 4D 5A 90 00 }
  condition:
    $b at 0 and $a
}
```
**Um ficheiro produz *match* nesta regra quando…**
a) Contém a string `"powershell"` (independentemente de maiúsculas/minúsculas) em qualquer posição **e** inicia-se pela sequência de bytes `4D 5A 90 00`
b) Contém apenas uma das duas strings, nunca ambas em simultâneo
c) Contém a string `"powershell"` exatamente em minúsculas no início do ficheiro
d) Nenhuma das outras

**13. [1 valor] Qual é a principal finalidade da ferramenta `bstrings` (de Eric Zimmerman)?**
a) Compilar regras YARA para execução mais rápida
b) Extrair strings ASCII e Unicode de ficheiros binários no Windows, com suporte a filtros e expressões regulares
c) Monitorizar a criação de processos em tempo real no formato EVTX
d) Gerir *Shadow Copies* em sistemas NTFS

**14. [1 valor] Num sistema Windows, qual a utilidade da ferramenta `Sysmon` (*Sysinternals*)?**
a) Substituir o *Windows Search* na indexação de documentos do utilizador
b) Cifrar os ficheiros `.evtx` para impedir a sua leitura em sistemas Linux
c) Nenhuma das outras
d) Registar telemetria avançada e detalhada em formato EVTX (como criação de processos com hashes e ligações de rede) para deteção de atividade maliciosa

**15. [1 valor] Para que servem ferramentas como o `Chainsaw` ou o `Hayabusa` em análise forense de logs Windows?**
a) Para apagar rapidamente logs antigos de modo a libertar espaço em disco
b) Para analisar grandes volumes de ficheiros `.evtx` de forma rápida, aplicando regras **SIGMA** na deteção de ameaças (*threat hunting*)
c) Para converter ficheiros de Prefetch em imagens de memória `.dmp`
d) Nenhuma das outras

**16. [1 valor] O que faz o comando `wevtutil epl Security C:\backup\sec.evtx` numa consola com privilégios de administrador?**
a) Apaga permanentemente o log `Security` sem criar cópia
b) Lista os processos ativos no sistema
c) Nenhuma das outras
d) Exporta o log `Security` para o ficheiro `C:\backup\sec.evtx`

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] Em investigações forenses no Windows 10/11, explique a diferença fundamental entre o que o artefacto *Prefetch* prova em comparação com a *ShimCache* (*AppCompatCache*), indicando ainda se algum deles permite identificar diretamente a conta de utilizador que executou o programa.**

**b) [2 valores] Numa aplicação web, porque é que as palavras-passe dos utilizadores não devem ser guardadas nem com cifragem reversível nem com um *hash* rápido (como SHA-256 simples), devendo antes utilizar um algoritmo lento (*key stretching*) acompanhado de um *salt* único por utilizador? Justifique convenientemente.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **c)** | **b)** | **b)** | **d)** | **c)** | **a)** | **c)** | **a)** | **c)** | **a)** | **d)** | **a)** | **b)** | **d)** | **b)** | **d)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **c)** — No W10/11 a ShimCache (`HKLM\SYSTEM`) regista existência/presença, mas a `InsertFlag` foi removida e não prova execução nem identifica utilizador. Ref.: [[Application Compatibility e ShimCache (AppCompatCache)]]
> 2. **b)** — `ActivitiesCache.db` (SQLite3). Ref.: [[Windows Activity Timeline - Arquitetura e Base SQLite]]
> 3. **b)** — `USBSTOR` regista marca, modelo e número de série de dispositivos USB ligados. Ref.: [[Artefactos Forenses de Dispositivos USB]]
> 4. **d)** — `vssadmin` gere Shadow Copies via CLI. Ref.: [[Gestão e Manipulação de VSS (CLI, PowerShell e Permissões)]]
> 5. **c)** — Inteiro de 10 dígitos (`173...`) = UNIX Timestamp. Ref.: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]
> 6. **a)** — `Amcache.hve` regista inventário de compatibilidade e *hash* SHA-1. Ref.: [[AmCache - Arquitetura, Hives e Evolução para SQLite]]
> 7. **c)** — ~`7.99 bits/byte` (próximo do máximo `8`) indica elevada entropia (compactado ou cifrado). Ref.: [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]
> 8. **a)** — NIST SP 800-63-4 privilegia comprimento, verificação contra listas comprometidas e elimina rotação periódica arbitrária. Ref.: [[Segurança de Passwords, Paradigma xkcd e Diretrizes NIST (2003 vs SP 800-63-4)]]
> 9. **c)** — `bcrypt` é algoritmo de *key stretching* para passwords. Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]] · [[Limite do bcrypt (Okta Bypass), Credential Stuffing e Caso FortiBleed]]
> 10. **a)** — `WebAuthn` é a API web do FIDO2 para autenticação por chave pública. Ref.: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]
> 11. **d)** — Fraude executiva por personificação via email = *Business Email Compromise (BEC)*. Ref.: [[Business Email Compromise (BEC) e Fraudes Executivas com Deepfake de Áudio e Vídeo]]
> 12. **a)** — `$b at 0` exige os bytes `4D 5A 90 00` no offset `0` e `$a` com `nocase` aceita `"powershell"` em qualquer capitalização. Ref.: [[YARA - Introdução, Estrutura de Regras, Metadados e Condições]] · [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]]
> 13. **b)** — `bstrings` extrai strings ASCII/Unicode no Windows com regex/filtros. Ref.: [[Eric Zimmerman bstrings - Parâmetros, Expressões Regulares e Exercícios]]
> 14. **d)** — `Sysmon` gera logs EVTX detalhados para monitorização/deteção de ameaças. Ref.: [[Monitorização Avançada com Sysmon (Sysinternals)]]
> 15. **b)** — `Chainsaw` e `Hayabusa` fazem *threat hunting* rápido sobre `.evtx` usando regras SIGMA. Ref.: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]
> 16. **d)** — `wevtutil epl` (*export-log*) exporta o log indicado para um ficheiro `.evtx`. Ref.: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) Prefetch vs. ShimCache**:
>   * **Prefetch** (`C:\Windows\Prefetch\*.pf`) **prova execução efetiva** de um binário (guarda contador de execuções e até as últimas 8 datas de arranque).
>   * **ShimCache** (`HKLM\SYSTEM\...\AppCompatCache`) no Windows 10/11 **apenas prova presença/existência** do executável no sistema (ou partilha/USB), **não provando execução**, pois a flag `InsertFlag` deixou de existir.
>   * **Identificação de utilizador**: **Nenhum dos dois** identifica diretamente o utilizador — ambos são artefactos globais de sistema (para atribuir a um utilizador é necessário cruzar com artefactos por utilizador/SID como `UserAssist`, `Jump Lists`, `BAM` ou `SRUM`).
>   * Refs.: [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]] · [[Application Compatibility e ShimCache (AppCompatCache)]] · [[Taxonomia dos Artefactos de Execução no Windows]]
> * **b) Armazenamento seguro de passwords**:
>   * **Porque não cifragem reversível**: Se a base de dados e a chave de decifragem forem comprometidas, todas as palavras-passe em texto claro são recuperadas de imediato.
>   * **Porque não um hash rápido (ex.: SHA-256 simples)**: GPUs modernas conseguem testar milhares de milhões de candidatos por segundo (força bruta/dicionário) e, sem *salt*, palavras-passe iguais produzem o mesmo *hash* (expondo reutilização e permitindo *rainbow tables*).
>   * **Papel do *salt* único + *key stretching*** (`Argon2`, `bcrypt`, `PBKDF2`): O ***salt* único** garante que passwords idênticas geram *hashes* distintos e inutiliza tabelas pré-calculadas; o ***key stretching*** (algoritmo computacionalmente lento/exigente em memória) atrasa drasticamente cada tentativa de *cracking* offline sem penalizar o login legítimo.
>   * Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 2 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Correção - Prova Teórica 2024.11.25 (Diurno)]]

---
title: Simulado 5 - Prova Teórica ASSI (Capítulos 1-4)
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
  - Simulado 5 ASSI
  - Prova Modelo 5 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-06
custom-width: 95
---

# Simulado 5 — Prova Escrita (sem consulta) — Enunciado Modelo E

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica — Revisão Integral com Rasteiras)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Leia cada opção com atenção — se não tiver certeza, lembre-se de que `X` vale `0.00` e errar desconta `-0.25`.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] Relativamente às aplicações modernas UWP (*Universal Windows Platform*) no Windows 10/11, qual das seguintes afirmações está correta?**
a) Executam sempre com privilégios irrestritos de `SYSTEM` para aceder diretamente a qualquer ficheiro do disco
b) Não geram quaisquer artefactos forenses locais, pois todos os seus dados residem exclusivamente na nuvem
c) Executam dentro de uma *sandbox* para isolamento e proteção do sistema, mantendo dados próprios na pasta `Packages` do perfil do utilizador
d) Substituíram completamente o *Windows Registry*, deixando o sistema sem ficheiros de *hive*

**2. [1 valor] No Windows 10/11, qual das seguintes afirmações sobre o serviço *Windows Search* (`WSearch`) e a ferramenta `SIDR` está totalmente correta?**
a) O `WSearch` encontra-se ativo por predefinição, mantém um índice em base de dados (`Windows.edb` / `Windows.db`) e pode ser analisado forensicamente com o `SIDR`
b) O `WSearch` está desativado por predefinição no Windows 11, sendo o `SIDR` utilizado para o ativar em modo de administrador
c) O `WSearch` guarda o índice no ficheiro `SRUDB.dat` e o `SIDR` serve para exportar chaves do *Windows Registry*
d) O `WSearch` indexa apenas ficheiros do sistema em `C:\Windows`, ignorando pastas de utilizadores e dispositivos externos

**3. [1 valor] No contexto da arquitetura do *Windows Registry*, qual das seguintes afirmações está correta?**
a) A chave `WOW6432Node` existe apenas em sistemas de 32 bits para permitir a execução de aplicações de 64 bits
b) O ficheiro `NTUSER.DAT` é um *hive* global partilhado por todas as contas locais na pasta `C:\Windows\System32\config`
c) A chave `HKEY_LOCAL_MACHINE\HARDWARE` é gravada permanentemente em disco no ficheiro `HARDWARE.DAT` a cada encerramento
d) A chave `WOW6432Node` existe em sistemas de 64 bits para redirecionar e dar suporte a aplicações de 32 bits

**4. [1 valor] Um analista encontra duas marcas temporais num sistema Windows 11: `A = 1735689600` e `B = 133801632000000000`. Qual é a classificação correta de `A` e `B`?**
a) `A` é `Microsoft FILETIME64` (desde 1601) e `B` é `UNIX Timestamp` (desde 1970)
b) `A` é `UNIX Timestamp` (segundos desde 1 de janeiro de 1970) e `B` é `Microsoft FILETIME64` (intervalos de 100 ns desde 1 de janeiro de 1601)
c) Ambos estão em formato `ISO 8601`, diferindo apenas no fuso horário UTC vs. GMT
d) `A` é `UNIX Timestamp` (desde 1904) e `B` é `Microsoft FILETIME64` (segundos desde 1970)

**5. [1 valor] Relativamente ao artefacto forense *Background Activity Moderator* (`BAM`) no Windows 10/11, qual das seguintes afirmações está correta?**
a) Reside no ficheiro `C:\Windows\Prefetch` e não permite associar execuções a qualquer utilizador
b) Regista exclusivamente ligações de rede externas, sendo armazenado na base de dados `ActivitiesCache.db`
c) Regista dados de execução de aplicações no *Windows Registry* (`HKLM\SYSTEM`), associando cada execução ao respetivo utilizador através do seu **SID**
d) Serve apenas para gerir a luminosidade do ecrã e os planos de energia de computadores portáteis

**6. [1 valor] Numa investigação forense, pretende-se provar que uma conta de utilizador específica abriu um documento que já foi eliminado do disco. Qual par de artefactos é mais adequado para atribuir diretamente essa ação ao utilizador?**
a) *Jump Lists* e ficheiros `.lnk` (*Shell Links*) no perfil do utilizador
b) `Prefetch` (`C:\Windows\Prefetch`) e `ShimCache` (`AppCompatCache`)
c) `USBSTOR` (`HKLM\SYSTEM`) e `Amcache.hve`
d) `Windows.edb` e `WOW6432Node`

**7. [1 valor] Qual das seguintes afirmações sobre o *Windows Activity Timeline* está correta?**
a) Utiliza uma base de dados **ESE** chamada `SRUDB.dat` localizada em `System32\sru`
b) Guarda exclusivamente os comandos digitados na consola `cmd.exe`
c) Está armazenado no hive `SAM` do *Windows Registry* e é inacessível a ferramentas forenses
d) Utiliza a base de dados **SQLite3** `ActivitiesCache.db` no perfil do utilizador, registando histórico de aplicações/ficheiros abertos e podendo preservar dados do *clipboard*

**8. [1 valor] Uma organização precisa de eliminar permanentemente dados confidenciais de dois tipos de discos: um HDD magnético antigo e um SSD NVMe moderno. Qual estratégia está correta?**
a) Aplicar *Degaussing* (campo magnético intenso) em ambos os discos, pois destrói eficazmente tanto pratos magnéticos como células NAND
b) Aplicar *Degaussing* ou *wiping* certificado no HDD, e utilizar `Secure Erase` / *Crypto Erase* do fabricante (ou destruição física) no SSD
c) Formatar rapidamente ambos os discos em NTFS pelo Windows Explorer, o que sobrescreve todas as áreas de *over-provisioning*
d) Utilizar `vssadmin delete shadows` em ambos os discos, garantindo eliminação definitiva de todos os setores

**9. [1 valor] Em vez de testar milhares de palavras-passe contra uma única conta (arriscando bloqueá-la), um atacante testa uma única palavra-passe muito comum (ex.: `Outono2026!`) contra 5000 contas diferentes da mesma empresa. Como se denomina este ataque?**
a) *Credential Stuffing*
b) *Business Email Compromise (BEC)*
c) *Password Spraying*
d) *Rainbow Table Attack*

**10. [1 valor] Porque é que as *Passkeys* (assentes no padrão **FIDO2 / WebAuthn**) oferecem uma proteção superior ao protocolo **TOTP** contra ataques de *phishing* em tempo real (*Adversary-in-the-Middle*)?**
a) Porque a assinatura criptográfica de chave pública está vinculada criptograficamente ao domínio legítimo (*origin*), impedindo que um site falso reencaminhe a autenticação
b) Porque as *Passkeys* enviam o código de 6 dígitos por SMS em vez de utilizar uma aplicação autenticadora no telemóvel
c) Porque as *Passkeys* exigem que o utilizador memorize e digite uma palavra-passe de pelo menos 64 carateres em cada login
d) Porque o protocolo TOTP não utiliza qualquer segredo partilhado nem sincronização temporal com o servidor

**11. [1 valor] Qual das seguintes afirmações descreve corretamente a diferença entre `KeeShare` e *Auto-Type* no gestor de palavras-passe `KeePassXC`?**
a) `KeeShare` serve para quebrar cofres cifrados por força bruta e *Auto-Type* serve para exportar chaves do Registry
b) Ambos servem exclusivamente para sincronizar palavras-passe na *cloud* pública da Microsoft
c) `KeeShare` limpa automaticamente a área de transferência após 10 segundos e *Auto-Type* partilha grupos de senhas entre equipas
d) `KeeShare` permite partilhar grupos de credenciais entre bases de dados `KeePassXC`, enquanto *Auto-Type* digita as credenciais diretamente sem passar pela área de transferência (mitigando *Copy-Paste Hijacking*)

**12. [1 valor] Um atacante convence o suporte técnico de uma operadora móvel a transferir o número de telemóvel da vítima para um novo cartão SIM em sua posse, passando a receber os códigos 2FA enviados por SMS. Este ataque designa-se por…**
a) *Quishing*
b) *SIM-Jacking* (*SIM Swapping*)
c) *Vishing*
d) *Evil Maid*

**13. [1 valor] Considere a seguinte regra YARA:**
```yara
rule deteta_dropper {
  strings:
    $mz = { 4D 5A }
    $a = "powershell" nocase
    $b = "certutil" nocase
  condition:
    $mz at 0 and filesize < 500KB and 1 of ($a, $b)
}
```
**Qual ficheiro produz *match* nesta regra?**
a) Um ficheiro de 800 KB começado por `4D 5A` que contém `"powershell"` e `"certutil"`
b) Um ficheiro de 100 KB que contém `"CERTUTIL"` mas cujos primeiros bytes são `25 50 44 46` (`%PDF`)
c) Um ficheiro de 200 KB começado por `4D 5A` que contém `"PowerShell"` (mesmo não contendo `"certutil"`)
d) Um ficheiro de 50 KB começado por `4D 5A` que não contém nem `"powershell"` nem `"certutil"`

**14. [1 valor] Relativamente ao mecanismo *Mark of the Web* (`MOTW`) e aos *Alternate Data Streams* (`ADS`) em NTFS, qual das seguintes afirmações está correta?**
a) O MOTW é registado na ADS `Zone.Identifier` (com `ZoneId=3` para a Zona Internet), mas ferramentas como `certutil` ou a extração por omissão com `7-Zip` podem contornar a sua criação/propagação
b) O MOTW é armazenado no hive `SYSTEM` do Registry e é propagado obrigatoriamente por todos os programas de descompressão, incluindo o `7-Zip`
c) O comando `dir /a` na consola `cmd.exe` é o método padrão para listar todas as ADS associadas aos ficheiros de uma diretoria
d) As ADS existem apenas em partições FAT32 e são automaticamente removidas quando um ficheiro é guardado em NTFS

**15. [1 valor] Qual das seguintes associações entre comando/ferramenta de análise de logs e a sua função está totalmente correta?**
a) `wevtutil epl Security C:\sec.evtx` — elimina permanentemente todos os eventos do log `Security` sem exportar cópia
b) `psloglist -i 4625 security` — converte um ficheiro `.evtx` offline em Linux para formato JSON
c) `EvtxECmd` — executa regras **SIGMA** diretamente sobre logs `.evtx` para gerar alertas de *threat hunting*
d) `evtx_dump` + `jq` — permite converter ficheiros `.evtx` binários para JSON em Linux e filtrar eventos/campos na linha de comandos

**16. [1 valor] Porque é que os dados gerados pelo *Windows Error Reporting* (`WER`) têm interesse tanto para programadores legítimos como para investigadores forenses?**
a) Porque o WER guarda exclusivamente o histórico de páginas web visitadas no navegador padrão
b) Porque, aquando de uma falha (*crash*), o WER recolhe metadados técnicos (módulo em falha, código de erro) e frequentemente *memory dumps* (`.dmp`), ajudando a corrigir *bugs* mas também podendo expor a presença e *payloads* de malware
c) Porque o WER substitui o *Windows Event Log* no registo de todos os logons bem-sucedidos (`4624`)
d) Porque o WER apaga automaticamente as *Shadow Copies* sempre que uma aplicação encerra inesperadamente

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] Explique porque é que a autenticação multifator baseada em SMS e mesmo a baseada em TOTP apresentam fragilidades perante atacantes modernos (apresentando um vetor de ataque concreto para cada uma), e justifique como as *Passkeys* (FIDO2 / WebAuthn) eliminam o risco de *phishing* em tempo real.**

**b) [2 valores] Numa investigação de incidente num sistema Windows, suspeita-se que um atacante descarregou um binário malicioso usando `certutil`, instalou um serviço persistente e tentou limpar o log `Security`. Explique: (1) qual o impacto de usar `certutil` face ao mecanismo *Mark of the Web* (MOTW), e (2) que *Event IDs* críticos e ferramentas de análise de logs (ex.: `Hayabusa`, `EvtxECmd` ou `Sysmon`) utilizaria para investigar o incidente.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **c)** | **a)** | **d)** | **b)** | **c)** | **a)** | **d)** | **b)** | **c)** | **a)** | **d)** | **b)** | **c)** | **a)** | **d)** | **b)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **c)** — Aplicações UWP executam em *sandbox* e guardam dados próprios em `%LOCALAPPDATA%\Packages\...`. Refs.: [[Aplicações UWP (Universal Windows Platform) - Visão Geral]] · [[UWP - Artefactos Forenses e Estrutura de Dados]]
> 2. **a)** — `WSearch` está ativo por predefinição, usa `Windows.edb`/`Windows.db` e é analisável com `SIDR`. Ref.: [[Windows Search]]
> 3. **d)** — `WOW6432Node` existe em sistemas 64 bits para suportar aplicações 32 bits. (`NTUSER.DAT` é por utilizador; `HARDWARE` é volátil em RAM). Refs.: [[Arquitetura 32 vs 64 bits no Registry e Executáveis (WOW6432Node)]] · [[Estrutura e Hives do Windows Registry]]
> 4. **b)** — 10 dígitos (`1735689600`) = `UNIX Timestamp` (segundos desde `1970-01-01`); 18 dígitos (`1338...`) = `Microsoft FILETIME64` (100 ns desde `1601-01-01`). Ref.: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]
> 5. **c)** — `BAM` regista execução no Registry (`HKLM\SYSTEM`) indexada pelo **SID** do utilizador. Ref.: [[Artefactos Forenses de Execução e Persistência no Registry]]
> 6. **a)** — *Jump Lists* e `.lnk` residem no perfil do utilizador e preservam evidência mesmo após eliminação do ficheiro; `Prefetch`, `ShimCache`, `USBSTOR` e `Amcache` são de sistema. Refs.: [[Jump Lists - Arquitetura, AppIDs e Carving]] · [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário]]
> 7. **d)** — *Windows Activity Timeline* usa SQLite3 (`ActivitiesCache.db`), registando atividades e podendo guardar *clipboard*. Refs.: [[Windows Activity Timeline - Arquitetura e Base SQLite]] · [[Recuperação de Clipboard e Sincronização na Timeline]]
> 8. **b)** — *Degaussing* só funciona em suportes magnéticos (HDDs/fitas), nunca em memória flash (SSDs), onde se usa `Secure Erase` / *Crypto Erase* ou destruição física. Refs.: [[Sanitização e Destruição de Discos Magnéticos (HDDs) - Wiping, Degaussing e Destruição Física]] · [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]]
> 9. **c)** — 1 password comum contra muitas contas = ***Password Spraying*** (evita *lockout*). (*Credential Stuffing* usa pares `email:password` vazados). Ref.: [[Limite do bcrypt (Okta Bypass), Credential Stuffing e Caso FortiBleed]]
> 10. **a)** — FIDO2/WebAuthn vincula criptograficamente a assinatura de chave pública ao domínio real (*origin*), derrotando *phishing* em tempo real (AitM). Ref.: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]
> 11. **d)** — `KeeShare` partilha grupos entre cofres `KeePassXC`; *Auto-Type* evita passar a password pelo *clipboard*. Ref.: [[Gestores de Passwords (Cloud vs KeePassXC), KeeShare e Copy-Paste Hijacking]]
> 12. **b)** — Transferir o número da vítima para o SIM do atacante junto da operadora = ***SIM-Jacking*** (*SIM Swapping*). Ref.: [[Falhas de Autenticação por SMS - Protocolo SS7, SIM-Jacking, Vishing e StingRay]]
> 13. **c)** — `200KB < 500KB`, começa por `4D 5A` (`at 0`) e contém pelo menos 1 de `($a, $b)` com `nocase` (`"PowerShell"`). Ref.: [[YARA - Introdução, Estrutura de Regras, Metadados e Condições]]
> 14. **a)** — MOTW reside na ADS `Zone.Identifier` (`ZoneId=3` = Internet) em NTFS; `certutil` não grava MOTW e `7-Zip` por omissão não a propaga. (`dir /r` lista ADS, não `dir /a`). Refs.: [[Mark of the Web (MOTW) e Zone.Identifier - Formato, Zonas URLZONE e Verbosidade dos Browsers]] · [[Exceções à MOTW (Ficheiros Compactados, 7-Zip, certutil LOLBin) e Microsoft Defender SmartScreen]]
> 15. **d)** — `evtx_dump` + `jq` converte `.evtx` para JSON e filtra em Linux. (`wevtutil epl` exporta; `psloglist` é Sysinternals Windows; `EvtxECmd` converte para CSV/JSON, não corre SIGMA). Refs.: [[Extração e Análise Offline de EVTX (evtx_dump, jq, FullEventLogView e EvtxECmd)]] · [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]
> 16. **b)** — WER recolhe metadados do *crash* e *memory dumps* (`.dmp`), úteis para depuração e para análise forense/exposição de malware. Ref.: [[Memory Dumps (.dmp) e Windows Error Reporting (WER)]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) SMS vs. TOTP vs. Passkeys (FIDO2)**:
>   * **SMS**: Vulnerável a ***SIM-Jacking*** (engenharia social na operadora), interceção via falhas do protocolo **SS7** e falsas antenas (*StingRay* / *SMS Blaster* com *downgrade* 2G).
>   * **TOTP**: Apesar de mais seguro que SMS, o código temporário pode ser capturado e reencaminhado em tempo real num ataque de ***phishing* *Adversary-in-the-Middle* (AitM)** (proxy falso entre a vítima e o site real).
>   * **Passkeys (FIDO2 / WebAuthn)**: Baseiam-se em criptografia de chave pública e vinculam a autenticação criptograficamente ao **domínio legítimo (*origin*)** verificado pelo browser — num site de *phishing* com domínio diferente, o autenticador recusa assinar o desafio, eliminando o *phishing* em tempo real.
>   * Refs.: [[Falhas de Autenticação por SMS - Protocolo SS7, SIM-Jacking, Vishing e StingRay]] · [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]
> * **b) `certutil` + MOTW e Investigação EVTX**:
>   * **Impacto do `certutil` no MOTW**: Ao contrário dos browsers, o utilitário CLI `certutil` (abusado como LOLBin) **não cria a ADS `Zone.Identifier` (MOTW)** no ficheiro descarregado; assim, o Windows trata o executável como local/confiável, contornando defesas como o **SmartScreen**.
>   * **Event IDs críticos**: **`7045`** (log `System` — instalação de novo serviço persistente) e **`1102`** (log `Security` — limpeza do registo de auditoria `Security`). *(Adicionalmente, `4688` em `Security` ou logs do `Sysmon` registam a criação do processo `certutil` com linha de comandos e hashes).*
>   * **Ferramentas**: **`EvtxECmd`** converte múltiplos `.evtx` em CSV/JSON para correlação temporal (ex.: no *Timeline Explorer*); **`Hayabusa`** (ou `Chainsaw`) aplica regras **SIGMA** em alta velocidade para detetar automaticamente comportamentos maliciosos; **`Sysmon`** fornece telemetria avançada em EVTX (processos, hashes e ligações de rede).
>   * Refs.: [[Exceções à MOTW (Ficheiros Compactados, 7-Zip, certutil LOLBin) e Microsoft Defender SmartScreen]] · [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]] · [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 4 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Simulado 6 - Prova Teórica ASSI (Capítulos 1-4)]]

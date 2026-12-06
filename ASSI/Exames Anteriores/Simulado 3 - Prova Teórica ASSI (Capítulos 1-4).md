---
title: Simulado 3 - Prova Teórica ASSI (Capítulos 1-4)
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
  - Simulado 3 ASSI
  - Prova Modelo 3 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-06
custom-width: 92
---

# Simulado 3 — Prova Escrita (sem consulta) — Enunciado Modelo C

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica — Foco Forense & Armadilhas)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Selecione a resposta mais completa.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] No contexto do arranque seguro de sistemas (*UEFI Secure Boot*), em que consistiu a vulnerabilidade `PKfail`?**
a) Na ausência de cifragem nos ficheiros `.pf` do Prefetch
b) Na utilização em produção, por vários fabricantes de *hardware*, de uma *Platform Key* (PK) de teste com a string `"DO NOT TRUST"` cuja chave privada vazou, permitindo contornar o Secure Boot
c) Numa falha do protocolo TOTP que permitia reutilizar códigos expirados
d) Nenhuma das outras

**2. [1 valor] No Windows, qual é a função legítima do serviço `BITS` (*Background Intelligent Transfer Service*) e porque é frequentemente abusado por atacantes?**
a) Gere exclusivamente a indexação de ficheiros locais, sendo abusado para apagar o `Windows.edb`
b) Permite transferir ficheiros em segundo plano de forma resiliente (usando largura de banda ociosa), sendo abusado via `bitsadmin` (LOLBin) para descarregar *payloads* e manter persistência
c) Substitui o `svchost.exe` na gestão de *drivers* de placa gráfica
d) Nenhuma das outras

**3. [1 valor] No Windows 11, relativamente ao artefacto forense do Bloco de Notas moderno (*Notepad*), qual das seguintes afirmações é verdadeira?**
a) O Notepad moderno nunca grava em disco o conteúdo de separadores não guardados pelo utilizador
b) Os dados dos separadores abertos (mesmo sem guardar manualmente) são persistidos em ficheiros binários na pasta `TabState` do perfil do utilizador, utilizando codificação `uLEB128` para comprimentos
c) Os textos do Notepad são guardados em texto simples no hive `SYSTEM` do Windows Registry
d) Nenhuma das outras

**4. [1 valor] Em investigação forense no Windows, qual é o principal valor probatório da `Thumbcache` (cache de miniaturas)?**
a) Permite recuperar miniaturas de imagens/documentos visualizados no Windows Explorer, comprovando que o ficheiro existiu no sistema (ou numa pen USB) mesmo após ter sido apagado
b) Guarda o registo completo de todas as ligações TCP/UDP estabelecidas pelo sistema
c) Contém os *hashes* SHA-256 de todos os executáveis lançados no arranque
d) Nenhuma das outras

**5. [1 valor] Num sistema Windows 11 com vários utilizadores locais, qual dos seguintes artefactos permite atribuir **diretamente** a execução de uma aplicação gráfica (GUI) a uma conta de utilizador específica?**
a) `Prefetch` (`C:\Windows\Prefetch`)
b) `ShimCache` (`HKLM\SYSTEM\...\AppCompatCache`)
c) `UserAssist` (`NTUSER.DAT`)
d) Todas as outras opções

**6. [1 valor] Que informação forense particularmente útil pode ser obtida através da análise dos ficheiros `.etl` (*Event Trace Log*) do serviço *Delivery Optimization* no Windows?**
a) As palavras-passe em texto claro guardadas no Microsoft Edge
b) O histórico de endereços IP externos (públicos) utilizados pela máquina ao longo do tempo
c) A lista de todas as regras YARA compiladas no sistema
d) Nenhuma das outras

**7. [1 valor] Qual é a finalidade da ferramenta `ValiDrive` na administração e auditoria de dispositivos USB?**
a) Cifrar partições de pens USB com algoritmo AES-256 (substituto do VeraCrypt)
b) Verificar se uma pen drive USB é fraudulenta (capacidade real inferior à anunciada pelo controlador manipulado), testando escritas e leituras aleatórias ao longo de todo o espaço declarado
c) Extrair a chave `USBSTOR` diretamente do hive `SYSTEM`
d) Nenhuma das outras

**8. [1 valor] Como atua um ataque do tipo *BadUSB* (ex.: *USB Rubber Ducky*)?**
a) Envia descargas elétricas de alta tensão para queimar a *motherboard* do computador alvo
b) Apresenta-se ao sistema operativo como um dispositivo de interface humana (teclado HID) e injeta automaticamente comandos maliciosos a alta velocidade
c) Apaga a tabela MFT através de um campo magnético intenso (*degaussing*)
d) Nenhuma das outras

**9. [1 valor] Qual é a conhecida limitação técnica do algoritmo `bcrypt` que esteve na origem de falhas críticas de autenticação (como o *Okta Bypass*)?**
a) Não suporta a utilização de *salt*
b) Gera sempre *hashes* idênticos para qualquer palavra-passe com menos de 8 carateres
c) Trunca silenciosamente a entrada após os primeiros **72 bytes**, ignorando os carateres seguintes
d) Nenhuma das outras

**10. [1 valor] Relativamente ao uso de *salt* no armazenamento seguro de palavras-passe numa base de dados, qual das seguintes afirmações está correta?**
a) O *salt* tem de ser mantido estritamente secreto e nunca pode ser guardado na mesma base de dados que o *hash*
b) Deve usar-se exatamente o mesmo *salt* global para todos os utilizadores para simplificar a validação
c) O *salt* não precisa de ser secreto (é guardado junto ao *hash*), mas deve ser único por utilizador para inutilizar *rainbow tables* e garantir que passwords iguais produzem *hashes* distintos
d) Nenhuma das outras

**11. [1 valor] Num ataque com uma estação *SMS Blaster* (falsa antena celular), como consegue o atacante enviar mensagens de *smishing* falsificadas diretamente para telemóveis nas proximidades?**
a) Explorando uma falha no serviço `WSearch` do telemóvel
b) Forçando um *downgrade* da ligação móvel da vítima para a rede **2G (GSM)** — que carece de autenticação mútua da estação base — para injetar SMS falsificados
c) Substituindo o ficheiro `hosts` do router Wi-Fi da vítima
d) Nenhuma das outras

**12. [1 valor] Considere a seguinte regra YARA:**
```yara
rule deteta_script_suspeito {
  strings:
    $s1 = "Invoke-Expression" ascii wide nocase
    $s2 = "DownloadString" ascii wide nocase
    $s3 = "FromBase64String" ascii wide nocase
  condition:
    2 of ($s*)
}
```
**Qual das seguintes afirmações sobre esta regra é verdadeira?**
a) O modificador `wide` permite detetar strings codificadas em UTF-16LE (2 bytes por caráter, típico no Windows) e a regra dispara se pelo menos **duas** das três strings estiverem presentes
b) A regra só dispara se **todas as três** strings aparecerem no início do ficheiro (offset `0`)
c) O modificador `wide` restringe a pesquisa apenas a ficheiros com tamanho superior a 10 MB
d) Nenhuma das outras

**13. [1 valor] O que é o `YARA-X` (invocado através do utilitário `yr`)?**
a) Uma versão obsoleta do YARA que funciona apenas em Windows XP
b) A reimplementação moderna do motor YARA em **Rust**, concebida para oferecer maior desempenho, segurança de memória e compatibilidade evolutiva com regras YARA
c) Um módulo do `wevtutil` exclusivo para ficheiros `.evtx`
d) Nenhuma das outras

**14. [1 valor] Num ficheiro descarregado da Internet através de um browser no Windows (sistema NTFS), que valor do campo `ZoneId` na ADS `Zone.Identifier` identifica a **Zona Internet**?**
a) `ZoneId=0`
b) `ZoneId=1`
c) `ZoneId=3`
d) `ZoneId=99`

**15. [1 valor] No log `System` do Windows Event Log, qual é o *Event ID* que regista a **instalação de um novo serviço** no sistema (muito monitorizado para detetar persistência ou movimento lateral com *PsExec*)?**
a) `1102`
b) `4625`
c) `7045`
d) `4624`

**16. [1 valor] No contexto de logs *ad-hoc* do Windows, para que servem ficheiros `.odl` / `.odlgz` e que ferramenta forense permite analisá-los?**
a) São logs do **OneDrive** (atividade de sincronização de ficheiros/pastas na nuvem), analisáveis com ferramentas como o `OneDriveExplorer`
b) São ficheiros de *Prefetch* exclusivos de discos SSD NVMe
c) São cópias de segurança automáticas do hive `SAM`
d) Nenhuma das outras

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] No armazenamento seguro de palavras-passe, explique a diferença entre *salt* e *pepper*, justificando porque é que o *salt* não precisa de ser secreto e quais os dois problemas concretos de segurança que resolve mesmo quando um atacante obtém uma cópia completa da base de dados.**

**b) [2 valores] Durante a investigação de um incidente num servidor Windows, suspeita-se que um atacante executou comandos ofuscados em PowerShell, instalou um serviço malicioso para persistência e tentou limpar o log `Security`. Indique dois *Event IDs* críticos que procuraria (e em que canal/log), e explique como ferramentas como `EvtxECmd` ou `Hayabusa` facilitam esta análise.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **b)** | **b)** | **b)** | **a)** | **c)** | **b)** | **b)** | **b)** | **c)** | **c)** | **b)** | **a)** | **b)** | **c)** | **c)** | **a)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **b)** — `PKfail` resultou do uso de chaves de teste `"DO NOT TRUST"` (com chave privada vazada) como *Platform Key* em dispositivos UEFI de múltiplos fabricantes. Ref.: [[PKfail - Vulnerabilidade do UEFI Secure Boot]]
> 2. **b)** — `BITS` transfere ficheiros em segundo plano e é frequentemente abusado (`bitsadmin`) como LOLBin para download/persistência. Ref.: [[Serviço BITS]]
> 3. **b)** — O Notepad do Windows 11 persiste separadores não guardados em `TabState` (`.bin`) usando inteiros de tamanho variável `uLEB128`. Refs.: [[Artefacto Forense do Bloco de Notas (Notepad Windows 11)]] · [[Codificação uLEB128 em Estruturas de Dados do Windows]]
> 4. **a)** — A `Thumbcache` preserva miniaturas de ficheiros visualizados no Explorer mesmo após eliminação ou remoção de USB. Ref.: [[Caches de Ícones e Miniaturas (IconCache e Thumbcache)]]
> 5. **c)** — `UserAssist` reside no `NTUSER.DAT` de cada utilizador. Tanto `Prefetch` como `ShimCache` são artefactos de sistema e não identificam o utilizador. Refs.: [[Artefacto Forense UserAssist]] · [[Taxonomia dos Artefactos de Execução no Windows]]
> 6. **b)** — Os logs `.etl` do *Delivery Optimization* registam endereços IP externos/públicos históricos da máquina. Ref.: [[Logs ETL e Caso de Estudo Delivery Optimization (IP Externo)]]
> 7. **b)** — `ValiDrive` deteta pens USB falsas validando escritas/leituras aleatórias ao longo de toda a capacidade declarada. Ref.: [[Pen Drives USB Falsas e Verificação com ValiDrive (Ficha 11)]]
> 8. **b)** — *BadUSB* / *Rubber Ducky* emula um teclado HID para injetar comandos rapidamente. (`USB-Killer` é que usa descargas elétricas). Ref.: [[Vetores de Ataque USB (BadUSB, Rubber Ducky, LNK, USB-Killer) e Defesas (GPO, Pad Jack, ESD Dogs)]]
> 9. **c)** — `bcrypt` trunca entradas após **72 bytes**, origem do *Okta Bypass*. Ref.: [[Limite do bcrypt (Okta Bypass), Credential Stuffing e Caso FortiBleed]]
> 10. **c)** — O *salt* é armazenado junto ao *hash* (não é secreto), sendo único por utilizador para derrotar *rainbow tables* e evitar hashes iguais para passwords idênticas. Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]
> 11. **b)** — *SMS Blasters* forçam *downgrade* para 2G (sem autenticação mútua da torre) para injetar SMS falsificados. Ref.: [[Smishing, Estações SMS Blaster (Downgrade 2G) e Quishing (Códigos QR)]]
> 12. **a)** — `wide` corresponde a UTF-16LE (2 bytes/caráter) e `2 of ($s*)` exige pelo menos 2 das 3 strings `$s1`, `$s2`, `$s3`. Ref.: [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]]
> 13. **b)** — `YARA-X` (`yr`) é a reimplementação moderna do YARA em Rust. Ref.: [[YARA-X (Reimplementação em Rust) e Ferramenta CLI yr]]
> 14. **c)** — `ZoneId=3` corresponde à Zona Internet (`0`=Local Machine, `1`=Intranet, `2`=Trusted Sites, `3`=Internet, `4`=Restricted). Ref.: [[Mark of the Web (MOTW) e Zone.Identifier - Formato, Zonas URLZONE e Verbosidade dos Browsers]]
> 15. **c)** — Event ID **`7045`** (`System`) = novo serviço instalado. (`1102` = limpeza do log Security; `4624`/`4625` = logon sucesso/falha). Ref.: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]
> 16. **a)** — Ficheiros `.odl`/`.odlgz` são logs de sincronização do OneDrive, analisados com `OneDriveExplorer`. Ref.: [[Análise Forense de Logs do OneDrive (ODL, SQLite e OneDriveExplorer)]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) *Salt* vs. *Pepper***:
>   * **Diferença**: O ***salt*** é um valor aleatório **único por utilizador**, guardado em texto claro na base de dados junto ao *hash*. O ***pepper*** é um segredo adicional (chave secreta) guardado **fora da base de dados** (ex.: no código/cofre de segredos/HSM do servidor), normalmente partilhado pela aplicação.
>   * **Porque o *salt* não precisa de ser secreto**: A sua segurança não depende do segredo, mas da **unicidade e aleatoriedade**.
>   * **Dois problemas resolvidos mesmo com roubo da BD**: (1) **Inutiliza *rainbow tables*** (tabelas pré-calculadas deixam de servir, obrigando a atacar cada hash separadamente); (2) **Garante que dois utilizadores com a mesma password produzem *hashes* diferentes**, impedindo o atacante de identificar reutilização de senhas ou quebrar várias contas de uma só vez.
>   * Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]
> * **b) Investigação EVTX (PowerShell, Serviços e Limpeza de Logs)**:
>   * **Event IDs e canais críticos** (dois ou mais):
>     * **`4104`** em `Microsoft-Windows-PowerShell/Operational` (*Script Block Logging* — regista o código PowerShell executado, inclusive após desofuscação).
>     * **`7045`** em `System` (instalação de novo serviço malicioso).
>     * **`1102`** em `Security` (registo de auditoria `Security` foi limpo).
>     * *(Outros válidos: `4688` criação de processo em `Security`, `104` limpeza de log em `System`, `4698` criação de tarefa agendada em `Security`.)*
>   * **Papel de `EvtxECmd` e `Hayabusa`**: O `EvtxECmd` converte rapidamente múltiplos ficheiros `.evtx` binários em formatos estruturados (CSV/JSON) fáceis de cruzar em *timelines* (ex.: no *Timeline Explorer*); o `Hayabusa` aplica milhares de regras **SIGMA** em alta velocidade sobre os `.evtx`, destacando automaticamente alertas priorizados por severidade (*threat hunting*).
>   * Refs.: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]] · [[Deteção Forense de PowerShell e Persistência (Task Scheduler) em EVTX]] · [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 2 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Simulado 4 - Prova Teórica ASSI (Capítulos 1-4)]]

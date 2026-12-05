---
title: Simulado 2 - Prova Teórica ASSI (Capítulos 1-4)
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
  - Simulado 2 ASSI
  - Prova Modelo 2 ASSI
fonte_aula: Padrão Provas Teóricas ASSI 2023-24 e 2024-25 (Capítulos 1 a 4)
atualizado: 2026-12-05
---

# Simulado 2 — Prova Escrita (sem consulta) — Enunciado Modelo B

**Duração sugerida**: 60 min · **Âmbito**: Capítulos 1 a 4 (1.ª Prova Teórica)

> [!NOTE] Regras da Prova (Réplica Oficial)
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla independentes. Certa: **`+1.00` valor**; Errada: **`-0.25` valor**; Não respondida (`X`): **`0.00` valores**. Selecione a resposta mais completa.
> * **Grupo II (4 valores)**: 2 alíneas de desenvolvimento curto (2 valores cada).
> * A **correção detalhada com links para as notas** encontra-se colapsada no final do documento para permitir resolver sem spoilers.

---

## Grupo I — Escolha Múltipla [16 valores]

**1. [1 valor] Num sistema Windows 11, qual das seguintes afirmações sobre os ficheiros `.lnk` (*Shell Links*) é verdadeira?**
a) São ficheiros de texto simples que guardam apenas o nome do ficheiro de destino
b) São artefactos associados à sessão do utilizador (ex.: `%APPDATA%\Microsoft\Windows\Recent\`) que preservam metadados como caminho de destino, *timestamps* e número de série do volume
c) São criados exclusivamente pelo serviço *Windows Search*
d) Nenhuma das outras

**2. [1 valor] Em que *hive* físico do Windows Registry são armazenadas as chaves `UserAssist` (codificadas em ROT13)?**
a) `SYSTEM`
b) `SAM`
c) `NTUSER.DAT`
d) `Amcache.hve`

**3. [1 valor] No Windows, qual das seguintes afirmações sobre o serviço *Windows Search* (`WSearch`) e a ferramenta `SIDR` está correta?**
a) `SIDR` permite exportar e analisar a lista de ficheiros indexados nas bases de dados do serviço `WSearch` (`Windows.edb` / `Windows.db`)
b) `WSearch` está desativado por omissão no Windows 10 e 11
c) `SIDR` serve para desativar o *Secure Boot* em máquinas UEFI
d) Nenhuma das outras

**4. [1 valor] Qual das seguintes afirmações sobre o `Prefetch` no Windows 10/11 está correta?**
a) Os ficheiros `.pf` localizam-se em `C:\Windows\Prefetch`
b) O número máximo suportado no Windows 10/11 é de `1024` ficheiros `.pf`
c) Pode ser analisado forensicamente com a ferramenta `PECmd`
d) Todas as outras opções

**5. [1 valor] No Windows Registry, o que representa o *hive* `USRCLASS.DAT`?**
a) Um ficheiro por utilizador onde residem, entre outros dados, os registos de `ShellBags` do Windows Explorer
b) O ficheiro global onde o Windows guarda os hashes das passwords das contas locais
c) O ficheiro binário de registo de eventos do sistema (substituto do `.evtx`)
d) Nenhuma das outras

**6. [1 valor] Qual é a principal diferença prática entre `assoc` e `ftype` numa consola `cmd.exe` do Windows?**
a) `assoc` lista os processos ativos e `ftype` termina processos pelo PID
b) `assoc` exporta chaves do Registry e `ftype` limpa registos de eventos
c) `assoc` associa uma extensão de ficheiro a um tipo lógico (`ProgID`), enquanto `ftype` define/mostra o comando executável associado a esse tipo lógico
d) Nenhuma das outras

**7. [1 valor] No contexto da engenharia social, o que designa o termo *Vishing*?**
a) *Phishing* através de códigos QR impressos ou digitais
b) *Phishing* realizado através de chamadas de voz / telefone
c) Substituição maliciosa do cartão SIM junto da operadora
d) Nenhuma das outras

**8. [1 valor] Relativamente ao protocolo `TOTP` (*Time-based One-Time Password*) usado em 2FA…**
a) O código muda periodicamente com base no tempo e num segredo partilhado entre servidor e aplicação cliente
b) Exige sincronização temporal entre o cliente e o servidor
c) É vulnerável a ataques de *phishing* em tempo real (*adversary-in-the-middle*), ao contrário das *Passkeys* (FIDO2)
d) Todas as outras opções

**9. [1 valor] Qual dos seguintes algoritmos NÃO é recomendado para armazenamento seguro de palavras-passe num servidor web?**
a) `Argon2`
b) `PBKDF2`
c) `MD5` simples sem *salt*
d) `bcrypt`

**10. [1 valor] Num ataque de *decommissioning* de discos magnéticos tradicionais (HDDs), o que é o *Degaussing*?**
a) A aplicação de um campo magnético intenso para destruir os dados gravados no disco magnético (tornando geralmente o disco inutilizável)
b) A formatação rápida do sistema de ficheiros NTFS através do Windows Explorer
c) A execução do comando `Secure Erase` exclusivo de discos SSD/NVMe
d) Nenhuma das outras

**11. [1 valor] Qual é a principal diferença entre os utilitários `yara` e `yarac`?**
a) `yara` apenas funciona em Linux e `yarac` apenas funciona em Windows
b) `yarac` compila regras YARA para um formato binário pré-compilado de modo a acelerar a sua execução posterior pelo `yara`
c) `yarac` gera automaticamente regras SIGMA a partir de logs `.evtx`
d) Nenhuma das outras

**12. [1 valor] Que utilitário de linha de comandos nativo em sistemas Unix/Linux permite extrair sequências de carateres imprimíveis presentes dentro de ficheiros binários?**
a) `ent`
b) `vssadmin`
c) `strings`
d) `schtasks`

**13. [1 valor] Num sistema Windows com auditoria ativa, qual é o *Event ID* do log `Security` que regista a **limpeza do próprio registo de auditoria** (forte indicador de tentativa de ocultação de rastos por um atacante)?**
a) `1102`
b) `4624`
c) `1001`
d) `7045`

**14. [1 valor] Qual das seguintes afirmações sobre a ferramenta `LOKI` (e a sua reimplementação `Loki-RS`) está correta?**
a) Serve apenas para visualizar ficheiros `.evtx` em formato gráfico
b) É um scanner de indicadores de comprometimento (IOCs) que combina regras YARA, hashes e expressões regulares para detetar ameaças no sistema
c) É um gestor de palavras-passe local de código aberto
d) Nenhuma das outras

**15. [1 valor] Num sistema com a suite *Sysinternals*, o que faz o comando `psloglist -i 4625 security`?**
a) Apaga todos os eventos com ID `4625` do log `security`
b) Cria uma tarefa agendada com o nome `security`
c) Nenhuma das outras
d) Lista todas as entradas do log `security` cujo *Event ID* seja `4625` (tentativas de logon falhadas)

**16. [1 valor] No contexto da análise de incidentes em Windows, o que são regras `SIGMA`?**
a) Regras de filtragem de pacotes TCP/UDP para firewalls perimetrais
b) Assinaturas binárias aplicadas exclusivamente a ficheiros executáveis PE
c) Nenhuma das outras
d) Regras escritas num formato genérico (YAML) para deteção de ameaças e comportamentos suspeitos em **logs**

---

## Grupo II — Desenvolvimento [4 valores]

**a) [2 valores] Porque é que apagar ficheiros, formatar o sistema de ficheiros ou mesmo sobrescrever ficheiros individuais não garante a eliminação definitiva de dados sensíveis num disco **SSD**, e qual é o procedimento recomendado para a sua sanitização segura? Justifique convenientemente.**

**b) [2 valores] Explique o que são os *Alternate Data Streams (ADS)* no sistema de ficheiros NTFS, qual a sua relação com o mecanismo *Mark of the Web (MOTW)* e dê um exemplo de como um atacante ou ferramenta (ex.: `7-Zip` ou `certutil`) pode contornar a proteção do MOTW.**

---

## Correção e Notas de Referência

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **b)** | **c)** | **a)** | **d)** | **a)** | **c)** | **b)** | **d)** | **c)** | **a)** | **b)** | **c)** | **a)** | **b)** | **d)** | **d)** |

> [!success]- Ver Correção Detalhada (Grupo I e Grupo II)
> **Grupo I**:
> 1. **b)** — Ficheiros `.lnk` são binários (`[MS-SHLLINK]`) no perfil do utilizador com caminho, timestamps e serial de volume. Ref.: [[Ficheiros LNK (Shell Links) - Metadados e Formato Binário]]
> 2. **c)** — `UserAssist` reside no `NTUSER.DAT` de cada utilizador. Ref.: [[Artefacto Forense UserAssist]]
> 3. **a)** — `SIDR` (*Search Index DB Reporter*) analisa/exporta dados do `WSearch`. Ref.: [[Windows Search]]
> 4. **d) Todas as outras opções** — `C:\Windows\Prefetch`, máx. `1024` (W10/11), analisado com `PECmd`. Refs.: [[Serviço Prefetch e SysMain - Arquitetura e Funcionamento]] · [[Análise Forense e Criação a Pedido do Prefetch]]
> 5. **a)** — `USRCLASS.DAT` é o hive de utilizador que guarda `ShellBags`. Ref.: [[Artefacto Forense ShellBags]] · [[Estrutura e Hives do Windows Registry]]
> 6. **c)** — `assoc` liga extensão → `ProgID`; `ftype` liga `ProgID` → executável. Ref.: [[Tipos de Dados e Associação de Ficheiros no Registry]]
> 7. **b)** — *Vishing* = *Voice Phishing*. Ref.: [[Falhas de Autenticação por SMS - Protocolo SS7, SIM-Jacking, Vishing e StingRay]]
> 8. **d) Todas as outras opções** — Segredo partilhado + tempo, sincronização temporal e vulnerável a *phishing* em tempo real (ao contrário de FIDO2/Passkeys). Ref.: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]
> 9. **c)** — `MD5` simples sem *salt* é criptograficamente quebrado e extremamente rápido (péssimo para passwords). Ref.: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]
> 10. **a)** — *Degaussing* usa um campo magnético intenso para apagar suportes magnéticos (HDDs/fitas). Ref.: [[Sanitização e Destruição de Discos Magnéticos (HDDs) - Wiping, Degaussing e Destruição Física]]
> 11. **b)** — `yarac` pré-compila regras YARA para acelerar execução. Ref.: [[Execução e Compilação no YARA (yara e yarac), Casos Reais (UPX, WannaCry) e LLMs]]
> 12. **c)** — `strings` extrai sequências imprimíveis de binários em Unix/Linux. Ref.: [[Conceito de Strings e Comando strings em Unix-Linux]]
> 13. **a)** — Event ID **`1102`** (`Security` log cleared). (`4624` = logon com sucesso, `7045` = novo serviço instalado). Ref.: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]
> 14. **b)** — `LOKI` / `Loki-RS` são scanners de IOCs baseados em YARA, hashes e regex. Refs.: [[Scanner de IOCs LOKI (Versão Python) - Métodos de Deteção e Configuração]] · [[Loki-RS (Versão Rust) - Compilação, Atualização e Parâmetros CLI]]
> 15. **d)** — `-i 4625` filtra eventos com Event ID `4625` (logon falhado) no log `security`. Ref.: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]
> 16. **d)** — Regras `SIGMA` descrevem deteção de ameaças em **logs** em formato YAML genérico. Ref.: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]
>
> **Grupo II — Tópicos de Resposta Modelo**:
> * **a) Sanitização de SSDs vs. HDDs**:
>   * **Porque falha o apagamento/sobrescrita tradicional em SSDs**: Os controladores SSD usam **FTL (*Flash Translation Layer*)**, ***wear leveling*** (que redistribui escritas por diferentes células NAND para equilibrar desgaste) e áreas de ***over-provisioning*** / blocos remapeados invisíveis ao sistema operativo. Assim, sobrescrever um ficheiro escreve geralmente noutros blocos físicos, deixando cópias residuais dos dados antigos na memória NAND.
>   * **Procedimento recomendado**: Utilizar o comando **`Secure Erase`** (ou *Crypto Erase* / sanitização NVMe/ATA) fornecido pelo fabricante do SSD — que instrui o controlador a limpar todas as células ou destruir a chave interna de cifragem — ou recorrer à **destruição física** certificada do suporte.
>   * Refs.: [[Arquitetura SSD e Memória NAND (Wear Leveling e Garbage Collection)]] · [[Decommissioning de Equipamentos, Destruição de Papel (P-1 a P-7) e Enquadramento Legal UE]]
> * **b) ADS e MOTW**:
>   * **ADS (*Alternate Data Streams*)**: Funcionalidade do sistema de ficheiros **NTFS** que permite associar fluxos de dados adicionais ocultos a um ficheiro (`ficheiro.txt:fluxo`) sem alterar o seu conteúdo principal nem o tamanho visível normal.
>   * **Relação com MOTW**: Quando um ficheiro é descarregado da Internet por um browser, o Windows cria automaticamente a ADS **`Zone.Identifier`** (tipicamente `ZoneId=3`, Zona Internet), sinalizando a origem externa para ativar defesas como o **SmartScreen** e a **Vista Protegida** do Office.
>   * **Exemplo de contorno**: Descompactar um arquivo `.zip`/`.7z` com o **`7-Zip`** (que por omissão não propaga a ADS `Zone.Identifier` para os ficheiros extraídos) ou descarregar o ficheiro via CLI com **`certutil` / `curl` / `wget`** (que não gravam a MOTW), fazendo o Windows tratar o ficheiro malicioso como local e confiável.
>   * Refs.: [[Alternate Data Streams (ADS) no NTFS - Arquitetura, Manipulação em CMD e PowerShell]] · [[Mark of the Web (MOTW) e Zone.Identifier - Formato, Zonas URLZONE e Verbosidade dos Browsers]] · [[Exceções à MOTW (Ficheiros Compactados, 7-Zip, certutil LOLBin) e Microsoft Defender SmartScreen]]

---

## Navegação

* [[00 ASSI]] · [[Simulado 1 - Prova Teórica ASSI (Capítulos 1-4)]] · [[Correção - Prova Teórica 2024.12.14 (Pós-Laboral)]]

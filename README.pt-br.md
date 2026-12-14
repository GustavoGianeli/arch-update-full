 <img src="https://flagcdn.com/16x12/us.png" alt="US">  [English (US)](README.md) | <img src="https://flagcdn.com/16x12/br.png" alt="BR">  [Português (BR)](README.pt-br.md)
---
***🛡️ Arch Update Full (Protocolo Sentinela)🔄*** **Versão 4.3**
<img width="1280" height="832" alt="arch-update-full-banner-preview" src="https://github.com/user-attachments/assets/8fe816a2-9500-491d-bec1-262f31123b9d" />
---

**Organizador avançado, leve e totalmente automatizado desenvolvido para o Arch Linux. Centraliza atualizações, otimizações de desempenho e auditorias de integridade do sistema..**

**Arch-Update-Full: O Protocolo de Elite para Gestão de Atualizações do Arch Linux. Sincronização inteligente de Pacman, AUR e Flatpaks e Snaps,  com auditoria de integridade em tempo real. Automação absoluta, incluído tudo que é preciso para atualização e manutenções de rotina( pacote órfãos e cache) mas ainda mantendo o controle nas suas mãos.**

---
**🚀 Arch Update Full — Release v4.3**

bugs fixes!

Destaques da nova versão do protocolo de automação:

* **Suporte Multilíngue Nativo e Automático (`PT-BR`, `EN-US`, `ES-ES`):**
  * Detecção automática do idioma do sistema operacional (`LC_ALL`, `LANGUAGE`, `LC_MESSAGES`, `LANG`, além de leitura direta de `locale.conf` no Sentinela), com fallback inteligente para inglês.
  * Fim das linhas duplicadas `[LANG: PT-BR]` / `[LANG: EN-US]` — agora o terminal exibe apenas o seu idioma de forma limpa.

* **Barras de Progresso em Tempo Real (Zero sensação de congelamento):**
  * **Otimização de Espelhos (Reflector):** barra ao vivo (`0%` a `100%`) acompanhando cada espelho testado, seguida do ranking com latência real em `ms` (via ICMP ping com fallback TCP via `curl`).
  * **Sincronização do Pacman:** acompanhamento em 4 etapas claras desde a verificação de trava até a conclusão.
  * **Auditoria de Integridade (`pacman -Qkk`):** barra de progresso fluida de `0%` a `100%` com contador `(atual/total)` e exibição em tempo real do pacote que está sendo verificado.

* **Transparência Total na Limpeza de Órfãos e Cache:**
  * **Pacotes Órfãos:** prévia detalhada antes da remoção usando `pacman -Rs --print`, separando os órfãos diretos das dependências que saem em cascata, com nome, versão e contagem total.
  * **Cache de Pacotes (`paccache`):** exibe o tamanho ocupado antes e depois da limpeza (`du -sh`) e lista exatamente quais pacotes antigos serão removidos.

* **Identidade Visual Renovada:**
  * Novo ícone oficial da v4.3 mais limpo e minimalista.
  * Caixas e separadores alinhados em Bash puro sem subshells desnecessários.

---

**💡 Observação para Atualizações**
**Após atualizar o pacote pelo AUR/pacman, execute o programa principal uma vez no terminal para que a migração automática do serviço Sentinela seja concluída ou abra o App desktop**

**​⚜️Módulo Sentinela (Notificações Inteligentes):**

Introdução do sistema visual de alertas dinâmicos com ícones exclusivos de faróis em três níveis:
( botão de notificação espera por 37 minutos antes de encerrar como ignorado pelo operado!)

**🔷 Farol Azul: Atualizações de rotina (baixo volume).**

**🔶 Farol Amarelo: Volume moderado de pacotes pendentes.**

**🔴 Farol Vermelho Refatorado:** O ícone do Farol Vermelho passa a ser acionado estritamente por acúmulo de pacotes (=+ 34  pacotes pendentes), garantindo uma hierarquia de alertas mais precisa e clara para o usuário.
( botão de notificação espera por 37 minutos antes de encerrar como ignorado pelo operado!)

**🐧 Novo Ícone Especial & Ajustes na Lógica do Farol** Novo Ícone Tux com Ferramentas: Adicionada uma notificação especial e exclusiva com o ícone do Tux segurando chave e engrenagem para sinalizar atualizações de Kernel e Drivers de Vídeo (GPU).

**⚡ Suporte Oficial ao Pikaur:**

Além do yay e paru, agora o script conta com integração completa e nativa para o helper pikaur, expandindo a compatibilidade para os usuários do AUR.

**🧱 Arquitetura Modular & Sentinela Isolado:**

* Desacoplamento de Módulos: O modo Sentinela foi separado do script principal e agora possui seu próprio binário dedicado (arch-update-full-sentinela), reduzindo drasticamente o tamanho do script interativo.

* Eliminação de Race Condition (Modo Corrida): Fim dos conflitos de execução entre a interface do usuário e as verificações automáticas em segundo plano.

* Operação Fantasma Otimizada: O Sentinela executa a cada 3 horas via systemd --user de forma 100% invisível e sem necessidade de sudo, emitindo notificações apenas quando houver atualizações pendentes.

* Mecanismo de Auto-Reparo (Self-Healing): O script principal agora identifica configurações antigas do systemd e atualiza automaticamente os arquivos de serviço e timer para o novo caminho na primeira execução pós-atualização.

**📰 Arch Linux News Integrado:**
Agora você pode ler a última notícias oficiais do Arch Linux diretamente pelo terminal dentro do arch-update-full, garantindo que você saiba de intervenções manuais antes de atualizar.

✅ **Certificação ShellCheck: Código 100% validado**. Zero erros de sintaxe e lógica, garantindo estabilidade máxima no Bash.

---
**📦 Instalação (AUR): O Arch Update Full está disponível no AUR. Esta é a forma recomendada de instalação para manter o software sempre atualizado.**
---

**👉  Link do pacote no AUR:https://aur.archlinux.org/packages/arch-update-full**

### 🚀 **Instalação Rápida (AUR Helpers)**
**Escolha o seu gerenciador do AUR de preferência para sincronizar e instalar o pacote automaticamente:**

 **➡ Instalação via Yay:** 
```bash
yay -S arch-update-full
```
 **➡ Instalação via Paru:**
```bash
paru -S arch-update-full
```
**➡ Instalação via Pikaur:**
```bash
pikaur -S arch-update-full
```

---
# **Arquitetura do Protocolo (Core Functions):**

**🛡️ Arch Update Full: Sentinel Protocol (v4.3)**

O arch-update-full evoluiu de um simples script para um ecossistema de manutenção autônomo. Agora, ele executa uma sequência rigorosa de 16 camadas de integridade e inteligência, garantindo que o seu Arch Linux esteja sempre na vanguarda da performance e segurança:

### 🚀 Camadas de Integridade e Inteligência 

1. **Modo Sentinela (Silent Interception)**: Implementação de monitoramento em segundo plano via Systemd User Timers. O sistema verifica atualizações silenciosamente **a cada 3 horas** e emite notificações nativas via libnotify apenas se houver novos pacotes disponíveis.

2. **Auto-Instalação Dinâmica:** O script possui lógica de autoconfiguração. Ao ser executado, ele valida sua própria persistência no sistema, garantindo que o serviço Sentinela esteja sempre ativo, independente do diretório de instalação.

3. **Mirror Optimization (Reflector):** Otimiza dinamicamente a *mirrorlist* para os 5 servidores HTTPS mais rápidos e sincronizados, maximizando a largura de banda de download.

4. **Integrity & Core Sync (Pacman):** Sincronização profunda dos repositórios oficiais e atualização dos pacotes vitais do sistema.

5. **AUR Intelligence Hub:** Detecção automática de *AUR Helpers*. Possui suporte nativo e inteligente para **Yay**,**PikAur** ou **Paru**, permitindo a escolha do motor de atualização em tempo real.

6. **Universal Sandbox Update:** Sincronização completa de aplicações isoladas via **Flatpak** e pacotes universais via **Snapd**, garantindo que nenhum setor do sistema fique desatualizado.

7. **Disk Integrity Reserve:** Auditoria de espaço em disco pré-atualização. Se o SSD estiver com menos de 5GB livres, o script executa uma limpeza de emergência ou aborta o processo para evitar a corrupção de dados.

8. **Auditoria de Núcleo (Kernel & Driver Check):** Varredura em tempo real nos logs do Pacman para detectar alterações críticas em drivers **Nvidia**, **AMD** **Kernel Linux**, **Mesa** ou **Systemd**.

9. **Purga de Órfãos & Cache:** Localização e remoção de dependências residuais (órfãos) e estabilização de cache mantendo os últimos 3 via `paccache` `paccache -r` `pacman -Sc`, preservando a vida útil do SSD.

10. **Sentinel Logs (FIFO Rotation):** Sistema de telemetria com logs rotativos. O script mantém apenas as últimas 13 sessões de atualização, garantindo histórico para depuração sem poluir o armazenamento.

11. **Protocolo de Notificação Universal:** Ao concluir a sequência de manutenção ou achar uma atualização (modo sentinela ghost), o script dispara um alerta para a interface desktop via `libnotify`. Isso garante que, em **qualquer interface, desktop environment (DE)** mesmo em outra área de trabalho ou focado em outros estudos, você receba a confirmação imediata de que o **Sentinel** finalizou a tarefa ou se alguma atualição foi detectada e que os logs foram gerados.

12.**Notificação Interativa (Modo Sentinela AGORA com ícones personalizados para notificar): O daemon em background agora dispara um alerta visual inteligente com um botão "Click to Launch App". Ao clicar, ele aciona o lançador .desktop nativo e abre o terminal automaticamente na sua frente.** 
    
13. **Sistema de Telemetria (Logs)**
O protocolo mantém dois fluxos de logs independentes:
**~/.logs_arch_update_full/:** Histórico completo das sessões manuais. (retenção de 13 versões)
**~/.logs_sentinel_check/:** Logs técnicos da ronda do sentinela (retenção de 3 versões).

14. **Validação ShellCheck (Certificação de Qualidade)** O Padrão: O código foi passado pelo crivo do ShellCheck e saiu com zero erros. Resultado: Isso garante que a sintaxe do Bash está impecável, as variáveis estão protegidas com aspas e não há riscos de falhas silenciosas por má formação de comandos. É um código blindado.

15.**Smart Connectivity Gatekeeper:** O teste de rede foi aprimorado. O protocolo agora faz um ping primário nos seus mirrors locais. Se não houver resposta, uma segunda tentativa direta no archlinux.org é feita antes de abortar a operação.

16.**Atualização do AUR Híbrida: O controle absoluto está nas suas mãos. Agora você pode escolher o modo de operação na hora de atualizar o AUR:**
**Automático: Executa a atualização rápida (--noconfirm).**
**Manual: Modo interativo onde você pode auditar os PKGBUILDs e confirmar as alterações passo a passo ([!] caso erro de digitação modo manual é executado por padrão).**

---
**Notificações Inteligentes**

<img width="533" height="205" alt="novanotificação" src="https://github.com/user-attachments/assets/4e157ec2-dc43-4a3d-bc49-8e90c52c39a5" />

<img width="438" height="156" alt="novanotificação2" src="https://github.com/user-attachments/assets/cfb32734-3294-4219-8e6d-3eec6d920ff3" />

---


---
**Alertas desktop em tempo real sobre a disponibilidade de novas atualizações e a confirmação imediata ao concluir o protocolo de manutenção.**

**Logica de uso dos ícones:**

<img width="1200" height="896" alt="novo funcionamento arch " src="https://github.com/user-attachments/assets/b5507f91-90db-4e78-a0d6-573961bdae8f" />

---
## **Interface e Visual :**
**CLI: Estética Neon Blue com logs detalhados e assinatura personalizada.**

**Menu: Integração nativa com os ambientes através do atalho customizado.**

 **⚡ Protocolo Sentinela em Ação:** 
---

<img width="1146" height="829" alt="1" src="https://github.com/user-attachments/assets/895ae4c0-060c-47ed-be71-980a3d3f5ed5" />
<img width="1146" height="829" alt="2" src="https://github.com/user-attachments/assets/6fe47665-d9ed-4885-9842-083bc552eadc" />
<img width="1146" height="829" alt="3" src="https://github.com/user-attachments/assets/e981e4af-52dd-4339-a5e0-38f4b8aed79a" />
<img width="1146" height="829" alt="4" src="https://github.com/user-attachments/assets/9160ff66-881e-44a0-a602-af167acc146a" />
<img width="1146" height="829" alt="5" src="https://github.com/user-attachments/assets/be114911-e034-4b47-b86f-c25b8174ca87" />
<img width="1146" height="829" alt="6" src="https://github.com/user-attachments/assets/0d4309f5-30a6-42e1-991e-5b68e0e31a8a" />
<img width="1146" height="829" alt="7" src="https://github.com/user-attachments/assets/18e624d1-fff5-487f-941b-0f9799411149" />
<img width="1146" height="829" alt="8" src="https://github.com/user-attachments/assets/fc84dd4b-2f23-448c-bd8e-142db5d8a532" />
<img width="1146" height="829" alt="9" src="https://github.com/user-attachments/assets/150157ec-3d9f-4a16-b133-1ed9bf7efa9e" />

https://github.com/user-attachments/assets/54a713fa-0475-4719-992b-6ab1d637a216

### **🚀 Menu do Sistema** 
---

<img width="1024" height="1024" alt="arch nova" src="https://github.com/user-attachments/assets/b0a2a8aa-84dc-4349-ac36-c0c29cbd7dc2" />

---
### **📁 Localização dos arquivos de Logs: /home/$USER/. (arquivo oculto) (~/.logs_arch_update_full/ & ~/.logs_sentinel_check/)**
---
<img width="325" height="180" alt="pasta de logs" src="https://github.com/user-attachments/assets/f62cefa6-c59f-4f41-9571-3389a2c1075c" />
<img width="2012" height="1288" alt="logs script completo" src="https://github.com/user-attachments/assets/23425720-bc8d-49be-ac76-51031f53ff46" />
<img width="2012" height="1288" alt="logs do sentinela" src="https://github.com/user-attachments/assets/6e383cce-85ad-4572-940f-4035da5808bd" />

---
**⚠️RECOMENDAMOS INSTALAR VIA PACOTE AUR⚠️** 

**...mas se prefirir fazer manualmente...**

**Como Instalar Manualmente:**
---

**➡ Para usar o script como um comando nativo e ter o atalho no seu menu de aplicativos, execute os seguinte comando:**
```bash
git clone https://aur.archlinux.org/arch-update-full.git
cd arch-update-full
makepkg -si
```
---

Created By: **Gustavo Gianeli(𝕿𝖍𝖊 S𝖊𝖛𝖊𝖓𝖙𝖍)**"

---

**🛡️ Developer Profile (Red Team Focus)**

**Foco do Projeto:** Automação Shell para Manutenção e Auditoria da Base Arch Linux.

**Autor:** Gustavo Gianeli (The Seventh)

**Educação:** Estudante de Ciência da Computação (entusiasta de Linux e fuçador)








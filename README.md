# NB-OS — Private Cloud & NAS OS Exclusivo

![Versão](https://img.shields.io/badge/NB--OS-v1.0.59-0ea5e9?style=for-the-badge)
![Kernel](https://img.shields.io/badge/Kernel-Linux%206.18.70%20LTS%20%2B%20OpenZFS-10b981?style=for-the-badge)
![ISO](https://img.shields.io/badge/ISO%20Híbrida-UEFI%20%2B%20BIOS%20(~638%20MB)-6366f1?style=for-the-badge)
![Android](https://img.shields.io/badge/Apps%20Android-Photos%20%26%20Audio%20Music-ec4899?style=for-the-badge)
![Licença](https://img.shields.io/badge/Licença-Gratuito%20(Freeware)-f59e0b?style=for-the-badge)

**NB-OS** é um sistema operacional de **Nuvem Privada e NAS exclusivo**, ultraleve, rápido e seguro — projetado como um **Appliance Imutável A/B** com **Kernel Linux 6.18.70 LTS**, **OpenZFS**, **WireGuard VPN Nativo**, **Cloudflare Tunnel**, **App Store com +700 aplicativos Docker** e **Super Apps Nativos para Android** (`NB-OS Photos` e `NB-OS Audio Music`).

> **Distribuição Oficial**: Este repositório distribui oficialmente a imagem ISO híbrida (`x86_64` UEFI + Legacy BIOS), os pacotes de atualização OTA atômica verificados por SHA-256 e os aplicativos oficiais para Android do **NB-OS** (software proprietário 100% gratuito para uso pessoal e comercial).

---

## Downloads Oficiais (`v1.0.59`)

[![Baixar NB-OS v1.0.59](https://img.shields.io/badge/Baixar%20NB--OS%20v1.0.59-ISO%20%2B%20Apps%20Android-0ea5e9?style=for-the-badge&logo=github)](https://github.com/naybinho/nb-os-releases/releases/latest)

| Arquivo na Release | Descrição |
| :--- | :--- |
| **`nbos-1.0.59-amd64.iso`** | Imagem híbrida única (~638 MB, UEFI + Legacy BIOS) pronta para gravar em pendrive USB ou montar em VM. |
| **`nbos-photos-android.apk`** | Super App oficial **NB-OS Photos** para Android 8.0+ (backup automático verificado por SHA-256, limpeza inteligente do celular, WhatsApp e auto-atualização). |
| **`nbos-audio-android.apk`** | Super App oficial **NB-OS Audio Music** para Android 8.0+ (player em 2º plano, Bluetooth/tela de bloqueio, modo offline, letras LRC, equalizador e rádios ao vivo). |
| **`nbos-appliance-ota-linux-amd64.tar.zst`** | Imagem OTA A/B SquashFS baixada automaticamente pelo botão **Atualizar Agora** dentro do NB-OS. |
| **`*.sha256`** | Assinaturas criptográficas SHA-256 para validação de integridade de todos os artefatos. |

---

## Todas as Funcionalidades do NB-OS

### 1. Appliance Imutável A/B + Kernel Linux `6.18.70 LTS` + Drivers de Vídeo
- **Raiz Somente-Leitura (SquashFS `zstd`)**: O sistema operacional permanece blindado contra corrupção; apenas suas configurações, bancos de dados, volumes e containers Docker são persistidos em `NBOS-DATA`.
- **Atualizações OTA Atômicas em 1 Clique (`Slot A ↔ Slot B`)**: Grava a nova versão no slot inativo com verificação **SHA-256** e valida a saúde no boot (`/healthz`). Em caso de falha elétrica ou de hardware, o GRUB reverte automaticamente para o slot anterior intacto.
- **Compatibilidade Ampliada de Hardware**: Kernel `6.18.70 LTS` com **OpenZFS integrado**, drivers de vídeo para **Intel, AMD e NVIDIA** e suporte robusto para servidores com até **20+ HDs/SSDs**.

### 2. Armazenamento NAS Corporativo, SMART & Disk Doctor Automático
- **RAID & Sistemas de Arquivos Nativos**: **OpenZFS**, **BTRFS**, **mdadm (RAID 0, 1, 5, 10)**, **Single/JBOD**, **ext4**, **XFS**, **NTFS** e **exFAT**.
- **Modo *"Remontar sem apagar"* & Remoção Não-Destrutiva**: Monte discos que já possuem arquivos sem formatar; a remoção de pool é protegida por senha e não apaga seus dados.
- **Saúde SMART Real & Utilização Individual por Disco**: Vida útil/desgaste (%) de NVMe/SSD, temperatura (°C), horas de uso, bad sectors, tabela SMART detalhada e medição exata de capacidade e uso individual de cada disco.
- **Disk Doctor Automático**: Detecta automaticamente discos em estado crítico e inicia sozinho rotinas seguras de reparo e realocação de setores defeituosos para **prorrogar a vida útil do HD/SSD**.
- **Snapshots & Rede Local**: Snapshots instantâneos BTRFS/ZFS e compartilhamentos **SMB (Windows/macOS/Linux)** e **NFS**.

### 3. NB-OS Photos (Web + Portal `/photos` + Super App Android)
- **Alta Velocidade para Bibliotecas Gigantes**: Arquitetura estilo Synology Photos / Immich otimizada para carregar **65.000+ fotos e vídeos** com fluidez instantânea e mínimo uso de processador.
- **Espaço Pessoal Privado por Usuário & Portal Exclusivo (`/photos`)**: Cada usuário possui seu espaço isolado onde ninguém mais vê seus arquivos, acessível também em endereço dedicado (`http://<IP-OU-DOMINIO>:8080/photos`) com seu login e senha do NB-OS.
- **Abas Dedicadas & Controle Total**: Abas separadas para **Fotos**, **Vídeos**, **Álbuns** (manuais e inteligentes), **Pessoas**, **Lugares (GPS)** e **Links Públicos**, zoom no scroll do mouse, seleção múltipla, exclusão sincronizada com a pasta de origem e uso exclusivo das pastas definidas em **`Fontes`** (com navegador visual de diretórios).
- **Super App Android (`nbos-photos-android.apk`)**:
  - Descoberta automática do servidor NB-OS na rede Wi-Fi/LAN.
  - **Upload automático em 2º plano** de fotos e vídeos 4K em streaming com verificação **SHA-256** e suporte total a nomes com acentos.
  - **Apagar do Celular Após Upload**: verifica criptograficamente no servidor o que já foi enviado e remove do celular automaticamente para liberar armazenamento com zero risco de perda.
  - Navegação deslizando a foto (*swipe*), *pinch-to-zoom*, seleção em lote, **compartilhamento direto no WhatsApp** e **Auto-Atualização automática**.

### 4. NB-OS Audio Music (Web + Rádios FM Ao Vivo + Super App Android)
- **Central Musical Compartilhada**: Biblioteca unificada para os usuários com pasta padrão configurável por qualquer administrador, organizada por **Músicas, Álbuns, Artistas, Gêneros, Compositores, Pastas, Favoritas, Recentes e Playlists**.
- **Equalizador 10 Bandas & Letras Sincronizadas (`.lrc`)**: Busca online automática de letras, destaque linha a linha no ritmo da música e edição de tags ID3.
- **Rádios FM Ao Vivo Integradas**: Acesso em 1 clique para **Rádio Itatiaia 95.7 FM**, **Nossa Rádio 97.3 FM**, **Rádio Super 100.5 FM**, **Rádio 107 FM BH** e estações mundiais, além de adição livre de qualquer stream.
- **Super App Android (`nbos-audio-android.apk`)**:
  - Reprodução contínua em segundo plano com controles na **tela de bloqueio** e **Bluetooth automotivo / fones**.
  - **Download Offline** de músicas e playlists para ouvir sem internet, Equalizador DSP nativo, letras LRC, compartilhamento de músicas via **WhatsApp** e **Auto-Atualização automática**.

### 5. App Store Docker + 12 Lojas Comunitárias Pré-Configuradas (~700 Apps)
- **12 Lojas Comunitárias já Incluídas por Padrão**: `Lintuxer`, `CasaOS-AppStore`, `CasaOS-LinuxServer-AppStore`, `CasaOS-Coolstore`, `CasaOS HomeAutomation AppStore`, `TMC Community App Store`, `CasaOS Pentest-Docker AppStore`, `JSDs Generative AI Workbench`, `bmartino1 CasaOS App Store`, `IceStore`, `Junkerderprovinz` e `iSanto1306 Apps` — sincronizadas automaticamente em segundo plano!
- **Compatibilidade com Lojas JSON & ZIP**: Adicione novas lojas `.json` (ZimaOS/CasaOS v2, Portainer, NB-OS) ou `.zip` / GitHub, ou implante qualquer **`docker-compose.yml` customizado** com editor visual Forma/YAML e seletor de pastas do host.

### 6. WireGuard VPN Nativo, Cloudflare Tunnel & Rede Avançada
- **WireGuard VPN Nativo**: Crie túneis VPN seguros em segundos com geração de **QR Code** e arquivo `.conf` para celular e notebook, estatísticas em tempo real e atualização automática.
- **Cloudflare Tunnel com Rotas no Painel**: Publique seus serviços na internet com HTTPS sem abrir portas no roteador e configure **rotas de subdomínios diretamente dentro do NB-OS**.
- **Configurações Profissionais de Rede**: IPv4 Estático ou DHCP, Gateway, DNS, MTU e ferramenta de `Ping`.

### 7. SSH Terminal Web, Energia (Reiniciar/Desligar), Fans (PWM), Permissões & E-mail SMTP
- **SSH Terminal Integrado na Web**: Menu dedicado para administradores com **Terminal Local direto no servidor** (PTY) e **cliente SSHv2** (senha ou chave privada PEM) em múltiplas abas, atalhos rápidos de diagnóstico, copiar/colar, zoom de fonte e tela cheia.
- **Botões Seguros de Reiniciar e Desligar**: Botão **Energia** sempre acessível na barra superior com confirmação explícita, `sync` nos discos antes da ação, reconexão automática após reinicialização e tela dedicada de desligamento seguro.
- **Controle de Velocidade dos Fans**: Modos *Silencioso*, *Equilibrado*, *Performance*, *Máximo* e *Manual (%)* em placas-mãe com sensores PWM compatíveis.
- **Gerenciador de Arquivos com Permissões Granulares**: Defina por pasta quais usuários podem **Ver, Editar e Excluir**, ative/desative compartilhamentos, mova pastas com navegador visual e confirmação de segurança.
- **Grupos Customizáveis & Recuperação de Senha via E-mail (SMTP)**: Defina permissões por grupo, edite usuários, envie credenciais automaticamente por e-mail ao criar contas e permita **recuperar senhas esquecidas via e-mail** direto na tela de login.

---

## Requisitos de Hardware

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **CPU** | x86_64 (64-bit) Dual-Core | x86_64 Quad-Core+ |
| **RAM** | 2 GB (4 GB para ZFS) | 8 GB+ |
| **Disco do Sistema** | 16 GB | 32 GB+ SSD/NVMe |
| **Discos de Dados** | Opcional | 1 a 20+ HDs/SSDs para Storage Pools |
| **Firmware** | UEFI (Secure Boot desativado) ou Legacy BIOS | UEFI |

---

## Como Instalar (Passo a Passo)

1. **Grave a ISO** (`nbos-1.0.59-amd64.iso`) em um pendrive com **Rufus**, **BalenaEtcher** ou **Ventoy** (ou monte diretamente em Proxmox / VMware / VirtualBox / Hyper-V).
2. **Inicie pelo pendrive/ISO** (em placas UEFI, mantenha o *Secure Boot* desativado).
3. No **Instalador Exclusivo NB-OS** (no monitor ou via navegador em `http://<IP-EXIBIDO>:8080`), escolha idioma, disco do sistema, rede, hostname e confirme.
4. Após reiniciar, acesse o endereço exibido na tela do servidor:
   ```text
   http://<IP-DO-SERVIDOR>:8080
   ```
5. Para instalar os apps no celular Android, clique no botão **App Android** dentro do menu **Photos** ou **Audio Music** e escaneie o **QR Code** (ou baixe os `.apk` diretamente na página de Releases).

---

## Como Atualizar (OTA com 1 Clique)

- **No Servidor NB-OS**: Acesse **Configurações → Atualizações → Verificar Agora → Atualizar Agora e Reiniciar**.
- **Nos Apps Android (`Photos` e `Audio Music`)**: Os aplicativos verificam novas versões automaticamente ao abrir e exibem um banner de **1 toque** para baixar e atualizar.

---

## Colabore com o Projeto (Doação via PIX)

> ### **"Sua nuvem privada é 100% livre de mensalidades — seu apoio é o combustível que faz o NB-OS voar cada vez mais alto!"**
>
> O **NB-OS** é construído com dedicação para entregar a você um sistema operacional NAS completo, moderno, seguro e com Super Apps Android nativos — **totalmente gratuito, sem mensalidades e sem anúncios**.
>
> Se o NB-OS protege suas fotos, organiza seus arquivos, roda seus containers ou facilita o seu trabalho, **colabore com qualquer valor via PIX**! Seu investimento vai direto para o desenvolvimento de novas funcionalidades, suporte a mais hardwares e evolução contínua do projeto.

<p align="center">
  <img src="assets/pix-colabore-nbos.png" alt="QR Code PIX Oficial — Colabore com o NB-OS" width="260" />
</p>

- **Favorecido**: `Douglas Valeriano Geraldo de Souza`
- **Chave PIX (Aleatória)**: `9281e59a-88f7-4287-9bf8-c22016455bd0`
- **Código PIX Copia e Cola (Valor Livre — Padrão Oficial Banco Central)**:
  ```text
  00020126580014br.gov.bcb.pix01369281e59a-88f7-4287-9bf8-c22016455bd05204000053039865802BR5925DOUGLAS VALERIANO G SOUZA6006BRASIL62070503***63042A09
  ```

*(Você também encontra o QR Code interativo com opções de valores diretamente no menu **Colabore** dentro do seu servidor NB-OS!)*

---

## Licença

**NB-OS** é software proprietário disponibilizado gratuitamente (*freeware*) para uso pessoal e comercial. A redistribuição modificada ou engenharia reversa dos binários não é permitida. Consulte o arquivo `LICENSE` para detalhes.

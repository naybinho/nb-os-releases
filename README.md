# NB-OS — Private Cloud & NAS OS Exclusivo

![Versão](https://img.shields.io/badge/NB--OS-v2.0.0-0ea5e9?style=for-the-badge)
![USB RAM-OS](https://img.shields.io/badge/Flash%20USB-RAM--OS%20Plug%20%26%20Play-06b6d4?style=for-the-badge)
![ISO](https://img.shields.io/badge/ISO%20Híbrida-UEFI%20%2B%20BIOS-6366f1?style=for-the-badge)
![Appliance](https://img.shields.io/badge/Sistema-Imutável%20A%2FB%20%2B%20Rollback-10b981?style=for-the-badge)
![Licença](https://img.shields.io/badge/Licença-Gratuito%20(Closed--Source)-f59e0b?style=for-the-badge)

**NB-OS** é um sistema operacional NAS exclusivo, ultraleve, rápido e seguro — agora em **edição Flash USB / RAM-OS** (roda direto do pendrive na memória RAM, no estilo Synology/TerraMaster/Unraid) e também como **ISO Híbrida A/B** para SSD/NVMe e máquinas virtuais (`x86_64` UEFI e Legacy BIOS).

> **Distribuição Oficial**: Este repositório distribui exclusivamente as imagens Flash USB (`.img.xz`), ISOs híbridas, pacotes de atualização OTA verificados por SHA-256 e documentação para usuários finais do **NB-OS** (software proprietário gratuito para uso pessoal e comercial, código fechado).

---

## Download da Última Versão (`v2.0.0`)

[![Baixar NB-OS](https://img.shields.io/badge/Baixar%20NB--OS%20v2.0.0-Flash%20USB%20RAM--OS%20%2B%20ISO-0ea5e9?style=for-the-badge&logo=github)](https://github.com/naybinho/nb-os-releases/releases/latest)

- **`nbos-usb-2.0.0-amd64.img.xz`** — **Recomendado para Servidores NAS (Pendrive USB / RAM-OS)**: Grave no pendrive com Rufus ou BalenaEtcher, espete e ligue — zero instalação, roda direto da memória RAM!
- **`nbos-2.0.0-amd64.iso`** — **ISO Híbrida (UEFI + Legacy BIOS)**: Para instalar em SSD/NVMe interno ou em máquinas virtuais (Proxmox, VMware, VirtualBox, Hyper-V).
- **`*.sha256`** — Assinaturas SHA-256 para verificação de integridade.
- **`nbos-appliance-ota-linux-amd64.tar.zst`** — Utilizado automaticamente pelo botão **Atualizar Agora** dentro do sistema (não precisa baixar manualmente).

---

## Novidades do NB-OS `v2.0.0`

### 1. Modo Flash USB / RAM-OS (Plug & Play)
- **Carregamento Direto em RAM (`nbos.toram=1`)**: O sistema copia a raiz imutável (~500 MB) para a memória RAM no boot e libera a partição do pendrive — resposta instantânea e todas as portas SATA/NVMe 100% livres para seus HDs/SSDs de dados!
- **Proteção Anti-Wear para Pendrives**: `/var/log` e `/var/cache` em `tmpfs` (RAM), escrita reduzida (`commit=60`) e sincronização automática periódica e no desligamento.
- **Auto-Expansão no 1º Boot**: Compatível com qualquer pendrive >= 8 GB (expande automaticamente para 16/32/64/128 GB).
- **Docker & `/DATA` em Storage Pool**: Seletor com 1 clique em **Storage & Discos → Pools & Volumes** para armazenar containers Docker e AppData diretamente em seu Storage Pool HDD/SSD.

### 2. Disk Doctor (Auto-Healing & Longevidade)
- Monitora automaticamente todos os discos a cada 10 minutos e inicia rotinas seguras de reparo (`btrfs/zfs scrub`, `e2fsck`/`ntfsfix`, `fstrim` para SSDs, `hdparm` + autoteste SMART para HDDs) sempre que um disco entra em estado **CRÍTICO**, prolongando sua vida útil.

### 3. Sistema Imutável A/B com Rollback Automático
- **Raiz Somente-Leitura (SquashFS `zstd`)**: O sistema operacional permanece isolado e protegido contra corrupção; apenas suas configurações e dados são persistidos na partição `NBOS-DATA`.
- **Atualizações em 1 Clique (Slot A ↔ Slot B)**: Funciona tanto no Pendrive USB quanto em SSD/VM, com verificação **SHA-256** e rollback automático se o novo boot falhar.

### 2. Armazenamento NAS Completo & Saúde dos Discos (SMART)
- **Sistemas de Arquivos & RAID Nativos**: **ZFS**, **BTRFS**, **mdadm (RAID 0, 1, 5, 10)**, **ext4**, **XFS**, **NTFS** e **exFAT**.
- **Modo Seguro "Remontar sem apagar"**: Reconecte HDs/SSDs com dados existentes sem formatar nem perder arquivos.
- **Remoção Protegida por Senha**: Desmonta pools sem apagar os dados do disco.
- **Saúde SMART em Tempo Real**: Status (`Saudável`, `Atenção`, `Crítico`), barra de vida útil/desgaste (%) para NVMe e SSDs SATA, contagem de horas ligado, temperatura (°C) e relatório completo de atributos SMART.
- **Snapshots & Compartilhamentos**: Snapshots BTRFS/ZFS e compartilhamentos de rede **SMB** e **NFS**.

### 3. App Store Docker & Lojas Externas
- Instale aplicativos como **Immich, Jellyfin, Nextcloud, qBittorrent, Vaultwarden, Syncthing, Portainer** e muitos outros com 1 clique.
- Adicione **lojas comunitárias externas** (compatíveis com catálogos CasaOS / ZimaOS / BigBear) ou cole seu próprio `docker-compose.yml`.
- Monitoramento ao vivo de **CPU, RAM e tempo de atividade** de cada container + seletor visual de pastas do host.

### 4. Interface Moderna & Gerenciador de Arquivos
- **Menu Lateral Retrátil** responsivo para desktop e celular, com temas **Escuro / Claro** e idiomas **Português (BR) / English**.
- **Gerenciador de Arquivos** com Locais Rápidos customizáveis, visualização da Unidade do Sistema e Storage Pools, upload, lixeira e links públicos de compartilhamento.
- **Usuários & Segurança**: Controle de acesso RBAC (`admin`, `operator`, `user`, `guest`), grupos, cotas, gerenciamento de sessões e log de auditoria.

---

## Requisitos de Hardware

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **CPU** | x86_64 (64-bit) Dual-Core | x86_64 Quad-Core+ |
| **RAM** | 2 GB (4 GB para ZFS) | 8 GB+ |
| **Disco do Sistema** | 16 GB | 32 GB+ SSD/NVMe |
| **Discos de Dados** | Opcional | 1+ HDs/SSDs para Storage Pools |
| **Firmware** | UEFI (Secure Boot desativado) ou Legacy BIOS | UEFI |

---

## Como Instalar (Passo a Passo)

1. **Grave a ISO** (`nbos-1.0.6-amd64.iso`) em um pendrive usando **Rufus**, **BalenaEtcher** ou **Ventoy** (ou anexe diretamente na sua VM Proxmox / VMware / VirtualBox / Hyper-V).
2. **Dê boot pela mídia** (em UEFI, certifique-se de que o *Secure Boot* esteja desativado).
3. No **Instalador Exclusivo NB-OS** (no monitor via teclado ou pelo navegador em `http://<IP-EXIBIDO>:8080`), selecione idioma, disco do sistema, rede (DHCP ou IP estático), hostname e confirme a instalação.
4. Em menos de 1 minuto o sistema reinicia pronto e exibe o endereço da Interface Web no monitor:
   ```text
   http://<IP-DO-SERVIDOR>:8080
   ```
5. Acesse pelo navegador, crie sua conta de **Administrador** e, se já possuir discos com dados, reconecte-os em **Storage & Discos → + Novo Pool → Remontar sem apagar**.

---

## Como Atualizar (OTA com 1 Clique)

1. Acesse **Configurações → Atualizações** na interface Web do NB-OS.
2. Clique em **Verificar Agora**.
3. Havendo nova versão, clique em **Atualizar Agora e Reiniciar** — o sistema baixa, valida por SHA-256, instala no slot inativo (A ↔ B) e reinicia automaticamente mantendo todos os seus arquivos, pools e containers intactos.

---

## Perguntas Frequentes (FAQ)

- **O NB-OS funciona em UEFI e Legacy BIOS?**
  Sim! A ISO e o particionamento instalado suportam ambos nativamente.
- **Se uma atualização falhar, perco meus dados?**
  Não. O sistema usa slots A/B imutáveis com rollback automático no boot, e todos os seus dados/pools ficam isolados na partição `NBOS-DATA` e nos seus discos de dados.
- **Por que meus discos em VM mostram `SMART N/D`?**
  Discos virtuais de hipervisores normalmente não expõem sensores SMART físicos. Em servidores físicos (ou VMs com passthrough de disco/controladora), a saúde SMART completa (%, desgaste, horas e temperatura) é exibida automaticamente.

---

## Licença

**NB-OS** é software proprietário disponibilizado gratuitamente (*freeware*) para uso pessoal e comercial. A redistribuição modificada ou engenharia reversa dos binários não é permitida. Consulte o arquivo `LICENSE` para detalhes.

# POP-TI-INFRA-MASTER-001: Procedimento Operacional Padrão para Implantação e Otimização de Workstation Linux (Pop!_OS 24.04 LTS) em Hardware ASUS VivoBook X515JA

## 1. Controle de Documento

|**Parâmetro**|**Definição Técnica**|
|---|---|
|**Código**|POP-TI-INFRA-MASTER-001|
|**Título**|Master Guide: Implantação de Pop!_OS 24.04 LTS (COSMIC) em ASUS X515JA|
|**Versão**|1.0 (Final Release)|
|**Data**|10 de Fevereiro de 2026|
|**Hardware Alvo**|ASUS VivoBook X515JA (Intel Core i5-1035G1 / 8GB RAM / NVMe 256GB)|
|**Software Alvo**|Pop!_OS 24.04 LTS (Kernel 6.17+ / COSMIC DE / Wayland)|
|**Objetivo**|Estabelecer a metodologia definitiva para instalação, particionamento avançado (BTRFS/LUKS), e otimização de recursos (ZRAM, Áudio, Vídeo) em hardware com restrições específicas.|

---

## 2. Introdução e Escopo Técnico

Este documento consolida as melhores práticas de engenharia de sistemas para a migração do ASUS VivoBook X515JA para o Pop!_OS 24.04 LTS. A análise técnica do hardware revela desafios críticos que exigem intervenção manual:

1.  **Processador (Ice Lake i5-1035G1):** Requer kernel atualizado (6.17+) para gerenciamento eficiente de energia e suporte a instruções AVX-512.
2.  **Memória (8GB RAM):** Limiar mínimo para multitarefa moderna. A estratégia de swap convencional em disco é inadequada; a implementação de **ZRAM (Compressed RAM)** com prioridade agressiva é mandatória.
3.  **Armazenamento (NVMe 256GB):** O controlador Intel VMD (Volume Management Device) oculta o disco do instalador Linux padrão. A desativação no BIOS é crucial. O uso de **BTRFS com compressão ZSTD** é necessário para maximizar a capacidade útil e a vida útil do SSD.
4.  **Vídeo (Intel Iris Plus G1 / HDMI 1.4):** A largura de banda limitada da porta HDMI exige configurações personalizadas (CVT-RB) para suportar monitores Ultrawide (3440 x 1440) em 60Hz.

---

## 3. Preparação do Firmware (BIOS/UEFI) - Etapa Crítica

A configuração incorreta nesta etapa inviabilizará a detecção do disco e a estabilidade do sistema.

**Procedimento:**

1.  **Acesso ao BIOS:** Desligue o notebook. Pressione e mantenha **F2**, depois pressione o botão **Power** até entrar no Setup. Pressione **F7** para o "Advanced Mode".
2.  **Armazenamento (VMD):**
    *   Navegue até **Advanced > VMD Setup Menu**.
    *   Altere **Enable VMD controller** para **Disabled**.
    *   *Nota:* Confirme o aviso de perda de dados RAID. Isso expõe o NVMe diretamente ao barramento PCIe (AHCI), permitindo que o Linux o detecte nativamente.
3.  **Segurança (Secure Boot):**
    *   Navegue até **Security > Secure Boot**.
    *   Altere **Secure Boot Control** para **Disabled**.
    *   *Justificativa:* Necessário para carregar módulos de kernel de terceiros (como drivers de rede Realtek DKMS e VirtualBox) sem complicações de assinatura.
4.  **Inicialização (Fast Boot):**
    *   Navegue até **Boot > Fast Boot**.
    *   Altere para **Disabled**. Garante a reinicialização completa dos controladores USB e de Rede a cada boot.
5.  **Salvar:** Pressione **F10** e confirme.

---

## 4. Particionamento e Sistema de Arquivos (Arquitetura BTRFS)

Utilizaremos **BTRFS** com subvolumes planos (`@` e `@home`) para permitir snapshots atômicos e **Compressão ZSTD** para performance.

**Ferramenta:** Instalador Pop!_OS (Modo Custom Advanced).

### 4.1. Layout de Disco Recomendado (NVMe 256GB)

| Partição | Tamanho | Tipo | Ponto de Montagem | Função |
| :--- | :--- | :--- | :--- | :--- |
| **p1** | 1024 MiB | FAT32 | `/boot/efi` | Bootloader Systemd-boot e Kernels. (1GB evita falta de espaço). |
| **p2** | 4096 MiB | FAT32 | `/recovery` | Partição de recuperação do Pop!_OS (Recurso "Refresh Install"). |
| **p3** | Restante | BTRFS (LUKS) | `/` | Sistema e Dados. Criptografia LUKS é mandatória. |
| **p4** | 4096 MiB | Swap (LUKS) | `swap` | *Opcional.* Swap em disco criptografado para emergências (fallback do ZRAM). |

### 4.2. Procedimento de Instalação e Subvolumes

1.  Inicie o instalador, selecione "Custom (Advanced)".
2.  Crie as partições conforme a tabela acima.
    *   Para **p3**, selecione "Format", "Encrypt" (crie senha forte), e use como **Root (/)**.
3.  Execute a instalação. **NÃO REINICIE** ao finalizar.
4.  **Configuração Pós-Instalação Imediata (Chroot):**
    *   Abra o terminal (`Super + T`).
    *   Monte a partição raiz recém-instalada:
        ```bash
        sudo cryptsetup luksOpen /dev/nvme0n1p3 cryptdata
        sudo mount -o subvolid=5 /dev/mapper/cryptdata /mnt
        ```
    *   Crie os subvolumes (se o instalador não os criou):
        ```bash
        cd /mnt
        sudo btrfs subvolume create @
        sudo btrfs subvolume create @home
        # Mova os arquivos da raiz para @ e de /home para @home
        ls | grep -v @ | xargs sudo mv -t @
        # Mova o conteúdo de /home para o subvolume @home
        sudo mv @/home/* @home/
        ```
    *   **Otimização fstab:** Edite `/mnt/@/etc/fstab`. Adicione as opções de compressão e SSD às montagens BTRFS:
        `defaults,subvol=@,compress=zstd:1,ssd,noatime,space_cache=v2`
    *   **Ajuste Kernelstub:** Informe ao bootloader sobre o subvolume raiz:
        *   Monte as partições de sistema (`/boot/efi`, `/dev`, `/proc`, etc) em `/mnt/@`.
        *   Chroot: `sudo chroot /mnt/@`.
        *   Edite `/etc/kernelstub/configuration`: adicione `"rootflags=subvol=@"` nas opções de kernel do usuário.
        *   Atualize o initramfs: `update-initramfs -u`.

---

## 5. Pós-Instalação: Otimização de Hardware e Recursos

Após o primeiro boot, execute as seguintes otimizações críticas para o X515JA.

### 5.1. Memória: ZRAM Agressivo (Mitigação de 8GB RAM)

O ZRAM comprime dados na RAM (taxa ~3:1), sendo muito mais rápido que o swap em disco.

1.  Edite `/etc/pop-os/zram-generator.conf`:
    ```ini
    [zram0]
    zram-size = ram / 2
    compression-algorithm = zstd
    swap-priority = 1000
    ```
2.  **Otimização de Swappiness (Sysctl):**
    Crie o arquivo `/etc/sysctl.d/99-pop-optimization.conf` com o conteúdo:
    ```ini
    # Forçar uso agressivo de ZRAM antes de descartar cache de disco
    vm.swappiness = 180
    vm.watermark_boost_factor = 0
    vm.watermark_scale_factor = 125
    vm.page-cluster = 0
    ```
    *Aplique:* `sudo sysctl --system`.

### 5.2. Áudio: Intel Ice Lake (SOF/Legacy Fix)

Se o áudio estiver mudo ("Dummy Output") ou o microfone não funcionar:

1.  Instale firmware: `sudo apt install firmware-sof-signed`.
2.  **Fix Definitivo (Driver Legado):** Se o driver SOF falhar, force o driver HDA legado adicionando o parâmetro ao kernel:
    ```bash
    sudo kernelstub -a "snd-intel-dspcfg.dsp_driver=1"
    ```
    *Reinicie para aplicar.*

### 5.3. Vídeo: Monitor Ultrawide e HDMI 1.4

Para suportar **3440 x 1440** na porta HDMI 1.4 (limitada a 300MHz), use Reduced Blanking.

1.  Se o modo não for detectado automaticamente no COSMIC Settings, force via kernel:
    ```bash
    sudo kernelstub -a "video=HDMI-A-1:3440x1440@60"
    ```
2.  Caso a tela pisque ou apague a 60Hz, reduza para 50Hz ou 30Hz, pois é uma limitação física do chassi.

### 5.4. Rede: Realtek USB (Ethernet)

Previna desconexões da rede cabeada desativando a suspensão USB automática.

1.  Crie `/etc/udev/rules.d/50-usb-realtek.rules`:
    ```bash
    ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="0bda", ATTR{idProduct}=="8153", ATTR{power/autosuspend}="-1"
    ```
2.  Recarregue: `sudo udevadm control --reload-rules && sudo udevadm trigger`.

### 5.5. Energia: System76 Power

Utilize o perfil **Balanced** para uso diário e **Battery** para mobilidade.
*   Comando: `system76-power profile balanced`
*   *Nota:* Não instale o TLP para evitar conflitos com o gerenciador nativo da System76.

---

## 6. Manutenção e Recuperação (Timeshift)

Implemente uma estratégia de backup robusta aproveitando os subvolumes BTRFS.

1.  Instale: `sudo apt install timeshift`.
2.  Configuração:
    *   **Tipo:** BTRFS.
    *   **Local:** Partição do sistema (detectada automaticamente).
    *   **Agendamento:** Boot (Keep 3), Daily (Keep 5).
3.  **Uso:** Em caso de falha de atualização, inicie pelo Live USB, instale o Timeshift e restaure o snapshot anterior em segundos.

---

**Conclusão:**
Esta configuração transforma o ASUS VivoBook X515JA em uma estação de trabalho Linux resiliente e performática, contornando limitações de hardware com soluções de software avançadas (ZRAM, BTRFS Compression, Kernel Parameters).

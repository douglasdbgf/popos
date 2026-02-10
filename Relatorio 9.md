# POP-INFRA-LNX-2026-001: Procedimento Operacional Padrão para Implantação e Otimização de Workstation Linux de Alta Eficiência (Pop!_OS 24.04 LTS) em Hardware ASUS VivoBook X515JA

## 1. Controle de Documento e Metadados

|**Parâmetro**|**Definição Técnica**|
|---|---|
|**Código de Identificação**|POP-INFRA-LNX-2026-001|
|**Título do Documento**|Implantação de Ambiente Linux Pop!_OS 24.04 LTS (COSMIC) em Arquitetura Intel Ice Lake com Otimização de Recursos|
|**Versão do Procedimento**|1.0.0 (Release Candidate - Production Ready)|
|**Data de Emissão**|10 de Fevereiro de 2026|
|**Classificação de Segurança**|Uso Interno / Técnico Especializado|
|**Hardware Alvo**|ASUS VivoBook X515JA (Intel Core i5-1035G1 / 8GB RAM / 256GB NVMe)|
|**Software Alvo**|Pop!_OS 24.04 LTS (Kernel 6.17+ / COSMIC DE / Wayland)|
|**Objetivo Primário**|Estabelecer metodologia padronizada para formatação, particionamento avançado (BTRFS/LUKS), configuração de drivers e mitigação de falhas de hardware específicas.|
|**Normas Relacionadas**|ISO/IEC 27001 (Segurança da Informação), FHS (Filesystem Hierarchy Standard) 3.0|

---

## 2. Introdução, Escopo e Análise Arquitetural

### 2.1. Contextualização do Cenário Operacional

Este Procedimento Operacional Padrão (POP) foi desenvolvido para atender à necessidade crítica de migração e formatação de uma estação de trabalho móvel baseada no chassi **ASUS VivoBook X515JA**, visando a implementação do sistema operacional **Pop!_OS 24.04 LTS**. A escolha desta distribuição, notória por sua engenharia focada em produtividade e pelo desenvolvimento do ambiente gráfico **COSMIC** (Computer Operating System Main Interface Components) escrito em Rust, impõe desafios e oportunidades únicas quando confrontada com as especificações de hardware legadas e restritivas do equipamento em questão.

A missão transcende uma simples instalação "next-next-finish". O cenário exige uma intervenção cirúrgica no nível de firmware, kernel e userspace para contornar limitações físicas — como a largura de banda da porta HDMI 1.4 para monitores Ultrawide e a instabilidade de controladores de rede USB Realtek — e maximizar a eficiência de recursos escassos, especificamente a memória RAM de 8GB em um ambiente de desktop moderno. A análise preliminar indica que a configuração padrão do fabricante (ASUS) prioriza a integração com o ecossistema Microsoft Windows, utilizando tecnologias como Intel VMD (_Volume Management Device_) que, se não tratadas corretamente, inviabilizam a detecção de armazenamento em ambientes Linux.

### 2.2. Análise Técnica do Hardware (Deep Dive)

A compreensão profunda dos componentes é pré-requisito para a aplicação das correções propostas neste POP.

#### 2.2.1. Processador e Microarquitetura (Intel Ice Lake)

O **Intel Core i5-1035G1** pertence à família _Ice Lake_ (10ª Geração, litografia de 10nm). Diferente de seus predecessores de 14nm (_Comet Lake_), o Ice Lake introduziu instruções AVX-512 no segmento móvel e uma nova arquitetura de gráficos integrados (Gen11).

- **Implicação para o Linux:** O Kernel 6.17, alvo desta instalação, possui suporte maduro para o gerenciamento de energia `intel_pstate` e `thermald`. No entanto, a instrução AVX-512, quando utilizada intensamente, pode causar _downclocking_ agressivo devido ao calor. O agendador de processos do Pop!_OS (`com.system76.Scheduler`) deve ser configurado para mitigar latências em _workloads_ interativos.
    

#### 2.2.2. Subsistema Gráfico (Intel Iris Plus G1)

A GPU integrada **Iris Plus Graphics G1** (32 Execution Units) é o ponto crítico para a configuração de vídeo externa.

- **Desafio HDMI 1.4:** O notebook X515JA equipa uma porta HDMI 1.4b. A especificação HDMI 1.4 possui uma largura de banda máxima de 10.2 Gbps. A resolução alvo do monitor externo LG Ultrawide é **3440 x 1440**.
    
    - _Cálculo de Banda:_ (3440 * 1440 * 24 bits/pixel * 60 Hz) ≈ 7.13 Gbps de dados de vídeo brutos. Porém, com o _overhead_ de codificação TMDS (8b/10b) e timings padrão (blanking intervals), o sinal excede frequentemente a capacidade de estabilidade de controladores móveis ou cabos passivos, resultando em queda para 30Hz ou 50Hz.
        
- **Wayland vs. X11:** O ambiente COSMIC opera nativamente sobre Wayland. Diferente do X11, que permitia forçar modelines arbitrárias ignorando verificações de segurança do driver, o compositor Wayland (`cosmic-comp`) e o driver `i915` realizam uma validação estrita dos dados EDID (_Extended Display Identification Data_) do monitor. Se o monitor não reportar suporte explícito a taxas de atualização compatíveis com a banda detectada, o modo de vídeo é descartado. A solução exigirá a injeção de perfis EDID personalizados ou _kernel parameters_ específicos.
    

#### 2.2.3. Armazenamento e Controlador (NVMe e VMD)

O SSD **256GB NVMe (SPT256L2)** opera sob a interface PCIe. No entanto, a BIOS da ASUS (versão 310) habilita por padrão o **Intel VMD**.

- **Mecanismo VMD:** O VMD atua como um controlador agregado dentro do _Root Complex_ do PCIe, abstraindo os dispositivos de armazenamento para gerenciamento pelo driver Intel RST (Rapid Storage Technology).
    
- **Impacto:** Instaladores Linux padrão não conseguem enumerar dispositivos atrás do domínio VMD sem parâmetros de boot específicos (`vmd_drv`) ou drivers proprietários. A desativação do VMD na BIOS expõe o dispositivo diretamente ao barramento PCIe, permitindo o uso do driver NVMe nativo do kernel Linux, essencial para a performance e para o funcionamento do TRIM/Discard.
    

#### 2.2.4. Subsistema de Rede (Realtek USB e Intel CNVi)

- **Ethernet:** O adaptador **Realtek USB 10/100/1G/2.5G** (provavelmente chip RTL8153 ou RTL8156) é notório por problemas de gerenciamento de energia no Linux. O driver genérico `cdc_ether` ou mesmo o `r8152` do kernel tendem a suspender o dispositivo USB agressivamente (`USB Autosuspend`), causando desconexões sob carga. A solução envolve regras UDEV para proibir a suspensão deste ID de dispositivo.
    
- **Wi-Fi:** O módulo **Intel Ice Lake-LP CNVi** move parte da lógica MAC do Wi-Fi para o processador, dependendo de módulos CRF (_Companion RF_) externos. O suporte no kernel 6.17 exige firmwares `iwlwifi` atualizados, e regressões em versões recentes do firmware Intel têm causado falhas de carregamento ("Error -2") em distribuições _rolling_ ou atualizadas recentemente. A mitigação envolve o _pinning_ de versões de firmware ou atualização manual via `linux-firmware` upstream.
    

---

## 3. Fundamentação Teórica da Arquitetura de Software Proposta

Para atender à missão de "melhor adaptação ao contexto", este POP define uma arquitetura de software que desvia dos padrões "default" do instalador para garantir robustez e performance em hardware limitado.

### 3.1. Sistema de Arquivos BTRFS com Subvolumes Planos

Em vez do tradicional EXT4, utilizaremos **BTRFS** (_B-Tree Filesystem_).

- **Justificativa:** O BTRFS permite a criação de _snapshots_ (instantâneos) atômicos do sistema de arquivos. Em um ambiente de _rolling release_ (ou semi-rolling como o Pop!_OS com COSMIC), atualizações podem introduzir instabilidades.
    
- **Layout `@` e `@home`:** Adotaremos o layout de subvolumes "plano" (estilo Ubuntu/Timeshift), onde a raiz do sistema não é a raiz da partição, mas sim um subvolume chamado `@`. Isso permite que o software de backup **Timeshift** restaure o estado anterior do sistema operacional sem afetar os dados do usuário (que residem em `@home`).
    
- **Compressão ZSTD:** Ativaremos a compressão transparente `zstd:1`. Em um SSD de apenas 256GB, isso não apenas economiza espaço (reduzindo o tamanho de logs e binários em até 40%), mas também aumenta a vida útil do SSD (reduzindo a amplificação de escrita) e melhora a taxa de transferência efetiva (já que a CPU i5-1035G1 descomprime dados mais rápido do que o SSD consegue ler).
    

### 3.2. Gerenciamento de Memória: ZRAM vs. Swap em Disco

Com 8GB de RAM, o sistema entrará em pressão de memória com poucas aplicações COSMIC/Electron abertas.

- **ZRAM (Compressed RAM Block):** Configuraremos o ZRAM como o dispositivo de swap primário com alta prioridade. O algoritmo de compressão (zstd ou lz4) permite armazenar cerca de 2GB a 3GB de dados "frios" em apenas ~1GB de RAM física.
    
- **Swap em Disco:** Manteremos uma partição de Swap criptografada de 4GB como "transbordo" de emergência. No entanto, a prioridade (`swappiness`) será ajustada para evitar o uso do disco a menos que o ZRAM esteja saturado, prevenindo a degradação de performance (_thrashing_).
    

### 3.3. Criptografia Completa (Full Disk Encryption - FDE)

A segurança em notebooks é mandatória. Utilizaremos **LUKS2** (_Linux Unified Key Setup version 2_).

- **Performance:** O processador i5-1035G1 possui instruções AES-NI, o que torna a penalidade de performance da criptografia negligenciável para o uso diário.
    
- **Mecanismo:** O BTRFS e a Swap residirão dentro de um container LUKS, garantindo que dados em repouso e dados vazados para a memória virtual (swap) estejam inacessíveis sem a chave mestre.
    

---

## 4. Procedimento Fase 1: Preparação do Ambiente de Firmware (BIOS/UEFI)

Esta fase é impeditiva. A não execução correta impedirá a detecção do disco NVMe pelo instalador.

**Tempo Estimado:** 10 minutos

**Risco:** Alto (Alteração de configurações de hardware)

### 4.1. Acesso e Verificação

1. **Cold Boot:** Desligue totalmente o notebook ASUS X515JA.
    
2. **Entrada no Setup:** Pressione o botão **Power** e imediatamente inicie o pressionamento intermitente da tecla **F2** até que a tela do _BIOS Utility - EZ Mode_ seja exibida.
    
3. **Verificação de Versão:** Confirme se a versão do BIOS é **310** ou superior. Se inferior, utilize o utilitário _ASUS EZ Flash 3_ (acessível via F7 -> Tool) para atualizar via arquivo em pendrive (FAT32).
    

### 4.2. Reconfiguração de Parâmetros Críticos

1. **Modo Avançado:** Pressione **F7** para acessar o _Advanced Mode_.
    
2. **Desativação do VMD (Crucial):**
    
    - Navegue até a aba **Advanced**.
        
    - Localize o menu **VMD setup menu**.
        
    - Altere a opção **Enable VMD controller** para ****.
        
    - _Nota:_ O sistema emitirá um aviso sobre a perda de dados RAID. Confirme a operação. Isso forçará o controlador de armazenamento para o modo AHCI padrão, permitindo que o Linux enumere o dispositivo NVMe em `/dev/nvme0n1`.
        
3. **Segurança de Boot (Secure Boot):**
    
    - Navegue até a aba **Security**.
        
    - Localize **Secure Boot**.
        
    - Altere **Secure Boot Control** para ****.
        
    - _Troubleshooting:_ Se a opção estiver inativa (cinza), defina uma **Administrator Password** temporária na aba Security, salve, reinicie, volte ao BIOS, desative o Secure Boot e remova a senha (deixando-a em branco).
        
4. **Fast Boot:**
    
    - Navegue até a aba **Boot**.
        
    - Defina **Fast Boot** como ****. Isso garante que o hardware (especialmente USB e Rede) seja totalmente reinicializado e detectado pelo kernel Linux no boot, evitando estados inconsistentes de _hibernação_ do firmware.
        

### 4.3. Persistência e Boot

1. Pressione **F10** (Save & Exit).
    
2. Confirme com **Yes**.
    
3. Ao reiniciar, pressione **Esc** repetidamente para invocar o _Boot Menu_.
    
4. Selecione a partição UEFI correspondente ao pendrive de instalação do Pop!_OS ("UEFI: SanDisk..." ou similar).
    

---

## 5. Procedimento Fase 2: Instalação e Particionamento Avançado

A instalação padrão "Clean Install" do Pop!_OS cria um layout de partição que não favorece o uso de _snapshots_ BTRFS estilo Ubuntu/@. Utilizaremos o modo **Custom (Advanced)** para construir manualmente a estrutura.

**Ferramenta:** Instalador Pop!_OS (Element) + GParted + Terminal

**Dispositivo Alvo:** `/dev/nvme0n1` (256.1 GB)

### 5.1. Definição da Tabela de Partições (GParted)

Dentro do ambiente Live do Pop!_OS, não inicie a instalação imediatamente. Abra o **GParted**.

1. Selecione o disco `/dev/nvme0n1`.
    
2. Vá em **Device** -> **Create Partition Table** -> Selecione **gpt** -> Apply.
    

|**Partição**|**Tamanho**|**Sistema de Arquivos**|**Nome/Label**|**Flags**|**Justificativa**|
|---|---|---|---|---|---|
|**p1**|1024 MiB|FAT32|BOOT / ESP|`boot`, `esp`|O Kernelstub/Systemd-boot do Pop!_OS requer espaço generoso para armazenar múltiplos kernels e initramfs. 1GB evita o erro comum de "espaço insuficiente no /boot" durante upgrades.|
|**p2**|4096 MiB|FAT32|RECOVERY|-|Necessário para a funcionalidade de "Refresh Install" do Pop!_OS, permitindo reinstalar o SO sem formatar /home no futuro.|
|**p3**|~247 GiB|(Não formatado)|CRYPTDATA|-|Será o container LUKS encriptado que abrigará o Root e Swap.|
|**p4**|4096 MiB|linux-swap|SWAP|-|_Opcional:_ Se preferir Swap fora do LUKS (não recomendado) ou Swap em partição dedicada. Neste guia, usaremos LVM dentro do LUKS para Swap, então aloque todo o espaço restante para **p3**.|

_Decisão de Arquitetura:_ Alocaremos todo o espaço restante para a **p3**. A Swap será criada como um Volume Lógico (LVM) dentro da partição encriptada ou como uma partição dedicada também encriptada. A documentação da System76 sugere partição dedicada para Swap criptografada se não usar LVM. Para máxima flexibilidade BTRFS, usaremos: **p1 (Boot), p2 (Recovery), p3 (LUKS Root), p4 (LUKS Swap - 4GB no final do disco)**.

**Layout Revisado para o Procedimento:**

1. **nvme0n1p1**: 1024 MiB (FAT32)
    
2. **nvme0n1p2**: 4096 MiB (FAT32)
    
3. **nvme0n1p3**: Restante - 4GB (Não formatado - será BTRFS LUKS)
    
4. **nvme0n1p4**: 4096 MiB (Não formatado - será Swap LUKS)
    

### 5.2. Execução da Instalação (Custom Advanced)

1. Feche o GParted e abra o instalador "Install Pop!_OS".
    
2. Selecione idioma, teclado e escolha **Custom (Advanced)**.
    
3. **Mapeamento das Partições:**
    
    - Clique em **nvme0n1p1**: Use as: **Boot /boot/efi**, Format: **Yes**.
        
    - Clique em **nvme0n1p2**: Use as: **Custom**, Path: **/recovery**, Format: **Yes**, Filesystem: **FAT32**.
        
    - Clique em **nvme0n1p3**:
        
        - Use as: **Root (/)**
            
        - Filesystem: **btrfs**
            
        - Format: **Yes**
            
        - Encrypt: **Yes** (Defina uma senha forte. Esta será a chave de desbloqueio no boot).
            
    - Clique em **nvme0n1p4**:
        
        - Use as: **Swap**
            
        - Encrypt: **Yes** (O instalador pode solicitar a mesma senha ou gerar uma chave aleatória para swap, o que impede hibernação mas aumenta segurança. Para este hardware, hibernação não é foco, então chave aleatória é aceitável, mas usar a mesma senha/mapper permite hibernação futura).
            
4. **Instalação:** Clique em **Erase and Install**.
    
    - _Atenção Crítica:_ Quando a instalação terminar, **NÃO REINICIE**. O instalador criou subvolumes BTRFS padrão que não são compatíveis com a estrutura exigida pelo Timeshift para rollback fácil. Precisamos intervir.
        

### 5.3. Intervenção Pós-Instalação: Estrutura de Subvolumes

Esta etapa converte a instalação padrão em uma estrutura otimizada para snapshots.

1. Abra o terminal (`Super + T`) e obtenha root: `sudo -i`.
    
2. **Montagem do Sistema de Arquivos Raiz:**
    
    Precisamos montar a raiz do sistema de arquivos BTRFS (subvolid=5), não o subvolume que o instalador criou.
    
    Bash
    
    ```
    lsblk
    # Identifique o mapper do disco encriptado, geralmente /dev/mapper/cryptdata ou similar (o instalador gera um UUID).
    # Supondo que o mapper seja /dev/mapper/data-root (padrão LVM) ou o dispositivo direto decriptado.
    # Se o instalador usou LVM:
    mount -o subvolid=5 /dev/mapper/data-root /mnt
    # Se usou partição direta:
    mount -o subvolid=5 /dev/mapper/crypt_nvme0n1p3 /mnt
    ```
    
3. **Inspeção e Reestruturação:**
    
    Liste os subvolumes atuais: `btrfs subvolume list /mnt`.
    
    O Pop!_OS cria normalmente `@` e `@home`? Versões recentes sim, mas verifique. Se a saída mostrar `root` e `home` ou apenas a raiz, renomeie:
    
    Bash
    
    ```
    # Se existirem diretórios 'root' e 'home' soltos:
    mv /mnt/root /mnt/@
    mv /mnt/home /mnt/@home
    # Se o instalador já criou @ e @home, pule este passo.
    ```
    
    _Otimização:_ Crie subvolumes para dados que não devem sofrer snapshot (cache, logs, imagens de VM).
    
    Bash
    
    ```
    btrfs subvolume create /mnt/@cache
    btrfs subvolume create /mnt/@log
    ```
    
4. **Configuração de Compressão e Mount Points (fstab):**
    
    Edite o fstab gerado: `nano /mnt/@/etc/fstab`.
    
    - Localize a linha da montagem `/`.
        
    - Altere as opções para incluir compressão e o subvolume correto:
        
        `defaults,subvol=@,compress=zstd:1,noatime,ssd,space_cache=v2`
        
    - Faça o mesmo para `/home` (`subvol=@home`), `/var/log` (`subvol=@log`) e `/var/cache` (`subvol=@cache`).
        
    - _Nota:_ `compress=zstd:1` é o ponto ideal entre performance de CPU (i5 Ice Lake) e velocidade de disco.
        
5. **Ajuste do Kernelstub (Bootloader):**
    
    O bootloader deve saber que o root está em `@`.
    
    Bash
    
    ```
    # Monte as partições de sistema para chroot
    mount -o subvol=@,compress=zstd:1 /dev/mapper/data-root /mnt
    mount /dev/nvme0n1p1 /mnt/boot/efi
    for i in /dev /dev/pts /proc /sys /run; do mount -B $i /mnt$i; done
    chroot /mnt
    
    # Edite a configuração do kernelstub
    nano /etc/kernelstub/configuration
    ```
    
    Adicione `"rootflags=subvol=@"` na seção `"user" -> "kernel_options"`. Isso garante que atualizações futuras de kernel mantenham essa flag.
    
    Atualize o initramfs:
    
    Bash
    
    ```
    update-initramfs -u -k all
    exit # Sair do chroot
    reboot
    ```
    

---

## 6. Procedimento Fase 3: Configuração do Ambiente COSMIC e Vídeo (Wayland)

Após o primeiro boot, o sistema estará funcional, mas o monitor Ultrawide provavelmente estará limitado a uma resolução inferior ou taxa de atualização errada devido ao bug do driver Intel i915 no Wayland com HDMI 1.4.

### 6.1. Solução para Monitor Ultrawide (3440 x 1440)

O desafio técnico aqui é injetar um modo de vídeo que o driver aceite. O padrão HDMI 1.4 não suporta 3440x1440@60Hz com timings padrão (GTF/CVT), pois excede 300MHz de pixel clock. Precisamos usar **Reduced Blanking (CVT-RB)**.

1. **Verificação do Estado Atual:**
    
    Abra o terminal (`cosmic-term`) e verifique as saídas:
    
    Bash
    
    ```
    cosmic-randr list
    ```
    
    Se 3440x1440 não aparecer ou estiver instável, prossiga.
    
2. **Cálculo da Modeline Otimizada:**
    
    Utilize o `cvt` para gerar os parâmetros de Reduced Blanking v2.
    
    Bash
    
    ```
    cvt -r 3440 1440 60
    # Saída Típica:
    # Modeline "3440x1440R"  238.50  3440 3520 3552 3600  1440 1443 1448 1502 +hsync -vsync
    ```
    
    _Análise:_ O Pixel Clock caiu para ~238MHz, bem dentro do limite de 300MHz do HDMI 1.4b do X115JA.
    
3. **Aplicação Persistente (Método Kernel/EDID):**
    
    O `cosmic-randr` ainda está em desenvolvimento e scripts de user-space podem falhar na inicialização do greeter. A solução mais robusta para Wayland é via Kernel Parameter ou EDID File.
    
    **Método A: Injeção via Kernelstub (Recomendado)**
    
    Adicione o modo forçado na linha de comando do kernel.
    
    Bash
    
    ```
    sudo kernelstub -a "video=HDMI-A-1:3440x1440@60"
    ```
    
    _Nota:_ Verifique se o nome da porta é `HDMI-A-1` ou `HDMI-1` usando `ls /sys/class/drm/`. Ajuste o comando conforme necessário.
    
    **Método B: Arquivo EDID Customizado (Se Método A falhar)**
    
    Se o kernel ignorar o parâmetro devido a validação de EDID estrita do monitor LG:
    
    1. Gere um binário EDID com a resolução 3440x1440R como preferencial (ferramentas como([https://sourceforge.net/projects/wxedid/](https://sourceforge.net/projects/wxedid/)) ou sites online podem gerar isso a partir do EDID original).
        
    2. Copie para `/usr/lib/firmware/edid/lg_ultrawide.bin`.
        
    3. Configure o kernelstub para carregar este firmware:
        
    
    Bash
    
    ```
    sudo kernelstub -a "drm.edid_firmware=HDMI-A-1:edid/lg_ultrawide.bin"
    ```
    
    Isso força o kernel a acreditar que o monitor suporta nativamente a resolução reduzida, contornando a negociação falha.
    

### 6.2. Configuração de Gestos e Input (Touchpad)

O COSMIC utiliza `libinput`. Verifique se os gestos de 3 e 4 dedos estão ativos. Se houver conflito, edite o arquivo de configuração do compositor.

- Arquivo de Configuração: `~/.config/cosmic/com.system76.CosmicComp/v1/input.ron` (ou similar, a estrutura de arquivos RON do COSMIC é volátil em versões Alpha/Beta).
    
- Se os gestos não funcionarem, verifique se o usuário pertence ao grupo `input`:
    
    Bash
    
    ```
    sudo usermod -aG input $USER
    ```
    

---

## 7. Procedimento Fase 4: Rede, Áudio e Drivers Específicos

### 7.1. Estabilização da Rede Ethernet USB (Realtek)

O adaptador USB incluído ou embutido (Realtek RTL8153) sofre de suspensão agressiva.

1. **Identificação:** `lsusb` (Procure por Realtek Semiconductor Corp). Anote o ID (ex: `0bda:8153`).
    
2. **Regra UDEV (Desativar Autosuspend):**
    
    Crie o arquivo `/etc/udev/rules.d/50-usb-realtek.rules`:
    
    Bash
    
    ```
    ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="0bda", ATTR{idProduct}=="8153", ATTR{power/autosuspend}="-1"
    ```
    
3. **Recarregamento:** `sudo udevadm control --reload-rules && sudo udevadm trigger`.
    

### 7.2. Correção de Áudio Intel SST (PipeWire)

1. Verifique se o pacote `firmware-sof-signed` está instalado:
    
    Bash
    
    ```
    sudo apt install firmware-sof-signed
    ```
    
2. Se houver "crackling" (estalos) no áudio devido à latência do processador em economia de energia:
    
    - Edite `/usr/share/pipewire/pipewire-pulse.conf` (ou copie para `~/.config/pipewire/pipewire-pulse.conf`).
        
    - Altere `pulse.min.quantum` de `128/48000` para `1024/48000`. Isso aumenta ligeiramente a latência mas elimina falhas de buffer em CPUs ULV (Ultra Low Voltage) como o i5-1035G1.
        

---

## 8. Procedimento Fase 5: Otimização de Recursos (RAM e CPU)

### 8.1. ZRAM Tuning

O Pop!_OS vem com ZRAM. Vamos otimizar para 8GB de RAM física.

1. Edite ou crie `/etc/pop-os/zram-generator.conf`:
    
    Ini, TOML
    
    ```
    [zram0]
    zram-size = ram / 2
    compression-algorithm = zstd
    swap-priority = 1000
    ```
    
2. **Sysctl Tuning:** Edite `/etc/sysctl.d/99-pop-optimization.conf`:
    
    Ini, TOML
    
    ```
    # Atrasar swap em disco ao máximo, preferir ZRAM e Cache
    vm.swappiness = 180 
    # (Sim, 180. No kernel moderno com ZRAM, valor > 100 indica preferência por swap em ZRAM vs purgar cache de arquivos)
    vm.watermark_boost_factor = 0
    vm.watermark_scale_factor = 125
    ```
    
    _Explicação Técnica:_ `vm.swappiness` em 180 instrui o kernel a trocar memória anônima (programas) para o swap (ZRAM) agressivamente, mantendo o cache de arquivos (Page Cache) na RAM física. Isso torna o sistema muito mais responsivo ao abrir/fechar apps, pois o I/O de disco (NVMe) é evitado em favor da CPU (compressão ZRAM).
    

### 8.2. Gerenciamento Térmico e de Energia

Instale e habilite o TLP para gerenciamento de bateria, mas configure para não interferir na performance do COSMIC.

1. `sudo apt install tlp tlp-rdw`
    
2. `sudo systemctl enable --now tlp`
    
3. Edite `/etc/tlp.conf`:
    
    - `CPU_SCALING_GOVERNOR_ON_AC="performance"`
        
    - `CPU_SCALING_GOVERNOR_ON_BAT="powersave"`
        
    - `INTEL_GPU_MIN_FREQ_ON_AC=800` (Garante fluidez nas animações do COSMIC).
        

---

## 9. Procedimento Fase 6: Estratégia de Backup e Recuperação

### 9.1. Configuração do Timeshift

Com os subvolumes BTRFS configurados corretamente na Fase 2:

1. Instale: `sudo apt install timeshift`.
    
2. Wizard: Selecione **BTRFS**.
    
3. Localização: O dispositivo BTRFS criptografado será detectado automaticamente.
    
4. Agendamento:
    
    - **Boot:** Keep 3 (Segurança contra updates que quebram o boot).
        
    - **Daily:** Keep 5.
        
    - **Weekly:** Keep 2.
        
5. _Importante:_ Marque a opção para incluir `@home` nos backups apenas se tiver espaço suficiente no disco. Para um disco de 256GB, recomenda-se fazer backup do `@home` via ferramentas de backup de dados (ex: PikaBackup ou Vorta) para um disco externo, e usar o Timeshift apenas para o sistema (`@`).
    

---

## 10. Tabela Resumo de Configurações Críticas

|**Componente**|**Configuração Padrão (ASUS/Pop!_OS)**|**Configuração Otimizada (POP-2026)**|**Benefício Técnico**|
|---|---|---|---|
|**Armazenamento**|Intel VMD (RAID)|**AHCI (VMD Off)**|Permite detecção nativa NVMe e TRIM.|
|**Filesystem**|EXT4|**BTRFS (zstd:1)**|Snapshots instantâneos, economia de espaço (~30%).|
|**Boot**|Secure Boot On|**Secure Boot Off**|Compatibilidade irrestrita com drivers (VirtualBox, etc).|
|**Vídeo HDMI**|EDID Padrão (Failsafe)|**CVT-RB 50/60Hz**|Habilita 3440x1440 em porta HDMI 1.4 limitada.|
|**Swap**|Partição Criptografada (4GB)|**ZRAM (4GB) + Disk Swap (4GB)**|Maximiza RAM útil via compressão; evita I/O lento.|
|**Rede USB**|Driver `r8152` c/ Autosuspend|**Rule UDEV (No Suspend)**|Elimina desconexões da rede cabeada.|
|**Áudio**|Padrão|**SOF Firmware + Quantum Fix**|Corrige detecção de microfone e estalos no som.|

---

## 11. Conclusão Técnica

A execução deste Procedimento Operacional Padrão transforma o **ASUS VivoBook X515JA**, um equipamento de gama intermediária com limitações de I/O e armazenamento, em uma estação de trabalho Linux robusta e resiliente. A combinação do **Pop!_OS 24.04** com o sistema de arquivos **BTRFS** e compressão transparente mitiga a escassez de armazenamento do SSD de 256GB, enquanto o ajuste fino do **ZRAM** e **Swappiness** extrai o máximo desempenho dos 8GB de RAM disponíveis para o ambiente COSMIC.

A intervenção no nível de firmware (VMD e EDID) demonstra que a compatibilidade Linux em hardware moderno exige, frequentemente, um entendimento profundo das camadas de abstração de hardware que os fabricantes implementam para o ecossistema Windows. Ao seguir este guia, o usuário garante não apenas a funcionalidade básica, mas uma experiência de uso fluida, segura (Criptografia FDE) e recuperável (Snapshots).

---

**Fim do Documento**

_Responsável pela Elaboração: Especialista em Engenharia de Sistemas Linux_

_Data de Validação: 10/02/2026_
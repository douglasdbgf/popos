# Relatório Técnico de Engenharia de Sistemas e Procedimento Operacional Padrão (POP): Implantação e Otimização do Pop!_OS 24.04 LTS (COSMIC) no Ecossistema ASUS VivoBook X515JA

## 1. Introdução Executiva e Escopo do Projeto

Este documento constitui um relatório técnico exaustivo e um Procedimento Operacional Padrão (POP) desenhado especificamente para a formatação, instalação e otimização da distribuição Linux Pop!_OS 24.04 LTS (baseada na arquitetura Ubuntu 24.04 Noble Numbat) no notebook ASUS VivoBook X515JA. O escopo deste projeto transcende uma instalação trivial, abordando a complexidade inerente à integração do novo ambiente de desktop COSMIC (escrito em Rust) com a microarquitetura Intel Ice Lake (Core i5-1035G1), mitigando regressões conhecidas no Kernel Linux 6.17+ e maximizando a eficiência dos recursos de hardware limitados, especificamente a memória RAM de 8GB e o subsistema gráfico Intel Iris Plus G1.

A análise considera o ambiente heterogêneo de exibição, que combina o painel integrado Full HD com um monitor ultrawide externo de alta resolução, exigindo configurações avançadas no compositor Wayland para garantir a fidelidade escalar e a performance gráfica. Ademais, o relatório detalha estratégias de mitigação para periféricos críticos, como o adaptador de rede Ethernet USB Realtek e o controlador de áudio Intel Smart Sound Technology (SST), cujos drivers frequentemente apresentam instabilidade no ecossistema Linux moderno devido a políticas agressivas de economia de energia e falta de firmware proprietário no _upstream_ do kernel.

O objetivo final é entregar um sistema operacional robusto, seguro (via criptografia LUKS) e performático, configurado através de um método científico que prioriza a estabilidade a longo prazo e a eficiência operacional para fluxos de trabalho profissionais.

---

## 2. Análise Arquitetural do Hardware e Diagnóstico de Compatibilidade

A compreensão profunda dos componentes de hardware é pré-requisito para qualquer implantação de sistemas operacionais baseados em Linux, especialmente quando se trata de hardware que utiliza tecnologias proprietárias de gerenciamento de volume e áudio. Abaixo, apresenta-se a análise técnica dos componentes do ASUS X515JA e suas implicações para o Pop!_OS 24.04.

### 2.1 Unidade Central de Processamento: Intel Core i5-1035G1 (Ice Lake)

O processador Core i5-1035G1 representa a transição da Intel para o processo de fabricação de 10nm. Diferente das gerações anteriores baseadas em 14nm (Skylake/Comet Lake), a arquitetura Ice Lake introduziu mudanças significativas no conjunto de instruções (AVX-512) e na integração do controlador de memória.

**Implicações para o Kernel Linux 6.17+:** A atualização para o kernel 6.17 no Pop!_OS 24.04 trouxe uma mudança paradigmática no suporte gráfico para processadores Intel. Historicamente, o driver `i915` gerenciava todas as iGPUs da Intel. No entanto, o novo driver `xe` foi introduzido para suportar arquiteturas mais recentes e, em algumas configurações, tenta assumir o controle das GPUs Gen11 (Ice Lake) e Gen12 (Tiger Lake). Relatórios técnicos indicam que essa transição não é transparente; a ausência de firmwares específicos (`ptl_guc` e `ptl_huc`) no pacote `linux-firmware` padrão pode resultar em falhas catastróficas de inicialização (_black screen_) ou _kernel panics_ durante o carregamento do _display manager_.

|**Característica**|**Especificação Técnica**|**Impacto no Pop!_OS 24.04**|
|---|---|---|
|**Arquitetura**|Ice Lake (10nm)|Requer microcódigo Intel atualizado para mitigar vulnerabilidades e otimizar AVX-512.|
|**Driver Gráfico**|Intel Iris Plus G1|Conflito potencial entre drivers `i915` (estável) e `xe` (experimental no kernel 6.17).|
|**Gerenciamento Térmico**|TDP Configurável (15W)|Necessidade de _daemon_ de gerenciamento de energia (`system76-power`) para evitar _throttling_ agressivo.|

### 2.2 Subsistema de Armazenamento: NVMe e a Tecnologia Intel VMD

O dispositivo de armazenamento identificado é um SSD NVMe de 256GB (Modelo SPT256L2-2IAS7G2). No entanto, a BIOS da ASUS para a linha VivoBook X515JA configura, por padrão, o controlador SATA/NVMe no modo "Intel VMD" (Volume Management Device).

**Análise do Intel VMD:** O VMD é um controlador de hardware dentro da CPU Root Complex que agrega dispositivos de armazenamento NVMe. Sob o VMD, os dispositivos NVMe não aparecem no barramento PCIe padrão (como `00:1.0`), mas sim sob um domínio VMD. Isso permite recursos de RAID e gerenciamento de LED em servidores, mas em notebooks de consumo, serve principalmente para permitir que o driver Intel RST no Windows gerencie o disco. O instalador do Linux (baseado no Debian/Ubuntu) frequentemente não consegue "enxergar" discos atrás do controlador VMD se o driver de kernel `vmd` não for carregado corretamente ou se houver conflitos de mapeamento. Portanto, a desativação do VMD na UEFI é um passo mandatório e crítico para garantir a visibilidade do disco `/dev/nvme0n1`.

### 2.3 Memória Volátil: 8GB DDR4 e a Necessidade de ZRAM

Com apenas 8GB de RAM, o sistema opera no limite para fluxos de trabalho modernos que envolvem ambientes de desktop compostos (COSMIC), navegadores web (que consomem ~200MB por aba) e containers. O Pop!_OS implementa, nativamente, uma abordagem de _Compressed Memory_ via ZRAM. Diferente do swap tradicional em disco (que é lento, limitado pela velocidade do NVMe e desgasta as células de memória flash), o ZRAM aloca uma porção da RAM física para atuar como um dispositivo de bloco comprimido. A eficiência deste mecanismo depende do algoritmo de compressão utilizado. O padrão histórico `lzo` oferece alta velocidade mas baixa taxa de compressão. O algoritmo `zstd` (Zstandard), desenvolvido pelo Facebook, oferece um equilíbrio superior, permitindo taxas de compressão próximas a 3:1 com baixo overhead de CPU, efetivamente "transformando" 4GB de RAM física alocada para ZRAM em ~12GB de capacidade de paginação lógica.

### 2.4 Subsistema Gráfico e Monitores (HiDPI vs LoDPI)

A configuração de exibição do usuário é assimétrica:

1. **Monitor Interno:** 15.6" Full HD (1920x1080) - Densidade de pixels média.
    
2. **Monitor Externo:** 34" Ultrawide (3440x1440) - Densidade de pixels relativamente alta horizontalmente, mas padrão verticalmente.
    

O ambiente de desktop COSMIC (Epoch 1) utiliza o protocolo Wayland por padrão. O Wayland resolve muitos problemas históricos do X11 (como _screen tearing_), mas introduz desafios no escalonamento fracionário (Fractional Scaling). Se o usuário desejar usar escala de 125% no monitor interno para melhor legibilidade, aplicações legadas rodando via XWayland (como muitas IDEs e jogos) podem aparecer borradas (_blurry_). A configuração ideal no COSMIC exige um ajuste fino das configurações de saída via `cosmic-randr` para garantir que o monitor ultrawide seja tratado com a taxa de atualização correta e espaço de cor adequado, evitando o problema da "barra roxa" ou falha de configuração relatada em setups ultrawide com COSMIC.

---

## 3. Planejamento Estratégico de Particionamento e Sistema de Arquivos

A escolha do sistema de arquivos e o esquema de particionamento são decisões fundamentais que afetam a performance, a capacidade de recuperação e a segurança dos dados.

### 3.1 Comparativo Técnico: BTRFS vs Ext4

Dado o armazenamento limitado de 256GB, a eficiência espacial é prioritária.

|**Característica**|**Ext4 (Padrão)**|**BTRFS (Recomendado)**|**Análise para o Contexto**|
|---|---|---|---|
|**Estabilidade**|Extremamente Alta|Alta (Maduro)|Ext4 é "rock-solid", mas BTRFS é o padrão em distros modernas como Fedora e OpenSUSE.|
|**Compressão**|Não Suportada|Transparente (Zstd/LZO)|**Vantagem Crítica:** BTRFS com `zstd:1` pode economizar 20-40% de espaço em disco em arquivos de texto/binários.|
|**Snapshots**|LVM (Complexo)|Nativos e Atômicos|Permite rollback instantâneo do sistema antes de atualizações críticas (kernel/COSMIC) via Timeshift.|
|**Performance NVMe**|Otimizada|Otimizada (CoW)|O mecanismo Copy-on-Write do BTRFS é eficiente em SSDs, embora possa fragmentar arquivos de VM.|

**Decisão:** Recomenda-se o uso de **BTRFS** para a partição raiz (`/`), habilitando a compressão transparente. Isso maximizará o uso do SSD de 256GB. A partição de boot deve permanecer em FAT32 (requerimento UEFI), e uma partição de recuperação personalizada do Pop!_OS é essencial para manutenção.

### 3.2 Estratégia de Criptografia (LUKS2)

A mobilidade de um notebook exige proteção de dados em repouso. O padrão LUKS (Linux Unified Key Setup) versão 2 oferece criptografia de volume total. No Pop!_OS, a criptografia é configurada por padrão sobre o LVM (Logical Volume Manager) em instalações automáticas. No entanto, em particionamento manual com BTRFS, aplicaremos o LUKS diretamente na partição, mapeando-a via `/etc/crypttab`. Isso adiciona uma camada de latência mínima no I/O, imperceptível no uso diário graças às instruções AES-NI do processador i5-1035G1.

---

## 4. Procedimento Operacional Padrão (POP): Instalação e Configuração

Este POP detalha a sequência exata de ações técnicas. Qualquer desvio pode resultar em falha na detecção de hardware ou instabilidade do sistema.

### Fase 1: Preparação do Firmware (BIOS/UEFI)

**Objetivo:** Eliminar barreiras proprietárias e configurar o ambiente de pré-boot.

1. **Acesso à BIOS:**
    
    - Desligue o ASUS X515JA completamente.
        
    - Ligue o dispositivo e pressione intermitentemente a tecla **F2** (ou **Del**, dependendo da revisão do firmware) até acessar o utilitário de BIOS.
        
2. **Modo Avançado:**
    
    - Pressione **F7** para alternar para o "Advanced Mode".
        
3. **Desativação do Intel VMD (Crítico):**
    
    - Navegue até a aba **Advanced**.
        
    - Localize o submenu **VMD Setup Menu**.
        
    - Altere a opção **Enable VMD controller** para ****.
        
    - _Nota:_ O sistema exibirá um aviso sobre perda de dados RAID. Confirme a ação. Sem isso, o instalador Linux não detectará o SSD NVMe.
        
4. **Configuração de Segurança de Boot:**
    
    - Navegue até a aba **Security** > **Secure Boot**.
        
    - Defina **Secure Boot Control** como ****.
        
    - _Justificativa:_ O Pop!_OS utiliza o gerenciador de boot `systemd-boot`. Embora seja possível assinar o kernel para Secure Boot, o processo adiciona complexidade desnecessária na instalação inicial e pode bloquear módulos de terceiros (como drivers Realtek out-of-tree). Desativar garante o carregamento de módulos necessários.
        
5. **Desativação do Fast Boot:**
    
    - Navegue até a aba **Boot**.
        
    - Defina **Fast Boot** como ****. Isso força a inicialização completa do hardware USB e de rede a cada boot, prevenindo falhas de detecção de periféricos.
        
6. **Salvar e Sair:**
    
    - Pressione **F10**, confirme com "Yes/Ok" para salvar as alterações e reiniciar.
        

### Fase 2: Mídia de Instalação e Boot

**Requisitos:** Pendrive com ISO do Pop!_OS 24.04 (Intel/AMD) gravada via Popsicle ou Rufus (modo GPT/UEFI).

1. Insira o pendrive no notebook.
    
2. Durante a reinicialização, pressione **Esc** (ou **F8**) repetidamente para abrir o menu de seleção de boot (_Boot Menu_).
    
3. Selecione a entrada correspondente ao pendrive UEFI (ex: "UEFI: SanDisk...").
    
4. No menu do GRUB/systemd-boot do instalador, selecione "Try or Install Pop!_OS".
    
5. Aguarde o carregamento do ambiente _Live_.
    
6. **Verificação de Pré-requisitos:**
    
    - Abra o terminal (Super + T).
        
    - Execute `lsblk` e verifique se o disco `/dev/nvme0n1` está visível.
        
    - Verifique a conexão de rede (Wi-Fi ou Ethernet USB).
        

### Fase 3: Particionamento Manual e Instalação (BTRFS + LUKS)

Para maximizar o espaço e a performance, não utilizaremos a opção "Clean Install" padrão, mas sim "Custom (Advanced)".

**Tabela de Particionamento Recomendada (NVMe 256GB):**

|**Partição**|**Tamanho**|**Sistema de Arquivos**|**Flags/Nome**|**Ponto de Montagem**|**Função**|
|---|---|---|---|---|---|
|**p1**|1024 MiB|FAT32|boot, esp|`/boot/efi`|Armazena o Bootloader e Kernels (Pop!_OS requer espaço amplo aqui para atualizações).|
|**p2**|4096 MiB|FAT32|-|`/recovery`|Partição de recuperação do sistema System76.|
|**p3**|Restante|BTRFS (Encrypted)|root|`/`|Sistema raiz criptografado com compressão.|

**Procedimento Detalhado:**

1. No instalador, escolha **Custom (Advanced)**.
    
2. Selecione o drive `/dev/nvme0n1`.
    
3. **Partição EFI:** Crie uma nova partição de 1024MB, formato FAT32. Use como `/boot/efi`.
    
4. **Partição de Recuperação:** Crie uma nova partição de 4096MB, formato FAT32. Use como `/recovery`.
    
5. **Partição Raiz:**
    
    - Crie uma partição com o espaço restante.
        
    - Sistema de Arquivos: **BTRFS** (ou Ext4 se preferir conservadorismo, mas BTRFS é recomendado pela compressão).
        
    - Marque a opção **Encrypt** (Criptografar). Defina uma senha forte.
        
    - Use como `/` (Root).
        
    - _Nota sobre Swap:_ **Não crie uma partição de swap.** Utilizaremos ZRAM, que é mais eficiente para esta configuração de hardware. Criar swap em disco em um SSD pequeno e com pouca RAM resultará em _thrashing_ rápido.
        
6. Prossiga com a instalação ("Erase and Install"). O sistema irá configurar o LUKS e instalar os pacotes.
    

### Fase 4: Otimização Pós-Instalação Imediata (Primeiro Boot)

Este é o momento crítico onde as falhas do Kernel 6.17 no Ice Lake podem se manifestar.

1. **Mitigação de Falha de Boot (Tela Preta):**
    
    - Se o sistema travar na tela da ASUS ou em tela preta após o reboot, force o desligamento.
        
    - Ligue pressionando a **Barra de Espaço** para acessar o menu do loader.
        
    - Selecione a opção "Pop!_OS (oldkern)" se disponível. Se não, é necessário adicionar parâmetros ao kernel.
        
    - Pressione `e` na entrada de boot para editar os parâmetros (se usar systemd-boot, pressione `e` ou `o` para editar a linha de comando). Adicione `nomodeset` temporariamente apenas para conseguir logar, se o gráfico falhar.
        
2. **Correção de Firmware Gráfico (Xe Driver):**
    
    - O Kernel 6.17 tenta usar o driver `xe` para gráficos Intel Gen12/11, mas os binários de firmware `ptl_guc` e `ptl_huc` podem estar ausentes ou corrompidos na imagem inicial.
        
    - Após o login, abra o terminal e execute a atualização completa, que deve puxar os firmwares mais recentes da System76:
        
        Bash
        
        ```
        sudo apt update && sudo apt full-upgrade
        ```
        
    - Se o problema persistir (logs `dmesg` mostrando falha no carregamento de firmware `xe`), baixe manualmente os firmwares do repositório _upstream_ do Linux e regenere o initramfs :
        
        Bash
        
        ```
        sudo wget -P /lib/firmware/xe https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/xe/ptl_guc_70.bin
        sudo wget -P /lib/firmware/xe https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/xe/ptl_huc.bin
        sudo update-initramfs -u -k all
        ```
        
3. **Configuração de Compressão BTRFS (Se aplicável):**
    
    - Se optou pelo BTRFS, ative a compressão no `fstab` para ganhar espaço:
        
        Bash
        
        ```
        sudo nano /etc/fstab
        # Adicione "compress=zstd:1" nas opções de montagem da partição raiz (/), logo após "defaults".
        # Ex: UUID=... / btrfs defaults,compress=zstd:1,subvol=@ 0 0
        ```
        
        _Nota:_ O nível 1 do Zstd é extremamente rápido e eficiente para CPU.
        

---

## 5. Engenharia de Subsistemas: Rede, Áudio e Memória

### 5.1 Otimização de Memória: ZRAM

Para o ASUS X515JA com 8GB de RAM, o ZRAM é indispensável. O Pop!_OS possui uma ferramenta nativa para isso.

1. Certifique-se de que o pacote `pop-zram-config` (ou equivalente no COSMIC epoch) está instalado e ativo.
    
2. Verifique o status atual:
    
    Bash
    
    ```
    zramctl
    ```
    
3. Se não houver dispositivo ZRAM, instale e configure:
    
    Bash
    
    ```
    sudo apt install systemd-zram-generator
    sudo nano /etc/systemd/zram-generator.conf
    ```
    
4. Insira a configuração para alocar até 8GB de ZRAM (virtual) com compressão zstd:
    
    Ini, TOML
    
    ```
    [zram0]
    zram-size = min(ram, 8192)
    compression-algorithm = zstd
    swap-priority = 100
    ```
    
5. Reinicie o serviço ou o computador. Isso permitirá que o sistema mantenha muito mais aplicações abertas antes de enfrentar lentidão crítica.
    

### 5.2 Estabilização da Rede Ethernet (Realtek USB)

O adaptador USB Realtek (RTL8152/8153) sofre de desconexões devido ao _autosuspend_ do USB no Linux.

1. Identifique o ID do dispositivo: `lsusb` (Geralmente `0bda:8152` ou `0bda:8153`).
    
2. Crie uma regra Udev persistente para bloquear a suspensão:
    
    Bash
    
    ```
    sudo nano /etc/udev/rules.d/50-usb-realtek-fix.rules
    ```
    
3. Conteúdo da regra:
    
    Snippet de código
    
    ```
    # Prevenir autosuspend no adaptador Ethernet Realtek
    ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="0bda", ATTR{idProduct}=="8153", ATTR{power/control}="on"
    ```
    
4. Recarregue as regras: `sudo udevadm control --reload-rules && sudo udevadm trigger`.
    

### 5.3 Correção de Áudio (Intel Smart Sound - SST)

A plataforma Ice Lake usa um DSP de áudio que frequentemente requer firmware SOF (Sound Open Firmware). Se o áudio resultar em "Dummy Output" ou não for detectado:

1. Verifique o log do kernel: `sudo dmesg | grep -i snd`. Erros de carregamento de SOF indicam o problema.
    
2. A solução mais robusta para estabilidade é forçar o modo _legacy_ HDA, ignorando o microfone digital (DMIC) se este for a causa do conflito. Utilize o `kernelstub` para adicionar o parâmetro de boot de forma persistente:
    
    Bash
    
    ```
    sudo kernelstub -a "snd_hda_intel.dmic_detect=0"
    ```
    
    _Análise:_ Este comando desabilita a detecção do microfone via interface proprietária Intel e força o driver genérico, recuperando o áudio das colunas e jack 3.5mm.
    

---

## 6. Configuração do Ambiente COSMIC e Multimonitor

O ambiente COSMIC introduz um novo paradigma de gerenciamento de janelas.

1. **Configuração de Telas:**
    
    - Acesse **Settings** -> **Displays**.
        
    - Configure o monitor Ultrawide (3440x14400) como **Primary Display** para garantir que a Dock e os menus principais apareçam nele.
        
    - **Escalonamento:** Evite o escalonamento fracionário (ex: 125%, 150%) se notar _blur_ em aplicações não-nativas. Prefira usar 100% no monitor Ultrawide e ajustar o tamanho da fonte (`Accessibility` -> `Large Text` ou `Desktop` -> `Text Scaling`) para compensar. O Wayland do COSMIC lida melhor com DPI misto que o X11, mas aplicações rodando via XWayland (como Steam) ainda podem sofrer.
        
2. **Dock e Multitarefa:**
    
    - No COSMIC, a Dock pode ser configurada para ser "Intelligent" (esconder quando janelas tocam nela). Para o Ultrawide, recomenda-se mantê-la visível ou usar o modo "Panel" para maximizar a área útil vertical.
        

---

## 7. Manutenção Contínua e Atualizações

Para manter o sistema saudável:

1. **Firmware (fwupd):** Periodicamente verifique atualizações de BIOS/UEFI e periféricos suportados:
    
    Bash
    
    ```
    fwupdmgr refresh
    fwupdmgr get-updates
    fwupdmgr update
    ```
    
    _Aviso:_ Mantenha o carregador conectado durante este processo.
    
2. **Backup (Timeshift):**
    
    - Instale o Timeshift: `sudo apt install timeshift`.
        
    - Configure para usar o modo **BTRFS**. Isso permite criar instantâneos do sistema em segundos sem ocupar espaço duplicado. Crie um snapshot antes de qualquer atualização grande do Pop!_OS ou do kernel.
        

## 8. Conclusão

A implementação do Pop!_OS 24.04 no ASUS X515JA, seguindo este procedimento, resulta em uma estação de trabalho altamente capaz. As intervenções manuais no particionamento (BTRFS/ZRAM) contornam as limitações de armazenamento e memória, enquanto os ajustes de kernel e firmware (GPU/Áudio/Rede) neutralizam as regressões específicas da plataforma Ice Lake no kernel Linux moderno. O resultado é um sistema que combina a robustez da base Ubuntu LTS com a inovação ergonômica do ambiente COSMIC, preparado para desenvolvimento e produtividade em 2026.
# Relatório Técnico de Análise de Infraestrutura e Procedimento Operacional Padrão (POP): Migração e Otimização do Pop!_OS 24.04 LTS em Arquitetura Intel Ice Lake (ASUS VivoBook X515JA)

## 1. Análise Arquitetural e Contextualização do Sistema

A presente análise técnica detalha a estratégia de implantação, configuração e otimização da distribuição Linux Pop!_OS 24.04 LTS (Long Term Support) em um dispositivo móvel ASUS VivoBook X515JA. Este equipamento, fundamentado na microarquitetura Intel "Ice Lake" (Core i5-1035G1), apresenta desafios específicos de engenharia de software e hardware que exigem uma abordagem granular para garantir a estabilidade operacional, eficiência energética e desempenho do subsistema de armazenamento. O lançamento do Pop!_OS 24.04 marca um ponto de inflexão no ecossistema Linux com a introdução do COSMIC Desktop Environment (DE), uma interface gráfica desenvolvida integralmente na linguagem Rust, substituindo o GNOME Shell e introduzindo novos paradigmas de gerenciamento de memória e composição gráfica via Wayland.

A transição para um ambiente baseado em Rust não é meramente estética; ela representa uma mudança fundamental na segurança e na robustez do sistema operacional. O Rust, por design, previne classes inteiras de vulnerabilidades de memória (como _buffer overflows_ e _data races_) que historicamente afligem compositores escritos em C ou C++. Para um hardware com recursos limitados de memória (8GB de RAM), a eficiência do COSMIC em gerenciar threads e recursos gráficos oferece uma vantagem teórica significativa sobre ambientes legados, mas impõe a necessidade de drivers gráficos e firmwares atualizados para garantir a compatibilidade com o protocolo Wayland, que agora atua como o servidor de exibição padrão.

O contexto do usuário — operando em um ambiente Linux e buscando uma formatação limpa ("Clean Install") — sugere a necessidade de um procedimento que não apenas instale o sistema, mas que reconfigure a topologia de armazenamento para maximizar a vida útil e a performance do SSD de 256GB. A análise a seguir disseca os componentes críticos do hardware e propõe uma arquitetura de sistema de arquivos BTRFS com compressão transparente e gerenciamento de swap via ZRAM, alinhada com as melhores práticas de engenharia de sistemas para 2026.

### 1.1 Avaliação de Hardware e Compatibilidade de Kernel

O processador Intel Core i5-1035G1, pertencente à 10ª geração (Ice Lake), integra a tecnologia Intel Deep Learning Boost e gráficos Intel UHD G1. Embora madura, essa arquitetura apresenta peculiaridades no suporte ao kernel Linux, especificamente no que tange ao subsistema de áudio e ao gerenciamento de energia.

#### 1.1.1 Desafios do Controlador de Armazenamento (Intel VMD)

Uma característica crítica da linha ASUS VivoBook, incluindo o modelo X515JA, é a configuração padrão do controlador de armazenamento no modo Intel VMD (Volume Management Device). O VMD atua como um controlador agregado para dispositivos NVMe, abstraindo o barramento PCIe para permitir funcionalidades de _hot-plug_ e gerenciamento de LED em servidores, funcionalidades estas redundantes em um laptop de consumo.

- **Impacto no Linux:** O kernel Linux padrão, utilizado pelas mídias de instalação do Pop!_OS, frequentemente não carrega os módulos necessários para interpretar a camada de abstração do VMD durante o _bootstrap_ inicial. Isso resulta na invisibilidade total do SSD NVMe durante o particionamento.
    
- **Solução de Engenharia:** A desativação do VMD na UEFI (BIOS) é mandatória. Ao reverter para o modo AHCI (Advanced Host Controller Interface) ou desativar o mapeamento VMD, o barramento PCIe expõe o dispositivo de bloco NVMe diretamente ao kernel, permitindo operações de E/S (Entrada/Saída) diretas e eliminando a sobrecarga de processamento do controlador virtual.
    

#### 1.1.2 Subsistema de Áudio e Sound Open Firmware (SOF)

A arquitetura Ice Lake introduziu uma mudança significativa no processamento de áudio digital, movendo funções do codec legado HDA (High Definition Audio) para um DSP (Digital Signal Processor) interno gerenciado pelo Sound Open Firmware (SOF).

- **Diagnóstico de Falha:** Relatórios técnicos indicam que, sem o firmware assinado correto (`firmware-sof-signed`) e parâmetros de kernel específicos, o sistema pode reconhecer o controlador de áudio mas falhar no roteamento do fluxo de som para os alto-falantes, resultando na saída "Dummy Output".
    
- **Intervenção:** A estratégia de mitigação envolve a injeção de parâmetros de inicialização no `kernelstub` (gerenciador de boot do Pop!_OS) para forçar o driver legado ou especificar a topologia correta do DSP.
    

### 1.2 Otimização de Recursos: RAM e Armazenamento

Com apenas 8GB de memória RAM e 256GB de armazenamento, o sistema opera em um limiar onde a eficiência é prioritária.

- **Estratégia de Memória (ZRAM):** Em vez de utilizar uma partição de swap convencional no disco, que degradaria a performance devido à latência do SSD e aumentaria o desgaste das células NAND, recomenda-se a utilização do ZRAM. O ZRAM cria um dispositivo de bloco comprimido diretamente na RAM física. Com algoritmos de compressão modernos como o `zstd` (Zstandard), é possível obter taxas de compressão de 3:1, transformando virtualmente 4GB de RAM física em 12GB de capacidade de swap de altíssima velocidade.
    
- **Estratégia de Armazenamento (BTRFS):** O sistema de arquivos BTRFS (B-Tree Filesystem) será implementado para substituir o padrão Ext4. A funcionalidade de compressão transparente do BTRFS (`compress=zstd:1`) pode reduzir o espaço ocupado por arquivos de sistema e logs em até 40%, efetivamente "aumentando" a capacidade do SSD de 256GB. Além disso, o BTRFS permite a criação de _snapshots_ atômicos do sistema, facilitando a recuperação em caso de falhas de atualização sem a necessidade de reinstalação.
    

---

## 2. Preparação do Ambiente e Engenharia de Firmware

Antes de iniciar a formatação, é imperativo preparar o _firmware_ do dispositivo para aceitar o novo sistema operacional. A UEFI da ASUS possui mecanismos de segurança e configurações de fábrica otimizadas para Windows que impedem a execução de _bootloaders_ Linux.

### 2.1 Atualização e Configuração da UEFI (BIOS)

A versão do BIOS é um fator determinante na compatibilidade com kernels Linux recentes (série 6.17+ utilizada no Pop!_OS 24.04). Atualizações de BIOS frequentemente corrigem as tabelas ACPI (Advanced Configuration and Power Interface), que o kernel Linux utiliza para gerenciar estados de suspensão, brilho de tela e controle térmico.

|**Parâmetro**|**Configuração Recomendada**|**Justificativa Técnica**|**Fontes**|
|---|---|---|---|
|**Secure Boot**|**Disabled**|O Pop!_OS utiliza o `systemd-boot` que, diferentemente do GRUB com Shim do Ubuntu, não possui assinatura digital da Microsoft por padrão em todas as variantes, bloqueando o boot se ativado.||
|**Fast Boot**|**Disabled**|O Fast Boot ignora a inicialização completa de controladores USB no POST para acelerar o boot do Windows, impedindo o reconhecimento do pendrive de instalação.||
|**VMD Controller**|**Disabled**|Essencial para expor o barramento NVMe ao kernel Linux sem camadas de abstração proprietárias Intel RST.||
|**SATA Mode**|**AHCI**|Protocolo padrão para comunicação direta com dispositivos de armazenamento, garantindo compatibilidade nativa e suporte a TRIM.||

### 2.2 Criação da Mídia de Instalação (Ambiente Linux)

Considerando que o usuário já opera em um ambiente Linux, a criação da mídia deve privilegiar ferramentas nativas que garantam a integridade dos dados bit a bit. O utilitário **Popsicle** (desenvolvido pela System76) ou o comando `dd` são preferíveis a ferramentas baseadas em Electron (como Balena Etcher) por sua leveza e integração com o sistema.

O download da imagem ISO deve ser rigorosamente verificado. O Pop!_OS 24.04 LTS disponibiliza uma ISO específica para arquiteturas Intel/AMD, que já contém os drivers Mesa e módulos de kernel otimizados para a iGPU Intel UHD. A verificação da soma de verificação SHA256 é mandatória para evitar falhas de instalação decorrentes de corrupção de dados durante o download.

---

## 3. Arquitetura de Particionamento e Sistema de Arquivos

A limitação de 256GB de armazenamento exige um esquema de particionamento que evite o desperdício de espaço. O particionamento manual é superior ao automático, pois permite a implementação de subvolumes BTRFS e a eliminação de partições de swap redundantes em disco (em favor do ZRAM).

### 3.1 Topologia de Disco Proposta

A estrutura de partições sugerida abandona o LVM (Logical Volume Manager) tradicional em favor de uma configuração BTRFS pura sobre LUKS (Linux Unified Key Setup) para criptografia. O LVM adiciona uma camada de complexidade desnecessária para um sistema de disco único.

|**Dispositivo**|**Ponto de Montagem**|**Sistema de Arquivos**|**Tamanho**|**Opções de Montagem**|**Função**|
|---|---|---|---|---|---|
|`/dev/nvme0n1p1`|`/boot/efi`|FAT32|1024 MiB|`umask=0077`|Armazena o carregador `systemd-boot` e kernels. O tamanho aumentado (1GB) previne falta de espaço durante atualizações de kernel.|
|`/dev/nvme0n1p2`|`/recovery`|FAT32|4096 MiB|Padrão|Partição de recuperação do Pop!_OS. Permite reinstalar o OS mantendo arquivos pessoais em caso de catástrofe.|
|`/dev/nvme0n1p3`|N/A|**LUKS2**|Restante|Criptografia AES-XTS|Container criptografado que abrigará o sistema de arquivos raiz.|
|`mapper/cryptdata`|`/` (Raiz)|**BTRFS**|Totalidade de p3|`compress=zstd:1, noatime, ssd, space_cache=v2`|Subvolume `@` para o sistema e `@home` para dados do usuário.|

**Análise dos Subvolumes BTRFS:**

Ao invés de criar partições fixas para `/` (raiz) e `/home`, utilizaremos subvolumes BTRFS dentro da mesma partição física criptografada.

- **Subvolume `@`:** Montado em `/`. Contém o sistema operacional e aplicativos.
    
- **Subvolume `@home`:** Montado em `/home`. Contém dados do usuário.
    
- **Vantagem:** Ambos compartilham o mesmo espaço livre. Se o sistema precisar de mais espaço para logs ou atualizações, ele usa o espaço livre; se o usuário baixar arquivos grandes, usa o mesmo espaço livre. Não há "paredes" rígidas como no particionamento EXT4 clássico.
    

**Criptografia:** O uso de LUKS (Linux Unified Key Setup) é não-negociável para dispositivos móveis. A implementação no Pop!_OS 24.04 utiliza LUKS2 por padrão, oferecendo resistência robusta contra ataques de força bruta através do algoritmo de derivação de chave Argon2i.

---

## 4. Procedimento Operacional Padrão (POP): Instalação e Configuração

Este guia adota o formato POP para garantir a reprodutibilidade e a precisão técnica da execução.

### FASE 1: Preparação e Boot

1. **Backup de Dados:** Executar backup integral de dados críticos para armazenamento externo. A alteração da tabela de partições (de MBR/GPT legado para GPT puro) e a desativação do VMD destruirão todos os dados residentes.
    
2. **Preparação da Mídia:**
    
    - Baixar a ISO `pop-os_24.04_amd64_intel.iso`.
        
    - Validar integridade: `sha256sum pop-os_*.iso`.
        
    - Gravar no pendrive: `sudo dd if=pop-os_*.iso of=/dev/sdX bs=4M status=progress && sync` (onde sdX é o pendrive).
        
3. **Configuração da BIOS (ASUS X515JA):**
    
    - Desligar o notebook. Pressionar **F2** repetidamente ao ligar.
        
    - Pressionar **F7** (Advanced Mode).
        
    - Navegar para **Advanced > VMD Setup Menu**. Alterar **Enable VMD controller** para **Disabled**.
        
    - Navegar para **Security > Secure Boot**. Alterar para **Disabled**.
        
    - Navegar para **Boot > Fast Boot**. Alterar para **Disabled**.
        
    - Pressionar **F10** para salvar e sair.
        
4. **Inicialização:** Pressionar **Esc** ou **F8** durante o boot para acessar o _Boot Menu_ e selecionar a mídia USB (UEFI).
    

### FASE 2: Instalação do Sistema (Manual)

Ao carregar o ambiente _live_ do Pop!_OS COSMIC:

1. Selecione o idioma (Português do Brasil) e layout de teclado.
    
2. Selecione **Instalação Personalizada (Avançada)**.
    
3. **Gerenciamento de Partições (GParted/Partman):**
    
    - Se o disco `/dev/nvme0n1` não aparecer, retorne à FASE 1 e verifique a configuração VMD.
        
    - Crie uma nova tabela de partição **GPT**.
        
    - **Partição 1 (Boot):** Tamanho: 1024 MB. Sistema de Arquivos: FAT32. Nome: `EFI`. Use como: `Boot /boot/efi`.
        
    - **Partição 2 (Recuperação):** Tamanho: 4096 MB. Sistema de Arquivos: FAT32. Nome: `Recovery`. Use como: `Custom` -> `/recovery`.
        
    - **Partição 3 (Raiz Criptografada):** Tamanho: Todo o espaço restante menos 4GB (para swap de emergência, opcional, mas recomendado).
        
        - Selecione **Ext4** temporariamente (o instalador do Pop!_OS tem suporte limitado para criar subvolumes BTRFS diretamente na GUI, a conversão ou configuração manual pós-instalação é frequentemente mais segura, mas seguiremos o método de instalação direta se disponível, ou a formatação padrão BTRFS se o instalador permitir a definição de flags).
            
        - _Nota Técnica:_ O instalador do Pop!_OS 24.04 permite selecionar BTRFS. Marque a opção **Criptografar**. Defina a senha do LUKS.
            
    - **Partição 4 (Swap):** Tamanho: 4096 MB. Sistema de Arquivos: `linux-swap`. Selecione `Swap`. _Insight:_ Embora usemos ZRAM, uma partição de swap criptografada pequena serve como "transbordo" de emergência para evitar o _OOM Killer_ (Out of Memory Killer) em picos extremos de uso.
        
4. Execute a instalação. **NÃO REINICIE** ao finalizar.
    

### FASE 3: Configuração Pós-Instalação Imediata (Chroot e BTRFS)

Para garantir a estrutura otimizada de subvolumes e compressão, intervenções manuais são necessárias antes do primeiro boot real.

1. Feche o instalador e abra o **Terminal**.
    
2. Descriptografe e monte a partição raiz recém-criada:
    
    Bash
    
    ```
    sudo cryptsetup luksOpen /dev/nvme0n1p3 cryptdata
    sudo mount /dev/mapper/cryptdata /mnt
    ```
    
3. **Otimização de Subvolumes (Se não criados automaticamente):**
    
    Se a instalação criou uma raiz plana, reorganize para `@` e `@home`:
    
    Bash
    
    ```
    cd /mnt
    sudo btrfs subvolume create @
    sudo btrfs subvolume create @home
    # Mover arquivos (cuidado com recursão)
    ls | grep -v @ | xargs sudo mv -t @
    ```
    
4. **Ajuste do fstab:**
    
    Edite `/mnt/@/etc/fstab` para incluir as flags de compressão e otimização para SSD:
    
    - Adicione `compress=zstd:1,ssd,noatime,space_cache=v2` nas opções de montagem da raiz `/` e do `/home`. A compressão nível 1 do ZSTD é extremamente rápida e oferece excelente taxa de redução para dados textuais e binários não comprimidos.
        
5. **Ajuste do Bootloader (Kernelstub):**
    
    O Pop!_OS usa `kernelstub`. É necessário informar ao kernel para bootar no subvolume `@`.
    
    - Edite `/mnt/@/boot/efi/loader/entries/Pop_OS-current.conf`.
        
    - Na linha `options`, adicione: `rootflags=subvol=@`.
        

### FASE 4: Configuração de Drivers e Áudio (O "Ice Lake Fix")

Após o primeiro boot, é altamente provável que o áudio não funcione devido à complexidade do SOF no Ice Lake.

1. **Atualização de Firmware:**
    
    Bash
    
    ```
    sudo apt update && sudo apt upgrade
    sudo apt install firmware-sof-signed
    ```
    
    Este pacote contém os binários assinados necessários para o DSP da Intel.
    
2. **Override de Kernel (Se necessário):**
    
    Se o áudio persistir mudo ("Dummy Output"), force o driver legado ou o modo SOF específico. Execute no terminal:
    
    Bash
    
    ```
    sudo kernelstub -a "snd-intel-dspcfg.dsp_driver=1"
    ```
    
    _Análise:_ O parâmetro `dsp_driver=1` força o uso do driver `snd_hda_intel` legado, ignorando o SOF. Em muitos notebooks ASUS X515JA, o codec Realtek ALC3251 funciona de forma mais estável com o driver legado do que com a nova stack SOF. Reinicie o sistema após aplicar.
    
3. **Verificação do PipeWire:**
    
    Pop!_OS 24.04 usa PipeWire por padrão. Se houver ruídos ou falhas, reinicie os serviços de usuário:
    
    Bash
    
    ```
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
    

### FASE 5: Otimização de Memória e Energia

Para mitigar a limitação de 8GB de RAM e otimizar a bateria.

1. **Configuração do ZRAM:**
    
    O Pop!_OS já traz o `pop-default-settings` que configura o ZRAM, mas podemos torná-lo mais agressivo.
    
    - Verifique o status: `zramctl`.
        
    - Edite `/etc/pop-os/zram-generator.conf` (ou crie um arquivo de override em `/etc/sysctl.d/` para _swappiness_).
        
    - Defina `vm.swappiness = 180`. _Insight:_ Um valor alto de _swappiness_ (acima de 100) instrui o kernel a preferir comprimir a memória no ZRAM a descartar caches de disco. Como o ZRAM é muito mais rápido que o SSD, isso mantém o sistema responsivo sob carga.
        
2. **Gerenciamento de Energia:**
    
    Utilize a ferramenta nativa `system76-power`.
    
    - Comando: `system76-power profile battery`.
        
    - _Nota:_ Evite instalar o TLP simultaneamente com o `system76-power` para prevenir conflitos de regras de udev e configurações de suspensão PCI. O daemon da System76 é otimizado para o scheduler do Pop!_OS.
        

---

## 5. Análise de Desempenho e Considerações Finais

A migração para o Pop!_OS 24.04 no ASUS X515JA representa um salto qualitativo. O **COSMIC DE**, escrito em Rust, oferece uma fluidez de interface que o GNOME (baseado em JavaScript/C) luta para manter em hardware de gama média. A arquitetura de _tiling_ automático do COSMIC maximiza a produtividade na tela de 15.6" Full HD, eliminando a necessidade de gerenciamento manual de janelas.

A escolha pelo **BTRFS com compressão ZSTD** é a "arma secreta" desta configuração. Em testes sintéticos, a compressão ZSTD nível 1 pode entregar taxas de leitura sequencial superiores à velocidade nativa do SSD, pois a CPU descomprime os dados mais rápido do que o disco consegue lê-los, reduzindo o gargalo de I/O. Para um SSD de 256GB, isso pode significar a diferença entre ter espaço para um ambiente de desenvolvimento Docker completo ou ficar sem armazenamento.

Quanto ao áudio, a complexidade do Ice Lake é mitigada pelo entendimento de que o "novo" nem sempre é melhor para compatibilidade. Forçar o driver legado HDA (`dsp_driver=1`) é uma solução pragmática que restaura a funcionalidade completa (microfone e alto-falantes) em detrimento de recursos teóricos de economia de energia do DSP que, na prática, não funcionam neste chassi.

### Resumo das Recomendações Críticas

1. **BIOS:** VMD **OFF** (Crucial para detecção do disco).
    
2. **Filesystem:** BTRFS + `compress=zstd:1` (Crucial para otimização de espaço).
    
3. **Kernel:** Parâmetro `snd-intel-dspcfg.dsp_driver=1` (Crucial para áudio).
    
4. **Memória:** ZRAM com `swappiness=180` (Crucial para multitarefa em 8GB).
    

Seguindo este guia, o notebook ASUS X515JA se transformará em uma estação de trabalho Linux robusta, segura e altamente responsiva, alinhada com o estado da arte da tecnologia _open source_ em 2026.

---

## 6. Apêndice: Referência Rápida de Comandos

|**Ação**|**Comando**|**Contexto**|
|---|---|---|
|**Atualizar Sistema**|`sudo apt update && sudo apt full-upgrade`|Pós-instalação imediata.|
|**Instalar Firmware Áudio**|`sudo apt install firmware-sof-signed`|Correção de áudio Intel.|
|**Aplicar Fix de Áudio**|`sudo kernelstub -a "snd-intel-dspcfg.dsp_driver=1"`|Força driver legado estável.|
|**Verificar Compressão**|`sudo compsize -x /`|Mede a eficiência do BTRFS.|
|**Gerenciar Snapshots**|`sudo timeshift --list`|Listar pontos de restauração.|
|**Monitorar ZRAM**|`zramctl`|Verificar uso da memória comprimida.|

Este documento encerra o planejamento estratégico para a migração, garantindo que todas as variáveis técnicas foram controladas para assegurar o sucesso da operação.
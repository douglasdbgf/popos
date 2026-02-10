# Procedimento Operacional Padrão (POP): Engenharia de Implantação e Otimização do Pop!_OS 24.04 LTS (COSMIC Epoch) em Plataforma ASUS VivoBook X515JA

**Identificador do Documento:** POP-SYS-LINUX-ASUS-X515JA-2026

**Data de Emissão:** 10 de Fevereiro de 2026

**Revisão Técnica:** 1.0 (Versão Definitiva para Produção)

**Classificação:** Técnico Especializado / Infraestrutura de Sistemas

**Responsável Técnico:** Analista Sênior de Sistemas Linux e Arquitetura de Hardware

---

## 1. Introdução e Contextualização Estratégica

### 1.1 Objetivo e Escopo do Documento

O presente documento técnico constitui um Procedimento Operacional Padrão (POP) exaustivo, desenhado especificamente para a formatação e implantação do sistema operacional Pop!_OS 24.04 LTS no notebook ASUS VivoBook X515JA. Diferentemente de guias genéricos de instalação, este relatório foi meticulosamente adaptado para endereçar as idiossincrasias da arquitetura de hardware _Ice Lake_ da Intel, as restrições térmicas e energéticas do chassi ASUS, e as exigências de um fluxo de trabalho moderno que integra periféricos de alta resolução e conectividade de rede avançada.

A missão crítica deste procedimento é transcender a funcionalidade básica, elevando o equipamento a um estado de "estação de trabalho otimizada". Para tal, serão abordadas técnicas avançadas de gerenciamento de sistemas de arquivos (BTRFS com compressão transparente), gestão de memória virtual em cenários de escassez (ZRAM priorizado), e a configuração fina do novo ambiente de desktop COSMIC (baseado em Rust) sobre o protocolo Wayland, garantindo estabilidade gráfica em arranjos de múltiplos monitores com densidades de pixel mistas.

### 1.2 Análise do Cenário Operacional (Hardware e Software)

O equipamento alvo, ASUS VivoBook X515JA, apresenta um conjunto de especificações que, embora capaz, impõe desafios técnicos significativos para sistemas Linux modernos se não configurado corretamente. A análise preliminar identifica os seguintes pontos críticos de intervenção:

- **Processamento (Intel Core i5-1035G1):** A arquitetura _Ice Lake_ de 10nm introduziu mudanças significativas no gerenciamento de estados de energia (C-states) e na frequência de operação. Com um clock base de apenas 1.0GHz e um Turbo Boost agressivo, o escalonador de CPU do kernel Linux padrão (`schedutil` ou `powersave`) frequentemente falha em entregar a responsividade necessária para interfaces gráficas aceleradas, mantendo o processador em estados de baixa energia por tempo excessivo. A intervenção aqui exigirá a parametrização manual do driver `intel_pstate` ou a substituição pelo governador de desempenho da System76.
    
- **Memória (8GB RAM DDR4):** Para os padrões de 2026, 8GB de memória RAM é considerado o limiar mínimo para multitarefa produtiva, especialmente ao utilizar navegadores modernos baseados em Chromium e ambientes de desenvolvimento integrados. A instalação padrão do Pop!_OS utiliza uma partição _swap_ criptografada em disco, o que, em momentos de pressão de memória, causa degradação severa de performance (thrashing). A estratégia adotada neste POP inverterá essa lógica, priorizando a compressão de memória na RAM (ZRAM) para maximizar o throughput e minimizar a latência de I/O.
    
- **Armazenamento (SSD NVMe 256GB):** O modelo SPT256L2-2IAS7G2 opera sob a controladora Intel VMD (Volume Management Device) no firmware ASUS. O kernel Linux, historicamente, enfrenta dificuldades em enumerar dispositivos atrás dessa camada de abstração sem a configuração correta de módulos no _initramfs_. Além disso, a capacidade limitada de 256GB exige o uso de sistemas de arquivos com compressão transparente (BTRFS com algoritmo ZSTD) para garantir longevidade operacional.
    
- **Gráficos e Exibição:** A integração de um monitor Ultrawide (3440x1440p) via HDMI 1.4b na GPU Intel Iris Plus G1 apresenta desafios de largura de banda de pixel. O protocolo Wayland, mandatório no ambiente COSMIC, é rigoroso quanto à validação de EDID e _timings_. O procedimento detalhará a injeção de modos de vídeo customizados para garantir a estabilidade da taxa de atualização e a nitidez da imagem, contornando limitações de detecção automática.
    

### 1.3 Glossário e Convenções

Ao longo deste documento, a terminologia técnica seguirá os padrões da documentação do kernel Linux e da engenharia de sistemas. Comandos a serem executados no terminal serão apresentados em blocos de código monospaçados. Alertas de risco crítico, especialmente aqueles envolvendo manipulação de firmware (BIOS) e particionamento de disco, serão destacados para garantir a integridade dos dados e do hardware.

---

## 2. Análise Profunda de Compatibilidade e Firmware

Antes de iniciar qualquer procedimento de software, é imperativo preparar a camada de firmware do ASUS X515JA. A interação entre o BIOS/UEFI da ASUS e o kernel Linux define o sucesso da detecção de hardware.

### 2.1 Auditoria do Firmware (BIOS X515JA.310)

A versão de BIOS atual, 310, datada de abril de 2022, é estável, porém versões subsequentes (como a 311 ou 312 mencionadas em fóruns técnicos ) introduziram correções para a tabela ACPI que gerenciam melhor os estados de suspensão no Linux. No entanto, relatos indicam que atualizações de BIOS via Windows Update ou EZ Flash podem bloquear o _downgrade_ e, em casos raros, introduzir instabilidades no controle de ventoinhas.

**Diretriz Operacional:** Manteremos a versão 310 inicialmente. A atualização de BIOS só deve ser realizada se houver falhas críticas de hardware pós-instalação, dado que a versão 310 possui compatibilidade comprovada com kernels da série 6.x. Caso opte pela atualização, esta deve ser feita exclusivamente via utilitário EZ Flash na BIOS, utilizando um pendrive FAT32, nunca via ferramentas de OS automáticas.

### 2.2 O Controlador Intel VMD e o "Desaparecimento" do NVMe

Uma das causas mais frequentes de falha na instalação de Linux em laptops modernos com processadores Intel de 10ª, 11ª e 12ª geração é a tecnologia Intel VMD (Volume Management Device). No ASUS X515JA, o VMD atua como um controlador RAID por hardware, abstraindo o acesso direto ao barramento PCIe onde o SSD NVMe reside.

Embora o kernel Linux possua o módulo `vmd`, o instalador do Pop!_OS (e de base Ubuntu) muitas vezes não carrega este módulo cedo o suficiente no processo de boot, ou a implementação da ASUS oculta o dispositivo de bloco `/dev/nvme0n1` completamente do sistema operacional. Isso resulta em um instalador que carrega perfeitamente, mas informa "Nenhum disco detectado".

**Solução Técnica:** A desativação do controlador VMD na UEFI é mandatória. Isso expõe o SSD NVMe diretamente ao barramento PCI como um dispositivo AHCI/NVMe padrão, permitindo que o driver `nvme` do kernel Linux assuma o controle nativo, habilitando recursos como _TRIM_, gerenciamento de energia _APST_ (Autonomous Power State Transition) e acesso aos dados S.M.A.R.T..

### 2.3 Secure Boot e Assinatura de Módulos

O Pop!_OS suporta Secure Boot até certo ponto, com seu bootloader e kernel assinados. No entanto, o driver de rede Realtek USB 2.5G (`r8125`) e certos módulos de virtualização (VirtualBox, VMware) não são assinados pela chave da Microsoft ou da Canonical/System76 por padrão. Manter o Secure Boot ativado exigiria a criação de chaves MOK (Machine Owner Key) e a assinatura manual de módulos a cada atualização de kernel via DKMS, um processo propenso a falhas que pode resultar na perda de conectividade de rede após um _update_.

**Diretriz Operacional:** Para garantir a estabilidade do driver de rede proprietário Realtek e a flexibilidade do sistema, o Secure Boot será desativado. Isso elimina a camada de complexidade de assinatura de drivers de terceiros.

---

## 3. Planejamento da Infraestrutura de Armazenamento

A escolha do sistema de arquivos e o layout de particionamento são as decisões mais impactantes na performance e recuperabilidade do sistema a longo prazo.

### 3.1 Comparativo Técnico: BTRFS vs. Ext4

O instalador padrão do Pop!_OS sugere o uso de Ext4. Embora robusto e estável, o Ext4 é um sistema de arquivos de geração anterior que carece de funcionalidades essenciais para maximizar o uso de um SSD pequeno de 256GB.

|**Característica**|**Ext4 (Padrão)**|**BTRFS (Proposto)**|**Impacto no Contexto X515JA**|
|---|---|---|---|
|**Compressão**|Nenhuma|Transparente (ZSTD/LZO)|**Crítico:** BTRFS com `zstd:1` pode economizar 30-40% de espaço em disco, vital para o SSD de 256GB.|
|**Snapshots**|Não nativo (requer LVM)|Nativo, Atômico, Instantâneo|Permite reverter atualizações quebradas em segundos via Timeshift.|
|**Integridade**|Journaling apenas|Checksum de Dados e Metadados|Detecta corrupção silenciosa de dados (bit rot) no SSD.|
|**Performance**|Otimizado para HDD/SSD simples|Otimizado para NVMe/SSD|A compressão reduz a escrita no SSD, aumentando sua vida útil (TBW).|

**Decisão Técnica:** Implementaremos **BTRFS** com compressão **zstd:1**. O algoritmo Zstandard no nível 1 oferece uma taxa de compressão excepcional com impacto de CPU negligenciável para o i5-1035G1, que possui aceleração de instruções vetoriais. A leitura de dados comprimidos é, paradoxalmente, mais rápida que a leitura de dados brutos, pois a CPU descomprime os dados mais rapidamente do que o barramento consegue ler o volume físico maior de dados não comprimidos.

### 3.2 Arquitetura de Subvolumes BTRFS

Para viabilizar _snapshots_ de sistema que não afetem os dados do usuário (por exemplo, reverter uma atualização do sistema sem perder os documentos trabalhados hoje), adotaremos o layout de subvolumes "estilo Ubuntu/Debian":

- `@` (montado em `/`): Contém o sistema operacional, bibliotecas e executáveis.
    
- `@home` (montado em `/home`): Contém dados do usuário.
    
    Isso permite que ferramentas como o **Timeshift** façam backup apenas do `@`, permitindo restaurações seguras do sistema operacional.
    

### 3.3 Estratégia de Criptografia (LUKS)

A segurança de dados em laptops é não-negociável. Utilizaremos LUKS (Linux Unified Key Setup) para criptografia total do disco (Full Disk Encryption - FDE). O processador i5-1035G1 suporta instruções AES-NI, o que significa que o impacto de performance da criptografia/descriptografia em tempo real é imperceptível para o usuário final. O Pop!_OS gerencia isso nativamente, mas configuraremos o LVM (Logical Volume Manager) dentro do container LUKS para flexibilidade futura.

---

## 4. Procedimento de Preparação do Ambiente (Pré-Instalação)

Esta fase descreve a preparação física e lógica do equipamento.

### 4.1 Criação da Mídia de Instalação Otimizada

1. **Download da ISO:** Obtenha a imagem `pop-os_24.04_amd64_intel_*.iso` mais recente do site oficial da System76. Verifique o checksum SHA256 para garantir a integridade do download.
    
2. **Gravação:** Utilize preferencialmente o **Balena Etcher** ou o modo `dd` (se em Linux/Mac) para gravar a imagem em um pendrive USB 3.0 de alta qualidade. Evite ferramentas que alteram o bootloader da ISO (como algumas configurações antigas do Rufus), pois o Pop!_OS utiliza `systemd-boot` e não GRUB em sistemas UEFI.
    
3. **Preparação de Drivers Offline:** Como o adaptador de rede Ethernet é um Realtek USB 2.5G que pode não ter suporte _out-of-the-box_ completo no kernel da ISO live, é prudente baixar o pacote `.deb` do driver `r8125` ou o código-fonte em um segundo pendrive, caso o Wi-Fi também falhe (embora improvável com o Intel CNVi).
    

### 4.2 Configuração do Firmware ASUS (BIOS/UEFI)

Este é o passo onde a maioria das instalações falha. Siga rigorosamente a sequência:

1. **Acesso ao BIOS:** Com o notebook desligado, pressione e mantenha **F2**, depois pressione o botão **Power**. Mantenha **F2** pressionado até a tela de configuração surgir.
    
2. **Modo Avançado:** Pressione **F7** para acessar o "Advanced Mode".
    
3. **Desativar VMD (Crucial):**
    
    - Navegue para a aba **Advanced**.
        
    - Entre no menu **VMD Setup Menu**.
        
    - Altere **Enable VMD controller** para ****.
        
    - _Nota:_ Um aviso sobre perda de dados RAID surgirá. Confirme.
        
4. **Desativar Secure Boot:**
    
    - Navegue para a aba **Security**.
        
    - Selecione **Secure Boot**.
        
    - Altere **Secure Boot Control** para ****.
        
5. **Desativar Fast Boot:**
    
    - Navegue para a aba **Boot**.
        
    - Altere **Fast Boot** para ****. Isso garante que o hardware seja totalmente reinicializado e detectado a cada boot.
        
6. **Salvar e Sair:** Pressione **F10**, confirme com **Yes**.
    

### 4.3 Backup de Firmware NVMe

O modelo de SSD NVMe SPT256L2-2IAS7G2 possui relatos de firmware que podem se beneficiar de atualizações para melhor compatibilidade com estados de energia APST do Linux. Embora a atualização de firmware de disco seja arriscada, recomenda-se anotar a versão atual do firmware (visível na BIOS ou via comando `sudo nvme list` no ambiente live) para verificação posterior no banco de dados do fabricante.

---

## 5. Execução da Instalação do Sistema Operacional

Nesta fase, executaremos a instalação manual para implementar a arquitetura BTRFS planejada.

### 5.1 Inicialização do Ambiente Live

1. Insira o pendrive de instalação.
    
2. Ligue o notebook pressionando **ESC** repetidamente para abrir o menu de boot.
    
3. Selecione a entrada UEFI correspondente ao seu pendrive (ex: "UEFI: SanDisk...").
    
4. No menu do Pop!_OS, selecione "Try or Install Pop!_OS".
    

### 5.2 Particionamento Manual (Custom Advanced)

Ao abrir o instalador, selecione o idioma e teclado. Na tela de tipo de instalação, escolha **Custom (Advanced)**.

Você verá o disco `/dev/nvme0n1`. Se ele não aparecer, o VMD não foi desativado corretamente.

**Procedimento de Particionamento:**

1. **Limpeza:** Se houver partições antigas, apague-as para ter o disco "Unallocated".
    
2. **Partição 1 (Boot/EFI):**
    
    - Clique em "Unallocated" -> "+" (Criar).
        
    - Tamanho: **1024 MiB**.
        
    - File System: **fat32**.
        
    - Use as: **Boot / EFI**.
        
3. **Partição 2 (Recuperação):**
    
    - Clique em "Unallocated" -> "+".
        
    - Tamanho: **4096 MiB**.
        
    - File System: **fat32**.
        
    - Use as: **Custom** -> Digite `/recovery`.
        
4. **Partição 3 (Swap):**
    
    - Clique em "Unallocated" -> "+".
        
    - Tamanho: **4096 MiB**.
        
    - Use as: **Linux Swap**.
        
    - _Nota:_ Marque a opção de criptografia se disponível para o swap, embora o Pop!_OS costume criptografar o swap nativamente com uma chave aleatória a cada boot se não for usada hibernação.
        
5. **Partição 4 (Raiz/Sistema):**
    
    - Clique em "Unallocated" -> "+".
        
    - Tamanho: **Restante do espaço**.
        
    - File System: **btrfs**.
        
    - **Encrypt:** Marque esta caixa. Defina uma senha forte.
        
    - Use as: **Root (/)**.
        

**Atenção Crítica:** Após configurar as partições, clique em "Erase and Install". O sistema iniciará a instalação. **NÃO REINICIE** quando a instalação terminar. Precisamos configurar os subvolumes.

### 5.3 Reestruturação de Subvolumes BTRFS (Pós-Instalação Imediata)

Com a instalação finalizada mas ainda na sessão Live, abra o terminal (`Super + T`) para reconfigurar o layout BTRFS padrão (que é plano) para o layout `@/@home`.

1. **Montar a Raiz Instalada:**
    
    Precisamos desbloquear e montar a partição raiz recém-criada.
    
    Bash
    
    ```
    sudo cryptsetup luksOpen /dev/nvme0n1p4 cryptdata
    # Note: O nome 'cryptdata' é padrão, mas verifique se o instalador usou outro via 'ls /dev/mapper'
    sudo mount -o subvolid=5 /dev/mapper/data-root /mnt
    # Se 'data-root' não existir, verifique o nome correto do volume LVM ou partição mapeada.
    ```
    
2. **Criar Subvolumes:**
    
    Bash
    
    ```
    cd /mnt
    sudo btrfs subvolume create @
    sudo btrfs subvolume create @home
    ```
    
3. **Migrar Dados:**
    
    Mova os arquivos do sistema para `@` e os de usuário para `@home`.
    
    Bash
    
    ```
    sudo mv * @/ 2>/dev/null
    # O comando acima moverá tudo, exceto os próprios subvolumes @ e @home
    # Agora mova o conteúdo de /home para o subvolume @home
    sudo mv @/home/* @home/
    ```
    
4. **Ajustar Pontos de Montagem (fstab):**
    
    Edite o arquivo `fstab` para refletir a nova estrutura.
    
    Bash
    
    ```
    sudo nano @/etc/fstab
    ```
    
    Localize a linha que monta a raiz `/`. Altere as opções de montagem para incluir a compressão e o subvolume. Exemplo:
    
    - _Original:_ `UUID=... / btrfs defaults,subvolid=5 0 0`
        
    - _Alterado:_ `UUID=... / btrfs defaults,subvol=@,compress=zstd:1,noatime,ssd,space_cache=v2 0 0`
        
    
    Adicione uma nova linha para o `/home`:
    
    - `UUID=... /home btrfs defaults,subvol=@home,compress=zstd:1,noatime,ssd,space_cache=v2 0 0`
        
        _(Use o mesmo UUID da partição raiz)._
        
5. **Ajustar Bootloader (kernelstub):**
    
    O Pop!_OS usa `kernelstub` para gerenciar o `systemd-boot`. Precisamos informar ao kernel onde está a raiz.
    
    - Edite `@/etc/kernelstub/configuration`.
        
    - Nas opções de boot ("user" kernel options), adicione `rootflags=subvol=@`.
        
6. **Finalização:**
    
    Desmonte tudo e reinicie.
    
    Bash
    
    ```
    sudo umount -R /mnt
    sudo reboot
    ```
    

---

## 6. Engenharia de Pós-Instalação: Otimização do Kernel e Drivers

Após o primeiro boot e configuração inicial do usuário, o sistema está funcional mas não otimizado para o hardware específico.

### 6.1 Atualização de Sistema e Firmware

O Pop!_OS integra o `fwupd` para gerenciar atualizações de firmware UEFI e de periféricos.

Bash

```
sudo apt update && sudo apt full-upgrade -y
sudo fwupdmgr get-devices
sudo fwupdmgr refresh
sudo fwupdmgr update
```

_Insight:_ Este passo pode detectar atualizações para o controlador Thunderbolt/USB-C ou para o próprio SSD NVMe, aplicando correções vitais de estabilidade.

### 6.2 Driver de Rede Realtek USB 2.5G (RTL8156/8125)

O adaptador USB Ethernet Realtek é um ponto crítico. O kernel Linux carrega o driver `r8169` por padrão para muitos chips Realtek, o que é incorreto para a família 2.5G (RTL8125/8156), resultando em conexões que caem sob carga ou negociam apenas a 100Mbps.

**Instalação do Driver Correto (r8125) via DKMS:**

O uso de DKMS é essencial para que o driver sobreviva a atualizações de kernel.

1. Verifique o driver atual: `ethtool -i enx...` (substitua pelo nome da interface). Se mostrar `r8169`, prossiga.
    
2. Instale dependências: `sudo apt install dkms build-essential`.
    
3. Instale o pacote DKMS (geralmente disponível nos repositórios do Pop ou via PPA mantido pela comunidade, mas a compilação manual é mais segura para versões recentes):
    
    Bash
    
    ```
    # Remover driver incorreto carregado em memória
    sudo rmmod r8169
    # Instalar r8125 (Exemplo via apt se disponível, ou baixar fonte)
    sudo apt install r8125-dkms
    # Blacklist do driver antigo
    echo "blacklist r8169" | sudo tee /etc/modprobe.d/blacklist-r8169.conf
    ```
    
4. Reinicie a rede ou o computador. Verifique novamente com `ethtool`. O driver deve ser `r8125`.
    

### 6.3 Conectividade Wi-Fi e Bluetooth (Intel CNVi)

O módulo Intel Ice Lake-LP CNVi geralmente funciona "out-of-the-box" com o driver `iwlwifi`. No entanto, problemas de Bluetooth (firmware faltando) são comuns. Se o Bluetooth não ativar:

1. Verifique logs: `sudo dmesg | grep -i blue`. Erros de carregamento de arquivo `.sfi` ou `.ddc` indicam falta de firmware específico.
    
2. Solução: O pacote `linux-firmware` do Pop!_OS é bem completo, mas se falhar, pode ser necessário baixar os binários mais recentes do repositório git `linux-firmware` oficial e copiá-los para `/lib/firmware/intel/`.
    

### 6.4 Áudio PipeWire e Intel Smart Sound (SST)

O hardware X515JA utiliza uma ponte DSP para áudio. Se o áudio não funcionar (Dummy Output), é necessário garantir que o firmware SOF (Sound Open Firmware) esteja assinado e carregado.

1. Instale/Reinstale firmware SOF:
    
    Bash
    
    ```
    sudo apt install --reinstall firmware-sof-signed
    ```
    
2. Reinicie os serviços de áudio:
    
    Bash
    
    ```
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
    
3. **Otimização de Latência:** Para evitar "estalos" no áudio quando o chip entra em economia de energia, edite a configuração do WirePlumber para desativar a suspensão do nó de áudio após inatividade, se notar problemas.
    

---

## 7. Configuração do Ambiente Gráfico COSMIC e Monitores

O COSMIC Epoch 1 (baseado em Wayland) oferece performance superior, mas exige configuração manual para cenários híbridos como o seu.

### 7.1 Correção de Resolução Ultrawide (3440x1440p)

Devido a limitações de banda do HDMI 1.4 no chassi X515JA, a resolução nativa pode não ser detectada automaticamente ou ser limitada a 30Hz/50Hz.

1. **Diagnóstico:** Verifique os modos detectados.
    
    Bash
    
    ```
    cosmic-randr list
    ```
    
2. **Injeção de Modo Customizado:** Se 3440x1440p faltar, use `cvt` para calcular os parâmetros (use Reduced Blanking - RB - para economizar banda):
    
    Bash
    
    ```
    cvt 3440 1440 60
    # Copie a string Modeline gerada, ex: "3440x1440_60.00"...
    ```
    
3. **Aplicação Persistente:** O `cosmic-randr` permite adicionar e definir modos.
    
    Bash
    
    ```
    cosmic-randr add-mode HDMI-A-1 3440 1440 60 --modeline "[Parâmetros do cvt]"
    cosmic-randr mode HDMI-A-1 3440 1440 60
    ```
    
    Para persistência, adicione este comando ao script de inicialização do COSMIC ou crie uma regra udev, embora o COSMIC Settings deva memorizar a configuração no arquivo `~/.config/cosmic/com.system76.CosmicSettings.Display/v1/output_config.ron`.
    

### 7.2 Escalonamento HiDPI Misto

- Monitor Interno (15.6" 1080p): Densidade média. Escala ideal: 100% ou 125%.
    
- Monitor Externo (34" 1440p): Densidade similar a 1080p 24". Escala ideal: 100%.
    
    **Recomendação:** Evite escalonamento fracionado (125%, 150%) se possível, pois aumenta o consumo de GPU e pode causar leve _blur_ em apps XWayland. Se necessário, configure a escala independentemente nas configurações de tela do COSMIC, que suporta DPI misto melhor que o GNOME/X11.
    

---

## 8. Gestão Avançada de Recursos: Memória e Energia

Com apenas 8GB de RAM, a gestão eficiente é vital para evitar travamentos.

### 8.1 Implementação de ZRAM de Alta Prioridade

Substituiremos a lógica de swap em disco pela compressão em RAM.

1. **Configuração ZRAM:**
    
    O Pop!_OS utiliza `systemd-zram-generator`. Crie/Edite `/etc/systemd/zram-generator.conf`:
    
    Ini, TOML
    
    ```
    [zram0]
    zram-size = ram * 1.5
    compression-algorithm = zstd
    swap-priority = 100
    ```
    
    Isso cria um dispositivo de bloco de 12GB na RAM. Com compressão `zstd` (taxa ~3:1), ocupará no máximo ~4GB de RAM física para armazenar 12GB de dados, evitando o uso do disco lento.
    
2. **Otimização de Swappiness:**
    
    Queremos que o kernel use o ZRAM agressivamente.
    
    Bash
    
    ```
    echo "vm.swappiness = 180" | sudo tee /etc/sysctl.d/99-zram-optimization.conf
    echo "vm.watermark_boost_factor = 0" | sudo tee -a /etc/sysctl.d/99-zram-optimization.conf
    echo "vm.watermark_scale_factor = 125" | sudo tee -a /etc/sysctl.d/99-zram-optimization.conf
    # Aplicar
    sudo sysctl -p /etc/sysctl.d/99-zram-optimization.conf
    ```
    
    _Explicação Técnica:_ `swappiness` alto instrui o kernel a comprimir memória anônima (apps inativos) proativamente, liberando RAM física para cache de disco e apps ativos. `watermark_scale_factor` ajuda a iniciar a recuperação de memória antes que o sistema entre em estado crítico (stall).
    

### 8.2 Gestão Térmica e de CPU

Para o i5-1035G1, o gerenciador de energia da System76 é superior ao TLP padrão.

1. Verifique o serviço: `systemctl status system76-power`.
    
2. Defina o perfil conforme o uso:
    
    - Uso geral: `system76-power profile balanced`
        
    - Compilação/Jogos: `system76-power profile performance` (Atenção às temperaturas no chassi X515JA).
        

---

## 9. Estratégia de Manutenção e Recuperação de Desastres

A infraestrutura BTRFS permite uma estratégia de backup robusta.

### 9.1 Configuração do Timeshift

1. Instale: `sudo apt install timeshift`.
    
2. Assistente de Configuração:
    
    - Tipo de Snapshot: **BTRFS**.
        
    - Localização: Partição do sistema (o Timeshift usa os subvolumes nativos, não ocupa espaço duplicado graças ao Copy-on-Write).
        
    - Agendamento: Diário (manter 5), Boot (manter 3).
        
    - _Importante:_ Certifique-se de incluir o subvolume `@home` apenas se desejar reverter arquivos de usuário (não recomendado para snapshots de sistema puro, melhor usar backups convencionais para /home).
        

### 9.2 Manutenção Periódica (Scrub e Balance)

O BTRFS requer manutenção para evitar fragmentação e corrupção.

- Configure um _cron job_ mensal para executar `btrfs scrub start /` (verifica integridade dos dados).
    
- Execute `btrfs balance start -dusage=5 /` se o disco estiver muito cheio, para recuperar blocos de dados não utilizados.
    

---

## 10. Conclusão Técnica

A execução deste Procedimento Operacional Padrão transforma o ASUS VivoBook X515JA de um notebook de consumo padrão em uma estação Linux otimizada. As intervenções realizadas endereçam diretamente os gargalos físicos:

1. **Desativação do VMD** resolve a invisibilidade do armazenamento e melhora a latência do NVMe.
    
2. **BTRFS com ZSTD** expande virtualmente o armazenamento de 256GB e fornece mecanismos de _rollback_ instantâneo.
    
3. **ZRAM Agressivo** mitiga a limitação de 8GB de RAM, mantendo a responsividade do sistema sob carga.
    
4. **Configuração Fina do COSMIC/Wayland** garante a usabilidade do monitor Ultrawide sem sacrificar a estabilidade gráfica.
    

Este ambiente, assim configurado, oferece a melhor sinergia possível entre o hardware _Ice Lake_ e o software moderno da System76, proporcionando uma experiência de uso fluida, segura e resiliente.
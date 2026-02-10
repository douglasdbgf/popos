# Relatório Técnico e Procedimento Operacional Padrão: Implantação e Otimização do Pop!_OS 24.04 LTS (COSMIC) em Notebooks ASUS VivoBook

## 1. Introdução e Contextualização Estratégica

A evolução do ecossistema Linux atingiu um marco significativo com o lançamento do Pop!_OS 24.04 LTS, introduzindo o ambiente de desktop COSMIC (Computer Operating System Main Interface Components). Desenvolvido pela System76, este sistema operacional representa um desvio paradigmático das fundações tradicionais baseadas no GNOME, adotando uma arquitetura inteiramente nova escrita na linguagem de programação Rust. Para usuários técnicos operando notebooks da série ASUS VivoBook, especificamente modelos equipados com arquiteturas Intel Core de 10ª (Ice Lake) e 11ª gerações (Tiger Lake), esta transição oferece oportunidades substanciais de otimização de desempenho, segurança e eficiência energética, mas também apresenta desafios técnicos específicos que exigem uma abordagem de implantação meticulosa.

Este documento serve como um Procedimento Operacional Padrão (POP) exaustivo, desenhado para orientar a formatação, instalação e configuração avançada do Pop!_OS 24.04 LTS. A análise transcende a mera instalação, aprofundando-se nas nuances da interação entre o firmware UEFI proprietário da ASUS, o subsistema de armazenamento NVMe e as novas camadas de composição gráfica do COSMIC baseadas em Wayland. O objetivo é entregar um sistema operacional robusto, resiliente a falhas e perfeitamente adaptado ao hardware disponível, maximizando a produtividade em um ambiente Linux moderno.

A escolha do Pop!_OS 24.04 como a distribuição "mais adaptada" justifica-se pela sua engenharia focada em desempenho e pela integração vertical de drivers, o que é crucial para mitigar idiossincrasias de hardware comuns em laptops de consumo, como a gestão térmica e a comutação de gráficos híbridos. Além disso, a implementação do Rust no COSMIC Epoch 1 promete eliminar classes inteiras de vulnerabilidades de memória e _race conditions_ que historicamente afligiram ambientes de desktop baseados em C e C++, resultando em uma experiência de usuário significativamente mais estável e responsiva, mesmo em hardware com recursos limitados de RAM.

---

## 2. Análise de Hardware e Preparação do Firmware UEFI

A etapa preliminar crítica para qualquer implantação de sistema operacional em hardware moderno reside na configuração correta do firmware do sistema. Nos notebooks ASUS VivoBook, a interface UEFI (Unified Extensible Firmware Interface) apresenta configurações padrão otimizadas para o ecossistema Windows, as quais atuam frequentemente como barreiras para a instalação bem-sucedida de distribuições Linux. A compreensão técnica dessas configurações é imperativa para evitar cenários de não-detecção de armazenamento ou falhas de inicialização.

### 2.1 O Desafio do Intel Volume Management Device (VMD)

Uma das características mais notáveis e problemáticas na arquitetura dos notebooks ASUS recentes é a ativação padrão da tecnologia Intel Volume Management Device (VMD). Projetado primariamente para ambientes corporativos e servidores, o VMD atua como um controlador agregado que gerencia dispositivos de armazenamento NVMe no barramento PCIe. Em implementações de consumo, ele frequentemente opera em conjunto com o Intel Rapid Storage Technology (RST) para abstrair os dispositivos de armazenamento físicos, apresentando-os ao sistema operacional como volumes lógicos RAID, mesmo quando apenas um único disco está presente.

Para o kernel Linux, a presença do controlador VMD ativo oculta os dispositivos de bloco NVMe subjacentes (`/dev/nvme0n1`), tornando o SSD invisível para instaladores padrão que esperam acesso direto ao hardware via protocolo AHCI/NVMe. Embora versões recentes do kernel Linux (6.x) incluam suporte aprimorado para VMD, a implementação específica da ASUS muitas vezes requer drivers proprietários ou configurações que não são carregadas automaticamente durante a fase de inicialização da mídia de instalação.

A desativação do VMD no firmware UEFI é, portanto, uma etapa obrigatória. Ao desabilitar o VMD, o controlador de armazenamento reverte para o modo AHCI padrão ou NVMe direto, expondo o SSD como um dispositivo de bloco PCI padrão. Isso permite que o kernel Linux carregue o driver `nvme` nativo, garantindo não apenas a visibilidade do disco para o particionamento, mas também o acesso a funcionalidades críticas de manutenção, como o comando TRIM, essencial para a longevidade e performance de unidades de estado sólido. É crucial notar que esta alteração torna qualquer instalação existente do Windows "inbootável" sem intervenção complexa, o que se alinha com o objetivo de formatação completa deste procedimento.

### 2.2 Secure Boot e a Assinatura de Módulos

O Secure Boot é um protocolo de segurança da especificação UEFI projetado para impedir a execução de binários e bootloaders não assinados ou maliciosos durante a inicialização. Embora muitas distribuições Linux, incluindo o Ubuntu (base do Pop!_OS), possuam _shims_ assinados pela Microsoft para permitir o boot com Secure Boot ativado, o Pop!_OS adota uma postura distinta, especialmente em configurações que envolvem drivers proprietários ou módulos de kernel externos.

Para garantir a funcionalidade completa do sistema, a desativação do Secure Boot é recomendada neste contexto. O Pop!_OS utiliza o `systemd-boot` como gerenciador de inicialização em sistemas UEFI, que oferece uma arquitetura mais simples e rápida em comparação ao GRUB. A desativação do Secure Boot elimina potenciais conflitos de assinatura digital que poderiam impedir o carregamento de módulos essenciais pós-instalação, como os drivers de WiFi da Realtek (`rtw88` ou versões DKMS) ou drivers de áudio da Intel (SOF), que são frequentemente necessários na linha VivoBook. Além disso, facilita o uso de ferramentas de virtualização como VirtualBox ou VMware, que exigem o carregamento de módulos de kernel não assinados no espaço do usuário.

### 2.3 Matriz de Configuração do BIOS

A navegação e alteração das configurações no firmware da ASUS exigem precisão. O acesso é tipicamente obtido pressionando a tecla `F2` repetidamente durante o POST, seguido pela tecla `F7` para acessar o "Advanced Mode". A tabela abaixo detalha as configurações mandatórias para preparar o ambiente para o Pop!_OS.

|**Parâmetro de Firmware**|**Localização Típica no Menu**|**Configuração Padrão**|**Configuração Alvo (Linux)**|**Justificativa Técnica e Impacto**|
|---|---|---|---|---|
|**Intel VMD Controller**|Advanced > VMD setup menu|Enabled|**Disabled**|Permite a detecção direta do SSD NVMe pelo kernel Linux, contornando a abstração RAID da Intel.|
|**Secure Boot Control**|Security > Secure Boot|Enabled|**Disabled**|Habilita o carregamento irrestrito de módulos de kernel (DKMS) e o bootloader systemd-boot.|
|**Fast Boot**|Boot|Enabled|**Disabled**|Força a reinicialização completa do hardware a cada boot, prevenindo problemas de inicialização de dispositivos USB e WiFi.|
|**SATA Mode Selection**|Advanced > SATA Config|Intel RST / RAID|**AHCI**|(Se visível e aplicável) Garante o gerenciamento de energia correto e suporte a TRIM para SATA SSDs.|

---

## 3. Planejamento da Arquitetura de Armazenamento

A escolha do sistema de arquivos e a estratégia de particionamento são decisões fundamentais que definem a resiliência, a performance e a capacidade de recuperação do sistema a longo prazo. Para este procedimento, abandonaremos o padrão EXT4 em favor do **BTRFS (B-Tree Filesystem)**, aproveitando suas capacidades avançadas de gerenciamento de volumes e snapshots.

### 3.1 BTRFS: A Escolha Estratégica para Resiliência

O BTRFS é um sistema de arquivos moderno baseado no princípio de _Copy-on-Write_ (CoW). Diferente de sistemas de arquivos tradicionais que sobrescrevem dados no local, o CoW grava novos dados em blocos livres antes de atualizar os metadados para apontar para os novos blocos. Esta arquitetura oferece vantagens críticas para um ambiente de trabalho profissional:

1. **Snapshots Atômicos:** O BTRFS permite criar "fotografias" instantâneas do estado do sistema de arquivos. Um snapshot não duplica os dados fisicamente; ele apenas cria uma nova árvore de referências que aponta para os mesmos blocos de dados. Isso permite backups de sistema instantâneos com consumo de espaço insignificante inicialmente.
    
2. **Compressão Transparente (ZSTD):** O suporte nativo à compressão permite que os dados sejam comprimidos antes de serem gravados no disco e descomprimidos ao serem lidos, de forma transparente para as aplicações. O algoritmo **Zstandard (zstd)**, desenvolvido pelo Facebook, oferece um equilíbrio excepcional entre taxa de compressão e velocidade. Utilizar `compress=zstd:1` reduz a quantidade física de dados escritos no SSD, aumentando sua vida útil e melhorando a performance de leitura em dispositivos onde a CPU é mais rápida que o barramento de armazenamento.
    
3. **Subvolumes:** Em vez de partições rígidas, o BTRFS utiliza subvolumes que compartilham o mesmo pool de espaço livre. A criação de subvolumes distintos para a raiz do sistema (`@`) e para os dados do usuário (`@home`) permite operações de manutenção, como a restauração do sistema operacional para um estado anterior, sem afetar os arquivos pessoais do usuário.
    

### 3.2 Criptografia de Disco Completo (LUKS)

A segurança dos dados em um notebook portátil é não negociável. O Pop!_OS suporta nativamente a criptografia LUKS (Linux Unified Key Setup). Neste procedimento, a criptografia será aplicada ao nível da partição que conterá o sistema de arquivos BTRFS. Isso significa que, sem a chave de acesso, os dados são indistinguíveis de ruído aleatório, protegendo contra roubo físico do dispositivo. A penalidade de desempenho em processadores modernos com instruções AES-NI (como os Ice Lake e Tiger Lake) é negligenciável para o uso diário.

### 3.3 Esquema de Particionamento Proposto

Para um SSD típico de 256GB ou 512GB, o particionamento automático pode não ser ideal, especialmente ao integrar uma partição de recuperação personalizada e subvolumes BTRFS. O esquema manual abaixo é desenhado para maximizar a funcionalidade de recuperação do Pop!_OS e a flexibilidade do BTRFS.

|**Partição**|**Tamanho Recomendado**|**Sistema de Arquivos**|**Ponto de Montagem**|**Função e Detalhes Técnicos**|
|---|---|---|---|---|
|**/dev/nvme0n1p1**|1024 MiB|FAT32|`/boot/efi`|**Bootloader e Kernel:** O systemd-boot armazena os kernels e initramfs aqui. Um tamanho de 1GB previne a falta de espaço durante atualizações de kernel múltiplas.|
|**/dev/nvme0n1p2**|4096 MiB|FAT32|`/recovery`|**Recuperação:** Partição dedicada para a imagem de recuperação do Pop!_OS. Permite a funcionalidade "Refresh Install", reinstalando o OS sem perder a `/home`.|
|**/dev/nvme0n1p3**|Restante (-4GB)|BTRFS (LUKS)|`/`|**Sistema e Dados:** Container criptografado contendo subvolumes `@` (root) e `@home` (home).|
|**/dev/nvme0n1p4**|4096 MiB|SWAP (LUKS)|``|**Memória Virtual:** Swap encriptada com chave aleatória (`cryptswap`). Necessária como overflow de RAM, embora a hibernação não seja suportada nesta configuração.|

A alocação de 4GB para a partição de recuperação é uma especificidade do Pop!_OS que oferece uma rede de segurança inestimável. Em caso de falha catastrófica, o usuário pode bootar nesta partição (pressionando a barra de espaço durante o boot) e reparar o sistema sem necessidade de mídia externa USB.

---

## 4. Procedimento de Instalação e Configuração de Subvolumes

A instalação do Pop!_OS com BTRFS personalizado requer uma intervenção manual que desvia do instalador gráfico padrão em momentos chave. O uso de um Live USB criado com ferramentas como **Ventoy** é altamente recomendado, pois permite armazenar múltiplas ISOs e ferramentas de diagnóstico no mesmo dispositivo sem reformatá-lo a cada uso.

### 4.1 Criação da Mídia e Verificação

Antes de iniciar, é imperativo verificar a integridade da imagem ISO baixada. Uma corrupção silenciosa no download pode resultar em erros de instalação inescrutáveis. Utilize o checksum SHA256 fornecido pela System76 para validar o arquivo.

- **Comando de Verificação:** `sha256sum pop-os_24.04_amd64_intel_XX.iso`
    
- **Hash de Referência:** Compare a saída com o hash oficial (ex: `7b5a3039...` para a versão NVIDIA, ou o correspondente para Intel).
    

### 4.2 Execução do Instalador em Modo Avançado

1. **Boot Inicial:** Insira a mídia USB e inicie o notebook, acessando o menu de boot (`Esc` ou `F8`). Selecione a partição UEFI da mídia.
    
2. **Ambiente Live:** Ao carregar o desktop, certifique-se de conectar à internet. Isso permite que o instalador baixe pacotes de idioma e drivers de firmware atualizados durante o processo.
    
3. **Particionamento:** Inicie o instalador e selecione "Custom (Advanced)".
    
    - Utilize o GParted ou a ferramenta integrada para limpar a tabela de partição existente e criar uma nova tabela GPT.
        
    - Crie as partições conforme a tabela definida na seção 3.3.
        
    - Para a partição raiz (`p3`), selecione "Encrypt", defina uma senha forte, e escolha "Format". O sistema de arquivos deve ser definido como **BTRFS**. No entanto, não defina pontos de montagem para subvolumes ainda; apenas monte a raiz em `/`.
        

> **Nota Crítica de Procedimento:** O instalador do Pop!_OS 24.04 automatizou parte do processo BTRFS, mas para garantir a compatibilidade estrita com o **Timeshift** (que exige subvolumes nomeados `@` e `@home`), a melhor prática é permitir que o instalador conclua a cópia dos arquivos mas **NÃO reiniciar** o sistema ao final. A configuração final dos subvolumes será feita via terminal no ambiente chroot antes do primeiro boot.

### 4.3 Reestruturação de Subvolumes Pós-Instalação

Após a conclusão da instalação gráfica, feche a janela do instalador mas permaneça no ambiente Live. Abra um terminal (`Super + T`) para reconfigurar os subvolumes.

1. **Elevação de Privilégios e Montagem:**
    
    Bash
    
    ```
    sudo -i
    cryptsetup luksOpen /dev/nvme0n1p3 cryptdata
    mount /dev/mapper/cryptdata /mnt
    ```
    
2. **Inspeção e Migração:**
    
    Verifique a estrutura criada pelo instalador. Se ele criou diretórios planos em vez de subvolumes, ou usou nomes diferentes, você deve ajustá-los.
    
    Bash
    
    ```
    cd /mnt
    btrfs subvolume create @
    btrfs subvolume create @home
    # Migração de dados para os subvolumes corretos
    ls | grep -vE "@|@home" | xargs -I{} mv {} @/
    # Mover o conteúdo de /home para o subvolume @home
    mv @/home/* @home/
    ```
    
3. **Ajuste do Fstab:**
    
    Edite o arquivo `/mnt/@/etc/fstab` para atualizar os pontos de montagem. O UUID da partição será o mesmo, mas as opções de montagem devem incluir explicitamente os subvolumes e a compressão.
    
    - Para a raiz (`/`): `subvol=@,compress=zstd:1,noatime,space_cache=v2`
        
    - Para a home (`/home`): `subvol=@home,compress=zstd:1,noatime,space_cache=v2`
        
    
    _Insight:_ A opção `noatime` desativa a atualização do tempo de acesso a cada leitura de arquivo, reduzindo escritas desnecessárias. `space_cache=v2` melhora a performance de alocação de blocos em sistemas de arquivos grandes e fragmentados.
    
4. **Atualização do Bootloader:**
    
    Como os arquivos do kernel foram movidos para dentro do subvolume `@`, o bootloader precisa saber onde encontrá-los.
    
    Bash
    
    ```
    mount /dev/nvme0n1p1 /mnt/@/boot/efi
    for i in /dev /dev/pts /proc /sys /run; do mount -B $i /mnt/@$i; done
    chroot /mnt/@
    kernelstub -r "rootflags=subvol=@"
    update-initramfs -u
    exit
    ```
    
    O comando `kernelstub` é a ferramenta da System76 para gerenciar o systemd-boot. A flag `-r` adiciona opções persistentes aos parâmetros do kernel, instruindo-o a montar o subvolume `@` como raiz durante o boot.
    

---

## 5. Pós-Instalação: Otimização do Ecossistema

Com o sistema instalado e bootando corretamente, o foco muda para a otimização do ambiente, correções específicas de hardware e configuração de segurança.

### 5.1 Atualização Integral e Firmware

O primeiro passo lógico é a sincronização com os repositórios. O Pop!_OS encapsula o gerenciamento de atualizações de forma eficiente, mas para hardware ASUS, o gerenciador de firmware `fwupd` é vital.

Bash

```
sudo apt update && sudo apt full-upgrade -y
sudo fwupdmgr refresh
sudo fwupdmgr get-updates
sudo fwupdmgr update
```

Este processo busca atualizações de microcódigo para a CPU Intel e, crucialmente, pode aplicar patches de segurança ou correções de estabilidade ao firmware UEFI da ASUS se o fabricante as tiver publicado no Linux Vendor Firmware Service (LVFS).

### 5.2 Resolução de Conflitos de Áudio (Intel SST)

Uma das falhas mais comuns na linha VivoBook com processadores de 10ª e 11ª geração é a ausência de áudio ou a detecção apenas de "Dummy Output". Isso decorre da arquitetura de áudio Intel Smart Sound Technology (SST), que requer firmware DSP específico e uma negociação complexa com o kernel.

A stack de áudio padrão no Pop!_OS 24.04 é o **PipeWire**, que substituiu o PulseAudio e o JACK. O PipeWire oferece menor latência e melhor gerenciamento de dispositivos, mas depende dos drivers ALSA subjacentes (Sound Open Firmware - SOF) estarem corretos.

**Diagnóstico e Correção:**

1. Verifique o driver carregado: `lspci -k | grep -A 3 -i audio`. Se o driver for `sof-audio-pci-intel-tgl` (ou similar), o kernel está tentando usar o DSP moderno.
    
2. Instale os pacotes de firmware e configurações de uso:
    
    Bash
    
    ```
    sudo apt install sof-firmware alsa-ucm-conf
    ```
    
3. **Estratégia de Fallback:** Se o driver SOF falhar (som metálico, microfone mudo), a solução robusta é forçar o driver legado HDA. Isso desativa o processamento DSP (que economiza bateria), mas garante a funcionalidade básica dos alto-falantes e jack de fone.
    
    Crie/edite `/etc/modprobe.d/alsa-base.conf`:
    
    Bash
    
    ```
    options snd-hda-intel dmic_detect=0
    options snd-hda-intel model=generic
    blacklist snd_soc_avs
    ```
    
    O parâmetro `dmic_detect=0` é a chave: ele impede que o driver tente detectar o microfone digital conectado ao barramento DSP, permitindo que o codec de áudio principal seja inicializado em modo legado.
    

### 5.3 Otimização de Memória: ZRAM vs Swap

Em sistemas com 8GB a 16GB de RAM, o gerenciamento de memória é crítico. O Pop!_OS configura uma partição swap criptografada (`/dev/dm-X`) por padrão. No entanto, o swap em disco é ordens de magnitude mais lento que a RAM.

A tecnologia **ZRAM** cria um dispositivo de bloco comprimido diretamente na RAM. Quando o sistema precisa fazer "swap", ele comprime as páginas de memória e as armazena nesta área reservada da RAM em vez de enviá-las para o disco lento.

- **Vantagem de Performance:** A descompressão de dados da RAM é muito mais rápida do que a leitura do SSD.
    
- **Configuração Ideal:** Utilize o gerador do systemd para configurar o ZRAM.
    
    Instale o gerador: `sudo apt install systemd-zram-generator`.
    
    Configure `/etc/systemd/zram-generator.conf`:
    
    Ini, TOML
    
    ```
    [zram0]
    zram-size = ram / 2
    compression-algorithm = zstd
    swap-priority = 100
    ```
    
    Isso define um dispositivo ZRAM de até 50% da RAM física com alta prioridade. O sistema usará o ZRAM primeiro. A partição de swap no disco servirá apenas como transbordo de emergência se o ZRAM encher, embora com 8GB+ e compressão `zstd` (que atinge taxas de 3:1 ou 4:1 para texto/código), o uso do disco será raro.
    

---

## 6. O Ambiente COSMIC e Adaptação Gráfica

A transição para o COSMIC Epoch 1 traz o compositor `cosmic-comp`, construído sobre Wayland. Diferente do X11, o Wayland não permite que aplicações desenhem na tela sem a mediação estrita do compositor, o que melhora a segurança (isolamento de apps) e elimina o "tearing" visual.

### 6.1 Escalonamento Fracionário e Multi-Monitor

Uma limitação histórica do Linux em laptops com telas de alta densidade (HiDPI) ou resoluções intermediárias (como 1080p em 13-14 polegadas) era o escalonamento. No X11, o escalonamento era limitado a inteiros (100%, 200%), tornando elementos de interface ou minúsculos ou gigantescos. O escalonamento fracionário no GNOME/X11 causava alta carga de CPU e borrões.

O COSMIC implementa o protocolo de escalonamento fracionário do Wayland nativamente.

- **Configuração:** Em "Settings -> Displays", você pode definir escalas como 125% ou 150% individualmente para cada monitor.
    
- **Cenário Misto:** Se o usuário conectar um monitor externo 1440p ou 4K ao notebook 1080p, o COSMIC gerencia as densidades de pixel independentemente. O notebook pode operar a 125% enquanto o monitor externo opera a 100% ou 150%.
    
- **Atenção:** Aplicações legadas que ainda dependem do XWayland (a camada de compatibilidade X11) podem aparecer levemente borradas em escalas fracionárias. A mitigação atual é preferir versões nativas Wayland de navegadores e terminais ou ajustar o tamanho da fonte interna do aplicativo em vez da escala global, se a nitidez for crítica.
    

### 6.2 Gestão Térmica e de Energia

Notebooks ASUS tendem a ter perfis térmicos agressivos. O Pop!_OS integra o `system76-power`, um daemon que gerencia perfis de energia (Battery, Balanced, Performance).

- **Conflitos:** Evite instalar o TLP ou o `powertop --auto-tune` cegamente, pois eles podem entrar em conflito com o `system76-power`.
    
- **Otimização:** Para o X515JA, o perfil "Balanced" é geralmente o ideal. Se o usuário notar aquecimento excessivo, o `system76-power` permite a criação de perfis de ventoinha personalizados em alguns modelos, embora o suporte a controle de ventoinha da ASUS no kernel mainline possa variar. O comando `system76-power profile battery` pode ser usado em situações de mobilidade para desativar o Turbo Boost da CPU Intel, reduzindo drasticamente a temperatura e estendendo a autonomia.
    

---

## 7. Estratégia de Recuperação de Desastres (Disaster Recovery)

A robustez deste POP reside na capacidade de reverter falhas. Com o sistema de arquivos BTRFS configurado, a implementação de snapshots automáticos é a linha de defesa final.

### 7.1 Automação com Timeshift

O **Timeshift** deve ser configurado imediatamente após a instalação.

1. **Tipo de Snapshot:** Selecione **BTRFS**. Isso instrui o Timeshift a usar as funcionalidades nativas do sistema de arquivos em vez de RSYNC (que é lento e duplica dados).
    
2. **Localização:** O Timeshift detectará automaticamente os subvolumes `@` e `@home` se a nomenclatura estiver correta.
    
3. **Agendamento:** Configure snapshots automáticos:
    
    - **Boot:** Manter 3 (Garante que você sempre pode voltar ao estado de antes do último boot).
        
    - **Daily:** Manter 5 (Cobre a semana de trabalho).
        
    - **Weekly:** Manter 2.
        
4. **Inclusão de Home:** Por padrão, o Timeshift exclui a home (`@home`) para evitar reverter documentos do usuário. Recomenda-se manter essa exclusão para dados, mas incluir arquivos de configuração ocultos (`/home/user/.*`) se possível, embora o modelo de separação total seja mais seguro para evitar perda de dados de trabalho.
    

### 7.2 Cenário de Restauração

Imagine que uma atualização do sistema (`apt upgrade`) instale um novo kernel que causa kernel panic ou quebra o ambiente gráfico COSMIC.

- **Procedimento:**
    
    1. Reinicie o computador.
        
    2. No menu de boot, se o pacote `grub-btrfs` (ou integração systemd equivalente) estiver instalado e configurado, os snapshots aparecerão como opções de boot.
        
    3. Se não, inicie pelo Live USB do Pop!_OS.
        
    4. Instale o Timeshift na sessão Live: `sudo apt install timeshift`.
        
    5. Abra o Timeshift, selecione o disco do sistema, escolha o snapshot de "1 hora atrás" ou "Boot anterior" e clique em **Restore**.
        
    6. O processo leva segundos. Ao reiniciar, o sistema estará matematicamente idêntico ao momento do snapshot.
        

---

## 8. Conclusão

A implementação do **Pop!_OS 24.04 LTS** em um notebook ASUS VivoBook, seguindo este Procedimento Operacional Padrão, resulta em uma estação de trabalho Linux de calibre profissional. Ao desativar limitações de firmware como o Intel VMD, adotar um sistema de arquivos avançado como o BTRFS com compressão ZSTD, e configurar adequadamente o subsistema de áudio e memória, o usuário transcende as limitações típicas de hardware de consumo.

A arquitetura baseada em Rust do COSMIC oferece uma fundação de software que é intrinsecamente mais segura e performática que as gerações anteriores. Combinado com a estratégia de recuperação via Timeshift, este ambiente não apenas é "adaptado" ao contexto do usuário, mas é resiliente o suficiente para suportar operações críticas de desenvolvimento, engenharia ou uso diário intensivo com riscos operacionais minimizados. A longevidade desta instalação é garantida até 2029 (ciclo LTS), com um caminho claro de manutenção e upgrade delineado pelas práticas aqui estabelecidas.
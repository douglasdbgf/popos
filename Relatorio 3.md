# POP-TI-INFRA-005: Procedimento Operacional Padrão para Implantação e Otimização de Ambiente Linux (Pop!_OS 24.04 LTS) em Hardware ASUS VivoBook X515JA

## 1. Identificação e Controle do Documento

|**Parâmetro**|**Especificação Técnica**|
|---|---|
|**Código do Documento**|POP-TI-INFRA-005|
|**Título**|Implantação de Pop!_OS 24.04 (COSMIC Epoch 1) em ASUS X515JA|
|**Versão**|2.0 (Revisão Pós-Lançamento COSMIC Stable)|
|**Data de Emissão**|10 de Fevereiro de 2026|
|**Classificação**|Técnico / Avançado|
|**Hardware Alvo**|ASUS VivoBook X515JA (i5-1035G1 / 8GB RAM / NVMe 256GB)|
|**Sistema Operacional**|Pop!_OS 24.04 LTS (Base: Ubuntu 24.04 Noble Numbat)|
|**Kernel Alvo**|Linux 6.17+ (Generic System76)|
|**Ambiente Gráfico**|COSMIC Desktop Environment (Epoch 1)|
|**Responsável Técnico**|Especialista em Infraestrutura e Sistemas Open Source|

---

## 2. Objetivo e Escopo

### 2.1. Objetivo Primário

O presente Procedimento Operacional Padrão (POP) tem por objetivo estabelecer a metodologia técnica definitiva, exaustiva e padronizada para a formatação, instalação, configuração e otimização do sistema operacional **Pop!_OS 24.04 LTS** no notebook **ASUS VivoBook X515JA**. Este documento visa não apenas a instalação funcional, mas a maximização da performance do hardware disponível, a mitigação de incompatibilidades conhecidas de firmware e drivers (especificamente áudio, vídeo e gerenciamento de energia) e a garantia de estabilidade em um ambiente de produção que utiliza o novo ambiente gráfico COSMIC.

### 2.2. Escopo de Aplicação

Este procedimento aplica-se exclusivamente à configuração de hardware identificada como ASUS X515JA com processador Intel Core i5 de 10ª Geração (Ice Lake), operando com 8 GB de memória RAM e armazenamento NVMe. O escopo abrange desde a preparação da mídia de instalação, passando pela configuração de baixo nível do BIOS/UEFI, até o ajuste fino de parâmetros de kernel e serviços de sistema (`systemd`) para garantir a longevidade da bateria e a fluidez do fluxo de trabalho em múltiplos monitores.

### 2.3. Justificativa Técnica da Solução

A seleção do **Pop!_OS 24.04 LTS** com o ambiente **COSMIC** para este hardware específico baseia-se em uma análise arquitetural profunda das limitações e capacidades do ASUS X515JA:

1. **Eficiência de Memória em Hardware Restrito:** O notebook possui 8 GB de RAM, uma quantidade considerada limítrofe para fluxos de trabalho modernos que envolvem virtualização ou multitarefa pesada. O ambiente COSMIC, desenvolvido na linguagem **Rust**, oferece uma gestão de memória superior e segurança contra falhas de segmentação (_segmentation faults_) em comparação com ambientes legados baseados em C ou JavaScript (como o GNOME Shell). A arquitetura do COSMIC reduz o _overhead_ do compositor gráfico, liberando recursos críticos para as aplicações do usuário final.
    
2. **Suporte Avançado ao Hardware Ice Lake:** O kernel Linux mantido pela System76 (versão 6.17+ neste contexto temporal) integra _backports_ e patches específicos para a microarquitetura Intel Ice Lake (i5-1035G1), essenciais para o funcionamento correto do agendamento de tarefas (_scheduler_) e dos estados de economia de energia (C-states), que são problemáticos em kernels LTS padrão mais antigos.
    
3. **Gestão de Janelas em Setup Híbrido:** O perfil de uso do operador inclui um monitor Ultrawide (21:9) e a tela do laptop (16:9). O gerenciador de janelas do COSMIC (COSMIC Comp) oferece suporte nativo e robusto para _tiling_ (organização lado a lado) e gestão de _workspaces_ independentes por monitor, eliminando a necessidade de extensões de terceiros instáveis no protocolo Wayland.
    

---

## 3. Fundamentação Teórica e Análise de Hardware

Antes de proceder à intervenção técnica, é imperativo compreender as idiossincrasias do hardware ASUS X515JA que impactam diretamente a instalação de sistemas Linux.

### 3.1. Análise do Subsistema de Armazenamento (Intel VMD/RST)

O ASUS X515JA utiliza, por padrão de fábrica, a tecnologia **Intel Volume Management Device (VMD)**. Em termos técnicos, o VMD atua como um controlador agregado dentro da Root Port do PCIe, gerenciando dispositivos NVMe. Para o sistema operacional, isso significa que o dispositivo de bloco NVMe não é exposto diretamente ao barramento PCI padrão, mas sim ocultado atrás do controlador VMD, que requer drivers específicos (Intel RST) para ser acessado.

Historicamente, e inclusive na versão 24.04, o instalador do Linux (mesmo com kernels modernos) pode falhar ao detectar discos NVMe que estão sob controle do VMD se o módulo de kernel `vmd` não for carregado corretamente ou se houver conflitos de interrupção. A solução técnica mais robusta para ambientes Linux é a desativação do VMD no BIOS, forçando o controlador de armazenamento a operar no modo AHCI/NVMe padrão, permitindo o acesso direto e nativo ao hardware pelo kernel Linux.

### 3.2. Limitações Físicas da Interface de Vídeo (HDMI 1.4 vs. Ultrawide)

O processador i5-1035G1 possui uma GPU integrada Intel Iris Plus G1, que tecnicamente suporta resoluções 4K e Ultrawide. No entanto, a implementação física da porta HDMI no chassi do ASUS X515JA é frequentemente limitada à especificação **HDMI 1.4b**.

A matemática de largura de banda para a resolução alvo do usuário (3440x1440p) é crítica:

- **Resolução:** 3440 x 1440 pixels.
    
- **Taxa de Atualização:** 60 Hz.
    
- **Profundidade de Cor:** 8 bits por canal (24 bits total).
    
- **Clock de Pixel Necessário (CVT Standard):** Aproximadamente **320 MHz**.
    
- **Limite do HDMI 1.4:** 340 MHz teóricos, mas na prática, muitos controladores limitam-se a **300 MHz** (10.2 Gbps).
    

Essa discrepância cria um cenário onde o monitor pode não sincronizar ("Out of Range") ou cair para taxas de atualização inaceitáveis (30Hz) no Linux, que tende a respeitar estritamente os dados EDID (_Extended Display Identification Data_) fornecidos pelo monitor. A solução exigirá intervenção manual nos parâmetros de kernel ou modelines do Wayland para utilizar _Reduced Blanking_ (CVT-RB), uma técnica que reduz os intervalos de sincronização horizontal e vertical para diminuir a largura de banda necessária, permitindo "encaixar" o sinal 1440p Ultrawide no tubo do HDMI 1.4.

### 3.3. Subsistema de Áudio (Intel Smart Sound - DSP)

A arquitetura Ice Lake introduziu mudanças significativas no DSP de áudio, movendo o processamento para o _Intel Smart Sound Technology_ (ISST). No Linux, isso exige o framework SOF (_Sound Open Firmware_). Sem os arquivos de firmware binários corretos (`sof-audio-pci-intel-icl`) e a configuração correta do ALSA/PipeWire, o sistema apresentará apenas uma "Saída Fictícia" (_Dummy Output_). O Pop!_OS geralmente inclui esses firmwares, mas a persistência do problema é comum devido a conflitos com drivers legados HDA (_High Definition Audio_).

---

## 4. Pré-requisitos e Preparação do Ambiente

### 4.1. Backup e Preservação de Dados

A operação de formatação é destrutiva. A implementação da regra de backup 3-2-1 é mandatória.

1. **Inventário de Software:** Antes de formatar, gere uma lista dos pacotes instalados para facilitar a reconstrução do ambiente.
    
    Bash
    
    ```
    # Listar pacotes APT
    dpkg --get-selections > ~/Documents/backup_pkg_apt.txt
    # Listar pacotes Flatpak
    flatpak list --app --columns=application > ~/Documents/backup_pkg_flatpak.txt
    ```
    
2. **Backup de Dados do Usuário:** Utilize o `rsync` para garantir que permissões e metadados sejam preservados ao copiar para a mídia externa.
    
    Bash
    
    ```
    # Exemplo de comando para backup da Home
    rsync -avh --progress /home/seu_usuario/ /media/seu_usuario/HD_Externo/Backup_PopOS/
    ```
    
    _Nota:_ Verifique especificamente diretórios ocultos como `~/.ssh` (chaves criptográficas), `~/.gnupg` e configurações de aplicativos em `~/.config`.
    

### 4.2. Preparação da Mídia de Instalação (Bootable USB)

1. **Download da ISO:** Obtenha a imagem mais recente do Pop!_OS 24.04 LTS (versão Intel/AMD) diretamente dos servidores da System76.
    
2. **Verificação de Integridade (Hash SHA256):** Esta etapa é crítica para evitar falhas de instalação decorrentes de downloads corrompidos.
    
    - No terminal, execute: `sha256sum pop-os_24.04_amd64_intel.iso`
        
    - Compare a saída alfanumérica com o hash publicado no site oficial.
        
3. **Criação do Disco de Boot:** Recomenda-se o uso da ferramenta **Ventoy**, que permite armazenar a ISO do sistema juntamente com outras ISOs de diagnóstico (como MemTest86) no mesmo dispositivo USB.
    
    - Formate o pendrive com Ventoy.
        
    - Copie o arquivo `.iso` para a partição criada.
        

---

## 5. Configuração de Firmware (BIOS/UEFI) - Procedimento Crítico

O sucesso da instalação no ASUS X515JA depende inteiramente da correta configuração do firmware antes do boot da mídia de instalação.

### 5.1. Acesso ao Utilitário de BIOS

1. Desligue completamente o notebook.
    
2. Mantenha pressionada a tecla `F2`.
    
3. Pressione o botão **Power** (ligar) uma vez, mantendo `F2` pressionado até que a interface do BIOS (tela azul ou cinza da ASUS) apareça.
    
4. Pressione `F7` para acessar o **Advanced Mode** (Modo Avançado).
    

### 5.2. Desativação do Intel VMD (Controlador de Armazenamento)

Esta etapa é mandatória para que o Linux detecte o SSD NVMe SPT256L2.

1. Navegue até a aba **Advanced** (Avançado).
    
2. Localize o item **VMD setup menu**.
    
3. Altere a opção **Enable VMD controller** para ****.
    
    - _Alerta do Sistema:_ O BIOS exibirá um aviso sobre a perda de acesso a volumes RAID. Confirme a ação. Isso reconfigura o barramento PCIe do armazenamento para o modo AHCI padrão, compatível nativamente com o kernel Linux sem drivers proprietários complexos.
        

### 5.3. Configuração de Segurança de Boot (Secure Boot)

O Pop!_OS possui chaves assinadas, mas a desativação do Secure Boot é recomendada para garantir o carregamento de módulos de kernel de terceiros (como drivers de virtualização ou ferramentas de monitoramento de hardware específicas) sem complicações de assinatura MOK (_Machine Owner Key_).

1. Navegue até a aba **Security** (Segurança) ou **Boot**.
    
2. Selecione **Secure Boot**.
    
3. Altere **Secure Boot Control** para ****.
    
    - _Nota:_ Se a opção disponível for "OS Type", altere de "Windows UEFI Mode" para ****.
        

### 5.4. Definição da Ordem de Inicialização

1. Na aba **Boot**, vá para **Boot Option Priorities**.
    
2. Defina **Boot Option #1** para o seu dispositivo USB (geralmente prefixado com "UEFI: [Nome do Pendrive]").
    
3. Pressione `F10` para **Save & Exit** (Salvar e Sair) e confirme com [OK].
    

---

## 6. Instalação e Particionamento do Sistema

Ao iniciar pelo pendrive, o sistema carregará o ambiente _live_ do Pop!_OS. O instalador utilizado é o "Distinst", desenvolvido em Rust.

### 6.1. Configuração Inicial do Instalador

1. **Idioma:** Selecione "Português (Brasil)".
    
2. **Teclado:** Selecione o layout compatível com o X515JA (normalmente "Português (Brasil)" ABNT2). Teste as teclas `/` e `?` na caixa de teste.
    
3. **Tipo de Instalação:** Selecione **Clean Install** (Instalação Limpa).
    
    - _Justificativa:_ A formatação completa elimina resíduos de configurações de partições antigas e garante a integridade da tabela de partições GPT.
        

### 6.2. Estratégia de Criptografia (LUKS)

1. **Unidade de Destino:** Selecione o disco NVMe de 256GB.
    
2. **Encryption:** O instalador solicitará a criação de uma senha de criptografia.
    
    - **Recomendação:** **Habilite a criptografia (Encrypt)**. O processador i5-1035G1 possui o conjunto de instruções **AES-NI**, que acelera a criptografia e descriptografia via hardware. O impacto na performance de I/O é desprezível (menos de 3%), enquanto o ganho em segurança de dados é absoluto em caso de roubo do notebook.
        
    - Defina uma senha robusta. Esta senha será requerida no _bootloader_, antes mesmo do carregamento da interface gráfica.
        

### 6.3. Particionamento Automático e Swap

O instalador do Pop!_OS gerencia o particionamento automaticamente na opção "Clean Install". A estrutura criada será:

- `/boot/efi` (~1024 MB): Partição FAT32 para o bootloader systemd-boot.
    
- `/recovery` (~4096 MB): Partição de recuperação exclusiva do Pop!_OS, permitindo reinstalar o sistema sem formatar a partição `/home` no futuro (recurso "Refresh Install").
    
- `/` (Root): Restante do disco, formatado em ext4 sobre LVM criptografado.
    
- **Swap:** O Pop!_OS configurará uma partição Swap de aproximadamente 4 GB dentro do volume criptografado. Esta partição é necessária para hibernação e como _fallback_ caso a memória RAM se esgote, embora priorizaremos o ZRAM na pós-instalação.
    

Conclua a instalação e reinicie o sistema. Remova o pendrive quando solicitado.

---

## 7. Configuração Pós-Instalação: Hardware e Drivers

Após o primeiro login e a configuração inicial do usuário (COSMIC Initial Setup), o sistema estará funcional, mas não otimizado para as especificidades do ASUS X515JA. As etapas a seguir corrigem falhas conhecidas.

### 7.1. Correção do Subsistema de Áudio (Intel Ice Lake SOF)

Se o áudio não funcionar ("Dummy Output") ou o microfone não for detectado:

1. **Diagnóstico:** Verifique as mensagens de kernel relacionadas ao áudio.
    
    Bash
    
    ```
    dmesg | grep -i "sof"
    lspci -k | grep -i audio
    ```
    
    Se houver erros indicando falha no carregamento de firmware, prossiga.
    
2. **Instalação de Firmware Proprietário:**
    
    A System76 empacota binários específicos. Force a instalação/reinstalação:
    
    Bash
    
    ```
    sudo apt update
    sudo apt install firmware-sof-signed
    ```
    
3. **Reinicialização do Servidor de Áudio:**
    
    O Pop!_OS utiliza PipeWire. Reinicie os serviços de usuário para recarregar os módulos com o novo firmware:
    
    Bash
    
    ```
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
    
4. **Workaround de Kernel (Caso Persista):**
    
    Em alguns lotes do X515JA, é necessário instruir o driver a ignorar a detecção automática de microfone digital (DMIC) se houver conflito. Adicione o parâmetro ao bootloader `systemd-boot` usando a ferramenta `kernelstub`:
    
    Bash
    
    ```
    sudo kernelstub -a "snd_hda_intel.dmic_detect=0"
    ```
    
    Reinicie o computador para aplicar.
    

### 7.2. Solução para Monitor Ultrawide (3440x1440p) em HDMI 1.4

Este é o desafio técnico mais complexo devido à limitação de largura de banda do HDMI 1.4 do laptop.

1. **Verificação no COSMIC Settings:**
    
    Acesse **Settings -> Displays**. Tente selecionar 3440x1440p. Se a opção não existir ou se a tela ficar preta ("Out of Range"), o pixel clock padrão (CVT) está excedendo a capacidade do cabo/porta.
    
2. **Estratégia de Redução de Pixel Clock (CVT-RB):**
    
    O Wayland (COSMIC) não permite o uso fácil de `xrandr` para adicionar modelines customizadas como no X11. Devemos injetar a configuração via kernel.
    
    A solução envolve forçar uma taxa de atualização menor (50Hz ou 30Hz) ou usar timings reduzidos.
    
    _Opção A: Forçar via Kernel (Recomendado)_
    
    Adicione o parâmetro de vídeo forçado ao bootloader. Substitua `HDMI-A-1` pelo nome correto da sua saída (verifique com `ls /sys/class/drm/` - procure por pastas como `card1-HDMI-A-1`).
    
    Bash
    
    ```
    # Forçar resolução com taxa de atualização de 50Hz (muitas vezes funciona em HDMI 1.4 onde 60Hz falha)
    sudo kernelstub -a "video=HDMI-A-1:3440x1440@50"
    ```
    
    _Opção B: Forçar 30Hz (Fallback)_
    
    Se 50Hz falhar, 30Hz certamente funcionará, embora a experiência de uso do mouse seja degradada.
    
    Bash
    
    ```
    sudo kernelstub -a "video=HDMI-A-1:3440x1440@30"
    ```
    
    Reinicie após aplicar o comando.
    

### 7.3. Configuração de Rede (Priorização)

Dado o uso de um adaptador USB Ethernet Realtek e Wi-Fi Intel:

1. O COSMIC (via NetworkManager) deve priorizar automaticamente a conexão Ethernet quando o adaptador USB estiver conectado.
    
2. Para evitar conflitos de rota ou consumo de energia desnecessário, configure o sistema para não desconectar o Wi-Fi, mas priorizar a rota cabeada (metric). Isso é o padrão, mas verifique em **Settings -> Network**.
    

---

## 8. Otimização de Performance e Memória (8GB RAM)

Com 8GB de RAM, o sistema está no limiar para multitarefa pesada. O uso eficiente de **ZRAM** é a chave para evitar travamentos.

### 8.1. Ajuste Fino do ZRAM

O Pop!_OS habilita o ZRAM por padrão, mas a configuração padrão pode ser conservadora. Vamos otimizar para compressão máxima e prioridade.

1. **Verificação do Status Atual:**
    
    Bash
    
    ```
    zramctl
    ```
    
    Verifique se o algoritmo é `zstd` (Zstandard), que oferece o melhor equilíbrio entre compressão e velocidade de CPU.
    
2. **Otimização de Swappiness (Prioridade de Swap):**
    
    Ao contrário da crença popular para HDDs (onde `swappiness` baixo era bom), com ZRAM queremos que o sistema seja **agressivo** em mover dados inativos para a RAM comprimida (ZRAM), mantendo a RAM física livre para cache de aplicações.
    
    Crie um arquivo de configuração sysctl:
    
    Bash
    
    ```
    sudo nano /etc/sysctl.d/99-pop-optimization.conf
    ```
    
    Adicione o seguinte conteúdo:
    
    Ini, TOML
    
    ```
    # Aumenta a tendência de usar swap (ZRAM) para liberar RAM física
    vm.swappiness = 100
    
    # Mantém a pressão de cache de diretório/inode equilibrada
    vm.vfs_cache_pressure = 50
    
    # Reduz a latência de swap in/out (ideal para swap em memória/SSD)
    vm.page-cluster = 0
    ```
    
    _Explicação Técnica:_ `vm.page-cluster = 0` desativa o _read-ahead_ de páginas de swap. Como o ZRAM é acesso aleatório na RAM, ler blocos sequenciais (comportamento de HDDs) é desnecessário e aumenta a latência.
    
    Aplique as mudanças:
    
    Bash
    
    ```
    sudo sysctl --system
    ```
    

---

## 9. Gestão de Energia e Preservação da Bateria

Para prolongar a vida útil da bateria do notebook (especialmente se usado frequentemente conectado ao monitor externo), implementaremos um limite de carga.

### 9.1. Criação de Serviço Systemd para Limite de Carga

O ASUS X515JA suporta definir um limite de carga via interface `sysfs`, mas o valor reseta ao reiniciar. O Pop!_OS não possui GUI nativa para isso ainda no COSMIC Epoch 1.

1. **Verificação de Suporte:**
    
    Execute: `ls /sys/class/power_supply/BAT0/charge_control_end_threshold`. Se o arquivo existir, o suporte está ativo.
    
2. **Criação do Script de Serviço:**
    
    Criaremos um serviço `systemd` do tipo "oneshot" que aplica a configuração a cada boot.
    
    Bash
    
    ```
    sudo nano /etc/systemd/system/battery-charge-threshold.service
    ```
    
    Insira o conteúdo abaixo (Definindo limite em 80% para equilibrar autonomia e saúde; use 60% se o notebook nunca sair da tomada):
    
    Ini, TOML
    
    ```
    [Unit]
    Description=Set ASUS Battery Charge Threshold to 80%
    After=multi-user.target
    
    
    Type=oneshot
    ExecStart=/bin/bash -c 'echo 80 > /sys/class/power_supply/BAT0/charge_control_end_threshold'
    
    [Install]
    WantedBy=multi-user.target
    ```
    
3. **Ativação do Serviço:**
    
    Bash
    
    ```
    sudo systemctl daemon-reload
    sudo systemctl enable battery-charge-threshold.service
    sudo systemctl start battery-charge-threshold.service
    ```
    
4. **Verificação:**
    
    Bash
    
    ```
    cat /sys/class/power_supply/BAT0/charge_control_end_threshold
    # Deve retornar "80"
    ```
    
    Isso substitui a necessidade de ferramentas pesadas ou invasivas, utilizando a infraestrutura nativa do kernel Linux.
    

---

## 10. Atualização e Manutenção do Ambiente COSMIC

Como o COSMIC é um ambiente em rápida evolução, manter o sistema atualizado é vital para estabilidade.

### 10.1. Rotina de Atualização

O Pop!_OS separa atualizações de sistema (OS) e aplicações (Flatpak).

Execute semanalmente no terminal:

Bash

```
sudo apt update
sudo apt full-upgrade
flatpak update
```

_Nota Crítica:_ Utilize sempre `full-upgrade` no Pop!_OS. Diferente do `upgrade` simples, o `full-upgrade` tem permissão para remover pacotes antigos se necessário para resolver dependências de novas versões do kernel ou do COSMIC, prevenindo quebras parciais do sistema.

### 10.2. Atualização de Firmware (LVFS)

O serviço `fwupd` verifica se há atualizações de BIOS/UEFI para o ASUS X515JA publicadas no Linux Vendor Firmware Service.

Bash

```
sudo fwupdmgr refresh
sudo fwupdmgr get-updates
sudo fwupdmgr update
```

Isso é mais seguro do que atualizar o BIOS via Windows ou utilitários USB manuais.

---

## 11. Plano de Contingência e Recuperação

### 11.1. Snapshots de Sistema (Timeshift)

Imediatamente após concluir as configurações acima, configure o **Timeshift** para permitir reversão em caso de falha catastrófica após uma atualização.

1. Instale: `sudo apt install timeshift`.
    
2. Configure para modo **RSYNC** (salvo se você tiver optado manualmente por BTRFS na instalação, o que não é o padrão do modo "Clean Install").
    
3. Local de Snapshot: Partição raiz ou disco externo (recomendado disco externo se disponível).
    
4. Agendamento: **Boot** (mantendo 2 cópias) e **Semanal** (mantendo 2 cópias).
    

### 11.2. Acesso ao Modo de Recuperação

Se o sistema não iniciar, o Pop!_OS possui uma partição de recuperação acessível via Boot Menu.

1. Pressione Espaço ou F7 durante o boot.
    
2. Selecione **Pop!_OS Recovery**.
    
3. Neste ambiente, você pode usar a opção "Refresh Install" que reinstala o sistema operacional mantendo os arquivos da pasta `/home` intactos, uma vantagem significativa sobre outras distribuições.
    

---

## 12. Tabela Resumo de Configurações

|**Componente**|**Configuração / Comando**|**Motivo Técnico**|
|---|---|---|
|**BIOS - VMD**|`Disabled`|Permitir detecção nativa do NVMe pelo Kernel.|
|**BIOS - Secure Boot**|`Disabled`|Facilitar carregamento de módulos e hibernação.|
|**Kernel Boot**|`video=HDMI-A-1:3440x1440@50`|Contornar limite de banda HDMI 1.4 do chassi.|
|**Audio Driver**|`firmware-sof-signed`|Habilitar DSP Intel Smart Sound (Ice Lake).|
|**Swap / RAM**|`vm.swappiness = 100`|Priorizar compressão ZRAM sobre disco físico.|
|**Bateria**|Service `charge_control_end_threshold=80`|Preservar química da bateria (Li-ion).|
|**Criptografia**|LUKS (AES-NI)|Segurança de dados com aceleração de hardware.|

Este Procedimento Operacional Padrão consolida as melhores práticas de engenharia de sistemas Linux adaptadas especificamente para as restrições e capacidades do hardware ASUS X515JA, garantindo um ambiente Pop!_OS 24.04 robusto, seguro e performático.
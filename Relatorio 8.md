# Procedimento Operacional Padrão (POP): Implementação e Otimização Avançada do Pop!_OS 24.04 LTS (COSMIC) no Ecossistema ASUS VivoBook X515JA

## 1. Identificação e Controle do Documento

|**Parâmetro**|**Especificação**|
|---|---|
|**Título do Documento**|Procedimento Operacional Padrão para Instalação, Hardening e Otimização de Performance do Pop!_OS 24.04 LTS|
|**Código de Referência**|POP-SYS-LINUX-ASUS-X515-V2.0-2026|
|**Data de Emissão**|10 de Fevereiro de 2026|
|**Revisão**|2.0 (Adequação ao COSMIC Epoch 1 e Kernel 6.17 HWE)|
|**Autoridade Técnica**|Arquiteto Sênior de Infraestrutura Linux e Sistemas Embarcados|
|**Hardware Alvo**|ASUS VivoBook X515JA (Intel Core i5-1035G1, Ice Lake)|
|**Ambiente de Software**|Pop!_OS 24.04 LTS (Wayland/COSMIC)|
|**Status de Conformidade**|Em desenvolvimento ativo (Beta/Estável Híbrido)|

---

## 2. Introdução e Contextualização Estratégica

### 2.1 Visão Geral do Cenário Tecnológico em 2026

O cenário de sistemas operacionais baseados em Linux em 2026 atravessa um momento de inflexão histórica, marcado pela consolidação definitiva do protocolo Wayland como substituto do X11 e pela emergência de ambientes de desktop escritos em linguagens de memória segura, como o Rust. Neste contexto, o Pop!_OS 24.04 LTS, desenvolvido pela System76, destaca-se não apenas como uma distribuição derivada do Ubuntu, mas como uma plataforma pioneira ao introduzir o COSMIC Desktop Environment (DE).

Para o hardware específico em questão, o ASUS VivoBook X515JA, equipado com um processador Intel Core i5 de 10ª geração (Ice Lake) e 8GB de memória RAM, a escolha do sistema operacional é crítica. Embora o hardware seja competente, ele se situa no limiar das exigências modernas para multitarefa intensiva e fluxos de trabalho profissionais. A arquitetura do Pop!_OS 24.04, com seu foco em eficiência de scheduler e gestão de janelas acelerada por hardware, apresenta-se como a solução tecnicamente mais viável para estender o ciclo de vida deste equipamento, superando as limitações impostas por sistemas operacionais proprietários ou interfaces gráficas mais pesadas baseadas em tecnologias web ou interpretadas.

### 2.2 Objetivos do Procedimento

O objetivo primário deste Procedimento Operacional Padrão (POP) é fornecer um roteiro exaustivo, tecnicamente fundamentado e replicável para a formatação e instalação do Pop!_OS 24.04 LTS. No entanto, este documento transcende a simples instalação. Ele visa:

1. **Maximizar a Performance do Hardware:** Utilizar técnicas de otimização de kernel e memória (ZRAM) para mitigar a limitação de 8GB de RAM.
    
2. **Garantir a Estabilidade do Sistema:** Contornar regressões conhecidas no kernel 6.17 relacionadas aos módulos de conectividade Intel CNVi e áudio SOF (Sound Open Firmware).
    
3. **Otimizar a Experiência Visual:** Configurar corretamente o ambiente Wayland para lidar com a densidade de pixels mista entre a tela integrada do laptop e o monitor Ultrawide de 34 polegadas, evitando artefatos visuais e problemas de _fractional scaling_.
    
4. **Assegurar a Integridade e Segurança:** Implementar criptografia de disco completo (LUKS) sem penalizar o desempenho, aproveitando as instruções AES-NI do processador.
    

### 2.3 Justificativa Técnica da Escolha do Pop!_OS

A decisão de migrar para o Pop!_OS 24.04 LTS baseia-se em pilares técnicos sólidos quando analisados sob a ótica da arquitetura Ice Lake-U do i5-1035G1:

- **Gerenciamento de Energia:** O daemon `system76-power` oferece perfis de energia que interagem diretamente com o ACPI do hardware, permitindo um equilíbrio fino entre vida útil da bateria e performance, superior ao TLP padrão em muitos cenários de laptops ASUS.
    
- **Scheduler EEVDF:** O kernel Linux moderno (6.17+) incorporou o scheduler EEVDF (Earliest Eligible Virtual Deadline First), que substituiu o antigo CFS. O Pop!_OS ajusta os parâmetros deste scheduler para priorizar a latência de desktop, garantindo que a interface permaneça fluida mesmo quando o processador está sob carga de compilação ou renderização.
    
- **Eficiência do Rust:** O ambiente COSMIC, sendo escrito em Rust, elimina classes inteiras de bugs de memória e reduz o overhead da CPU comparado ao GNOME Shell (escrito em C e JavaScript). Em um sistema com iGPU (Intel Iris Plus G1), cada ciclo de CPU economizado na renderização da interface é um ciclo ganho para as aplicações do usuário.
    

---

## 3. Análise Detalhada dos Recursos e Pré-requisitos

Antes de iniciar qualquer procedimento de intervenção no hardware, é imperativo realizar uma análise profunda dos componentes envolvidos e suas interações com o kernel Linux.

### 3.1 Inventário e Análise de Hardware

#### 3.1.1 Processador: Intel Core i5-1035G1

Este processador pertence à família Ice Lake, fabricado no processo de 10nm da Intel. Possui 4 núcleos e 8 threads, com frequência base de 1.00 GHz e turbo de até 3.60 GHz.

- **Implicação para o Linux:** O suporte a Ice Lake é maduro no kernel Linux em 2026. No entanto, o gerenciamento térmico (DPTF - Dynamic Platform and Thermal Framework) pode ser agressivo em laptops ASUS, exigindo o módulo `thermald` configurado corretamente para evitar _throttling_ prematuro. As instruções AVX-512 presentes nesta CPU podem gerar calor excessivo; o scheduler do Pop!_OS tende a mitigar isso evitando o uso desnecessário dessas instruções em tarefas de fundo.
    

#### 3.1.2 Memória: 8GB DDR4 (Configuração Híbrida)

O ASUS X515JA tipicamente possui 4GB soldados na placa-mãe e um slot SO-DIMM ocupado por um módulo de 4GB, totalizando 8GB em Dual Channel.

- **Gargalo Crítico:** Para um ambiente de desenvolvimento ou multitarefa em 2026, 8GB é considerado o mínimo absoluto. Aplicações modernas baseadas em Electron (VS Code, Slack, Discord) e navegadores web consomem gigabytes de RAM rapidamente.
    
- **Estratégia de Mitigação:** A implementação de **ZRAM** (memória comprimida) é mandatória. Diferente do swap tradicional em disco, o ZRAM cria um bloco de dispositivo na própria RAM que armazena dados comprimidos. Com algoritmos modernos como `zstd`, é possível obter taxas de compressão de 3:1 ou 4:1, efetivamente "transformando" 8GB físicos em 10-12GB lógicos, com impacto mínimo na CPU.
    

#### 3.1.3 Armazenamento: 256GB NVMe SSD

O dispositivo de armazenamento utiliza o barramento PCIe. No entanto, a BIOS da ASUS configura, por padrão, a controladora no modo **Intel RST (Rapid Storage Technology)** com **VMD (Volume Management Device)** ativado.

- **O Problema do VMD:** O VMD é uma tecnologia que virtualiza o armazenamento no barramento PCIe para permitir gerenciamento de RAID e hot-plug avançado, principalmente para servidores ou configurações com Intel Optane. O kernel Linux padrão não consegue enumerar os dispositivos de bloco (`/dev/nvme0n1`) que estão ocultos atrás do domínio VMD a menos que parâmetros específicos de kernel sejam passados ou o driver `vmd` seja carregado precocemente no initramfs. A solução mais robusta e performática para um laptop de usuário único é desativar essa camada de virtualização na BIOS, expondo o NVMe diretamente via AHCI.
    

#### 3.1.4 Gráficos: Intel Iris Plus G1

A iGPU G1 (arquitetura Gen11) é um salto significativo sobre as antigas UHD 620, mas ainda é uma solução integrada que compartilha a RAM do sistema.

- **Suporte Wayland:** A Intel possui os drivers open-source mais robustos do ecossistema Linux (driver `i915` e o novo driver `xe` experimental no kernel 6.17). O suporte ao Wayland é nativo e excelente.
    
- **Limitação HDMI:** O ponto de atenção é a porta HDMI do chassi, que é versão 1.4. Isso limita a largura de banda máxima a 10.2 Gbps. Para o monitor Ultrawide (3440 x 1440), isso significa que 60Hz pode ser inatingível sem redução de _blanking_ ou compressão de cor (chroma subsampling), o que não é ideal para texto. A frequência de 50Hz ou 30Hz é o padrão esperado para esta resolução nesta porta.
    

### 3.2 Recursos de Software Necessários

Para a execução deste POP, os seguintes recursos de software devem ser preparados previamente:

1. **Imagem ISO do Pop!_OS 24.04 LTS:**
    
    - Deve-se baixar a versão padrão (Intel/AMD), e **não** a versão NVIDIA, visto que o equipamento não possui GPU discreta. Isso economiza espaço e evita o carregamento de módulos desnecessários que poderiam causar conflitos de gerenciamento de energia.
        
    - _Verificação de Integridade:_ É crucial verificar o checksum SHA256 da ISO baixada para evitar falhas de instalação decorrentes de corrupção de dados.
        
2. **Ferramenta de Criação de Mídia Bootável:**
    
    - Recomenda-se o uso do **Ventoy**. O Ventoy permite formatar o pendrive uma única vez e simplesmente copiar o arquivo ISO para ele. Isso facilita a manutenção futura, permitindo ter múltiplas ISOs (ex: uma ferramenta de recuperação como SystemRescue e o instalador do Pop!_OS) no mesmo dispositivo.
        
    - Alternativa: **BalenaEtcher**, para uma gravação direta e simples bloco-a-bloco.
        
3. **Backup de Dados:**
    
    - A formatação implicará na destruição total da tabela de partição existente. Todos os dados devem ser copiados para um armazenamento externo ou nuvem seguindo a regra 3-2-1 de backup.
        

---

## 4. Procedimentos de Preparação do Firmware (BIOS/UEFI)

Esta é a fase onde a maioria das falhas de instalação ocorre em laptops ASUS. A interface UEFI da ASUS, embora gráfica e acessível, esconde configurações críticas que impedem o funcionamento do Linux. A seguir, detalhamos o passo a passo técnico e a razão por trás de cada alteração.

### 4.1 Acesso e Navegação no BIOS Utility

1. Certifique-se de que o notebook esteja conectado à fonte de alimentação. Interrupções de energia durante configurações de BIOS são arriscadas.
    
2. Com o notebook completamente desligado, pressione e mantenha pressionada a tecla **F2**.
    
3. Pressione o botão **Power** uma vez, mantendo a tecla **F2** pressionada até que a interface do BIOS apareça.
    
4. A interface inicial é o "EZ Mode". Para ter acesso aos controles necessários, pressione **F7** para alternar para o **Advanced Mode**.
    

### 4.2 Desativação do Intel VMD (Volume Management Device)

Como discutido na seção 3.1.3, o VMD é o principal obstáculo.

1. Navegue até a aba **Advanced**.
    
2. Procure pela entrada **VMD setup menu**. Em algumas versões de BIOS, isso pode estar dentro de **SATA Configuration** ou **System Agent (SA) Configuration**.
    
3. Localize a opção **Enable VMD controller** e altere-a para ****.
    
4. _Aviso do Sistema:_ Ao fazer isso, o BIOS pode alertar que os dados existentes no disco (se houver um RAID configurado ou Optane) serão perdidos ou o Windows deixará de bootar. Como o objetivo é uma formatação completa, confirme a operação. Isso força a controladora de armazenamento a operar no modo AHCI padrão, que é nativamente suportado pelo kernel Linux sem a necessidade de drivers proprietários pré-boot.
    

### 4.3 Gestão do Secure Boot

O Secure Boot é um protocolo de segurança que impede a execução de binários não assinados durante a inicialização. O Pop!_OS e seu bootloader (systemd-boot) possuem assinaturas digitais válidas. No entanto, a desativação é recomendada durante a instalação para evitar problemas com drivers de terceiros (como módulos DKMS para Wi-Fi Realtek, se fossem usados, ou atualizações de firmware) que não estejam assinados com a chave da Microsoft ou da Canonical.

1. Navegue até a aba **Security** ou **Boot**.
    
2. Selecione o menu **Secure Boot**.
    
3. Altere a opção **Secure Boot Control** para ****.
    
    - _Solução de Problemas:_ Se a opção estiver inacessível (cinza), volte à aba **Security** e defina uma **Administrator Password**. Salve as alterações (F10), reinicie, entre no BIOS novamente com a senha, e a opção de Secure Boot estará liberada. Após desativar, você pode remover a senha definindo-a novamente como vazia.
        
    - _Método Alternativo:_ Em alguns firmwares, é necessário selecionar **Key Management** e executar **Clear Secure Boot Keys**. Isso remove as chaves de confiança (PK, KEK, DB), forçando o Secure Boot a entrar em modo de configuração ou desativado.
        

### 4.4 Configuração de Fast Boot

O Fast Boot da BIOS (não confundir com o Fast Startup do Windows) ignora a inicialização de certos dispositivos USB para acelerar o boot. Isso pode impedir que o pendrive de instalação seja detectado.

1. Na aba **Boot**, localize **Fast Boot**.
    
2. Defina como ****.
    

### 4.5 Definição da Prioridade de Boot

1. Insira o pendrive com o Pop!_OS na porta USB 3.0 (lado esquerdo geralmente, portas azuis ou vermelhas, para maior velocidade).
    
2. Navegue até a aba **Save & Exit**.
    
3. Na seção **Boot Override**, você deve ver o nome do seu pendrive (ex: "UEFI: Ventoy" ou "UEFI: SanDisk"). Selecione-o e pressione Enter. Isso forçará o boot imediato pelo dispositivo selecionado sem alterar a ordem permanente, embora alterar a ordem permanente na aba **Boot** também seja uma opção válida.
    

---

## 5. Procedimento de Instalação do Sistema Operacional

O instalador do Pop!_OS, desenvolvido pela Elementary OS e System76, é direto, mas oferece opções poderosas de criptografia e particionamento.

### 5.1 Ambiente Live e Verificação Prévia

Ao carregar o sistema, você entrará no ambiente Live do COSMIC. Antes de clicar em "Install", recomenda-se uma verificação rápida:

1. Abra o terminal (Super + T ou clique no ícone do terminal).
    
2. Execute `lsblk`. Verifique se o disco `nvme0n1` está listado com o tamanho correto (aprox. 238GiB ou 256GB). Se aparecer, o VMD foi desativado com sucesso.
    
3. Verifique a conectividade Wi-Fi e o som.
    

### 5.2 Processo de Instalação: Clean Install vs. Custom

Para o perfil deste hardware (8GB RAM, SSD único), a estratégia de particionamento deve focar na simplicidade e no uso de **swap dinâmico (ZRAM)** em vez de uma partição de swap fixa.

**Recomendação Técnica: Clean Install (Instalação Limpa)**

Embora o particionamento manual (Custom) ofereça controle granular, o modo "Clean Install" do Pop!_OS aplica as melhores práticas da System76 automaticamente, incluindo a configuração de uma partição de recuperação (`/recovery`) que permite reinstalar o sistema operacional mantendo os arquivos do usuário (`/home`) intactos no futuro – uma funcionalidade crítica para manutenção de longo prazo.

1. Selecione o idioma **Português (Brasil)** e o layout de teclado correspondente.
    
2. Na tela de seleção de disco, escolha **Clean Install**.
    
3. Selecione o disco NVMe.
    
4. **Criptografia (Mandatório):** Clique no botão **Choose Password** para habilitar a criptografia de disco completo (LUKS).
    
    - _Justificativa:_ Laptops são dispositivos móveis suscetíveis a roubo. A criptografia protege os dados em repouso. O impacto de performance no i5-1035G1 é negligenciável devido à aceleração de hardware AES-NI. Sem a senha, os dados são inacessíveis.
        
    - Crie uma senha forte. **Atenção:** Se você perder esta senha, os dados serão irrecuperáveis.
        
5. O sistema iniciará a instalação. O processo envolve a criação da tabela de partição GPT, a partição EFI (FAT32), a partição de recuperação (FAT32) e a partição raiz (EXT4 dentro de um container LUKS).
    

_Nota sobre Swap:_ O instalador padrão do Pop!_OS pode criar uma partição de swap de 4GB a 8GB. Em configurações pós-instalação, iremos reduzir a prioridade desta swap em disco em favor da ZRAM para melhorar a performance.

---

## 6. Pós-Instalação: Hardening e Otimização

Após o primeiro boot, a configuração inicial (criação de usuário, fuso horário) é realizada. A partir deste ponto, transformaremos a instalação padrão em um ambiente otimizado para o X515JA.

### 6.1 Atualização Integral do Sistema (HWE)

O Pop!_OS 24.04 LTS mantém o kernel e a stack gráfica (Mesa) atualizados. É fundamental sincronizar com os repositórios mais recentes.

1. Abra o terminal e execute a sequência de atualização:
    
    Bash
    
    ```
    sudo apt update
    sudo apt full-upgrade -y
    sudo apt autoremove -y
    flatpak update
    ```
    
2. Reinicie o sistema se houver atualização de kernel.
    

### 6.2 Otimização de Memória Virtual: Implementação do ZRAM

Com 8GB de RAM, o gerenciamento de memória é o fator mais crítico para a performance percebida. O ZRAM permite comprimir dados na RAM, evitando o I/O lento para o disco.

1. **Verificação:** O Pop!_OS geralmente ativa o ZRAM por padrão. Verifique com `zramctl`.
    
2. **Configuração Avançada:** Se o ZRAM não estiver ativo ou estiver mal configurado, instalaremos e configuraremos o `zram-tools` ou ajustaremos a configuração nativa.
    
    - Instalação (caso necessário):
        
        Bash
        
        ```
        sudo apt install zram-tools
        ```
        
    - Edição da configuração (`/etc/default/zramswap`):
        
        Bash
        
        ```
        ALGO=zstd
        PERCENTAGE=50
        PRIORITY=100
        ```
        
        - _Explicação:_ `zstd` oferece o melhor equilíbrio entre taxa de compressão e uso de CPU. Definir 50% significa que até 4GB de RAM podem ser usados para armazenar dados comprimidos (que podem representar 12GB+ de dados reais). A prioridade 100 garante que o ZRAM seja usado antes de qualquer partição de swap em disco.
            
3. **Ajuste de Swappiness:**
    
    Para forçar o kernel a usar o ZRAM agressivamente, altere o valor de swappiness.
    
    Bash
    
    ```
    echo "vm.swappiness = 180" | sudo tee /etc/sysctl.d/99-zram-optimization.conf
    echo "vm.watermark_boost_factor = 0" | sudo tee -a /etc/sysctl.d/99-zram-optimization.conf
    echo "vm.watermark_scale_factor = 125" | sudo tee -a /etc/sysctl.d/99-zram-optimization.conf
    echo "vm.page-cluster = 0" | sudo tee -a /etc/sysctl.d/99-zram-optimization.conf
    sudo sysctl -p /etc/sysctl.d/99-zram-optimization.conf
    ```
    
    - _Nota Teórica:_ Um valor de swappiness alto (até 200 é permitido em kernels recentes com ZRAM) instrui o kernel a "swapar" dados para o ZRAM proativamente, liberando RAM física para caches de sistema e aplicações ativas, mantendo o sistema responsivo.
        

### 6.3 Configuração de Vídeo e Monitores (Ultrawide + Wayland)

O ambiente COSMIC utiliza Wayland, que resolve o problema histórico do X11 de não permitir escalas diferentes (DPI) por monitor.

1. **Monitor Ultrawide (34" - 3440 x 1440):**
    
    - Conecte o monitor à porta HDMI.
        
    - Vá em **Settings -> Displays**.
        
    - Configure a resolução para 3440 x 1440.
        
    - **Atenção à Taxa de Atualização:** Devido à limitação do HDMI 1.4 do X515JA, se você notar _flickering_ (tela piscando) ou a tela ficar preta a 60Hz, reduza a taxa de atualização para **50Hz** ou **30Hz**. O driver `i915` pode tentar negociar 60Hz usando parâmetros de _blanking_ reduzidos (CVT-RB), mas a qualidade do cabo e a tolerância da porta variam.
        
    - **Escala:** Mantenha o monitor externo em 100% (escala 1.0).
        
2. **Monitor do Laptop (15.6"):**
    
    - Pode ser configurado para 100% ou 125% dependendo da sua preferência visual.
        
    - _Mitigação de Blur:_ Se usar 125%, aplicações que rodam via XWayland (não nativas Wayland) ficarão borradas. É imperativo forçar o modo Wayland em navegadores e IDEs.
        
3. **Forçando Wayland em Aplicações Chromium/Electron:**
    
    - Para o Google Chrome/Brave/Edge: Acesse `chrome://flags` e defina "Preferred Ozone platform" para **Wayland**.
        
    - Para o VS Code, crie um alias ou edite o atalho `.desktop` adicionando as flags:
        
        `code --enable-features=UseOzonePlatform --ozone-platform=wayland`
        
    - Isso garante texto nítido em qualquer fator de escala.
        

### 6.4 Gestão de Energia e Térmica

O sistema `system76-power` substitui o TLP no Pop!_OS. Não instale o TLP para evitar conflitos.

1. **Perfis de Energia:** Utilize o menu do sistema (canto superior direito) para alternar os perfis:
    
    - **Battery Life:** Reduz agressivamente o clock do i5-1035G1 e o brilho da tela.
        
    - **Balanced:** Otimizado para uso diário.
        
    - **High Performance:** Permite que a CPU atinja o Turbo Boost máximo (3.6GHz), mas aumentará a temperatura e o ruído da ventoinha.
        
2. **Gráficos Híbridos:** Como o sistema possui apenas iGPU, as opções de troca de gráficos não aparecerão, simplificando a gestão. O sistema gerenciará automaticamente o estado de energia da GPU Intel Iris Plus.
    

---

## 7. Resolução de Problemas Específicos (Troubleshooting)

### 7.1 Regressão do Módulo Wi-Fi (Intel CNVi) no Kernel 6.17

Relatórios indicam que a atualização para o kernel 6.17 pode quebrar a inicialização do firmware de placas Wi-Fi Intel CNVi (comuns neste modelo ASUS), resultando em falha de conexão ou erro "No suitable firmware found".

- **Diagnóstico:** Se o Wi-Fi falhar após atualização, execute `dmesg | grep iwl` no terminal. Procure por erros de carregamento de "ucode".
    
- **Correção Manual:**
    
    1. Conecte-se via cabo (ou tethering USB via celular).
        
    2. Baixe o repositório de firmware upstream do kernel Linux:
        
        Bash
        
        ```
        git clone https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
        ```
        
    3. Copie os arquivos de firmware atualizados para o diretório do sistema:
        
        Bash
        
        ```
        cd linux-firmware/intel/iwlwifi
        sudo cp iwlwifi-*.ucode /lib/firmware/
        ```
        
    4. Atualize o initramfs e reinicie:
        
        Bash
        
        ```
        sudo update-initramfs -u
        sudo reboot
        ```
        
- **Plano B (Reversão de Kernel):** No boot, mantenha a **Barra de Espaço** pressionada para acessar o menu do `systemd-boot`. Selecione a opção "Pop!_OS (oldkern.conf)" para iniciar com o kernel anterior (provavelmente 6.16 ou 6.8) que funcionava corretamente. Pressione 'd' para torná-lo padrão temporariamente.
    

### 7.2 Áudio Mudo ou "Dummy Output"

O hardware de áudio Ice Lake depende do _Sound Open Firmware_. Se o áudio não funcionar:

1. Verifique se o pacote de firmware está instalado: `sudo apt install firmware-sof-signed`.
    
2. Reinicie o servidor de áudio PipeWire, que é mais robusto que o PulseAudio antigo:
    
    Bash
    
    ```
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
    
3. Verifique o `alsamixer` no terminal e garanta que o canal "Master" ou "Speaker" não esteja mudo (indicado por "MM"). Pressione 'M' para "desmutar".
    

### 7.3 Falhas de Boot após Atualização

O Pop!_OS utiliza um mecanismo de "redundância" no boot. A partição `/boot/efi` contém duas configurações principais: `current` e `old`. Se uma atualização de kernel corromper o boot, o sistema deve permitir o boot pela configuração antiga.

- _Procedimento:_ Pressione e segure Espaço durante o POST da ASUS. No menu cinza, selecione a versão antiga do kernel.
    
- _Recuperação Extrema:_ Se nada funcionar, boot pela **Partição de Recuperação** (opção "Pop!_OS Recovery" no mesmo menu) e selecione **Refresh Install**. Isso reinstala o sistema base sem formatar a partição `/home`, salvando seus arquivos pessoais.
    

---

## 8. Considerações Finais e Manutenção Contínua

A implementação descrita neste documento transforma o ASUS VivoBook X515JA em uma plataforma de produtividade robusta e moderna. O uso do Pop!_OS 24.04 LTS com COSMIC DE oferece uma vantagem competitiva significativa em hardware com recursos limitados (8GB RAM) através de uma gestão de recursos superior proporcionada pela linguagem Rust e pelo kernel otimizado.

### 8.1 Rotina de Manutenção Recomendada

- **Semanal:** Executar `sudo apt update && sudo apt upgrade` para aplicar patches de segurança.
    
- **Mensal:** Verificar a integridade do disco NVMe via utilitário "Discos" (S.M.A.R.T. Data).
    
- **Backup:** Configurar a ferramenta **Timeshift** (disponível na loja COSMIC) para realizar snapshots automáticos do sistema (modo RSYNC), salvando-os preferencialmente em um drive externo ou na nuvem, garantindo uma rede de segurança contra falhas catastróficas.
    

Ao seguir rigorosamente este Procedimento Operacional Padrão, o usuário garante não apenas uma instalação funcional, mas um sistema operacional "hardened", performático e preparado para os desafios tecnológicos de 2026 e além.

---

**Anexos:**

- Anexo A: Lista de Comandos de Terminal para Cópia Rápida.
    
- Anexo B: Diagrama de Particionamento (EFI / Recovery / LUKS Root).
    

**Fim do Documento POP-SYS-LINUX-ASUS-X515-V2.0-2026**
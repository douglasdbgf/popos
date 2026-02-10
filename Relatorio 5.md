# Procedimento Operacional Padrão (POP): Reimplantação e Otimização Avançada do Pop!_OS 24.04 LTS (COSMIC) em Hardware ASUS VivoBook X515JA

## 1. Identificação do Procedimento e Escopo Executivo

### 1.1 Propósito e Definição Estratégica

Este documento técnico constitui um Procedimento Operacional Padrão (POP) exaustivo, desenhado especificamente para a formatação, instalação limpa e otimização pós-implantação do sistema operacional **Pop!_OS 24.04 LTS** no notebook **ASUS VivoBook X515JA**. O cenário tecnológico de referência é **fevereiro de 2026**, momento em que a distribuição Pop!_OS consolidou sua transição para o ambiente de desktop **COSMIC**, desenvolvido em Rust, abandonando a base GNOME Shell utilizada nas versões LTS anteriores (como a 22.04).

A análise aqui apresentada transcende uma simples guia de instalação. Trata-se de uma reengenharia do ambiente de software para mitigar as limitações físicas do hardware específico do usuário — notadamente a restrição de **8GB de memória RAM** e as peculiaridades térmicas do processador **Intel Core i5-1035G1 (Ice Lake)**. O objetivo é estabelecer uma estação de trabalho Linux robusta, segura e responsiva, utilizando tecnologias de sistema de arquivos de última geração (Btrfs com compressão transparente), gerenciamento de memória virtual avançado (ZRAM) e parametrização de kernel específica para a arquitetura da ASUS.

### 1.2 Análise Técnica do Hardware Alvo (ASUS VivoBook X515JA)

A compreensão profunda da arquitetura do ASUS X515JA é pré-requisito para evitar falhas de instalação e gargalos de desempenho. A combinação de componentes deste modelo apresenta desafios de compatibilidade com o kernel Linux que exigem intervenção manual.

|**Subsistema**|**Especificação Técnica**|**Análise de Impacto e Desafio de Implementação**|
|---|---|---|
|**Unidade Central de Processamento (CPU)**|Intel Core i5-1035G1 (10nm Ice Lake)|Baseada na microarquitetura Sunny Cove. Embora eficiente, a litografia de 10nm da Intel nesta geração sofre com densidade térmica ao utilizar instruções AVX-512. O _scheduler_ do kernel Linux 6.17+ deve ser otimizado para evitar _throttling_ agressivo sob carga no ambiente COSMIC.|
|**Gráficos Integrados (IGPU)**|Intel Iris Plus (Gen11 / G1)|Fundamental para a renderização do compositor Wayland do COSMIC. A alocação de memória de vídeo é dinâmica e compartilha a RAM do sistema, exacerbando a escassez de memória. Requer drivers Mesa atualizados para suporte a decodificação de vídeo por hardware (VA-API), aliviando a CPU.|
|**Memória de Acesso Aleatório (RAM)**|8GB DDR4 (Configuração Híbrida)|**Ponto Crítico de Falha.** Em 2026, 8GB é o limiar mínimo para multitarefa fluida. O uso de Swap em disco (SSD) causará latência perceptível (_thrashing_). A estratégia mandatória é a implementação de **ZRAM** com algoritmo `zstd` para compressão de páginas em memória.|
|**Controlador de Armazenamento**|NVMe SSD (Interface PCIe)|O chipset utiliza a tecnologia **Intel VMD (Volume Management Device)** por padrão. O kernel Linux padrão frequentemente não consegue enumerar dispositivos atrás do controlador VMD sem _flags_ específicas ou drivers proprietários, resultando em "disco não encontrado" durante a instalação.|
|**Interface de Firmware**|ASUS UEFI (AMI Aptio V)|Implementação proprietária com _Secure Boot_ ativado por padrão. O sistema de atualização de firmware via LVFS (`fwupd`) é historicamente instável na linha VivoBook, exigindo atualizações manuais prévias.|

### 1.3 Contexto de Software: Pop!_OS 24.04 e COSMIC DE

A versão 24.04 LTS representa uma ruptura tecnológica. O ambiente **COSMIC** não é apenas uma "skin" sobre o GNOME, mas um ambiente completo escrito na linguagem **Rust**, focado em segurança de memória e performance.

Para o hardware em questão (i5-1035G1 + 8GB RAM), o COSMIC oferece uma vantagem teórica sobre o GNOME: a ausência de _garbage collection_ pesada (típica do JavaScript no GNOME Shell) resulta em menor latência e uso de memória mais previsível. No entanto, sendo um ambiente Wayland-nativo, exige configurações específicas para garantir que aplicações legadas (X11) e configurações de múltiplos monitores funcionem corretamente na GPU Intel Iris Plus.

---

## 2. Preparação do Ambiente e Infraestrutura de Firmware

A falha na preparação correta do _firmware_ UEFI é a causa raiz de 80% dos problemas de instalação de Linux em notebooks ASUS modernos. Este estágio não pode ser ignorado.

### 2.1 Atualização de Firmware (BIOS/UEFI)

Antes de qualquer operação de disco, é imperativo atualizar o microcódigo da CPU e o firmware da placa-mãe. As versões de BIOS lançadas entre 2024 e 2026 para o X515JA (série 300, ex: v311, v312, v313) contêm correções críticas para a estabilidade do controlador de memória e mitigação de vulnerabilidades de execução especulativa que afetam o desempenho do Linux.

**Análise de Risco `fwupd`:** Embora o Pop!_OS inclua o serviço `fwupd` para atualizações automáticas, a ASUS não publica consistentemente atualizações para a linha de consumo (VivoBook/ZenBook) neste canal. Tentar forçar uma atualização via Linux pode resultar em _soft-brick_.

**Procedimento Operacional:**

1. **Verificação:** Aceda à página de suporte oficial da ASUS para o modelo X515JA e verifique a última versão de BIOS disponível.
    
2. **Download:** Baixe o arquivo de BIOS e extraia-o para a raiz de um pendrive formatado em FAT32.
    
3. **Execução (ASUS EZ Flash 3):**
    
    - Conecte o notebook à energia AC (mandatório).
        
    - Reinicie e pressione `F2` repetidamente para entrar na BIOS.
        
    - Navegue para **Advanced Mode** > **Tool** > **ASUS EZ Flash 3 Utility**.
        
    - Selecione o arquivo no pendrive e confirme a atualização. O sistema reiniciará múltiplas vezes.
        

### 2.2 Reconfiguração do Controlador de Armazenamento (O Problema VMD)

O ASUS X515JA sai de fábrica com o controlador SATA/NVMe configurado em modo **Intel RST Premium with Optane** (RAID), oculto atrás da camada de abstração **VMD (Volume Management Device)**. O instalador do Pop!_OS (e a maioria das distros Linux) espera acesso direto ao barramento PCIe para enumerar o dispositivo NVMe (`/dev/nvme0n1`).

Se o VMD permanecer ativado, o instalador reportará que "nenhum disco foi encontrado" ou exigirá a injeção manual de drivers proprietários Intel durante o boot, o que quebra a filosofia de kernel monolítico e dificulta atualizações futuras.

**Procedimento de Desativação:**

1. Na BIOS, pressione `F7` para entrar no **Advanced Mode**.
    
2. Navegue até a aba **Advanced**.
    
3. Localize a entrada **VMD Setup Menu**.
    
4. Altere a opção **Enable VMD controller** para **Disabled**.
    
    - _Nota Crítica:_ Ao desativar o VMD, o controlador de armazenamento muda para o modo AHCI/NVMe padrão. Isso torna o Linux capaz de ver o disco nativamente.
        

### 2.3 Segurança de Boot e Virtualização

O Pop!_OS utiliza o gerenciador de boot `systemd-boot` em sistemas UEFI, que é mais leve e rápido que o GRUB, mas possui uma integração diferente com o Secure Boot. Diferentemente do Ubuntu, o Pop!_OS não assina todos os seus binários (especialmente drivers NVIDIA e módulos out-of-tree) com a chave da Microsoft.

**Configurações Obrigatórias na BIOS:**

1. **Secure Boot:** Definir como **Disabled** (na aba **Security**).
    
    - _Justificativa:_ Manter o Secure Boot ativado impedirá o carregamento de módulos essenciais ou do próprio kernel em atualizações futuras, levando a um sistema não inicializável.
        
2. **Fast Boot:** Definir como **Disabled** (na aba **Boot**).
    
    - _Justificativa:_ O Fast Boot ignora a inicialização completa de dispositivos USB e pode manter o sistema de arquivos em estado "sujo" (hibernação), impedindo a montagem correta em modo de escrita.
        
3. **VT-d / Virtualization:** Manter **Enabled**. O suporte a virtualização é necessário não apenas para máquinas virtuais, mas também para recursos de segurança baseados em contêineres e para o funcionamento otimizado do subsistema gráfico Intel.
    

---

## 3. Arquitetura de Sistema de Arquivos e Estratégia de Particionamento

A escolha do sistema de arquivos e o layout das partições são determinantes para a performance e a recuperabilidade do sistema, especialmente em um dispositivo com armazenamento SSD limitado (tipicamente 256GB neste modelo) e RAM restrita.

### 3.1 A Escolha pelo Btrfs (B-Tree Filesystem)

Embora o instalador padrão do Pop!_OS sugira Ext4, a recomendação técnica para uma estação de trabalho moderna em 2026 é o uso do **Btrfs**.

**Vantagens Técnicas para o ASUS X515JA:**

1. **Compressão Transparente (`zstd`):** O Btrfs permite comprimir dados em tempo real antes de serem escritos no SSD. Utilizando o algoritmo `zstd` (nível 1), conseguimos reduzir o uso de espaço em disco em 30-40% para arquivos de texto/logs/binários, e mais importante, **aumentar a taxa de transferência efetiva** do SSD, pois o gargalo da CPU i5-1035G1 para descomprimir é menor que o tempo de I/O do disco.
    
2. **Snapshots Atômicos (CoW):** O mecanismo Copy-on-Write permite criar pontos de restauração do sistema (snapshots) que ocupam espaço quase nulo inicialmente. Isso é vital para reverter atualizações do ambiente COSMIC (que está em desenvolvimento ativo) caso algo quebre, sem a necessidade de reinstalação.
    

### 3.2 Tabela de Particionamento Personalizada

O particionamento automático deve ser evitado para garantir a estrutura correta de subvolumes. A tabela de partição deve ser **GPT (GUID Partition Table)**.

|**Partição**|**Tamanho**|**Sistema de Arquivos**|**Ponto de Montagem**|**Flags**|**Justificativa Técnica**|
|---|---|---|---|---|---|
|**p1**|1024 MiB|FAT32|`/boot/efi`|`boot`, `esp`|O Pop!_OS armazena kernels e initramfs na ESP devido ao uso do `systemd-boot`. Kernels antigos acumulam-se aqui; 512MB é insuficiente a longo prazo. 1GB é o padrão de segurança.|
|**p2**|4096 MiB|FAT32|`/recovery`|-|Partição dedicada para a imagem de recuperação do Pop!_OS. Permite "Refresh Install" sem perder dados do usuário em caso de catástrofe.|
|**p3**|Restante|Btrfs|`/` (root)|-|Partição única contendo subvolumes lógicos. Criptografia LUKS é recomendada, mas opcional dependendo do perfil de risco do usuário (note que a criptografia adiciona uma leve sobrecarga de CPU, mas o i5-1035G1 possui instruções AES-NI para aceleração).|

### 3.3 Layout de Subvolumes Btrfs

Dentro da partição `p3` (Btrfs), não montaremos a raiz diretamente. Criaremos subvolumes para separar o sistema operacional dos dados do usuário, facilitando snapshots seletivos.

- **Subvolume `@`:** Montado em `/`. Contém o sistema operacional, bibliotecas e configurações globais.
    
- **Subvolume `@home`:** Montado em `/home`. Contém dados do usuário.
    
    - _Benefício:_ Ao restaurar um snapshot do sistema (`@`) para corrigir uma atualização falha, os arquivos pessoais em `@home` permanecem intocados.
        

---

## 4. Procedimento de Instalação (Execução Passo a Passo)

### 4.1 Preparação da Mídia de Instalação

1. **Download:** Obtenha a ISO **Pop!_OS 24.04 LTS (Intel/AMD)**. _Atenção:_ Não utilize a ISO NVIDIA, pois o ASUS X515JA possui gráficos Intel Iris Plus. Drivers desnecessários apenas poluem o sistema.
    
2. **Verificação:** Valide o checksum SHA256 (`7eb7c...`) para garantir que o arquivo não está corrompido.
    
3. **Gravação:** Utilize a ferramenta **Ventoy** em um pendrive USB. O Ventoy permite copiar a ISO diretamente para o drive sem extração, facilitando a atualização futura da imagem de instalação.
    

### 4.2 Boot e Ambiente Live

1. Insira o pendrive e inicie o notebook pressionando `Esc` (Menu de Boot) ou `F8`.
    
2. Selecione a partição UEFI do pendrive.
    
3. No ambiente Live do COSMIC, conecte-se à internet (Wi-Fi ou Ethernet) para permitir que o instalador baixe pacotes de idioma e atualizações críticas durante a instalação.
    

### 4.3 Execução do Instalador Personalizado

1. Selecione o idioma (Português do Brasil) e layout de teclado.
    
2. Na tela de tipo de instalação, selecione **Personalizado (Avançado)**.
    
3. **Gerenciamento de Partições (GParted/Editor de Partição):**
    
    - Exclua todas as partições existentes (após backup prévio dos dados).
        
    - Crie a partição **EFI** (1024MB, FAT32).
        
    - Crie a partição **Recovery** (4096MB, FAT32).
        
    - Crie a partição **Root** (Restante, Btrfs). Se optar por criptografia, ative o LUKS neste momento e defina a senha.
        
4. **Configuração de Subvolumes (Intervenção via Terminal):**
    
    - _Nota:_ O instalador gráfico do Pop!_OS não cria subvolumes `@` e `@home` automaticamente no modo personalizado. Isso deve ser feito manualmente antes de confirmar a instalação.
        
    - Abra o **COSMIC Terminal** (`Super + T`).
        
    - Identifique a partição Btrfs (ex: `/dev/nvme0n1p3` ou `/dev/mapper/cryptdata` se criptografado).
        
    - Execute os comandos:
        
        Bash
        
        ```
        sudo mount /dev/nvme0n1p3 /mnt
        sudo btrfs subvolume create /mnt/@
        sudo btrfs subvolume create /mnt/@home
        sudo umount /mnt
        ```
        
5. **Finalização no Instalador:**
    
    - Volte à interface gráfica do instalador.
        
    - Clique na partição EFI -> "Usar como Boot/EFI".
        
    - Clique na partição Recovery -> "Usar como Recuperação".
        
    - Clique na partição Btrfs. **Não monte a raiz do volume.** Em vez disso, o instalador (nas versões mais recentes de 24.04) pode permitir selecionar subvolumes ou, caso contrário, instale na raiz e faremos o ajuste no `fstab` posteriormente. _Estratégia mais segura para o instalador padrão:_ Se o instalador não suportar mapeamento de subvolume visualmente, proceda com a instalação padrão Btrfs na raiz e configure os subvolumes pós-instalação, ou utilize o script de pós-instalação da comunidade.
        
    - Prossiga com a instalação.
        

---

## 5. Otimização Pós-Instalação e Ajustes de Kernel

Após o primeiro boot, o sistema estará funcional, mas não otimizado para as limitações de 8GB de RAM e para a arquitetura Ice Lake.

### 5.1 Gerenciamento de Memória: ZRAM (Crítico)

Com apenas 8GB de RAM, o sistema entrará em _swapping_ rapidamente ao abrir múltiplas abas de navegador ou utilizar aplicações Electron (como o próprio COSMIC Store ou Slack). O swap em disco degrada a performance e desgasta o SSD.

A solução é utilizar **ZRAM** (RAM comprimida). O kernel reserva uma porção da RAM para atuar como swap de alta prioridade, comprimindo os dados em tempo real.

1. **Instalação e Configuração:**
    
    - O Pop!_OS 24.04 pode vir com `systemd-zram-generator` instalado. Verifique com `zramctl`.
        
    - Se não estiver ativo, instale: `sudo apt install systemd-zram-generator`.
        
    - Crie/Edite o arquivo `/etc/systemd/zram-generator.conf`:
        
        Ini, TOML
        
        ```
        [zram0]
        zram-size = ram / 2
        compression-algorithm = zstd
        swap-priority = 100
        ```
        
    - _Análise:_ Definimos 50% da RAM (4GB) como ZRAM. O algoritmo `zstd` é superior ao `lz4` em taxa de compressão, essencial para maximizar a capacidade efetiva, e o i5-1035G1 lida bem com a carga extra de CPU.
        

### 5.2 Otimização do Sistema de Arquivos (fstab e compressão)

Para ativar a compressão transparente no SSD e prolongar sua vida útil:

1. Edite o arquivo `/etc/fstab`: `sudo nano /etc/fstab`.
    
2. Nas linhas referentes à montagem Btrfs (`/` e `/home`), adicione as opções: `compress=zstd:1,noatime,space_cache=v2`.
    
    - `compress=zstd:1`: Menor impacto na CPU, boa compressão.
        
    - `noatime`: Evita escritas no disco apenas para ler arquivos.
        
3. **Remoção de Swap em Disco:** Se o instalador criou uma partição swap ou swapfile, remova-a do `fstab` para forçar o uso exclusivo do ZRAM. Swap em disco em 2026 com 8GB de RAM é a principal causa de lentidão sistêmica (travamentos de "IO Wait").
    

### 5.3 Implementação de Snapshots (Timeshift)

1. Instale o Timeshift: `sudo apt install timeshift`.
    
2. Execute o assistente e selecione **BTRFS**.
    
3. Configure a periodicidade:
    
    - **Boot:** Manter 3 (Proteção contra updates que quebram o boot).
        
    - **Diário:** Manter 5.
        
4. Instale o hook para o gerenciador de pacotes: `sudo apt install timeshift-autosnap-apt`. Isso cria um snapshot automaticamente antes de qualquer operação `apt upgrade`.
    

---

## 6. Otimização de Hardware Específico (ASUS X515JA)

### 6.1 Gráficos Intel Iris Plus e Wayland

O ambiente COSMIC utiliza Wayland. A GPU Intel Iris Plus (G1) tem bom suporte, mas configurações de _scaling_ incorretas podem causar borrões.

1. **Configuração de Display:**
    
    - No ASUS X515JA (tela 15.6" 1080p), evite o escalonamento fracionado (125%). O Wayland suporta, mas aplicações legadas (XWayland) ficarão borradas. Mantenha 100% e aumente o tamanho da fonte nas configurações de acessibilidade se necessário.
        
2. **Aceleração de Vídeo:**
    
    - Instale os drivers de mídia não-livres para garantir que vídeos no navegador usem a GPU e não a CPU:
        
        Bash
        
        ```
        sudo apt install intel-media-driver libva-utils
        ```
        
    - Verifique o funcionamento com `vainfo`.
        

### 6.2 Gerenciamento de Energia e Bateria

A ASUS não expõe limites de carga de bateria (Battery Thresholds) de forma padrão para o kernel Linux mainline, e o `system76-power` (padrão do Pop!_OS) foca em hardware System76.

1. **Conflito de Gestores:** Não instale o **TLP** simultaneamente com o `system76-power`. Eles conflitam no gerenciamento de frequências da CPU e suspensão PCIe/USB. Mantenha o `system76-power` para integração com o menu do COSMIC.
    
2. **Controle de Carga (Workaround ASUS):**
    
    - Para limitar a carga a 80% (preservação de bateria), verifique se o módulo `asus_wmi` está carregado (`lsmod | grep asus`).
        
    - Se disponível, o limite pode ser definido via sysfs manualmente (adicione ao `/etc/rc.local` para persistência):
        
        Bash
        
        ```
        echo 80 > /sys/class/power_supply/BAT0/charge_control_end_threshold
        ```
        
    - Se o arquivo não existir, o firmware do X515JA não suporta esta função via software no Linux, exigindo o uso do recurso "ASUS Battery Health Charging" via Windows (configuração persistente no EC) ou aceitação do comportamento padrão.
        

### 6.3 Áudio (PipeWire e Intel SOF)

O processador Ice Lake usa a tecnologia Intel Smart Sound (SOF). Se o áudio não funcionar (Dummy Output) ou o microfone falhar :

1. Verifique erros no `dmesg | grep sof`.
    
2. Se houver falha de firmware, reinicie o subsistema de áudio do usuário:
    
    Bash
    
    ```
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
    
3. Em casos persistentes, force o driver legado criando o arquivo `/etc/modprobe.d/alsa-base.conf`:
    
    ```
    options snd-hda-intel dmic_detect=0
    ```
    
    _Isso desativa o microfone digital interno em favor da estabilidade da saída de áudio, caso o driver SOF esteja quebrado no kernel 6.17._
    

---

## 7. Manutenção e Ciclo de Vida

### 7.1 Política de Atualizações

O Pop!_OS 24.04 é uma versão LTS, mas o ambiente COSMIC é "rolling" em termos de funcionalidades.

- **Comando de Atualização:** Utilize sempre o terminal ou a COSMIC Store.
    
    Bash
    
    ```
    sudo apt update && sudo apt full-upgrade
    sudo flatpak update
    ```
    
    _Nota:_ O `full-upgrade` é preferível ao `upgrade` pois lida melhor com mudanças de dependências de kernel e drivers gráficos.
    

### 7.2 Monitoramento de Recursos

Com 8GB de RAM, o usuário deve monitorar o uso de ZRAM. Adicione o applet de monitoramento de sistema ao painel do COSMIC. Se o uso de ZRAM frequentemente atingir 100%, considere o upgrade físico para 16GB de RAM, pois nenhuma otimização de software substitui a falta física de memória em cargas de trabalho modernas.

---

## 8. Conclusão Técnica

A implementação detalhada neste Procedimento Operacional Padrão transforma o **ASUS VivoBook X515JA** em uma plataforma Linux de alto desempenho. Ao contornar as limitações do controlador VMD da Intel, adotar o sistema de arquivos Btrfs com compressão e mitigar a escassez de RAM com ZRAM, o usuário obtém um sistema **Pop!_OS 24.04** que é não apenas funcional, mas resiliente e ágil.

Esta configuração alinha-se com as melhores práticas de DevOps e administração de sistemas de 2026, priorizando a integridade dos dados (Snapshots), a eficiência de recursos (ZRAM/zstd) e a estabilidade a longo prazo (LTS + Firmware Management).

---

**Fim do Relatório Técnico**
# Relatório Técnico de Implementação e Otimização Avançada do Pop!_OS 24.04 LTS (COSMIC) na Estação de Trabalho ASUS VivoBook X515JA

## 1. Introdução e Análise Arquitetural

### 1.1 Escopo e Objetivo do Relatório

O presente documento técnico constitui uma análise exaustiva e um Procedimento Operacional Padrão (POP) detalhado para a implementação do sistema operacional Pop!_OS 24.04 LTS, equipado com o ambiente de desktop COSMIC, na plataforma de hardware ASUS VivoBook X515JA. Este relatório foi elaborado para atender às demandas de um ambiente de computação de alto desempenho, segurança e estabilidade, considerando o cenário tecnológico vigente em fevereiro de 2026. A migração de sistemas operacionais em hardware proprietário moderno exige uma compreensão profunda das interações entre o firmware (UEFI), o kernel Linux e os subsistemas de hardware específicos, como controladores de armazenamento Intel VMD e codecs de áudio Realtek, que frequentemente apresentam desafios de compatibilidade.

A escolha do Pop!_OS 24.04 LTS justifica-se pela sua arquitetura robusta baseada no Ubuntu 24.04 LTS, mas com diferenciais críticos implementados pela System76, notadamente o novo ambiente de desktop COSMIC escrito em Rust. Esta mudança arquitetural promete maior eficiência no gerenciamento de memória e estabilidade gráfica, fatores cruciais para o hardware do ASUS X515JA, que opera com recursos gráficos integrados e limitações térmicas inerentes ao formato ultrabook.

### 1.2 Análise Técnica do Hardware: ASUS VivoBook X515JA

Para garantir uma instalação bem-sucedida e otimizada, é imperativo dissecar a arquitetura do equipamento alvo. O ASUS VivoBook X515JA, identificado internamente como `X515JA`, apresenta uma configuração de hardware baseada na microarquitetura Intel "Ice Lake" de 10nm. A compreensão de cada subsistema permite antecipar gargalos e aplicar correções preventivas durante o processo de instalação.

#### 1.2.1 Unidade Central de Processamento: Intel Core i5-1035G1

O processador i5-1035G1 é uma CPU quad-core (8 threads) operando com uma frequência base de 1.00 GHz e turbo de até 3.60 GHz. Diferente das gerações anteriores (Skylake/Comet Lake), a arquitetura Ice Lake introduz o conjunto de instruções AVX-512 e uma nova topologia de cache.

- **Implicação para Linux:** O suporte ao Ice Lake no kernel Linux (versão 6.8 ou superior incluída no Pop!_OS 24.04) é maduro. No entanto, o gerenciamento de estados de energia (C-States) e a escala de frequência exigem atenção especial. O driver `intel_pstate` é o padrão para esta geração, mas a interação com o firmware ACPI da ASUS pode resultar em limitações de performance quando operando em bateria se não houver a configuração correta dos governadores de CPU.
    
- **Segurança:** A presença de instruções AES-NI nativas garante que a criptografia de disco completo (LUKS) tenha impacto negligenciável na performance do sistema, permitindo segurança de dados sem degradação da experiência do usuário.
    

#### 1.2.2 Subsistema Gráfico: Intel UHD Graphics G1

A GPU integrada (iGPU) Gen11 representa um salto significativo em relação às UHD 620 anteriores, mas ainda é uma solução de entrada.

- **Arquitetura de Driver:** No Linux, esta GPU é gerenciada pelo módulo de kernel `i915` e pelos drivers de espaço de usuário Mesa (Gallium3D Iris).
    
- **Desafio do Wayland:** O ambiente COSMIC opera nativamente sobre o protocolo Wayland. A arquitetura Gen11 possui excelente suporte ao Wayland, eliminando problemas de "screen tearing" (rasgo de tela) comuns no X11. Contudo, a aceleração de hardware para decodificação de vídeo (VA-API) em navegadores e players de mídia exige a configuração explícita das bibliotecas `intel-media-driver` (iHD), uma vez que o driver legado `i965` não suporta adequadamente os recursos de codificação/decodificação da arquitetura Ice Lake.
    
- **Limitação Física de Saída de Vídeo:** Uma restrição crítica do chassi X515JA é a implementação da porta HDMI na versão 1.4b. Esta interface possui uma largura de banda máxima teórica de 10.2 Gbps. Para usuários que pretendem utilizar monitores ultrawide (ex: 3440 x 1440), esta largura de banda é insuficiente para manter uma taxa de atualização de 60Hz sem compressão de cor (chroma subsampling), resultando frequentemente em falhas de negociação de sinal no Linux ou limitação para 30Hz/50Hz.
    

#### 1.2.3 Controlador de Armazenamento: Intel Volume Management Device (VMD)

Este é o ponto singular de maior complexidade na instalação de sistemas Linux em laptops ASUS modernos. O X515JA utiliza a tecnologia Intel VMD para gerenciar o armazenamento NVMe.

- **Mecanismo:** O VMD atua como um controlador de domínio raiz integrado à CPU, que agrega e gerencia as lanes PCIe conectadas aos dispositivos de armazenamento. Isso permite recursos como hot-plug e gerenciamento de LED em servidores, mas em laptops de consumo, é frequentemente usado para habilitar o modo Intel RST (Rapid Storage Technology).
    
- **Conflito:** Por padrão, o BIOS configura o controlador SATA/NVMe no modo "RAID" ou "Intel RST with Optane", ocultando o dispositivo NVMe físico atrás de uma camada lógica que o instalador padrão do Linux muitas vezes não consegue transpor sem drivers específicos ou parâmetros de kernel complexos. A solução definitiva e mais estável é a reconfiguração do firmware para o modo AHCI, expondo o dispositivo diretamente ao barramento PCIe.
    

#### 1.2.4 Subsistema de Áudio

O ASUS X515JA utiliza um codec de áudio de alta definição (HDA), tipicamente da Realtek.

- **Problema Crônico:** Existe um problema documentado na interação entre o driver ALSA (`snd_hda_intel`) e a implementação ACPI da ASUS, onde os amplificadores internos dos alto-falantes não são inicializados corretamente (os "verbs" HDA não são enviados no boot), resultando em volume extremamente baixo ou nulo, embora o sistema detecte o dispositivo e a saída para fones de ouvido funcione normalmente. A correção exige a injeção manual de parâmetros de modelo no módulo do kernel.
    

### 1.3 Arquitetura do Pop!_OS 24.04 LTS e COSMIC

O Pop!_OS 24.04 marca uma transição histórica com a introdução do ambiente de desktop COSMIC (Computer Operating System Main Interface Components), desenvolvido do zero em Rust.

- **Rust e Segurança de Memória:** A utilização de Rust elimina classes inteiras de vulnerabilidades de segurança relacionadas à memória (buffer overflows, use-after-free), proporcionando uma estabilidade superior ao antigo GNOME Shell (escrito em C e JavaScript).
    
- **Compositor Wayland:** O `cosmic-comp` é um compositor Wayland moderno. Para o usuário do X515JA, isso significa suporte a gestos multitoque no touchpad (precisão 1:1), melhor gerenciamento de energia da GPU e isolamento de aplicações.
    
- **Gerenciamento de Janelas Tiling:** O COSMIC integra um gerenciador de janelas lado a lado (tiling window manager) automático, otimizando o uso do espaço de tela limitado (15.6 polegadas) do notebook, permitindo fluxos de trabalho de alta produtividade sem a necessidade de arrastar janelas manualmente.
    

---

## 2. Preparação do Ambiente de Firmware (BIOS/UEFI)

A etapa de pré-instalação é crítica. A maioria das falhas de instalação em hardware ASUS decorre de configurações incorretas no firmware UEFI. O procedimento a seguir detalha a reconfiguração necessária para transformar o X515JA de um dispositivo "Windows-centric" para uma plataforma Linux nativa.

### 2.1 Análise de Risco e Backup de Firmware

Antes de alterar configurações de baixo nível, recomenda-se verificar a versão atual da BIOS. Versões desatualizadas podem conter bugs na tabela ACPI que afetam o gerenciamento de energia no Linux.

- **Verificação:** Acesse o site de suporte da ASUS para o modelo X515JA e verifique se há atualizações de BIOS. Se houver, atualize via ferramenta EZ Flash na própria BIOS antes de prosseguir. A atualização de BIOS pode resetar configurações, portanto deve ser feita _antes_ da configuração para Linux.
    

### 2.2 POP - Configuração do Firmware UEFI

Este Procedimento Operacional Padrão deve ser seguido rigorosamente.

|**Parâmetro**|**Configuração Alvo**|**Justificativa Técnica**|
|---|---|---|
|**Secure Boot**|Disabled|O Pop!_OS não suporta Secure Boot por padrão devido à complexidade de assinar módulos de kernel customizados e o driver NVIDIA (se aplicável, embora o X515JA use Intel). Desativar é mandatório para carregar o kernel.|
|**VMD Controller**|Disabled|O driver `vmd` no Linux pode introduzir latência ou falha de detecção. Desativar o VMD expõe o NVMe diretamente, permitindo que o kernel gerencie o disco nativamente e utilize recursos como TRIM e agendamento NVMe corretamente.|
|**SATA Mode**|AHCI|Necessário para compatibilidade total com o subsistema SCSI/SATA do Linux e ferramentas de diagnóstico de disco (SMART).|
|**Fast Boot**|Disabled|Garante a inicialização completa do hardware e o carregamento correto de dispositivos USB no boot. Impede hibernações parciais do Windows que travam o disco em modo "read-only".|

**Passo a Passo Detalhado:**

1. **Acesso ao Setup:** Com o notebook desligado, pressione o botão Power e imediatamente comece a pressionar a tecla `F2` repetidamente. Isso deve carregar o utilitário de BIOS.
    
2. **Modo Avançado:** Se a interface for a simplificada (EZ Mode), pressione `F7` para entrar no Advanced Mode.
    
3. **Desativação do VMD (Crítico):**
    
    - Navegue até a aba **Advanced**.
        
    - Localize o menu **VMD setup menu**. Entre nele.
        
    - Altere **Enable VMD controller** para **Disabled**.
        
    - _Nota:_ Se esta opção não estiver visível, use o comando de desbloqueio oculto: Pressione `Ctrl` + `S` na aba Main ou Advanced. Isso é um recurso técnico não documentado em manuais de usuário, mas comum em firmwares ASUS/Acer para revelar opções SATA ocultas.
        
    - Confirme qualquer aviso sobre perda de dados (irrelevante pois o disco será formatado).
        
4. **Configuração de Boot Seguro:**
    
    - Navegue até a aba **Security**.
        
    - Selecione **Secure Boot**.
        
    - Altere **Secure Boot Control** para **Disabled**.
        
    - Se a opção estiver inativa (cinza), pode ser necessário definir uma **Administrator Password** na aba Security, reiniciar, voltar à BIOS, desativar o Secure Boot e depois remover a senha (deixando-a em branco). Alternativamente, entre em **Key Management** e selecione **Clear Secure Boot Keys**.
        
5. **Finalização:** Pressione `F10` para salvar e sair.
    

---

## 3. Planejamento de Armazenamento e Particionamento

O Pop!_OS oferece opções avançadas de particionamento. A escolha correta impacta a performance (I/O), a capacidade de recuperação (snapshots) e a segurança (criptografia).

### 3.1 Estratégia de Sistema de Arquivos: Ext4 vs. Btrfs

Para o Pop!_OS 24.04, a System76 mantém o **Ext4** como padrão devido à sua estabilidade comprovada. No entanto, para usuários avançados ou desenvolvedores, o **Btrfs** oferece vantagens significativas:

- **Snapshots Atômicos:** Com Btrfs e a ferramenta Timeshift, é possível criar pontos de restauração instantâneos antes de atualizações de sistema. Se uma atualização quebrar o ambiente, o rollback é imediato.
    
- **Compressão Transparente:** A ativação de compressão Zstd (`compress=zstd:1`) no Btrfs pode economizar espaço em disco e aumentar a performance de leitura em SSDs, pois menos dados físicos são lidos para carregar a mesma quantidade de informação lógica.
    

**Recomendação:** Para este guia, focaremos na instalação padrão criptografada (Ext4 sobre LVM sobre LUKS) pela sua robustez e simplicidade de manutenção, mas com notas sobre a implementação Btrfs para usuários que priorizem snapshots.

### 3.2 Criptografia de Disco Completo (LUKS)

A segurança de dados em notebooks é mandatória. O X515JA, sendo um dispositivo móvel, está sujeito a roubo ou perda.

- **Implementação:** O Pop!_OS utiliza LUKS (Linux Unified Key Setup) versão 2.
    
- **Performance:** O processador i5-1035G1 possui aceleração de hardware AES-NI. Testes indicam que a penalidade de performance de I/O sequencial com criptografia AES-XTS-PLAIN64 é inferior a 3-5%, imperceptível no uso diário, enquanto a latência de acesso aleatório (IOPS) permanece praticamente inalterada. Portanto, a criptografia deve ser habilitada por padrão.
    

### 3.3 Esquema de Particionamento Proposto

|**Partição**|**Ponto de Montagem**|**Tamanho**|**Tipo**|**Descrição**|
|---|---|---|---|---|
|**EFI System**|`/boot/efi`|1024 MB|FAT32|Armazena o bootloader (systemd-boot) e kernels. Aumentado para 1GB para permitir múltiplos kernels/ISOs de recuperação.|
|**Recovery**|`/recovery`|4096 MB|FAT32|Partição de recuperação exclusiva do Pop!_OS. Permite restaurar o OS sem mídia USB externa.|
|**Root**|`/`|Restante|Ext4 (LUKS)|Contém o sistema e dados do usuário. Encapuslado em LVM cifrado.|
|**Swap**|``|4096 MB|SWAP|Opcional se usar ZRAM, mas recomendado como fallback e para suportar hibernação (suspend-to-disk).|

---

## 4. POP - Instalação do Sistema Operacional

Este procedimento cobre a instalação limpa ("Clean Install") que é o método mais seguro e performático, eliminando resquícios do Windows e partições OEM desnecessárias.

### 4.1 Criação da Mídia de Instalação

1. Baixe a ISO do Pop!_OS 24.04 LTS (versão Intel/AMD) do site oficial da System76.
    
2. Utilize software como **BalenaEtcher** ou **Ventoy** para gravar a ISO em um pendrive de no mínimo 8GB. O Ventoy é recomendado pois permite apenas copiar a ISO para o drive sem formatação repetitiva.
    
3. Valide o checksum SHA256 da ISO baixada para garantir integridade.
    

### 4.2 Execução do Instalador

1. Insira o pendrive no X515JA e ligue pressionando `Esc` ou `F8` para abrir o Boot Menu. Selecione o pendrive (UEFI).
    
2. No menu de boot do Pop!_OS, selecione "Try or Install Pop!_OS".
    
3. Após o carregamento do ambiente COSMIC, inicie o instalador.
    
4. **Seleção de Idioma:** Português (Brasil).
    
5. **Layout de Teclado:** Português (Brasil) -> Default. Teste as teclas `/?` (que no X515JA ficam na tecla Q ou W com AltGr, ou numa tecla dedicada próxima ao Shift direito, dependendo da variante regional do teclado ABNT2).
    
6. **Gerenciamento de Disco:**
    
    - Selecione **Clean Install** (Instalação Limpa).
        
    - Selecione o drive NVMe (ex: `KINGSTON OM8PCP3512F` ou similar).
        
    - **Criptografia:** Clique no botão **Encrypt Drive**.
        
    - Defina uma senha forte. **Atenção:** Se esta senha for perdida, os dados serão matematicamente irrecuperáveis.
        
7. **Criação de Usuário:** Defina o nome completo e nome de usuário. O Pop!_OS não pede senha de root separada; o usuário criado terá privilégios `sudo`.
    
8. **Instalação:** O processo iniciará. O instalador irá particionar, formatar, copiar arquivos e configurar o initramfs. Devido à velocidade do NVMe do X515JA, isso deve levar entre 5 a 10 minutos.
    

### 4.3 Pós-Instalação Imediata

Após a conclusão, reinicie o computador. Remova o pendrive quando solicitado.

1. Na tela de boot, insira a senha de descriptografia do disco (LUKS).
    
2. Faça login no ambiente COSMIC.
    
3. Conecte-se à rede Wi-Fi. O módulo Intel AX201 deve ser reconhecido automaticamente.
    
4. **Atualização Inicial do Sistema:** Abra o terminal (Super + T) e execute:
    
    Bash
    
    ```
    sudo apt update
    sudo apt full-upgrade -y
    flatpak update
    ```
    
    Reinicie o sistema se houver atualização de kernel ou firmware (`linux-firmware`).
    

---

## 5. Otimização Avançada de Hardware e Kernel

Esta seção diferencia uma instalação básica de uma configuração profissional otimizada. Abordaremos correções específicas para o X515JA.

### 5.1 Correção do Subsistema de Áudio (ALSA/HDA)

Um problema recorrente no ASUS X515JA é o volume excessivamente baixo ou a ausência de som nos alto-falantes internos, causado pela inicialização incorreta dos pinos do amplificador pelo driver genérico.

**Diagnóstico e Solução:**

O driver `snd_hda_intel` precisa ser forçado a usar um "quirk" (correção específica) para a topologia de áudio da ASUS.

1. Verifique o modelo de áudio carregado:
    
    Bash
    
    ```
    cat /sys/module/snd_hda_intel/parameters/model
    ```
    
    Se retornar `(null)`, o driver está operando em modo genérico.
    
2. Crie/Edite o arquivo de configuração do módulo ALSA:
    
    Bash
    
    ```
    sudo nano /etc/modprobe.d/alsa-base.conf
    ```
    
3. Adicione a seguinte linha ao final do arquivo:
    
    Properties
    
    ```
    options snd-hda-intel model=asus-zenbook
    ```
    
    _Análise Técnica:_ A opção `model=asus-zenbook` instrui o driver a aplicar uma sequência de inicialização de verbos HDA compatível com a maioria dos ultrabooks ASUS modernos, ativando corretamente o ganho do amplificador I2S/HDA. Se `asus-zenbook` não resolver após reinicialização, tente alternativamente `model=alc294-lenovo` ou `model=asus-laptop`, pois os chips Realtek ALC256/ALC294 são compartilhados entre fabricantes.
    
4. Reinicie o sistema. Verifique o controle de volume e teste o som.
    

### 5.2 Otimização Gráfica e Aceleração de Vídeo (VA-API)

O processador i5-1035G1 (Ice Lake) possui uma unidade de decodificação de vídeo capaz (Quick Sync Video), mas o Linux nem sempre a utiliza por padrão em navegadores, delegando a tarefa à CPU. Isso causa alto consumo de bateria e aquecimento ao assistir YouTube/Twitch/Netflix.

**Implementação do Driver Intel Media (iHD):** O driver legado `i965` não é otimizado para Gen11+. Devemos garantir o uso do `intel-media-driver`.

1. Instale os drivers e utilitários:
    
    Bash
    
    ```
    sudo apt install intel-media-driver libva-utils
    ```
    
2. Verifique a configuração do VA-API:
    
    Execute o comando `vainfo` no terminal.
    
    A saída esperada deve conter:
    
    vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics...
    
    VAProfileH264Main... VAEntrypointVLD
    
    VAProfileVP9Profile2... VAEntrypointVLD
    
    Se ocorrer erro ou carregar o driver errado, force via variável de ambiente global. Edite `/etc/environment`:
    
    Bash
    
    ```
    LIBVA_DRIVER_NAME=iHD
    ```
    
3. **Configuração do Firefox/Navegadores:**
    
    O Pop!_OS empacota o Firefox. Para garantir que ele use VA-API no Wayland:
    
    - Digite `about:support` na barra de endereço.
        
    - Verifique a linha **Compositing**: deve ser "WebRender".
        
    - Verifique a linha **Window Protocol**: deve ser "Wayland".
        
    - Se a aceleração de vídeo não estiver ativa, instale a extensão **Enhanced-h264ify** e bloqueie o codec AV1. O Ice Lake _não_ possui decodificação AV1 por hardware completa e eficiente como as gerações mais novas (Xe/Arc). Forçar vídeos para VP9 ou H.264 garantirá que a GPU faça o trabalho pesado, economizando bateria.
        

### 5.3 Gerenciamento de Memória: Otimização ZRAM

O X515JA com 8GB de RAM beneficia-se enormemente da tecnologia ZRAM (swap comprimido na RAM). O Pop!_OS habilita isso por padrão via pacote `pop-default-settings`, mas a otimização pode ser refinada.

**Análise ZRAM vs Disco:** Em vez de mover páginas de memória inativas para o SSD (lento e desgastante), o kernel as comprime e mantém na RAM. O algoritmo de compressão padrão costuma ser `lzo` ou `zstd`. O `zstd` oferece melhor taxa de compressão com custo de CPU marginalmente maior, ideal para CPUs modernas como o i5 Ice Lake.

**Verificação e Ajuste:**

1. Verifique o status: `zramctl`.
    
2. Confirme se o algoritmo é `zstd`. Se for `lzo`, recomenda-se alterar.
    
3. Ajuste de **Swappiness**: Para ZRAM, ao contrário do swap em disco, queremos que o sistema use o swap _mais_ agressivamente para maximizar a RAM livre para caches de disco e aplicações ativas.
    
    Verifique o valor atual: `cat /proc/sys/vm/swappiness`.
    
    O padrão do Pop!_OS (geralmente 60 ou 180 em builds recentes com systemd-zram-generator) é adequado. Se notar lentidão ao alternar janelas com muitas abas abertas, aumente o valor para encorajar a compressão proativa:
    
    Bash
    
    ```
    echo "vm.swappiness = 180" | sudo tee /etc/sysctl.d/99-zram-optimizations.conf
    ```
    
    _Nota:_ No kernel Linux moderno, o valor máximo pode ir até 200 para ZRAM, indicando preferência extrema por swap (compressão) em vez de descartar caches de arquivo.
    

### 5.4 Gerenciamento de Energia: CPU Governor

O driver `intel_pstate` é o mais sofisticado para processadores Intel Core. Ele opera em conjunto com o HWP (Hardware P-States) da CPU.

**Configuração Recomendada:**

Não altere para `acpi-cpufreq`. Mantenha `intel_pstate` no modo **active**.

Utilize a ferramenta de gerenciamento de energia do sistema (acessível no menu superior direito do COSMIC) para alternar perfis:

- **Battery Life:** Prioriza estados de repouso (C-States profundos) e limita o clock máximo.
    
- **Balanced:** Recomendado para uso geral.
    
- **High Performance:** Mantém clocks base mais altos, ideal para compilação ou renderização conectada à tomada. A System76 desenvolveu o daemon `system76-power` que gerencia perfis térmicos e de frequência melhor que o TLP padrão em hardware suportado. Mantenha o `system76-power` e evite instalar o TLP simultaneamente para evitar conflitos de governadores.
    

---

## 6. Ambiente de Desktop COSMIC e Ergonomia

### 6.1 Configuração de Monitores Externos (Desafio HDMI 1.4)

Como identificado na análise de hardware, a porta HDMI 1.4 do X515JA é um gargalo para monitores ultrawide (3440 x 1440).

**Problema:** A conexão de um monitor ultrawide pode resultar em tela preta ou fallback para 1920x1080.

**Solução no COSMIC (Wayland):**

1. Conecte o monitor.
    
2. Acesse **Configurações -> Telas (Displays)**.
    
3. Tente selecionar a resolução 3440 x 1440. Se a taxa de atualização de 60Hz não estiver disponível ou causar instabilidade (tela piscando), reduza manualmente para **50Hz** ou **30Hz**. A largura de banda em 50Hz (aprox. 7.5 Gbps) está dentro do limite seguro do HDMI 1.4, enquanto 60Hz (aprox. 9 Gbps) está no limiar de falha dependendo da qualidade do cabo e overhead do driver.
    
4. **HiDPI e Escalonamento Misto:** O COSMIC lida excepcionalmente bem com densidades de pixel diferentes. Configure a tela do laptop (15.6" FHD) para 125% de escala e o monitor externo para 100%. O Wayland renderizará cada janela na densidade correta sem o "borrão" característico do X11.
    

### 6.2 Customização de Produtividade

- **Tiling:** Ative o modo Tiling (ícone de janelas na barra superior). Aprenda os atalhos: `Super + Enter` para modo de ajuste, `Super + Setas` para navegar entre janelas. O tiling automático do COSMIC elimina a necessidade de gerenciamento manual de janelas, crucial em telas de laptop.
    
- **Docks e Painéis:** O COSMIC permite configurar o dock para ocultação inteligente, maximizando a área vertical útil para código e leitura, uma vantagem ergonômica significativa em telas 16:9 de 15 polegadas.
    

---

## 7. Procedimentos de Manutenção e Recuperação

A estabilidade a longo prazo depende de práticas de manutenção consistentes.

### 7.1 Atualizações de Sistema (Automáticas vs Manuais)

O Pop!_OS não força atualizações disruptivas (como o Windows), mas atualizações de segurança são vitais.

- **Recomendação:** Configure atualizações automáticas de firmware e aplicativos Flatpak nas configurações da Pop Shop (COSMIC Store). Mantenha atualizações de sistema (kernel/drivers) para execução manual semanal via terminal para monitorar possíveis erros:
    
    Bash
    
    ```
    sudo apt update && sudo apt full-upgrade
    ```
    

### 7.2 Plano de Backup

Mesmo com um sistema estável, falhas de hardware ocorrem.

- **Dados do Usuário:** Utilize a ferramenta **Pika Backup** (interface para o BorgBackup) disponível na loja. Configure backups incrementais da pasta `/home` para um drive externo ou NAS. A deduplicação do Borg economiza espaço drasticamente.
    
- **Imagem de Recuperação:** Lembre-se que o Pop!_OS criou uma partição de recuperação (`/recovery`). Se o sistema falhar ao iniciar, segure a barra de espaço ou `Esc` durante o boot para acessar o menu do systemd-boot e selecione **Pop!_OS Recovery**. Isso iniciará um ambiente live a partir do disco interno, permitindo reparar o sistema principal (opção "Refresh Install") sem formatar a pasta `/home`.
    

---

## 8. Tabela Resumo de Diagnóstico e Resolução (Troubleshooting Matrix)

Esta tabela condensa o conhecimento técnico para resolução rápida de problemas pós-instalação no X515JA.

|**Sintoma**|**Causa Provável**|**Ação Corretiva / Comando**|
|---|---|---|
|**Instalador não detecta SSD**|VMD/RAID ativo na BIOS|BIOS -> Advanced -> VMD Setup Menu -> Disabled. Definir SATA como AHCI.|
|**Boot falha após instalação**|Secure Boot ativo|BIOS -> Security -> Secure Boot Control -> Disabled.|
|**Sem áudio (Alto-falantes)**|Driver ALSA genérico|Adicionar `options snd-hda-intel model=asus-zenbook` em `/etc/modprobe.d/alsa-base.conf`.|
|**Vídeo travando/alto uso CPU**|Falta de driver VA-API|Instalar `intel-media-driver`. Verificar `vainfo`. Forçar `LIBVA_DRIVER_NAME=iHD`.|
|**Monitor Ultrawide instável**|Limite de banda HDMI 1.4|Reduzir refresh rate para 50Hz ou 30Hz nas configurações de tela do COSMIC.|
|**Sistema lento com muita RAM usada**|Swap em disco lento|Verificar ZRAM: `zramctl`. Aumentar `vm.swappiness` para 180.|
|**Wi-Fi instável**|Power saving agressivo|Desativar power save no NetworkManager: `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf` (mudar valor para 2).|

## 9. Conclusão

A implementação do Pop!_OS 24.04 LTS no ASUS VivoBook X515JA representa uma modernização significativa da plataforma, estendendo sua vida útil e performance através de um kernel Linux eficiente e um ambiente de desktop leve (COSMIC Rust). Embora o hardware apresente desafios específicos — nomeadamente o controlador VMD e o subsistema de áudio HDA — as soluções técnicas detalhadas neste relatório mitigam completamente esses obstáculos. Seguindo este Procedimento Operacional Padrão, o resultado será uma estação de trabalho robusta, segura (criptografada) e otimizada para desenvolvimento e produtividade em 2026.
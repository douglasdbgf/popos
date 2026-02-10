# Relatório Técnico de Implementação Estratégica: Pop!_OS 24.04 LTS em Hardware ASUS VivoBook X515JA com Foco em Fluxos de Trabalho de Alta Resolução

O ecossistema de computação pessoal em 2026 é definido pela convergência entre estabilidade de longo prazo e inovação em interfaces de usuário. A transição para o Pop!_OS 24.04 LTS em um dispositivo ASUSTeK VivoBook X515JA representa não apenas uma atualização de software, mas uma reestruturação fundamental da interação homem-máquina através do ambiente de desktop COSMIC, construído inteiramente na linguagem Rust. Este relatório detalha as nuances técnicas, os desafios de firmware e as otimizações necessárias para extrair o máximo desempenho da microarquitetura Intel Ice Lake e da saída de vídeo para monitores Ultrawide de alta densidade de pixels.

## Análise de Hardware e Microarquitetura do Sistema

O ASUS VivoBook X515JA é construído sobre a plataforma Intel de 10ª geração, utilizando o processador Core i5-1035G1. Este chip, baseado na arquitetura Sunny Cove de 10nm, introduziu melhorias significativas no IPC (instruções por ciclo) e suporte nativo para instruções AVX-512, que são fundamentais para o desempenho de aplicações modernas no Linux. A integração da GPU Intel Iris Plus Graphics G1 oferece uma base sólida para a renderização do ambiente COSMIC, que utiliza o protocolo Wayland de forma nativa e aproveita a aceleração por hardware para a composição de janelas.

A memória DDR4 de 8,0 GiB, embora atenda aos requisitos recomendados, exige um gerenciamento eficiente de memória virtual (swap). No Pop!_OS 24.04 LTS, o sistema utiliza por padrão configurações de swap que podem ser otimizadas para evitar o desgaste excessivo do SSD NVMe de 256,1 GiB. O armazenamento NVMe, embora rápido, apresenta um desafio inicial devido à tecnologia Intel VMD (Volume Management Device), que frequentemente oculta o disco de instaladores Linux padrão, exigindo uma reconfiguração profunda ao nível de firmware.

### Especificações Técnicas e Parâmetros de Compatibilidade

|**Componente**|**Detalhe Técnico**|**Implicação para Pop!_OS 24.04**|
|---|---|---|
|Processador|Intel Core i5-1035G1 (4C/8T)|Compatível com Kernel 6.17.9; suporte a estados de energia profundos.|
|Gráficos|Intel Iris Plus G1|Suporte nativo a Wayland e Vulkan 1.3 via Mesa 25.1.5.|
|Memória|8,0 GiB DDR4|Recomendado uso de zRAM ou Swapfile criptografado para evitar OOM.|
|Armazenamento|256,1 GiB NVMe|Exige AHCI mode; desativação do VMD é obrigatória para visibilidade.|
|Rede Sem Fio|Intel Wireless-AC 9560|Exige firmware `iwlwifi` atualizado; atenção ao Bluetooth em kernel 6.x.|
|Monitor Externo|LG Ultrawide 3440x1440p|Gerenciamento via Wayland; scaling fracionário suportado nativamente.|

A análise da capacidade térmica do X515JA indica que a dissipação de calor em cargas de trabalho sustentadas pode levar ao throttling. O Pop!_OS mitiga isso através do `system76-power`, um utilitário de gerenciamento de energia que permite alternar entre perfis de "Economia de Energia", "Balanceado" e "Alta Performance" diretamente da barra superior. Para o processador i5-1035G1, o perfil balanceado oferece a melhor curva de eficiência, mantendo frequências de turbo boost sem atingir o limite térmico de $100^\circ C$ rapidamente.

## A Revolução do Ambiente de Desktop COSMIC em Rust

A maior mudança no Pop!_OS 24.04 LTS é a introdução do COSMIC (Computer Operating System Mainline Interface Components). Ao contrário das versões anteriores baseadas no GNOME, o COSMIC é uma implementação do zero usando Rust, o que garante segurança de memória e alto desempenho multithreaded. Para um sistema com 8GB de RAM, a redução da pegada de memória do ambiente de desktop é vital. O Rust elimina classes inteiras de bugs, como estouro de buffer e ponteiros nulos, resultando em um ambiente que raramente trava ou vaza memória.

O COSMIC Epoch 1 introduz aplicativos nativos como COSMIC Files, COSMIC Terminal e COSMIC Store, que substituem as contrapartes do GNOME por alternativas mais leves e integradas ao workflow de tiling (ajuste automático de janelas). A capacidade de empilhar janelas (stacking) e criar layouts personalizados permite que o usuário aproveite a vasta área de trabalho de um monitor Ultrawide de 34 polegadas de forma muito mais eficiente do que no Windows ou no macOS.

### Inovações do COSMIC e Ciclo de Desenvolvimento

|**Recurso**|**Descrição**|**Status no Pop!_OS 24.04**|
|---|---|---|
|Renderizador Vulkan|Uso de Vulkan para composição de janelas e mídia|Integrado; reduz carga de CPU em 60-80%.|
|Tiling Nativo|Gestão automática de janelas via teclado/mouse|Suporte a layouts horizontais, verticais e persistentes.|
|Wayland-First|Arquitetura focada no protocolo Wayland|Padrão; XWayland disponível para compatibilidade.|
|Scaling Fracionário|Ajuste de escala em incrementos de 25%|Suportado, mas com bugs em apps X11 legados.|

O desenvolvimento futuro, planejado para o COSMIC Epoch 2 e 3, inclui a implementação de um renderizador Vulkan ainda mais eficiente, suporte para HDR e Night Light completo no compositor Wayland, e a capacidade de restaurar sessões de trabalho após o reinício, mantendo o posicionamento exato das janelas. Para o usuário do ASUS VivoBook, isso sinaliza um sistema que continuará a evoluir e ganhar performance ao longo do ciclo de vida do hardware.

## Infraestrutura de Firmware e Desafios de Instalação no ASUS X515JA

A instalação de qualquer distribuição Linux moderna em laptops ASUS da linha VivoBook e ROG requer a superação de barreiras de firmware impostas pela Microsoft e pela Intel. O principal obstáculo é o Intel VMD (Volume Management Device). Esta tecnologia, projetada para facilitar configurações RAID e gerenciar NVMe no Windows, atua como uma camada de abstração que o instalador do Pop!_OS não consegue penetrar nativamente sem os drivers IRST específicos, que não estão presentes no ambiente Live Linux.

A desativação do VMD no BIOS é imperativa para que o disco NVMe de 256,1 GiB seja reconhecido como um dispositivo de bloco padrão (`/dev/nvme0n1`). No entanto, essa alteração é destrutiva para instalações existentes do Windows, a menos que o Windows seja colocado em modo de segurança antes da alteração, permitindo que ele carregue os drivers AHCI genéricos no próximo boot. Se o objetivo é a formatação total, a limpeza do disco após a desativação do VMD é o caminho mais limpo para garantir que a tabela de partição GPT seja configurada corretamente pelo Pop!_OS.

### Configurações Críticas da BIOS para Pop!_OS

O acesso ao BIOS no ASUS X515JA é realizado mantendo-se a tecla `F2` pressionada durante a inicialização. Uma vez no menu principal, o usuário deve navegar para o "Advanced Mode" (tecla `F7`) para encontrar as configurações de segurança e armazenamento.

|**Configuração**|**Caminho no Menu**|**Valor Necessário**|
|---|---|---|
|Secure Boot|Security > Secure Boot|Disabled|
|VMD Controller|Advanced > VMD Setup Menu|Disabled|
|SATA Mode|Advanced > Storage|AHCI (Padrão após VMD off)|
|Fast Boot|Boot|Disabled|

A desativação do Secure Boot é recomendada pela System76 para garantir que o bootloader `systemd-boot` e os módulos de kernel carregados via DKMS (como drivers de rede ou som) funcionem sem a necessidade de chaves de assinatura complexas. Embora o Pop!_OS 24.04 tenha suporte para Secure Boot, desativá-lo simplifica a manutenção de drivers de terceiros, como os necessários para adaptadores de rede USB de 2.5G.

## Gestão de Vídeo e Monitor Ultrawide: Wayland vs HDMI

O monitor externo LG Ultrawide com resolução de $3440 \times 1440$ representa um desafio para a Intel Iris Plus G1 devido à largura de banda do cabo HDMI. A resolução total de $4.953.600$ pixels exige um clock de pixel elevado. Se a porta HDMI do VivoBook for 1.4b, a taxa de atualização pode ser limitada a 30Hz ou 50Hz, o que resulta em uma experiência de usuário degradada. Para mitigar isso, o uso de um cabo HDMI de "Alta Velocidade" ou um adaptador USB-C para DisplayPort (caso o modelo suporte DisplayPort Alt Mode) é fundamental para alcançar os 60Hz nativos.

No ambiente COSMIC, o gerenciamento de múltiplos monitores é superior ao GNOME e ao KDE. O Wayland permite que cada tela tenha seu próprio buffer de renderização e sua própria escala. Isso é crucial quando a tela do notebook de 15,6" (geralmente 1080p) é usada em conjunto com o Ultrawide. O usuário pode definir o monitor LG como tela principal com escala de 100% e manter a tela interna com escala de 125% para melhor legibilidade, sem os problemas de "screen tearing" comuns no X11.

### Resoluções e Frequências Suportadas

|**Resolução**|**Taxa de Atualização**|**Protocolo Sugerido**|
|---|---|---|
|$3440 \times 1440$|30Hz / 50Hz|HDMI 1.4b (Limite de Banda)|
|$3440 \times 1440$|60Hz / 75Hz|HDMI 2.0 / DP Alt Mode|
|$1920 \times 1080$|60Hz|HDMI 1.4+ (Tela Interna)|

Um problema documentado no Pop!_OS 24.04 em resoluções de 2K/4K é que alguns aplicativos instalados via `apt` podem ignorar o scaling do sistema quando definido em valores fracionários (como 125%). Eles podem "saltar" para 200%, tornando a interface excessivamente grande. A solução paliativa envolve forçar o fator de escala via variáveis de ambiente no arquivo `.desktop` do aplicativo, como `GDK_SCALE=1`. No entanto, para a resolução de $3440 \times 1440$ em uma tela de 34", a escala de 100% é geralmente a preferida por oferecer o máximo de espaço útil.

## Conectividade e Desafios de Drivers: Wi-Fi, Bluetooth e LAN 2.5G

O hardware ASUS X515JA utiliza o adaptador Intel Wireless-AC 9560. Embora seja um chip de alta qualidade, ele é conhecido por problemas de "firmware crash" no Linux, onde o Bluetooth ou o Wi-Fi param de funcionar subitamente após o retorno da suspensão. O erro comum "code 10" ou "code 43" visto no Windows traduz-se no Linux como falhas de carregamento no `dmesg` relacionadas ao módulo `iwlwifi`.

Além disso, se o usuário utiliza adaptadores USB de 2.5G com chipset Realtek RTL8156, a performance pode ser instável em kernels mais novos como o 6.17. Relatos de downgrade de velocidade para 100Mbps ou desconexões frequentes são comuns devido a bugs no driver `r8152` ou `r8169` do kernel. A solução definitiva muitas vezes requer a compilação do driver oficial da Realtek e sua integração via DKMS para garantir que o driver permaneça funcional após atualizações de kernel.

### Estratégia de Mitigação para Intel Wireless-AC 9560

Para estabilizar o Wi-Fi e o Bluetooth no i5-1035G1:

1. **Atualização de Microcode:** Garantir que os pacotes `intel-microcode` e `linux-firmware` estejam na versão mais recente fornecida pelo repositório do Pop!_OS.
    
2. **Gestão de Energia:** Desativar o gerenciamento agressivo de energia do Wi-Fi, que pode causar quedas de conexão. Isso pode ser feito via `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf`, definindo o valor para `2` (desativado).
    
3. **Resete de Hardware:** Em casos extremos onde o Bluetooth "desaparece" do sistema, um "hard reset" do notebook (desligar, desconectar carregador e segurar botão Power por 60 segundos) é necessário para limpar o estado estático do chip.
    

Para o adaptador Realtek RTL8156: A recomendação é baixar o driver oficial da Realtek (versão 2.21.4 ou superior para kernel 6.17) e instalá-lo usando um script de automação que desativa o driver nativo ineficiente do kernel. O uso de DKMS garante que, ao receber o Kernel 6.20 ou superior no futuro, o driver seja recompilado automaticamente.

## Procedimento Operacional Padrão (POP): Instalação e Formatação

Este POP define o método padrão para a transição completa do hardware ASUS X515JA para o Pop!_OS 24.04 LTS, priorizando a visibilidade do disco NVMe e a estabilidade da interface gráfica.

### Fase 1: Preparação e Integridade

1. **Obtenção da ISO**: Baixar a imagem `pop-os_24.04_amd64_intel_*.iso`. **Nota**: Não utilize a versão NVIDIA, pois o VivoBook em questão depende exclusivamente da Intel Iris Plus G1.
    
2. **Verificação de Checksum**: Validar o arquivo baixado via comando `sha256sum` para evitar falhas silenciosas durante a instalação.
    
3. **Criação do Pendrive**: Utilizar a ferramenta `Pop!_OS Live Disk Creator` ou `Etcher`. Evitar o uso do `Rufus` em modo ISO simples; preferir o modo DD para garantir a integridade da partição EFI.
    
4. **Backup Externo**: Realizar backup de todos os dados do NVMe de 256GB. O processo de desativação do VMD pode tornar os dados existentes ilegíveis.
    

### Fase 2: Configuração de Firmware (UEFI)

1. **Acesso**: Ligar o notebook e pressionar repetidamente `F2`.
    
2. **Modo Avançado**: Pressionar `F7` para acessar as configurações detalhadas.
    
3. **Desativação do VMD**: Navegar até `Advanced > VMD Setup Menu`. Definir `Enable VMD controller` como `Disabled`. Confirmar o aviso de perda de dados.
    
4. **Segurança**: No menu `Security`, definir `Secure Boot Control` como `Disabled`.
    
5. **Prioridade de Boot**: Em `Boot`, mover o `UEFI: USB Flash Drive` para o topo da lista.
    
6. **Finalização**: Pressionar `F10` para salvar e reiniciar.
    

### Fase 3: Instalação do Sistema Operacional

1. **Inicialização Live**: Selecionar a primeira opção no menu de boot. O sistema carregará o ambiente Live em RAM.
    
2. **Configurações Iniciais**: Escolher Idioma (Português Brasil), Teclado (ABNT2 ou US International, conforme o chassi) e Fuso Horário.
    
3. **Método de Instalação**:
    
    - **Clean Install**: Opção recomendada para a maioria dos usuários. Selecionar o drive NVMe de 256GB e clicar em `Erase and Install`.
        
    - **Custom (Advanced)**: Recomendado se o usuário desejar o sistema de arquivos BTRFS com suporte a snapshots.
        
4. **Criptografia de Disco**: O Pop!_OS solicitará a criação de uma senha para o LUKS. Esta senha é obrigatória em todos os boots para descriptografar a partição `/root`.
    
5. **Criação de Usuário**: Definir nome completo e nome de usuário (apenas letras minúsculas).
    

### Fase 4: Otimização Pós-Instalação

1. **Atualização Inicial**: Abrir o COSMIC Terminal e executar:
    
    Bash
    
    ```
    sudo apt update && sudo apt full-upgrade -y
    flatpak update -y
    ```
    
2. **Configuração do Monitor Ultrawide**: Conectar o monitor LG via HDMI/USB-C. Acessar `COSMIC Settings > Display`. Definir a resolução $3440 \times 1440$ e a taxa de atualização máxima disponível.
    
3. **Ajuste de Energia**: Certificar-se de que o `system76-power` está ativo para gerenciar a GPU Intel Iris Plus. Alternar para o modo "Balanced" para uso cotidiano.
    
4. **Snapshot do Sistema**: Se instalou via BTRFS, configurar o `Timeshift` para criar um snapshot inicial do sistema limpo, permitindo reversão em caso de quebra de drivers futuros.
    

## Estratégia de Particionamento e Recuperação de Dados

Para um NVMe de 256,1 GiB, o espaço é um recurso finito que deve ser gerenciado com precisão. O Pop!_OS 24.04 reserva automaticamente uma partição de recuperação de aproximadamente 4,4 GiB. Esta partição contém uma imagem completa do sistema operacional para reinstalação ou reparo offline, sendo acessível através do menu de boot ao segurar a tecla `Espaço`.

A escolha entre EXT4 e BTRFS é fundamental. O EXT4 é o padrão testado pela System76, oferecendo máxima performance de escrita linear. No entanto, o BTRFS oferece compressão `zstd` em nível de sistema de arquivos, o que pode aumentar a capacidade efetiva do SSD de 256GB para algo próximo de 300GB, dependendo da natureza dos dados. Para o processador i5-1035G1, a sobrecarga de CPU para a compressão `zstd:1` é insignificante frente aos benefícios de durabilidade do SSD.

|**Partição**|**Tamanho Sugerido**|**Sistema de Arquivos**|**Função**|
|---|---|---|---|
|/boot/efi|1024 MiB|FAT32|Bootloader systemd-boot|
|/recovery|4400 MiB|FAT32|Imagem de recuperação do Pop!_OS|
|/ (Root)|Restante|BTRFS / EXT4|Sistema, Apps e Dados (/home integrado)|
|swap|4096 MiB|CryptSwap|Memória virtual (opcional se usar zRAM)|

A ausência de uma partição `/home` separada é compensada no BTRFS pelo uso de subvolumes (`@` e `@home`). Isso permite que o usuário reinstale o sistema no subvolume `@` sem tocar nos dados do usuário em `@home`, mantendo a flexibilidade de uma partição separada sem o risco de ficar sem espaço em uma das divisões fixas.

## Experiência de Uso e Fluxo de Trabalho Ultrawide

O uso de um monitor Ultrawide de $3440 \times 1440p$ com o COSMIC Desktop redefine a produtividade. O recurso de "Auto-Tiling" permite que as janelas se organizem sozinhas conforme são abertas. Em uma tela de 21:9, isso significa que o usuário pode manter três colunas verticais de aplicativos (ex: Terminal, Navegador e Editor de Texto) sem sobreposição, maximizando a eficiência cognitiva.

O COSMIC Launcher, acessado pela tecla `Super` (Windows), funciona como um centro de comando. Ele permite não apenas abrir apps, mas realizar cálculos rápidos, pesquisar no histórico do navegador e executar comandos de terminal diretamente. Para o hardware ASUS, a integração do driver de brilho e as teclas de volume funcionam nativamente no kernel 6.17, com o OSD (On-Screen Display) fornecendo feedback visual imediato no topo da tela.

### Comparação de Experiência: Pop!_OS vs Outras Distros

|**Critério**|**Pop!_OS 24.04 (COSMIC)**|**Ubuntu 24.04 (GNOME)**|**Fedora 41 (GNOME)**|
|---|---|---|---|
|Escrita de Desktop|Rust (Seguro, Veloz)|C/JavaScript (Tradicional)|C/JavaScript (Vanguardista)|
|Gestão de Janelas|Tiling Nativo Automático|Janelas Flutuantes|Janelas Flutuantes|
|Kernel|6.17.9 (Otimizado)|6.8.x (Estável)|6.11.x+ (Mais Recente)|
|Drivers|Stack Mesa 25.1.5|Stack Mesa 24.x|Stack Mesa 24.x|

O diferencial do Pop!_OS para o VivoBook X515JA reside na curadoria de drivers. A System76 mantém um repositório próprio que atualiza o Kernel e os drivers Mesa com muito mais frequência do que o Ubuntu padrão, garantindo que as melhorias de performance para a Intel Iris Plus G1 cheguem ao usuário meses antes das outras distribuições estáveis.

## Manutenção de Longo Prazo e Ciclo de Vida do Produto

Ao adotar a versão 24.04 LTS, o usuário garante suporte oficial até 2029. No entanto, o hardware ASUS de 2021 (X515JA) começará a mostrar sinais de idade nos próximos anos. A modularidade do COSMIC permite que o sistema permaneça ágil mesmo quando as exigências de software aumentam. A substituição gradual de apps GNOME por apps COSMIC nativos reduzirá o uso de bibliotecas pesadas de legado, mantendo o consumo de RAM sob controle.

A estratégia de "Refresh Install" é uma ferramenta de manutenção vital. Se o sistema se tornar instável devido a configurações de usuário mal-sucedidas ou drivers experimentais, o usuário pode reinstalar o Pop!_OS mantendo todos os arquivos pessoais, configurações de rede e aplicativos Flatpak intactos. Isso reduz o tempo de inatividade de horas para minutos, uma característica essencial para um ambiente profissional.

### Roadmap do COSMIC Epoch 2 e 3

O futuro do sistema reserva melhorias que impactarão diretamente o usuário do monitor LG Ultrawide:

- **Epoch 2**: Otimizações de performance focadas em reduzir o uso de CPU em 60-80% através de renderização reativa.
    
- **Epoch 3**: Suporte total a HDR (High Dynamic Range) e Night Light nativo para o compositor COSMIC, melhorando o conforto visual em longas sessões de trabalho noturnas.
    
- **Aprimoramento do Vulkan**: O uso de Vulkan para decodificação de vídeoVA-API no COSMIC Media Player garantirá que filmes em 4K rodem no Ultrawide sem sobrecarregar os núcleos da CPU i5.
    

## Considerações Finais sobre a Implementação

A transição para o Pop!_OS 24.04 LTS no ASUS VivoBook X515JA é uma decisão técnica acertada, fundamentada na modernidade do ambiente COSMIC e na robustez do kernel Linux atualizado. A superação dos desafios iniciais de firmware (VMD e Secure Boot) é um investimento necessário para desbloquear a performance real do SSD NVMe e da GPU Intel Iris Plus. Com uma configuração de monitor Ultrawide bem ajustada via Wayland, o sistema oferece um espaço de trabalho incomparável, protegido por criptografia de nível militar e com a flexibilidade de snapshots para garantir a continuidade operacional.

Este guia, estruturado como um Procedimento Operacional Padrão, serve como o alicerce para uma instalação livre de erros e uma manutenção simplificada, permitindo que o hardware ASUS performe em seu ápice técnico até o final desta década. A sinergia entre o Rust no desktop e o silício da Intel de 10nm resulta em um sistema equilibrado, seguro e preparado para as demandas de computação de 2026 e além.
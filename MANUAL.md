# Manual do UNDAE 1.0.3

[← Voltar à apresentação e instalação](README.md)

O painel **UNDAE** fica na barra lateral da Vista 3D. Comece por **Superfície de referência**. Depois de gerar um resultado, **Gerador e relevo** define o padrão principal. A escolha do gerador determina quais painéis de edição aparecem.

**Navegação:** [Superfície](#superficie) · [Geradores](#geradores) · [Origens](#origens) · [Volumes](#volumes) · [Noise e captura](#noise) · [Máscaras e mescla](#mascaras) · [Simulação](#simulacao) · [Animação e presets](#salvar) · [Diagnóstico](#diagnostico)

<a id="superficie"></a>
## Preparar a superfície de referência

| Controle | Como usar |
| --- | --- |
| **Malha / Usar malha ativa** | Escolha o objeto no campo ou selecione-o na Vista 3D e clique no ícone ao lado. Use uma malha com faces e volte ao Modo Objeto antes de gerar. |
| **Subdivisão simples** | Use **Automática** no primeiro teste. A subdivisão cria vértices para desenhar os relevos. Use **0** quando a malha já for densa. Aumente o nível se as nervuras ficarem facetadas. |
| **Área de aplicação** | Escolha um grupo de vértices preparado na referência. Peso 1 aplica o efeito integral, 0 preserva a superfície e valores intermediários atenuam o relevo. Deixe vazio para usar a superfície inteira. |
| **Borda adicional** | As arestas abertas já contam como borda. Para criar uma transição em uma malha fechada, indique um grupo cujos vértices de referência tenham peso superior a 0,5. Depois ajuste a margem no painel do gerador. |
| **Ocultar referência ao gerar** | Oculta o original local na viewport e no render para facilitar a leitura do resultado. Você pode reexibi-lo no Outliner. |
| **Gerar relevo / Editar resultado** | O primeiro cria uma superfície editável a partir da referência e de seus modificadores visíveis. Se houver vários resultados na cena, o segundo campo escolhe qual deles o painel controla. |

<a id="geradores"></a>
## Escolher e regular o gerador

![Quatro geradores aplicados à mesma malha plana](ecos-geradores.png)

| Gerador | O que aparece | Primeiro ajuste |
| --- | --- | --- |
| **Voronoi** | Células e divisórias | Varie **Aleatoriedade das células** para reorganizar o mosaico e **Largura das divisórias** para alterar suas bordas. |
| **Noise fBM** | Um campo de altos e baixos contínuos | Ajuste **Escala espacial** para escolher o tamanho dos acidentes e **Oitavas de detalhe** para acrescentar variações menores. |
| **Noise Cristas** | Cristas formadas pelo campo de Noise | Acerte a escala, depois compare a nitidez das cristas ao mudar **Contraste**. |
| **Curvas de Noise** | Faixas que percorrem o campo | Ajuste **Número de faixas** ou ative **Orientar as faixas** para controlar espaçamento, curvatura e rotação. |
| **Ecos por origens** | Ondas distribuídas ao redor de pontos ou curvas | Mova uma origem. Em seguida, ajuste **Espaçamento das ondas** e experimente um segundo grupo. |
| **Ecos do Noise** | O traçado de um Noise capturado, com controles de expansão e deformação | Primeiro use **Capturar Noise e converter em ecos** no modo **Curvas de Noise**. |
| **Reaction Diffusion** | Um padrão que se desenvolve a partir de sementes na malha | Abra **Simulação de reação-difusão**, inicialize e reproduza a linha do tempo. |

**Controles comuns.** **Altura máxima** regula o deslocamento. **Margem sem relevo** reserva uma faixa lisa junto à borda. **Largura da transição** define a extensão do gradiente e **Expoente da transição**, a forma como a altura cresce nessa faixa. O painel indica a altura equivalente na escala da geração. A maior dimensão da referência corresponde a 320 unidades do padrão. Alterne **Exibir gerador na viewport** para comparar o efeito.

**Detalhe do Noise.** **Variação do campo** seleciona outra configuração do padrão, enquanto **Distorção** altera o percurso das formas. **Oitavas de detalhe** acrescenta escalas menores, **Rugosidade** regula sua contribuição e **Lacunaridade** a relação entre suas frequências. Ajuste um controle por vez, mantendo altura e escala fixas para comparar os resultados.

<a id="origens"></a>
## Origens, grupos e curvas

**Criar e posicionar.** Em **Origens e desenho dos ecos**, posicione o cursor 3D e clique em **+**. A nova origem pertence inicialmente ao grupo da origem selecionada. Clique no nome da origem para selecioná-la e pressione **G** para mover. **Levar ao cursor** a reposiciona em um ponto escolhido. **Ajustar marcadores a superficie** aproxima os marcadores ativos da superfície. **Atualizar origens** reconstrói o conjunto após uma edição. A lista permite desativar uma origem temporariamente ou removê-la com **−**.

**Usar um traçado como origem.** Clique em **Nova curva** para uma linha aberta ou **Novo anel** para um contorno fechado. Com a curva destacada, use **Editar pontos da curva**, mova os pontos ou alças com **G** e pressione **Tab** para sair da edição. As ondulações acompanham toda a curva. **Resolução da curva** regula a amostragem e **Suavização do campo das curvas** suaviza o relevo resultante. Para uma curva de uma única spline, **Curva fechada** liga as extremidades.

**Importar uma curva desenhada.** Selecione na Vista 3D uma curva com pelo menos dois pontos e clique em **Usar curva selecionada**. O UNDAE cria uma cópia independente como origem. Se houver um modificador que gere malha, use uma versão da curva que ainda conserve as splines.

| Controle de desenho | O que observar |
| --- | --- |
| **Grupo desta origem / Cruzar entre grupos** | Origens de um mesmo grupo podem formar um desenho unido. Para cruzar duas famílias de ondas, use grupos diferentes e ative o cruzamento. |
| **Raio de união / Raio de união no grupo** | Modifica a transição onde os campos das origens se encontram. Com cruzamento ligado, o ajuste atua dentro de cada grupo. |
| **Mistura do cruzamento / Arredondamento entre grupos** | Regule a combinação das duas famílias e o arredondamento no encontro. Compare no trecho em que as linhas se sobrepõem. |
| **Espaçamento das ondas** | Valores maiores afastam as nervuras. Compare duas configurações mantendo fixos a origem e o relevo. |
| **Desvio dos ecos / Escala do desvio** | O primeiro introduz irregularidade no percurso. O segundo regula a escala espacial dessa variação. |
| **Suavidade do nucleo / Contraste** | Suavize a região junto à origem ou acentue a definição das linhas ao longo do padrão. |
| **Velocidade de expansão / Quadro inicial / Atraso (s)** | Regule a velocidade e o início geral. Aplique o atraso a uma origem específica para que dois centros comecem em momentos diferentes. |
| **Suavidade da frente / Ondas em movimento** | Suavize a passagem entre a área revelada e a lisa. Desative o movimento para formar um desenho que permanece no lugar enquanto a frente avança. |
| **Reiniciar expansao / Restaurar controles dos ecos** | Reiniciar volta ao quadro inicial da expansão e ativa sua animação. Restaurar reaplica os parâmetros de exemplo dos ecos e reinicia a expansão. |

<a id="volumes"></a>
## Volumes e curvatura dos ecos

Em **Regiões e curvatura dos ecos**, escolha onde uma mudança deve atuar. Para os volumes de cruzamento, ative primeiro **Cruzar entre grupos** e use duas origens com grupos distintos.

| Seção | Procedimento |
| --- | --- |
| **Volumes A e B** | Ative **Usar mascaras laterais**, habilite a lateral desejada e clique em **Editar A** ou **Editar B**. Em cada origem, marque **Receber mascara A/B**. Mova o volume com **G**, gire com **R** e ajuste o alcance com **S**. A densidade 1 mantém a original. Abaixo de 1 surgem menos linhas dentro da região. |
| **Volume de cruzamento** | Habilite **Usar mascara local**, posicione o volume sobre a interseção e altere **Mistura dentro da mascara**, **Densidade local** ou **Arredondamento local**. Fora do volume vale a mistura global. **Largura da transicao** espalha a passagem pela borda e **Intensidade** regula a contribuição do ajuste. |
| **Curvatura por posição X/Z** | Ative o controle e determine onde a influência começa e se completa em X e Z locais. No gráfico, a horizontal corresponde à distância à borda de referência. Acima de 0,5 o traçado avança, abaixo recua. **Amplitude da curvatura** escala a alteração. Use amplitude 0 para comparar. |

Nos volumes A/B, **Mistura local** e o arredondamento agem no encontro dentro da região. **Preservar parte inferior** reduz o efeito nas superfícies voltadas para baixo. O controle de visibilidade do marcador ajuda a inspecionar a textura. Para desligar o efeito, use a caixa de ativação da máscara.

<a id="noise"></a>
## Curvas de Noise, puxadores e captura

**Orientar as faixas.** Em **Curvas de Noise**, ative **Orientar as faixas**. Ajuste **Espaçamento das faixas**, **Curvatura das linhas** e **Rotação do fluxo (graus)**. Use **Suavizar linhas** para experimentar o exemplo de fluxo direcionado. **Restaurar linhas anteriores** recupera os ajustes guardados antes desse exemplo. **Usar perfil procedural** ativa o perfil alternativo fornecido na versão 1.0.3, cuja escala tem controle próprio.

**Deslocar o campo inteiro.** Em **Puxadores e deslocamento do Noise**, **Deslocamento XYZ** altera a posição de amostragem. **Deslocamento por segundo** move essa amostragem ao longo do tempo. **Zerar deslocamento e velocidade** devolve os dois vetores a zero.

**Deformar uma área.** Ative **Ativar ajustes locais**, coloque o cursor na região desejada e clique em **+**. Selecione o puxador e use **G** ou **Puxar X/Y/Z**. O centro determina onde está a influência. O deslocamento do puxador determina para onde o campo se deforma.

| Parâmetro do puxador | Aplicação |
| --- | --- |
| **Raio / Nucleo / Forca** | Definem o alcance, a fração interna de influência plena e a intensidade. Para dobrar uma região estreita, reduza o raio antes de aumentar a força. |
| **Compactar area** | Concentra o desenho ao redor do centro. **Zerar este puxador** remove seu deslocamento e compactação. |
| **Normalizar sobreposicao** | Regula a combinação quando vários puxadores atingem a mesma região. Desative um puxador na lista para avaliar sua contribuição. |
| **Proteger parte inferior** | Use **Proteger ate Z** e **Transicao em altura** para atenuar a deformação abaixo de uma altura local. |
| **Selecionar centro / Centro no cursor** | Selecione a âncora ou reposicione-a no cursor. **+ / −** adicionam ou removem um conjunto. Atualize os puxadores após reorganizá-los. |

**Capturar e revelar.** Prepare o desenho em **Curvas de Noise**. Em Modo Objeto, clique em **Capturar Noise e converter em ecos**. A conversão guarda presets de antes e depois. Em **Ecos do Noise**, clique em **Iniciar expansao** e reproduza a linha do tempo. A frente revela as linhas já capturadas. Use **Mostrar desenho completo** para rever toda a superfície.

![As linhas do Noise capturado são reveladas a partir das origens](ecos-captura.gif)

**Deformar o desenho capturado.** Com **Deformar com as origens** desligado, mover um marcador muda o ponto de expansão. Ao ligar, seu deslocamento também deforma o traçado. Ajuste **Raio local**, **Nucleo**, **Forca** e **Compactar area** por origem. **Usar posicao atual como inicio** define uma nova posição neutra. **Zerar deformacao desta origem** recupera a posição neutra e zera a compactação. **Contraste relativo** altera a definição do perfil. **Uniao da expansao**, grupo e atraso controlam o encontro das frentes.

<a id="mascaras"></a>
## Pintar uma camada e mesclar dois relevos

| Painel | Peso 0 | Peso 1 | Quando usar |
| --- | --- | --- | --- |
| **Camada local de Noise** | Gerador principal | Camada local, conforme a intensidade | Acrescentar uma textura de Noise numa área pintada. |
| **Mescla de dois relevos** | Relevo B, editável no gerador | Relevo A, capturado | Manter uma textura em uma área enquanto se trabalha com outra no restante. |

**Camada local de Noise.** Ative a camada, clique em **Pintar área**, atribua pesos na malha e clique em **Concluir**. Ajuste **Intensidade** para dosar a camada, **Altura** para elevar o relevo e **Suavização da máscara** para suavizar a borda pintada. Para fazer o relevo desaparecer junto à borda de referência, ative **Fade da borda ativo** e regule margem, largura e expoente. Esta camada tem controles próprios de escala, variação, distorção, faixas, contraste, detalhe, direção e animação. **Guardar ajuste / Recuperar ajuste** grava e recupera os parâmetros da camada no objeto. **Limpar máscara da camada** restaura a máscara inicial.

**Mescla de dois relevos.** Prepare o primeiro padrão e clique em **Capturar relevo atual como A**. Ajuste o gerador até obter B e clique em **Pintar mescla**. Pinte peso 1 onde A deve aparecer. Use pesos intermediários para misturar. Clique em **Concluir** e regule **Intensidade** e **Suavização**. **Limpar máscara da mescla** zera os pesos, deixando B visível. A captura de A exige que a contagem de vértices do resultado seja a mesma da base editável.

<a id="simulacao"></a>
## Operar o modo Reaction Diffusion

Escolha **Reaction Diffusion**, abra **Simulação de reação-difusão** e clique em **Inicializar reação-difusão**. Reproduza a linha do tempo para acompanhar a evolução. Para comparar duas configurações com o mesmo ponto de partida, use **Reiniciar com as sementes atuais**.

| Controles | O que ajustar |
| --- | --- |
| **Semente aleatória / Quantidade de sementes / Raio de cada semente** | Definem a distribuição inicial. Use **Gerar novas sementes** para iniciar outra distribuição. |
| **Escala na borda / Escala no centro / Distância de transição** | Regulam a variação espacial entre o contorno e o interior. |
| **Anisotropia / Rotação do campo (graus)** | Regulam a influência direcional e sua orientação. |
| **Alimentação (f) / Remoção (k)** | Alteram a evolução do padrão. Mude um valor por vez e compare após o mesmo número de quadros. |
| **Passo de tempo / Iterações por quadro** | Controlam o avanço da simulação. Mais iterações exigem mais processamento por quadro. |
| **Concentração B mínima / Concentração B máxima** | Ajustam a faixa do campo que produz o relevo visível. |

**Limitação da versão 1.0.3.** O botão **Carregar exemplo denso** chama uma rotina ausente do instalador. Para começar em uma malha própria, use **Inicializar reação-difusão** e os controles de sementes.

<a id="salvar"></a>
## Animação, presets e cópia estática

| Ação | Resultado |
| --- | --- |
| **Reproduzir / pausar** | Controla a reprodução da linha do tempo do Blender. |
| **Congelar padrão / Retomar padrão** | Mantém ou retoma a evolução do gerador no tempo. Nos modos de Noise e Voronoi, **Fase** ajusta a configuração e **Evolução por segundo** define a velocidade. |
| **Voltar ao quadro 1** | Reposiciona a linha do tempo. Para recomeçar a propagação dos ecos, use **Reiniciar expansao**, que considera o **Quadro inicial** configurado. |
| **Carregar exemplo do gerador** | Nos modos Voronoi e Noise, aplica um exemplo de parâmetros e volta ao quadro 1. Guarde um preset antes caso queira recuperar seu ajuste. |
| **Salvar novo preset** | Em **Presets compartilhados**, escreva um **Nome** e salve. A lista pertence à cena e pode ser usada por outros resultados dessa mesma cena. Salve o arquivo do Blender para conservar os presets. |
| **Carregar / Sobrescrever / −** | Selecione uma entrada. **Carregar** restaura seus parâmetros, origens e quadro salvo. **Sobrescrever** atualiza essa entrada com o ajuste atual. **−** remove a entrada selecionada. |
| **Guardar cópia estática** | Cria uma malha com a geometria avaliada no quadro atual. A cópia começa oculta na viewport e no render. Abra a coleção **UNDAE \| Cópias estáticas** no Outliner para exibi-la. |

<a id="diagnostico"></a>
## Diagnóstico rápido

| Sintoma | O que verificar |
| --- | --- |
| **Gerar relevo** está desabilitado | Volte ao Modo Objeto e preencha o campo **Malha** com um objeto do tipo malha que tenha faces. |
| O painel de origens desapareceu | Confira o campo **Editar resultado** e o gerador ativo. O painel aparece em **Ecos por origens** e **Ecos do Noise**. |
| As duas ondas continuam unidas | Confira se as duas origens estão ativas, em posições diferentes e em grupos diferentes. Ative **Cruzar entre grupos**. |
| A margem não aparece numa superfície fechada | Atribua um grupo em **Borda adicional** antes de gerar. Confira os pesos superiores a 0,5 e a largura de transição. |
| O relevo parece facetado | Gere outra versão com maior **Subdivisão simples** ou aumente o espaçamento para que cada nervura ocupe mais vértices. |
| A expansão parece parada | Confira o quadro inicial, o atraso da origem e a velocidade. Reinicie a expansão e reproduza. No modo capturado, ative **Expandir a partir das origens**. |
| O resultado pintado ficou invertido | Confira a tabela de pesos de cada painel. Na mescla, peso 1 recupera A. Na camada local, peso 1 aplica Noise. |
| A referência ou a cópia estática sumiu | Verifique a visibilidade no Outliner. O original pode ser ocultado na geração e a cópia estática é criada oculta. |


# UNDAE para Blender

![UNDAE — amostra de relevo gerada por duas origens](undae-capa.png)

O UNDAE é um add-on de texturização procedural desenvolvido para um trabalho de conclusão de curso (TCC) em Design de Produto.

Desenhe nervuras sobre uma malha movendo pontos e curvas na Vista 3D. O UNDAE transforma a distância a essas origens em relevo. Você pode unir as linhas de dois centros, cruzá-las, revelar o desenho pela linha do tempo e guardar a versão que quiser continuar editando.

**[Baixar o instalador 1.0.3](https://github.com/MatlDesign/UNDAE-blender/raw/refs/heads/main/UNDAE_1_0_3.zip)** · **[Consultar o manual de controles](MANUAL.md)**  
Ambiente de teste: Blender 5.2.2 LTS para Windows. Nome na lista de complementos: **UNDAE**.

Se você já usa a versão 1.0.2, desative o complemento anterior em **Preferences → Add-ons** antes de habilitar o **UNDAE**.

## Seu primeiro relevo

1. **Instale o ZIP.** No Blender, abra **Edit → Preferences → Add-ons**. No menu do canto superior direito, escolha **Install from Disk**, selecione o ZIP compactado e habilite o complemento.
2. **Prepare uma superfície.** Em **Object Mode**, adicione um plano por **Add → Mesh → Plane**. Com o ponteiro sobre a Vista 3D, pressione **N** e abra a aba **UNDAE**.
3. **Gere a malha editável.** Em **Superfície de referência**, escolha o plano no campo **Malha**, mantenha **Subdivisão simples → Automática** e clique em **Gerar relevo**.
4. **Escolha o gerador.** Em **Gerador e relevo**, selecione **Ecos por origens**. Abra **Origens e desenho dos ecos**, selecione o marcador e mova-o com **G**. O centro dos anéis acompanha o marcador.
5. **Leia a superfície.** Orbite a vista para ver a altura das nervuras. Para abrir espaço entre elas, aumente **Espaçamento das ondas**. Para elevar o relevo, altere **Altura máxima**.

![Uma origem se move e o centro das ondas acompanha seu percurso](ecos-origem.gif)

## Experimente dois centros

Posicione o cursor 3D em outro ponto do plano. Na lista de origens, clique em **+**. A nova origem herda o grupo da selecionada. Troque **Grupo desta origem** para um número diferente, por exemplo, grupo 1 para a primeira e 2 para a segunda. Agora alterne **Cruzar entre grupos**.

![O mesmo plano com o cruzamento desligado, o cruzamento entre grupos e o cruzamento suavizado.](https://raw.githubusercontent.com/MatlDesign/UNDAE-blender/aada2c6eeab4c076b476198b8bf79d0f64e0ec63/ecos-mesclagem.png)

Com **Cruzar entre grupos** ligado, experimente duas configurações no mesmo plano:

- **Cruzamento entre grupos** (centro). Deixe **Mistura do cruzamento** e **Arredondamento entre grupos** em **0,0**.
- **Cruzamento suavizado** (direita). Mantenha o cruzamento ligado, aumente **Mistura do cruzamento** para **0,9** e **Arredondamento entre grupos** para **1,0**.

Para comparar a densidade mantendo os centros no lugar, altere apenas o espaçamento.

![O espaçamento aumenta de 15 para 36,8 unidades do padrão](ecos-espacamento.gif)

## Revele o desenho no tempo

Em **Origens e desenho dos ecos**, desative **Ondas em movimento** para deixar as nervuras formadas no lugar. Clique em **Reiniciar expansao** e, no painel **Animação**, em **Reproduzir / pausar**. Use **Congelar padrão** no instante desejado. **Guardar cópia estática** cria outra malha com o relevo daquele quadro.

![A expansão parte de dois centros e ocupa progressivamente a superfície](ecos-expansao.gif)

## Outros geradores e técnicas

| Para fazer isto | Comece por aqui |
| --- | --- |
| Criar células, campos de Noise, cristas ou faixas | [Escolher o gerador](MANUAL.md#geradores) |
| Fazer o relevo acompanhar uma curva aberta ou fechada | [Origens, grupos e curvas](MANUAL.md#origens) |
| Restringir um cruzamento a uma região | [Volumes e curvatura](MANUAL.md#volumes) |
| Puxar o Noise localmente ou revelar um traçado já desenhado | [Curvas de Noise e captura](MANUAL.md#noise) |
| Pintar uma camada ou combinar dois relevos | [Máscaras e mescla](MANUAL.md#mascaras) |
| Salvar uma configuração ou comparar quadros | [Animação, presets e cópia estática](MANUAL.md#salvar) |
| Resolver um controle desabilitado ou um efeito que não aparece | [Diagnóstico rápido](MANUAL.md#diagnostico) |


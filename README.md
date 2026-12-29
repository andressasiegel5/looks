# 👗 Acervo de Looks

Acervo das minhas roupas + prompts prontos para gerar looks novos no ChatGPT,
para não precisar pensar no que vestir de manhã para o trabalho.

## Abrir a página

👉 **[Looks do Dia](https://claude.ai/artifact/4aKopUPTGpFVxXRU8AG6q4)**: mural das peças e dos looks, sorteio do look do dia e montador de combinações com prompt pronto. O código fica em `app/`.

## Como funciona

```
1. Cadastro a peça   →  guarda-roupa/pecas.md
2. Peço ao Claude    →  "monta um prompt de looks com a saia X" (ou "looks para semana fria")
3. Claude gera o prompt e salva em prompts/
4. Colo o prompt no ChatGPT → ele gera a imagem com os looks
5. Salvo a imagem em looks/<pasta-da-coleção>/ e anoto os favoritos
6. De manhã: abro looks/, escolho um e pronto ✨
```

## Estrutura

| Pasta | O que tem |
|---|---|
| `guarda-roupa/pecas.md` | Catálogo de todas as minhas peças, com código (ex.: `SAI-01`) |
| `prompts/modelo-base.md` | Modelos de prompt (grade de 15 looks / look único) |
| `prompts/` | Prompts já gerados, um arquivo por pedido |
| `looks/` | Imagens geradas, organizadas por coleção, com a lista dos looks |

## Pedidos que funcionam bem

- "Cadastra essas peças: blazer preto de alfaiataria, calça pantalona bege..."
- "Gera um prompt de 15 looks novos usando só peças do acervo"
- "Prompt de 5 looks para a semana que vem, vai fazer frio"
- "Quero looks com a saia creme que eu ainda não fiz"
- "Look para reunião importante amanhã, com a camisa azul"

## Coleções

- [✈️ Viagem BH · Inhotim](looks/2026-12-viagem-bh-inhotim/)
- [Suéter chevron (Kookai) — com as suas peças, 6 looks](looks/2026-11-sueter-chevron-kookai/) ✨
- [Body de veludo com costas de tule — com as suas peças, 6 looks](looks/2026-11-body-veludo-tule/) ✨
- [Suéter meio-zíper listrado — com as suas peças, 6 looks](looks/2026-11-sueter-meio-ziper/) ✨
- [Suéter laranja texturizado — com as suas peças, 6 looks](looks/2026-11-sueter-laranja/) ✨
- [Suéter listrado de cashmere (Abercrombie) — com as suas peças, 6 looks](looks/2026-11-sueter-listrado-abercrombie/) ✨
- [Suéter de tranças (Anselmi) — com as suas peças, 6 looks](looks/2026-11-sueter-trancas-anselmi/) ✨
- [Suéter oversized de chenille — com as suas peças, 6 looks](looks/2026-11-sueter-chenille/) ✨
- [Conjunto texturizado caramelo — com as suas peças, 6 looks](looks/2026-11-conjunto-caramelo/) ✨
- [Suéter listrado com pala preta (City) — com as suas peças, 6 looks](looks/2026-11-sueter-pala-preta/) ✨
- [Suéter rosa queimado — com as suas peças, 6 looks](looks/2026-11-sueter-rosa-queimado/) ✨
- [Suéter camelo (Shoulder) — com as suas peças, 6 looks](looks/2026-11-sueter-camelo-shoulder/) ✨
- [Conjunto capa + calça creme (Lucy in the Sky) — com as suas peças, 6 looks](looks/2026-11-conjunto-capa-creme/) ✨
- [Suéter color block (Banana Republic) — com as suas peças, 6 looks](looks/2026-11-sueter-color-block/) ✨
- [Saia curta com barra de pégasos (Lança Perfume) — com as suas peças, 6 looks](looks/2026-11-saia-pegasos/) ✨
- [Saia lápis preta de malha — com as suas peças, 6 looks](looks/2026-11-saia-lapis-preta/) ✨
- [Saia lápis cinza chumbo — com as suas peças, 6 looks](looks/2026-11-saia-lapis-cinza/) ✨
- [Calça espinha de peixe marrom — com as suas peças, 6 looks](looks/2026-11-calca-espinha-de-peixe/) ✨
- [Short de alfaiataria risca de giz — com as suas peças, 6 looks](looks/2026-11-short-risca-de-giz/) ✨
- [Short acetinado preto (Calvin Klein) — com as suas peças, 6 looks](looks/2026-11-short-acetinado-ck/) ✨
- [Short de alfaiataria xadrez — com as suas peças, 6 looks](looks/2026-11-short-xadrez/) ✨
- [Saia envelope marinho estampada — com as suas peças, 6 looks](looks/2026-11-saia-envelope-estampada/) ✨
- [Saia preta transpassada (Max Mara) — com as suas peças, 6 looks](looks/2026-11-saia-preta-max-mara/) ✨
- [Calça saruel fluida cinza (Zara) — com as suas peças, 6 looks](looks/2026-11-calca-saruel-zara/) ✨
- [Calça cenoura terracota — com as suas peças, 6 looks](looks/2026-11-calca-cenoura-terracota/) ✨
- [Calças jeans azul e preta — com as suas peças, 6 looks](looks/2026-11-calcas-jeans/) ✨
- [Calça de linho amarelo-manteiga — com as suas peças, 6 looks](looks/2026-11-calca-linho-manteiga/) ✨
- [Calça pantalona marrom canela — com as suas peças, 6 looks](looks/2026-11-calca-marrom-canela/) ✨
- [Saia micro plissada preto e off-white — com as suas peças, 6 looks](looks/2026-11-saia-plissada-pb/) ✨
- [Calça reta cinza espinha de peixe (Zara) — com as suas peças, 6 looks](looks/2026-11-calca-reta-cinza-zara/) ✨
- [Sobretudo rosa antigo (Lauren Ralph Lauren) — com as suas peças, 6 looks](looks/2026-11-sobretudo-rosa/) ✨
- [Saia plissada preta midi — com as suas peças, 6 looks](looks/2026-11-saia-plissada-preta/) ✨
- [Legging marrom chocolate — com as suas peças, 6 looks](looks/2026-11-legging-marrom/) ✨
- [Casaco de tricô grosso oversized — com as suas peças, 6 looks](looks/2026-11-casaco-trico-oversized/) ✨
- [Calça jeans preta flare (Modab) — refeitos + 2 novos](looks/2026-11-calca-jeans-preta-flare/) ✨
- [Suéter chenille cropped — jeitos de usar](looks/2026-11-sueter-chenille-cropped/) ✨
- [Camisa Max Mara como vestido-camisa](looks/2026-11-maxmara-vestido-camisa/) ✨
- [Casaco de tricô marrom (Shoulder) — cor certa](looks/2026-11-casaco-marrom-shoulder/) ✨
- [Compras novas Zara (casaco cinza, bota, camisa listrada)](looks/2026-11-compras-novas-zara/) ✨
- [✨ Ocasião especial: jantar com vestido de cetim preto](looks/2026-11-festa-vestido-cetim/)
- [📅 Semana 9–13 nov](looks/2026-11-semana-09-13/) ✨
- [Suéter felpudo creme (Zara) — com as suas peças, 6 looks](looks/2026-11-sueter-creme-zara/) ✨
- [Suéter felpudo marinho (Zara) — com as suas peças, 6 looks](looks/2026-11-sueter-marinho-zara/) ✨
- [Colete espinha de peixe bege (Emme) — com as suas peças, 6 looks](looks/2026-11-colete-espinha-bege/) ✨
- [Regata de veludo (Zara) — com as suas peças, 6 looks](looks/2026-11-regata-veludo-zara/) ✨
- [Body manga bufante (Iorane) — com as suas peças, 6 looks](looks/2026-11-body-bufante-preto/) ✨
- [Regata canelada preta (Shoulder) — com as suas peças, 6 looks](looks/2026-11-regata-canelada-shoulder/) ✨
- [Regata tricô gola alta preta — com as suas peças, 6 looks](looks/2026-11-regata-trico-gola-alta-preta/) ✨
- [Regata muscle preta (Insider) — com as suas peças, 6 looks](looks/2026-11-regata-muscle-preta/) ✨
- [Regata decote V chumbo — com as suas peças, 6 looks](looks/2026-11-regata-decote-v-chumbo/) ✨
- [Blusa transpassada preta (Emme) — com as suas peças, 6 looks](looks/2026-11-blusa-transpassada-preta/) ✨
- [Blusa raglã preta (Vista-me) — com as suas peças, 6 looks](looks/2026-11-blusa-raglan-preta/) ✨
- [Blusa gola alta bege rosado — com as suas peças, 6 looks](looks/2026-11-blusa-gola-alta-nude/) ✨
- [Conjunto tricô caramelo — com as suas peças, 6 looks](looks/2026-11-conjunto-trico-caramelo/) ✨
- [Camiseta boxy bege — com as suas peças, 6 looks](looks/2026-11-camiseta-boxy-taupe/) ✨
- [Blusa listrada P&B (Emme) — com as suas peças, 6 looks](looks/2026-11-blusa-listrada-pb/) ✨
- [Camisa de linho off-white (Amaro) — com as suas peças, 6 looks](looks/2026-11-camisa-linho-offwhite/) ✨
- [Colete de tricô off-white — com as suas peças, 6 looks](looks/2026-11-colete-trico-offwhite/) ✨
- [Camisa tecnológica oliva (Insider) — com as suas peças, 6 looks](looks/2026-11-camisa-tech-oliva/) ✨
- [Camisa de linho sálvia (Zara) — com as suas peças, 6 looks](looks/2026-11-camisa-linho-salvia/) ✨
- [Camisa fluida cinza (Zara) — com as suas peças, 6 looks](looks/2026-11-camisa-cinza-zara/) ✨
- [Blusa com babados (Anselmi) — com as suas peças, 6 looks](looks/2026-11-blusa-babados-anselmi/) ✨
- [Vestido-suéter curto (Zara) — com as suas peças, 6 looks](looks/2026-11-vestido-sueter-zara/) ✨
- [Camisa-jaqueta Max Mara — com as suas peças, 6 looks](looks/2026-11-camisa-jaqueta-maxmara/) ✨
- [Parka leve verde-oliva (Zara) — com as suas peças, 6 looks](looks/2026-11-parka-oliva-zara/) ✨
- [Blazer curto xadrez — com as suas peças, 6 looks](looks/2026-11-blazer-curto-xadrez/) ✨
- [Jaqueta utilitária preta — com as suas peças, 6 looks](looks/2026-11-jaqueta-utilitaria-preta/) ✨
- [Bomber off-white (Zara) — com as suas peças, 5 looks](looks/2026-11-bomber-couro-offwhite/) ✨
- [Casaquinho bouclé (Lemoncola) — com as suas peças, 6 looks](looks/2026-11-casaquinho-boucle/) ✨
- [Blazer off-white (Amaro) — com as suas peças, 6 looks](looks/2026-11-blazer-offwhite-amaro/) ✨
- [Blazer de malha cinza (Zara) — com as suas peças, 5 looks](looks/2026-11-blazer-malha-cinza/) ✨
- [Vestido longo listrado (Viviane Furrier) — com as suas peças, 6 looks](looks/2026-11-vestido-longo-listrado/) ✨
- [Vestido letreiro (Lança Perfume) — com as suas peças, 6 looks](looks/2026-11-vestido-letreiro-lanca/) ✨
- [Casaco-camisa marrom — com as suas peças, 6 looks](looks/2026-11-casaco-camisa-marrom/) ✨
- [Vestido floral verde (Ralph Lauren) — com as suas peças, 6 looks](looks/2026-11-vestido-floral-verde/) ✨
- [Vestido de lã cinza chumbo — com as suas peças, 6 looks](looks/2026-11-vestido-la-cinza/) ✨
- [Camisa-jaqueta de cotelê — com as suas peças, 6 looks](looks/2026-11-camisa-jaqueta-cotele/) ✨
- [Blazer pied-de-poule — com as suas peças, 6 looks](looks/2026-11-blazer-pied-de-poule/) ✨
- [Casaco de tricô com cachecol — com as suas peças, 6 looks](looks/2026-11-casaco-trico-cachecol/) ✨
- [Jaqueta jeans oversized — com as suas peças, 6 looks](looks/2026-11-jaqueta-jeans-oversized/) ✨
- [Jaqueta jeans branca — com as suas peças, 6 looks](looks/2026-11-jaqueta-jeans-branca/) ✨
- [Saia transpassada verde-menta — com as suas peças, 6 looks](looks/2026-11-saia-transpassada-verde/) ✨
- [Tech T-shirts gola redonda e V — com as suas peças, 6 looks](looks/2026-11-tech-tshirts-insider/) ✨
- [Regatas gola alta azul e oliva — com as suas peças, 6 looks](looks/2026-11-regatas-gola-alta-insider/) ✨
- [Jaqueta de camurça caramelo — com as suas peças, 6 looks](looks/2026-11-jaqueta-camurca-caramelo/) ✨
- [Suéter taupe — com as suas peças, 6 looks](looks/2026-11-sueter-taupe/) ✨
- [Camiseta gola alta cinza — com as suas peças, 6 looks](looks/2026-11-camiseta-gola-alta-cinza/) ✨
- [Parka preta — com as suas peças, 6 looks](looks/2026-11-parka-preta/) ✨
- [Camiseta preta com debrum — com as suas peças, 6 looks](looks/2026-11-camiseta-debrum-preta/) ✨
- [Calça marrom escuro — com as suas peças, 6 looks](looks/2026-11-calca-marrom/) ✨
- [Coletes preto curto e creme — com as suas peças, 6 looks](looks/2026-11-coletes-preto-e-creme/) ✨
- [Blusa de tricô marrom — com as suas peças, 6 looks](looks/2026-11-blusa-trico-marrom/) ✨
- [Calça de alfaiataria cinza mescla (H&M) — com as suas blusas, 6 looks](looks/2026-11-calca-cinza-hm/) ✨
- [Calça wide leg off-white (H&M) — com as suas blusas, 6 looks](looks/2026-11-calca-offwhite-hm/) ✨
- [Saia slip animal print — com as suas blusas, 6 looks](looks/2026-11-saia-slip-animal-print/) ✨
- [Blusa Wingsuit branca — street style, 6 looks](looks/2026-11-blusa-wingsuit-branca/) ✨
- [Blusa preta com renda — street style, 6 looks](looks/2026-11-blusa-renda-preta/) ✨
- [Polo de tricô com botões preta — street style, 6 looks](looks/2026-11-polo-botoes-preta/) ✨
- [Camisa acetinada preta — street style, 6 looks](looks/2026-11-camisa-acetinada-preta/) ✨
- [Polo de tricô Erica Candy — street style, 6 looks](looks/2026-11-polo-tricot-pistache/) ✨
- [Blazer preto trespassado — street style, 6 looks](looks/2026-11-blazer-preto-trespassado/) ✨
- [Camiseta listrada vermelha — rodada 2, peças variadas](looks/2026-11-camiseta-listrada-rodada-2/) ✨
- [Camiseta listrada vermelha — street style, 6 looks](looks/2026-11-camiseta-listrada-street/)
- [Jaqueta bomber preta — street style, 6 looks](looks/2026-11-jaqueta-bomber-street/) ✨
- [Saia creme em camadas — 15 looks](looks/2026-11-saia-creme-camadas/)

## Prompts prontos

- [Saia creme — 15 looks novos (rodada 2)](prompts/2026-11-07-saia-creme-15-looks-novos.md)
- [Jaqueta bomber preta — 9 looks (v2)](prompts/2026-11-07-jaqueta-bomber-preta-9-looks-v2.md)
- [Jaqueta bomber preta — street style (v3)](prompts/2026-11-07-jaqueta-bomber-preta-street-style-v3.md)
- [Camiseta listrada vermelha — street style](prompts/2026-11-07-camiseta-listrada-vermelha-street-style.md)
- [Camiseta listrada vermelha — rodada 2 (peças variadas)](prompts/2026-11-07-camiseta-listrada-rodada-2.md)
- [Blazer preto trespassado (Zara) — street style v2](prompts/2026-11-07-blazer-preto-trespassado-street-style.md)
- [Polo de tricô Erica Candy — street style](prompts/2026-11-07-polo-tricot-pistache-street-style.md)
- [Camisa acetinada preta (Shoulder) — street style](prompts/2026-11-07-camisa-acetinada-preta-street-style.md)
- [Polo de tricô com botões preta (Shoulder) — street style](prompts/2026-11-07-polo-botoes-preta-street-style.md)
- [Blusa preta com renda (Anne Fernandes) — street style](prompts/2026-11-07-blusa-renda-preta-street-style.md)
- [Blusa Wingsuit branca (Insider) — street style](prompts/2026-11-07-blusa-wingsuit-branca-street-style.md)
- [Saia slip animal print (H&M) — street style](prompts/2026-11-07-saia-slip-animal-print-street-style.md)
- [Calça wide leg off-white (H&M) — street style](prompts/2026-11-07-calca-offwhite-hm-street-style.md)
- [Calça de alfaiataria cinza mescla (H&M) — street style](prompts/2026-11-07-calca-cinza-hm-street-style.md)
- [Blusa slim de tricô marrom (Hering) — street style](prompts/2026-11-07-blusa-trico-marrom-street-style.md)
- [Coletes preto curto e creme — street style](prompts/2026-11-07-coletes-preto-e-creme-street-style.md)
- [Calça de alfaiataria marrom escuro — street style](prompts/2026-11-07-calca-marrom-street-style.md)
- [Camiseta preta com debrum (Morena Rosa) — street style](prompts/2026-11-08-camiseta-debrum-preta-street-style.md)
- [Parka preta com capuz de pelo (Amaro) — street style](prompts/2026-11-08-parka-preta-street-style.md)
- [Camiseta gola alta cinza (Zara) — street style](prompts/2026-11-08-camiseta-gola-alta-cinza-street-style.md)
- [Suéter Future Knit taupe (Insider) — street style](prompts/2026-11-08-sueter-taupe-street-style.md)
- [Jaqueta-camisa de camurça caramelo — street style](prompts/2026-11-08-jaqueta-camurca-caramelo-street-style.md)
- [Regatas gola alta Tech (Insider) azul e oliva — street style](prompts/2026-11-08-regatas-gola-alta-insider-street-style.md)
- [Tech T-shirts (Insider) gola redonda e gola V — street style](prompts/2026-11-08-tech-tshirts-insider-street-style.md)
- [Saia transpassada de linho verde-menta — street style](prompts/2026-11-08-saia-transpassada-verde-street-style.md)
- [Jaqueta jeans branca (Zara) — street style](prompts/2026-11-08-jaqueta-jeans-branca-street-style.md)
- [Jaqueta jeans oversized azul — street style](prompts/2026-11-08-jaqueta-jeans-oversized-street-style.md)
- [Casaco de tricô com cachecol bege (Shoulder) — street style](prompts/2026-11-09-casaco-trico-cachecol-street-style.md)
- [Blazer longo pied-de-poule — street style](prompts/2026-11-09-blazer-pied-de-poule-street-style.md)
- [Camisa-jaqueta de veludo cotelê (Zara) — street style](prompts/2026-11-09-camisa-jaqueta-cotele-street-style.md)
- [Vestido sem manga de lã cinza chumbo — street style](prompts/2026-11-09-vestido-la-cinza-street-style.md)
- [Vestido floral verde (Ralph Lauren) — street style](prompts/2026-11-09-vestido-floral-verde-street-style.md)
- [Casaco-camisa aveludado marrom — street style](prompts/2026-11-09-casaco-camisa-marrom-street-style.md)
- [Vestido letreiro preto (Lança Perfume) — street style](prompts/2026-11-09-vestido-letreiro-lanca-street-style.md)
- [Vestido longo listrado (Viviane Furrier) — street style](prompts/2026-11-09-vestido-longo-listrado-street-style.md)
- [Blazer de malha cinza (Zara) — street style](prompts/2026-11-09-blazer-malha-cinza-street-style.md)
- [Blazer off-white (Amaro) — street style](prompts/2026-11-09-blazer-offwhite-amaro-street-style.md)
- [Casaquinho de bouclé com paetês (Lemoncola) — street style](prompts/2026-11-09-casaquinho-boucle-street-style.md)
- [Bomber de couro sintético off-white (Zara) — street style](prompts/2026-11-09-bomber-couro-offwhite-street-style.md)
- [Jaqueta utilitária preta — street style](prompts/2026-11-09-jaqueta-utilitaria-preta-street-style.md)
- [Blazer curto xadrez — street style](prompts/2026-11-09-blazer-curto-xadrez-street-style.md)
- [Parka leve verde-oliva (Zara) — street style](prompts/2026-11-09-parka-oliva-zara-street-style.md)
- [Camisa-jaqueta off-white (Max Mara) — street style](prompts/2026-11-09-camisa-jaqueta-maxmara-street-style.md)
- [Vestido-suéter curto de tricô (Zara) — street style](prompts/2026-11-09-vestido-sueter-zara-street-style.md)
- [Blusa canelada com babados (Anselmi) — street style](prompts/2026-11-09-blusa-babados-anselmi-street-style.md)
- [Camisa fluida cinza (Zara) — street style](prompts/2026-11-09-camisa-cinza-zara-street-style.md)
- [Camisa de linho verde-sálvia (Zara) — street style](prompts/2026-11-09-camisa-linho-salvia-street-style.md)
- [Camisa tecnológica oliva (Insider) — street style](prompts/2026-11-09-camisa-tech-oliva-street-style.md)
- [Colete de tricô off-white — street style](prompts/2026-11-09-colete-trico-offwhite-street-style.md)
- [Camisa de linho off-white (Amaro) — street style](prompts/2026-11-09-camisa-linho-offwhite-amaro-street-style.md)
- [Blusa listrada preta e branca (Emme) — street style](prompts/2026-11-09-blusa-listrada-pb-street-style.md)
- [Camiseta boxy bege acinzentado — street style](prompts/2026-11-09-camiseta-boxy-taupe-street-style.md)
- [Conjunto cardigã + regata caramelo — street style](prompts/2026-11-09-conjunto-trico-caramelo-street-style.md)
- [Blusa de tricô gola alta bege rosado — street style](prompts/2026-11-09-blusa-gola-alta-nude-street-style.md)
- [Blusa de tricô raglã preta (Vista-me) — street style](prompts/2026-11-09-blusa-raglan-preta-street-style.md)
- [Blusa transpassada preta (Emme) — street style](prompts/2026-11-09-blusa-transpassada-preta-street-style.md)
- [Regata decote V cinza chumbo — street style](prompts/2026-11-09-regata-decote-v-chumbo-street-style.md)
- [Regata muscle preta (Insider) — street style](prompts/2026-11-09-regata-muscle-preta-street-style.md)
- [Regata de tricô gola alta preta — street style](prompts/2026-11-09-regata-trico-gola-alta-preta-street-style.md)
- [Regata canelada preta (Shoulder) — street style](prompts/2026-11-09-regata-canelada-shoulder-street-style.md)
- [Body manga bufante preto (Iorane) — street style](prompts/2026-11-09-body-bufante-preto-street-style.md)
- [Regata de veludo gola alta (Zara) — street style](prompts/2026-11-09-regata-veludo-zara-street-style.md)
- [Colete espinha de peixe bege (Emme) — street style](prompts/2026-11-09-colete-espinha-bege-street-style.md)
- [Suéter felpudo azul-marinho (Zara) — street style](prompts/2026-11-09-sueter-marinho-zara-street-style.md)
- [Suéter felpudo creme (Zara) — street style](prompts/2026-11-09-sueter-creme-zara-street-style.md)
- [Suéter chevron (Kookai) — street style](prompts/2026-11-09-sueter-chevron-kookai-street-style.md)
- [Body de veludo com costas de tule — street style](prompts/2026-11-09-body-veludo-tule-street-style.md)
- [Suéter meio-zíper listrado — street style](prompts/2026-11-09-sueter-meio-ziper-listrado-street-style.md)
- [Suéter laranja texturizado — street style](prompts/2026-11-09-sueter-laranja-texturizado-street-style.md)
- [Suéter listrado de cashmere (Abercrombie) — street style](prompts/2026-11-09-sueter-listrado-abercrombie-street-style.md)
- [Suéter de tranças (Anselmi) — street style](prompts/2026-11-09-sueter-trancas-anselmi-street-style.md)
- [Suéter oversized de chenille — street style](prompts/2026-11-09-sueter-chenille-oversized-street-style.md)
- [Conjunto texturizado caramelo — street style](prompts/2026-11-09-conjunto-caramelo-texturizado-street-style.md)
- [Suéter listrado com pala preta (City) — street style](prompts/2026-11-09-sueter-listrado-pala-preta-street-style.md)
- [Suéter rosa queimado — street style](prompts/2026-11-09-sueter-rosa-queimado-street-style.md)
- [Suéter camelo (Shoulder) — street style](prompts/2026-11-09-sueter-camelo-shoulder-street-style.md)
- [Conjunto capa + calça creme (Lucy in the Sky) — street style](prompts/2026-11-09-conjunto-capa-creme-street-style.md)
- [Suéter color block (Banana Republic) — street style](prompts/2026-11-09-sueter-color-block-banana-street-style.md)
- [Saia curta com barra de pégasos (Lança Perfume) — street style](prompts/2026-11-09-saia-pegasos-lanca-perfume-street-style.md)
- [Saia lápis preta de malha — street style](prompts/2026-11-09-saia-lapis-preta-street-style.md)
- [Saia lápis cinza chumbo — street style](prompts/2026-11-09-saia-lapis-cinza-street-style.md)
- [Calça espinha de peixe marrom — street style](prompts/2026-11-09-calca-espinha-de-peixe-street-style.md)
- [Short de alfaiataria risca de giz — street style](prompts/2026-11-09-short-risca-de-giz-street-style.md)
- [Short acetinado preto (Calvin Klein) — street style](prompts/2026-11-09-short-acetinado-calvin-klein-street-style.md)
- [Short de alfaiataria xadrez — street style](prompts/2026-11-09-short-xadrez-street-style.md)
- [Saia envelope marinho estampada — street style](prompts/2026-11-09-saia-envelope-estampada-street-style.md)
- [Saia preta transpassada (Max Mara) — street style](prompts/2026-11-09-saia-preta-max-mara-street-style.md)
- [Calça saruel fluida cinza (Zara) — street style](prompts/2026-11-09-calca-saruel-zara-street-style.md)
- [Calça cenoura terracota — street style](prompts/2026-11-09-calca-cenoura-terracota-street-style.md)
- [Calças jeans azul e preta — street style](prompts/2026-11-09-calcas-jeans-street-style.md)
- [Calça de linho amarelo-manteiga com fenda — street style](prompts/2026-11-09-calca-linho-manteiga-street-style.md)
- [Calça pantalona marrom canela — street style](prompts/2026-11-09-calca-marrom-canela-street-style.md)
- [Saia micro plissada preto e off-white — street style](prompts/2026-11-09-saia-plissada-pb-street-style.md)
- [Calça reta cinza espinha de peixe (Zara) — street style](prompts/2026-11-09-calca-reta-cinza-zara-street-style.md)
- [Sobretudo rosa antigo (Lauren Ralph Lauren) — street style](prompts/2026-11-09-sobretudo-rosa-ralph-street-style.md)
- [Saia plissada preta midi — street style](prompts/2026-11-09-saia-plissada-preta-midi-street-style.md)
- [Legging marrom chocolate — street style](prompts/2026-11-09-legging-marrom-street-style.md)
- [Casaco de tricô grosso oversized — street style](prompts/2026-11-09-casaco-trico-oversized-street-style.md)
- [Calça jeans preta flare — street style](prompts/2026-11-09-calca-jeans-preta-flare-street-style.md)
- [Suéter chenille cropped — street style](prompts/2026-11-09-sueter-chenille-cropped-street-style.md)
- [Max Mara como vestido-camisa — street style](prompts/2026-11-09-maxmara-vestido-camisa-street-style.md)
- [Compras novas Zara — street style](prompts/2026-11-09-compras-novas-zara.md)
- [Festa: vestido de cetim preto](prompts/2026-11-14-festa-vestido-cetim-preto.md)
- [Morina · trabalho (21/11)](looks/2026-11-morina-trabalho/)
- [Morina · trabalho-2 (21/11)](looks/2026-11-morina-trabalho-2/)
- [Morina · trabalho-3 (21/11)](looks/2026-11-morina-trabalho-3/)
- [Morina · trabalho-4 (21/11)](looks/2026-11-morina-trabalho-4/)
- [Morina · trabalho-5 (21/11)](looks/2026-11-morina-trabalho-5/)
- [Morina · especiais (21/11)](looks/2026-11-morina-especiais/)
- [Polo oliva (desejo)](looks/2026-12-polo-oliva/)
- [Sandália pescador (desejo)](looks/2026-12-sandalia-pescador/)
- [Promoção Zara · dez/2026](looks/2026-12-zara-promo/)

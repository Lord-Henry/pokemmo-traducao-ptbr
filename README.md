# Repositório de traduções PT-BR específicas de jogos de Pokémon, para PokéMMO

Esse repositório tem como objetivo agrupar e distribuir traduções PT-BR específica dos jogos de Pokémon de GBA e NDS suportados pelo PokéMMO.

Por padrão, ao setar o idioma do PokéMMO para PT-BR, apenas os menus, parte da interface e os textos exclusivos do PokéMMO são traduzidos. O restante dos textos, como os nomes dos movimentos e itens, bem como o modo história de cada região específica (Kanto, Johto, Hoenn, Sinnoh e Unova), ficam todos em inglês.

Uma forma de amenizar isso é carregando o Pokémon Black com uma tradução PT-BR, como [esta do grupo Elite dos Quatro Traduções](https://e4t.com.br/projetos/projeto-preto-branco/) por exemplo, o que ao menos traduz todos os textos da região Unova, juntamente com os nomes de movimentos, itens, naturezas, habilidades, descrições de Pokémon e diálogos de batalhas. O mesmo vale para o Pokémon Platinum com uma tradução PT-BR, como [esta também do grupo Elite dos Quatro Traduções](https://e4t.com.br/downloads/pokemon-platina/), que traduz os textos da região Sinnoh. No entanto, isso nem sempre se aplica para as outras regiões, especialmente para os jogos de GBA Pokémon FireRed e Emerald, cujas traduções foram feitas em roms incompatíveis com o PokéMMO.

A ideia desse repo é tentar portar as traduções de Pokémon restantes para o PokéMMO, e manter persistido os arquivos XML de strings para serem carregados no PokéMMO, assim aplicando a localização para cada uma das regiões. Para mais informações, leia as seções abaixo, para cada uma das cinco regiões suportadas.

Há opção de escolher entre nomes de itens/movimentos/naturezas/habilidades em português ou em inglês. O arquivo "Editados/dump_strings_pt-BR.xml" contém esses termos em português, enquanto que o "Editados/dump_strings_pt-BR_IMNA_ingles.xml" contém esses termos em inglês.

## Kanto (Pokémon FireRed)

Para Kanto, a tradução usada foi [a do Breno, lançada em Abril de 2026](https://www.romhacking.net.br/index.php?topic=3337.0). Ela foi feita em cima da versão 1.1 das roms do FireRed/LeafGreen, sendo incompatível com o PokéMMO que só suporta a 1.0 do FireRed.

Para isso, extraí e passei para o Breno o arquivo "dump_BPR.xml" original, extraído direto pelo PokéMMO, com textos de Kanto em inglês. O Breno, tendo em mãos os arquivos do seu projeto de tradução, elaborou uma estratégia programática de extrair os textos traduzidos para um arquivo XML no formato esperado pelo PokéMMO. O resultado disso é o arquivo "dump_BPR_pt-BR.xml", que contém todos os textos da região de Kanto traduzidos para PT-BR, prontos para serem carregados pelo PokéMMO.

Algumas adaptações menores foram feitas no texto, como a remoção de palavras e frases que mudavam de acordo com o gênero do personagem. A maioria delas foi adaptada para ficar unissex, de modo a soar igual tanto pra jogadores com avatares masculinos como femininos. No mais, todo o restante do texto está igual como na tradução.

## Johto (Pokémon HeartGold)

Para Johto, a tradução usada foi [a do Zambrakas](https://romhackers.org/traducoes/portatil/nintendo-ds/pokemon-heartgold-version-ptp/). Ela não está completa, estando num estado que ora há textos em português, ora em espanhol, ora mantidos em inglês. E mesmo as linhas em português parecem ter sido feitas pesadamente com Google Translate sem uma revisão plena. Eu a incluí apenas para fins de completude, mas idealmente planejamos fazer uma iniciativa de tradução do zero desse jogo.

Os textos traduzidos do HeartGold foram extraídos diretamente pela interface do PokéMMO, e estão no arquivo "dump_IPK_0_pt-BR.xml".

## Hoenn (Pokémon Emerald)

Para Hoenn, a tradução usada foi [a do Zambrakas](https://romhackers.org/traducoes/portatil/game-boy-advance/pokemon-emerald-version-zambrakas/). É a mais completa que existe no momento, contendo a grande maioria dos textos traduzidos, e nomes de movimentos/itens/naturezas/habilidades traduzidos, embora não seguindo os mesmos padrões das traduções mais recentes. Está aceitável, mas não completa, e futuramente há planos para portar a tradução nova do Pokémon Omega Rubi / Alpha Sapphire de 3DS, para o Pokémon Emerald de GBA.

Os textos traduzidos do Emerald foram extraídos diretamente pela interface do PokéMMO, e estão no arquivo "dump_BPE_pt-BR.xml".

## Sinnoh (Pokémon Platinum)

Para Sinnon, como já citado anteriormente, a tradução usada foi [a do grupo Elite dos Quatro Traduções](https://e4t.com.br/traducoes/pokemon-platina/). É uma boa tradução, lançada um ano antes da tradução do Pokémon Black pelo mesmo grupo, consequentemente herdando das mesmas terminologias e padronizações. Ainda contém alguns erros ortográficos menores aqui e ali, mas está totalmente funcional.

Os textos traduzidos de Sinnoh foram extraídos diretamente pela interface do PokéMMO, e estão no arquivo "dump_CPU_0_pt-BR.xml". No entanto, o PokéMMO utiliza apenas os diálogos do modo história da região de Sinnoh nesse script, não fazendo uso de outras coisas como textos de batalha, nomes de itens/movimentos/naturezas/habilidades, etc.

Embora eu não tenha jogado Sinnoh no PokéMMO até o final, em tese é possível jogar do começo ao fim em português, sem erros ou diálogos faltantes.

## Unova (Pokémon Black)

Para Unova, como já citado anteriormente, a tradução usada foi [a do grupo Elite dos Quatro Traduções](https://e4t.com.br/projetos/projeto-preto-branco/). É uma tradução excelente, fazendo uso de terminologias e padronizações bastante similares às presentes em títulos oficiais como Pokémon Go e Pokémon TGC. É dessa tradução que o PokéMMO pega não somente os textos do modo história da região de Unova, como também todos os nomes de itens/movimentos/naturezas/habilidades.

Embora eu não tenha jogado Unova no PokéMMO até o final, em tese é possível jogar do começo ao fim em português, sem erros ou diálogos faltantes. Mas no que tange a menus, telas de batalhas e afins, estão todos em português oriundos dessa tradução, e tem funcionado muito bem em jogatinas minhas pelas regiões de Kanto, Johto e Hoenn.

# Créditos

- Breno: Tradução do Pokémon FireRed, cobrindo a região de Kanto.
- Zambrakas: Traduções dos jogos Pokémon Emerald e Pokémon HeartGold, cobrindo as regiões de Johto e Hoenn.
- Maldonny, Kosmus e Shokai: Tradução do Pokémon Platinum, cobrindo a região de Sinnoh.
- Hareon, Kosmus, Kamikaze496, Hentai-san e FiLLiP: Tradução do Pokémon Black, cobrindo a região de Unova.
- LookImDavid: Criação do XML opcional com nomes de itens/movimentos/naturezas/habilidades em inglês.

# Como aplicar as traduções no PokéMMO

Antes de seguir com as instruções específicas para plataforma, certifique-se de:

- Ter importado as ROMs dos jogos originalmente em inglês. Não precisa usar ROMs traduzidas, pois elas poderiam conflitar com os arquivos XML.
- Ter setado o idioma padrão do PokéMMO para **Português Brasileiro**, indo em `Settings -> Language -> Client Language`. Precisa reiniciar o PokéMMO para surtir efeito também.

Tenha em mente também que as instruções podem variar com o tempo, em caso de atualizações nos menus do PokéMMO que movam de lugar determinados elementos da interface.

## Windows / Linux

1. Baixe os arquivos .xml da pasta "Editados"
2. Copie-os para dentro de `PokeMMO\data\strings\`, porém atentando-se para escolher apenas um dos arquivos de "dump_strings":
    - Caso queira nomes de itens/movimentos/naturezas/habilidades em português, escolha o "dump_strings_pt-BR.xml".
    - Caso queira nomes de itens/movimentos/naturezas/habilidades em inglês, escolha o "dump_strings_pt-BR_IMNA_ingles.xml".
2. Reinicie o PokéMMO e verifique se os textos estão em português como esperado.

## Android / iOS

Em dispositivos Android ou iOS, as versões mais novas desse sistema operacional não permitem acessar as pastas internas do PokéMMO sem root ou jailbreak, então o processo de aplicação das traduções é um pouco diferente:

1. Baixe todos os arquivos .xml da pasta "Editados", e extraia-os para uma pasta comum do armazenamento do seu celular.
2. Toque no ícone de menu do canto superior direito da tela, e selecione a opção "Gerenciar Client".
3. Toque no botão "Importar Strings".
4. Selecione e importe os arquivos .xml do item 2 **um por um**, porém atentando-se para escolher apenas um dos arquivos de "dump_strings":
    - Caso queira nomes de itens/movimentos/naturezas/habilidades em português, escolha o "dump_strings_pt-BR.xml".
    - Caso queira nomes de itens/movimentos/naturezas/habilidades em inglês, escolha o "dump_strings_pt-BR_IMNA_ingles.xml".
5. Reinicie o PokéMMO e verifique se os textos estão em português como esperado.
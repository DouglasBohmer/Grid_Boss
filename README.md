# Grid Boss Releases e Mods

Repositório público usado para publicar instaladores e pacotes de atualização do Grid Boss.

Use também para fazer download e upload de mods do jogo!

Como instalar o programa:

1. Vá até a última versão de release;
2. Faça o download do "GridBoss-Setup-vX.X.X.exe";
3. Após baixar o arquivo basta roda-lo;
4. O sistema irá baixar novas atualizações de forma automática.

## Identificação da equipe

Cada registro de `equipes.json` precisa de um ID estável, nome completo e apelido preenchido. Por exemplo, a equipe com `"id": "penske"` usa `"nome": "Team Penske"` e `"apelido": "Penske"`. O menu usa o apelido. A sede mostra o nome completo e a imagem indicada em `arquivos.logo`. A central de mods permite alterar os apelidos locais para novas carreiras.

O regulamento usa `info.categoria` e `info.logo` na seleção de campeonato. Em `economia`, informe `equipesDeFabrica` com os IDs que usam motor próprio, `multaTrocaMotor` e `descontoBienalPiloto` como frações e `espacosPatrocinio` para pacotes que oferecem patrocinadores. No calendário, `idCircuito` identifica o traçado local quando disponível.

A edição de navegador incorpora os pacotes ao gerar o jogo. As alterações de apelidos feitas no jogo ficam na sessão local. Os pacotes que incluem patrocinadores devem declarar `economia.prazosPatrocinioMeses` e um fator por espaço em `economia.multiplicadoresPatrocinio`. Cada fator se aplica à mensalidade, às luvas, aos bônus de objetivo e a `valorPorPonto` quando disponível.

## Configuração da IA no navegador

O bloco `estrategia` de `regras.json` contém os cinco ritmos com efeito sobre tempo, desgaste, consumo e risco, os compostos disponíveis e os parâmetros de classificação, disputa e safety car. Os arquivos existentes trazem exemplos de calibração. As medidas de tempo estão em segundos, o consumo em kg/km e o desgaste em pontos percentuais por km, antes dos fatores da pista.

Quando `corrida.compostosDiferentesObrigatorios` está ativo, cadastre ao menos dois compostos com nomes distintos. Para reabastecimento, configure a capacidade inicial em kg e o tempo extra de abastecimento completo e parcial. Ao gerar o pacote, rode `node web/testes-ia.cjs` na raiz do jogo para testar a estratégia com os dados incorporados.

## Treino livre e notas dos pilotos

Em `regras.json`, `escalaPilotos` multiplica as notas do piloto ao carregar a carreira. Use um fator maior que zero e no máximo 1. O jogo arredonda o resultado uma vez. Os arquivos de pilotos guardam as notas originais. A F1 usa 1, a Indy usa 0,86 e a NASCAR usa 0,84. A escala afeta a nota geral, ritmo, preparo físico, largada, defesa, ultrapassagem e habilidades em mistos, rua e chuva. Experiência, agressividade e habilidade em ovais são independentes.

O bloco `treino` define `duracaoSegundos` e a lista crescente `precisao`. Em cada faixa, `minVoltas` é o primeiro número de voltas que ativa o percentual `valor`. Os quatro regulamentos usam 3.600 segundos e os pares 1/40, 2/60, 6/75 e 11/90. A precisão depende das voltas concluídas com o mesmo piloto, composto, ritmo e carga. Cada saída começa com pneus novos e consome o tempo da equipe.

Os fatores `erroTempo` e `erroConsumo` limitam o desvio das estimativas em relação à amostra, multiplicados por 1 menos a precisão em fração. O segundo fator vale para desgaste e consumo. A vida útil projetada vai até `estrategia.limitePneu` e a autonomia usa a carga testada. Rode `node web/testes-treino.cjs` depois de gerar o pacote para conferir limites, perfis e retomada de saves.

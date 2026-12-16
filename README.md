# Pulso · Indicadores hospitalares

Dashboard interativo de portfólio com HTML, CSS e JavaScript. Desenvolvido com auxílio do Codex. **Todos os dados são fictícios.** Não representa qualquer instituição.

[Baixar painel para abrir no navegador](https://raw.githubusercontent.com/Gstvh2/pulso-hospitalar/main/index.html) · [Base para importar no Power BI](dados.csv)

Salve o arquivo index.html e abra-o no navegador. Não precisa instalar pacotes nem iniciar um servidor. O HTML contém os dados básicos e simula os demais campos com semente fixa. O CSV é uma cópia da base expandida, com separador ponto e vírgula. Alterá-lo não modifica o painel.

## Como explorar

- **Visão geral** mostra volume diário, espera média, P90 e ocupação. Selecione Manhã para reproduzir 2.677 visitas com P90 de 48 minutos.
- **Internações** cruza entradas e altas, incluindo as altas previstas em abril. A permanência é a diferença em dias entre as duas datas.
- **Financeiro** estima receita, custo, resultado e margem pela data de entrada.
- **Procedimentos** compara os tipos de atendimento e as especialidades.

A tabela permite pesquisar o código simulado, ordenar por entrada e exportar em CSV. O censo de leitos responde só ao setor e à data final. Uma internação ocupa leito se a entrada já ocorreu e a alta é posterior ao dia do censo. A capacidade simulada é de 80 leitos. A série começa sem internações anteriores ao trimestre.

## Base simulada

As datas, os turnos e os minutos de espera vêm da [simulação em pandas](https://github.com/Gstvh2/portfolio/blob/main/analise.py). A base contém 5.964 visitas de janeiro a março de 2026, incluindo 1.154 internações. Há um procedimento principal por visita.

No CSV, d indica entrada, w é a espera em minutos, esp é a especialidade, med identifica a equipe fictícia e proc indica o procedimento. days registra a permanência em dias, com zero para atendimento sem internação. bill e cost são receita e custo simulados em reais. Use id como texto para manter o prefixo SIM.

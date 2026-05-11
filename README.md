# Criando um Dashboard de Vendas do Xbox com Excel

O objetivo deste desafio é criar um dashboard de vendas, com foco na organização e visualização de dados. O objetivo é transformar dados brutos em informações visuais claras e úteis, permitindo uma análise eficaz do desempenho de vendas e a tomada de decisões baseadas em dados, demonstrando técnicas independentes da tecnologia usada de como você orgaza e raciocina sobre um problema.
Um dashboard (ou painel de controle) é uma interface gráfica que compila e visualiza as principais informações, indicadores-chave de desempenho (KPIs) e métricas de um negócio em uma única página. Ele funciona como um centro de comando, transformando dados complexos em informações visuais, dinâmicas e de fácil leitura para facilitar tomadas de decisão rápidas.

## Método ABCDE (método de organização pessoal)

Organização do projeto com as seguintes pastas(ou abas) que podem ter subpastas:

- A - Assets (todos os recursos - imagens, vídeos, áudios, paletas de cores...).
- B - Bases (dados para gerar a dashboard principal ou outras medidas).
- C - Cálculos (meio de campo que processa dados para transformar em informações).
- D - Dashboard (Painel visual).
- E - Extras (outros elementos - pdf, documentação, etc.).

## Organização do arquivo base inicial

Arquivo inicial dado para o exercício, reproduzido neste repositório em TODO.
O arquivo contem algumas abas pré-definidas: Assets (paletas de cores, logos e ícones), Bases (base de dados de assinaturas oferecidas pela Xbox Cloud já trabalhados, em reais, com vários serviços de assinatura oferecidos), Cálculos(vazia), Dashboard (vazia).
Serão trabalhadas as abas de Cálculos e a Dashboard.
A dashboard inicial (ponto de partida) está em /arquivos excel/base.xlsx

## Transformando dados em informações

Dado: um valor que não responde por si mesmo uma pergunta de negócio.
Informação: pergunta de negócio respondida por uma análise de dados específica.

Perguntas:

- Qual o faturamento total de vendas de planos anuais contendo todas as assinaturas agregadas
- Qual o faturamento total de vendas de planos anuais, separado por auto-renovação não é por auto-renovação.

Foi criada uma tabela dinâmica a partir dos dados em Bases para responder a pergunta de negócio, sendo realizada a filtragem com os dados relevantes para responder às Perguntas

![Tabela dinâmica](images/01-primeiros_calculos.png)

## Data view: gráficos dinâmicos e filtros visuais

Recomendação de livro: "Não me faça pensar", por Steve Krug. Traz muito do pensamento crítico e ajuda você a se questionar para tornar uma informação visual e clara. Útil para a área de dados, apesar de focar em web e mobile.
Quote do livro: "Saber o básico de usabilidade o ajudará a identificar os problemas por conta própria - e o ajudará a manter isso em vista prioritariamente."

## Criando os gráficos da Dashboard

Perguntas de negócio respondidas:

- Qual o faturamento total de vendas de planos anuais contendo todas as assinaturas agregadas?

- Qual o faturamento total de vendas de planos anuais, separado por auto-renovação ou que não é por auto-renovação?

- Qual é o total de vendas de assinaturas do EA Play?

- Faturamento total de assinaturas do Minecraft Season Pass.

Criação de um gráfico dinâmico baseado na tabela dinâmica.

![Gráfico dinâmico](images/02-grafico-dinamico.png)

O próximo passo é transferir as visualizações para o Dashboard, que é onde o criente irá interagir.
Zona negativa: parte que você não quer que chame atenção (utilize cores mais escuras).

![Dashboard inicial](/images/03-dashboard-comeco.png)

Big number: é um número exibido de forma visua, através de um card ou outro recurso

![Big Number](/images/04-dashboard-big-number.png)

Resultado final:

![Resultado final](images/05-resultado-final.png)

A dashboard final está em /arquivos excel/resultado final.xlsx

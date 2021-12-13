# Ciclo 1

1) Conversa com o cliente. Criação da organização no Github. Forks projeto em nossa organização. Instalação e configuração dos ambientes admin/website/app. Definição dos horários com o grupo.

2) Realização do início da Issue #121 em Grupo onde foram incluídas animações com Lottie. Foi feito em grupo com o objetivo de todos começarem a se habituar com o ambiente de desenvolvimento e a linguagem de programação

# Ciclo 2

3) Nos dividimos em 3 equipes e cada uma escolheu uma issue para desenvolver. Fiquei no time com a Melissa e o Lucca e pegamos a issue #127 de filtros de classificações adicionais de pratos. Nos reunimos 2x por semana e no início tivemos dificuldade para entender e acessar o appjusto no modo de desenvolvedor. Por ser windows a compatibilidade  na minha máquina não estava legal e tentei o WSL que ajudou em partes mas não dava pra usar o ADB para conectar no celular, então instalei todo ambiente no linux em dual boot. 
Após o ambiente ser normalizado nas outras reuniões começamos a investigar o filtro e entender se a issue era pra criar o filtro ou ajustar ele, identificamos que o filtro existia, porém não funcionava. Ao ficarmos em dúvida em como o filtro funcionava no react, pedimos uma reunião com o Pedro e foi nos informado que essa issue era mais complicada do que aparentava e devia ser resolvida em partes no backend, o que estava fora do nosso alcance, então partimos para outra issue.
Pegamos a issue #121 que trata sobre a adição de ícones animados usado a biblioteca Lottie. Começamos entendendo os locais onde poderíamos colocar essas animações. O time inteiro já havia se reunido no início e iniciado a issue padronizando a chamada do Lottie no script, então nosso subgrupo ficou encarregado de utilizar e aplicar os ícones nas páginas. Identificamos 2 pontos que poderíamos colocar os ícones animados e adicionamos. Existem mais 2 ícones que devem ser adicionados, porém para identificar o local que deverá ser exibido precisamos adentrar o appjusto em testes de modo a fazer algum pedido/encomenda e estamos verificando com o Pedro como proceder em quesitos de disponibilidade de entregador em modo de desenvolvedor e questões de cartão de crédito para efetuar os pedidos.

4) Realização de atividade em conjunto no Metro: https://metroretro.io/board/LBCEOR4RFDNI#. 

# Ciclo 3

5) Reuniões com subgrupos para dar continuidade a resolução das issues. No total aplicamos as animações em 5 telas, utilizando 4 das 5 animações disponibilizadas. Ainda não achamos o local, dentro do aplicativo que contém a animação que falta, porém estamos tentando entrar em contato com o dono do aplicativo para ele nos informar a tela para alterarmos no código. Há uma dificuldade para acessar algumas telas devido que precisam estar com restaurantes disponíveis ou entregadores disponíveis e isso no ambiente de desenvolvimento é dificultado e ainda não conseguimos prosseguir.

6) Conversa com o cliente, para validação das funcionalidades implementadas. Na conversa com o Pedro mostramos as telas em que foram feitas as alterações e ele opinou sobre a utilidade das animações em cada uma das telas. 
Nesta conversa também nos foi apresentado o Figma do AppJusto contendo todas telas do aplicativo, o que nos ajuda, devido que há uma limitação na utilização para acessar determinadas telas devido ao funcionamento do aplicativo por si só. Assim, essas telas ajudarão para identificar onde existem pontos restantes para aplicar as animações e também ajudarão em outras futuras tasks.
Nesta conversa também nos foi apresentado e concedido acesso ao Firebase que é o local onde estão armazenados os dados do AppJusto, para que a gente possa acessar os arquivos e utiliza na versão de desenvolvimento.
Nesta conversa também nos foi apresentado o mecanismo de envio de mensagens push pelo expo no sistema android.

7) Conversa com o Pedro para o entendimento em detalhes dos requisitos para a resolução de outras issues que estão disponíveis. O Pedro apresentou outras possíveis issues para que possamos prosseguir no restante dos ciclos. Identificamos 3 possíveis issues e estamos começando a estudar qual será a issue que podemos atacar melhor.

# Ciclo 4

8) Decisão da tentativa de resolução da issue [#124](https://github.com/appjusto/app/issues/124). Reunião do subgrupo via discord para entender o problema verificando no Figma quais telas tinham o Toast e verificar em qual parte do código é chamado o Toast e como é chamado. Foi feito um estudo e identificado que o Toast é disparado via Redux no React utilizando um arquivo Toast.tsx que cria o componente "html". Para a próxima etapa é necessário verificar se há alguma forma de identificar nesse processo que o teclado está aberto e mudar uma propriedade CSS do Toast para que a posição mude.

9) Criação de uma nova branch (feat/toast-above-keyboard) e desenvolvimento do código para alterar a posição do toast caso o teclado esteja aberto no momento. 
Para o desenvolvimento foi estudado como é possível verificar que o teclado está aberto, através de um listener no React. Após esse estudo foi implementado o código, que está numa classe chamada "KeyboardListener", que adiciona o listener, com uma variável servindo de Flag para orientar o toast. 
Na interface do ToastState foi adicionado uma nova propriedade booleana "keyboardIsOpen" para orientar a posição do toast, que está setada como "false" a princípio.
Para que a posição do toast seja alterada é preciso importar a variável flag e a classe comentadas anteriormente, após isso é necessário adicionar o componente ao código e utilizar a variável como condicional para alterar a propriedade que vai nos argumentos da função showToast que é disparada por um Dispatch.
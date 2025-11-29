# Detalhamento SpeedZone

## wwwroot 
<img width="430" height="683" alt="image" src="https://github.com/user-attachments/assets/6f71c08f-3043-481d-9a59-56796a8b80c7" /><br>
Nesta pasta ficaram as pastas contendo as imagens, os arquivos de estilização em CSS e os arquivos de código em JS para dar algumas funcionalidades adicionais no sistema. <br/>

### CSS
Nós separamos a parte de estilização em vários arquivos em CSS, cada qual representando o código para uma página. Com isso, fica mais fácil a manutenção do código durante o desenvolvimento do trabalho. <br/>

### JS
O mesmo foi feito com o código em JS, os arquivos foram separados por funções das páginas.

## Controllers
<img width="458" height="177" alt="image" src="https://github.com/user-attachments/assets/76041f62-cc51-4659-83bd-150368861ced" /><br>
Nós organizamos o sistema em 5 controllers, a Home, onde ficam as páginas iniciais, Pagamento, onde está as telas e funções de pagamento, Pedido, que abriga a tela de compras e resumo do pedido, Personalização que possui a tela das marcas e a de personalização propriamente dito, e por fim Usuário, que contém a tela e as funcionalidades do cadastro e login do cliente

### Home
<img width="733" height="334" alt="image" src="https://github.com/user-attachments/assets/2fee1747-fffb-4e2f-a6f3-4bc717faf216" /><br>
Esse código inicia a Controller e cria a ação para as Views. Ele se mantém em todos os outros controller, vai diferir apenas os nomes das View e o da Controller. 

### Pagamento
<img width="775" height="586" alt="image" src="https://github.com/user-attachments/assets/816490f7-c672-4603-bf33-7fa3c5c89241" /><br>
Além do código padrão inicial, algumas Controllers vão ter funções específicas e vão necessitar de construtores, que instanciam nesse caso uma Interface, que será detalhada mais para frente, e também precisam do par GET e POST da View, onde o primeiro apenas cria a View normalmente e o segundo envia algum dado, nesse caso um formulário contendo as informações do cartão para cadastrar no banco de dados.

### Usuário
<img width="939" height="208" alt="image" src="https://github.com/user-attachments/assets/4d1ade0b-4a09-4ac1-805d-47c6395bd499" />
A Controller do usuário é um pouco mais complexa. O construtor dele instancia tanto a Interface do cliente quando o repositório que contem a parte do login e controle de sessão.
<br/>
<br/>

<img width="1297" height="544" alt="image" src="https://github.com/user-attachments/assets/ff661f10-cd7d-4f62-a745-6921cd4a327a" />
Temos a View de login que usa a classe Usuario para fazer login com os atributos de e-mail e senha. Nela é feita uma verificação para ver se o login foi realizado, caso tenha sido, ele muda a sessão da página, caso tenha falhado, ele exibe uma mensagem pro usuário falando para verificar os dados e inserir corretamente.
<br/>
<br/>

<img width="541" height="348" alt="image" src="https://github.com/user-attachments/assets/d1b7f311-8741-4da8-bbfb-aed722ef72b4" /><br>
A parte de cadastro do usuário segue o mesmo código de cadastro do cartão, a diferença vai ser de qual repositório vem o método de cadastro.

### Pedido
<img width="1277" height="256" alt="image" src="https://github.com/user-attachments/assets/51b8baf0-5347-4093-b063-0cb697d37576" />
No caso da Controller Pedido, ela precisou de três instâncias no construtor, uma pra Interface do pedido, outra do cliente e outra para o repositório do login.
<br>
<br>

<img width="920" height="486" alt="image" src="https://github.com/user-attachments/assets/a8543de4-0265-4e13-8908-1da835e94c19" />
A View resumo vai retornar o método "ObterTodosPedidos" que vai listar todos os atributos escolhidos pelo cliente e listar eles na View (essa parte vai ser mostrada mais para frente).
<br>
Já a View da compra confere se o usuário está logado, se ele estiver ele retorna para a View e exibe o nome do cliente além de outras informações, senão, ela o direciona a página de login.

## Libraries
<img width="304" height="147" alt="image" src="https://github.com/user-attachments/assets/42926ed8-80ed-4b79-8b16-70fea03e663e" /><br>
Aqui foi criado a pasta do Login e da Sessão, sendo uma servindo para armazenar os métodos de Login e GetUsuario, e a outra para gerenciar a sessão.

### LoginUsuario
Define a classe LoginUsuario, responsável por salvar um usuário logado na sessão e recuperar esse usuário depois. Ela faz isso transformando o objeto Usuario em JSON (serialização) para armazenar na sessão, e depois convertendo de volta para objeto (deserialização).
<br>
<br>
<img width="694" height="268" alt="image" src="https://github.com/user-attachments/assets/5840039e-7b9f-4337-a3a9-9577c2fffe67" /><br>
Esse código possui uma chave usada para guardar o usuário dentro da sessão, além disso ele instancia um objeto no construtor responsável por manipular a sessão.
<br>
<br>

<img width="831" height="476" alt="image" src="https://github.com/user-attachments/assets/2ccdefc8-deb3-4e2a-be1a-2c8a5e8d4fb3" />
<br>
Aqui temos os métodos de Login e GetUsuario. O primeiro vai converter o objeto Usuario em JSON para que ele possa ser armazenado na sessão. Já o segundo verifica se já tem um usuário salvo na sessão, se existir, esse converte novamente o JSON para o objeto Usuario e retorna ele, porém se não tiver ninguém salvo, ele retorna um valor nulo.

### Sessao
<img width="706" height="264" alt="image" src="https://github.com/user-attachments/assets/643e8458-a3c1-4ca1-8fcc-47ad5cb0883b" />
<br>
ASP.NET Core injeta automaticamente o IHttpContextAccessor no construtor, então ele é guardado na variável "_context" para ser usado nos métodos da classe. Isso permite que a classe possa ler, escrever e remover valores da sessão
<br>
<br>

<img width="822" height="528" alt="image" src="https://github.com/user-attachments/assets/c1c7f496-f86f-4e63-809f-d38303439d04" /><br>
<img width="1004" height="557" alt="image" src="https://github.com/user-attachments/assets/b44dff5d-6e95-4919-afca-972f8eb3de0c" /><br>
Esses são todos os métodos usados na classe da Sessao, cada qual com a sua função.

## Models
<img width="300" height="211" alt="image" src="https://github.com/user-attachments/assets/0b3f9607-3d7b-4db8-96f9-0c10a2dd0aca" />
<br>
Aqui ficam todos os modelos/classes, que são uma representação de algo do mundo real no sistema.
<br>
<br>

<img width="628" height="519" alt="image" src="https://github.com/user-attachments/assets/e04d44ac-99ef-472d-9c71-5ede1f1eb15c" />
<br>
Eles funcionam passando todos os atributos, colocando seus tipos de dados e se é um atributo que só vai ser visível por essa classe, ou seja "private" ou se ele será "public" e vai poder ser visualizado e editado por outras classes e repositórios.
<br>
Todos os arquivos da pasta Model seguem essa mesma estrutura.

## Repository
<img width="408" height="363" alt="image" src="https://github.com/user-attachments/assets/c4d7288b-6fe5-4e39-8db8-45f2c7931e82" />
<br>
Nessa pasta estão os arquivos "Repository" que vão servir para criar os métodos para manipular dados do banco de dados, seja inserir ou buscar dados. <br>
Já dentro da pasta Contract estão as Interfaces, que vão definir os métodos para o repositório implementar.
<br>
<br>

### Interface
<img width="539" height="279" alt="image" src="https://github.com/user-attachments/assets/1c6823b3-2a51-43b2-a381-c74e07d19da5" />
<br>
O código na Interface é bem simples, ele apenas define esses métodos. Aqui ele esta definindo o método de login, tendo como parâmetros o Email e Senha do objeto Uuario, e o método de cadastro, onde é passado o objeto Usuario.
<br>
<br>
<img width="519" height="137" alt="image" src="https://github.com/user-attachments/assets/9f3e7221-706b-44c0-bddd-72c2fe0876b4" />
<br>
Nesse caso o método vai enumerar e listar os atributos da classe Pedido.

### Repository
<img width="693" height="210" alt="image" src="https://github.com/user-attachments/assets/f4e8bec2-0e10-4cb7-8f4f-ef884ae9fea6" />
Na primeira parte do código, ele está declarando o repositório e herdando a Interface "IClienteRepository"
<br>
Logo em seguida declaramos a variável que vai armazenar a string de conexão com o banco de dados e passamos a string pra ela por meio do construtor.
<br>
<br>

### Método de Cadastro
<img width="1394" height="646" alt="image" src="https://github.com/user-attachments/assets/2d6fb2f0-8891-4387-b657-84ae9b7dd7e5" />
<br>
Esse é o método de cadastro do usuário. Para cadastrar os dados usamos o código em MySQL e passamos como parâmetros os atributos do objeto Usuario

### Método de Login
<img width="1189" height="359" alt="image" src="https://github.com/user-attachments/assets/16b313f2-7c95-4f5a-a2b3-941e41c8d89d" />
<img width="802" height="449" alt="image" src="https://github.com/user-attachments/assets/4ba45121-2446-4782-9443-444b4aa76bbd" />
Nesse método realizamos uma consulta no banco passando o email e senha como parâmetros e verificando se o banco retorna algo ou se vai vir nulo, ou seja, se tem um usuário com esse email e senha ou não.

### Método de Lista
<img width="957" height="697" alt="image" src="https://github.com/user-attachments/assets/479ad005-8b05-4060-8842-36a7f11e6337" />
Esse método retorna todos os pedidos cadastrados. A lista "pedidos" armazenará todos os pedidos lidos no banco.
<br>
Depois, os dados são guardados no "DataTable" que funciona como uma tabela em memória. Após isso, o código converte cada linha da tabela em um novo objeto da classe "Pedido".
<br>
Por fim, será retornado uma lista que contem os pedidos obtidos.

## Views
<img width="376" height="631" alt="image" src="https://github.com/user-attachments/assets/4eebc35d-a9f7-4cb8-9610-ca5977dea9ee" />
<br>
Cada uma das pastas desse local possuem as View de suas respectivas Controllers.
<br>
O formato de código das Views é ".cshtml" que mistura C# com HTML, mas em sua maior elas são feitas usando HTML pois representam a parte visível precisam de uma ferramenta de marcação de texto.
<br>
<br>

<img width="1234" height="134" alt="image" src="https://github.com/user-attachments/assets/0c3bca86-f566-4cd1-8364-3b8c55b05142" />
<br>
Aqui está um exemplo de uma funcionalidade do ASP.NET implementada pelo código HTML, ao invés de usar o "href", se usa o "asp-controller" e o "asp-action" para direcionar um link para uma certa página.
<br>
<br>

<img width="612" height="64" alt="image" src="https://github.com/user-attachments/assets/26bb7f20-d59a-4315-8dd4-d58ee15c1309" />
<br>
Aqui passamos um "ViewBag" que carrega o nome do usuário que foi recebido na Controller.
<br>
<br>

<img width="536" height="110" alt="image" src="https://github.com/user-attachments/assets/2e7e67bf-8eeb-421b-adca-1ae8a6f5e32b" />
<br>
Esse primeiro código indica que a view está recebendo da controller uma lista de objetos Pedido.
<br>
<br>

<img width="1152" height="537" alt="image" src="https://github.com/user-attachments/assets/e6f27a0f-c106-481c-9ede-7f64bf273338" />
<br>
Esse código realiza um loop que para cada item na Model ele realiza o código. Além disso, por meio desses códigos "@Html.DisplayFor(modelItem => item.Modelo)", que são usado em View Razor, eles exibem os valores das propriedades da Model.
<br>
<br>

<img width="1205" height="699" alt="image" src="https://github.com/user-attachments/assets/237abc5d-cfbb-4911-ac32-8f32ca6948f7" />
Aqui está um exemplo de como foi implementado o formulário de login. O código começa definindo a model Usuario para depois usar seus atributos como "asp-for" nos "inputs", que são as caixas de texto onde o usuário ira preencher suas informações.
<br>
Esse formulário precisa ter o "method='post'"pois ele vai enviar os dados recebidos para o banco.

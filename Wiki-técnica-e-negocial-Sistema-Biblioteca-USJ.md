# Welcome to the BibliotecaPHP wiki!

## Wiki técnica

### Sistema de Registros de Utilização da Biblioteca da USJ

O presente projeto tem por objetivo o desenvolvimento de uma plataforma para acompanhamento, organização, registro de visitas na biblioteca. A pretensão do sistema é tornar todo o processo do(s) bibliotecário(s) de registrar essas funções em menos tempo, e que em certo período possa ser gerado o relatório a seu dispor. Adicionamos funcionalidades onde o funcionário poderá adicionar informações extras, como fazer login, registro de visitas de alunos e professores, registro de entrada, saída e aquisição de novos livros bem como gerar relatórios a partir dos dados inseridos a hora que necessitar, sem que haja necessidade do funcionário ter que fazê-lo de forma manual e enviá-lo.  

## Configuração e recomendações do projeto:

Utilizar um servidor local. No projeto é utilizado o Servidor Apache.

Utilizar um banco de dados. Neste projeto é utilizado o MySQL junto com o PHpMyAdmin.

Para instalação dos itens anteriores recomendamos instalar o Xampp, que é um servidor independente de plataforma, um software livre, que consiste principalmente na base de dados MySQL, o servidor web Apache e os interpretadores para linguagens de script PHP e Perl.

Carregar no MySQL o Dump do banco de dados que está no repositório GitHub BibliotecaPHP/bancoDeDados/biblioteca.sql

Após instalado deve ser startado o Apache e o MySql. Para esse start automático na inicialização da máquina, há necessidade de se setar esses dois módulos na opção “Config” (canto direito superior) e ainda setar a opção “Start Control Panel Minimized” e salvar conforme destacado nas imagens abaixo. Posteriormente há necessidade de se parametrizar o Windows para que acione o Xampp na inicialização. Esta configuração é feita criando-se um atalho do painel de controle do Xampp (  ), que por default encontra-se no caminho C:\xampp, e colando o mesmo em:

![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem1.png)![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem2.png)

C: \ Users \ Nome do usuário \ AppData \ Roaming \ Microsoft \ Windows \ Start   Menu \ Programas \ Inicialização

ou

C: \ ProgramData \ Microsoft \ Windows \ Menu Iniciar \ Programas \ StartUp

Para habitação do sistema, deve-se na pasta C:\Xampp\htdocs deletar os arquivos existentes e após isto copiar os arquivos do sistema de biblioteca que está disponível em https://github.com/UlyssesWerlich/BibliotecaPHP.git para dentro da pasta htdocs.

Utilizar ferramenta para versionamento, no projeto é utilizado GITHUB.

Utilizar o Visual StudioCode para ter controle das dependências do projeto.

Se possível utilizar a versão mais recente do PHP.

***

## Wiki negocial

### Funcionalidades do projeto:

**Início**
**Cadastro de usuário:**

**Descrição**:
O cadastro de usuário é feito através de um formulário, onde o usuário deve informar o nome, CPF, e é feito primeiro por um administrador do sistema

**Composição**:
É utilizado o helper “form”, para criar o formulário de cadastro e suas validações, um link único que é cadastrado no banco de dados.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem3.jpg)

***
 
**Login**:

**Descrição**:
O login é utilizado por quem já está cadastrado no sistema, efetuando o login poderá ter acesso a todas as funcionalidades do sistema conforme seu perfil.

**Composição**:
Caso o usuário não tenha cadastro o sistema não permitirá a entrada no sistema, se errar o nome ou a senha ou os dois também não poderá acessar.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem4.jpg)

***
 
**Registrar visitas**:

**Descrição**:
O registro de visita é preenchido de acordo com a entrada de alunos ou professores que acessam a biblioteca.

**Composição**:
De acordo com a entrada o atendente da biblioteca clica no radio (caixa de seleção) do professor ou aluno e depois clica no botão registrar.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem5.jpg)

***

**Registrar ocorrência**: 

**Descrição**:
O registro de ocorrência é preenchido o título numa caixa de texto e a ocorrência é preenchida no segundo campo de texto conforme seu título.

**Composição**:
Depois de preencher o título e a ocorrência o usuário clica no botão registrar.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem6.jpg)

***
 
**Quantitativo de livros**:

**Descrição**:
O sistema tem no registro de quantitativo de livros três caixas de texto para registrar os livros emprestados por dia, os livros devolvidos e os novos livros, cada um numa caixa de texto.

**Composição**:
Depois de preencher o campo de acordo com sua característica é só clicar no botão de registrar.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem7.jpg)
 
***

**Relatórios externos**:

**Descrição**:
No menu relatório externo o usuário pode gerar relatório com datas de início da consulta, final da consulta e selecionar o tipo de relatório.
No sistema grava também a data e a hora dos registros, pegando a data e hora local do momento que é feito o registro.
Pode ser relatório de visitas, relatório de ocorrências, consultar ocorrência e quantitativo de livros.

**Composição**:
Preenchendo o campo de data inicial e data final o usuário seleciona no radio o tipo de relatório que quer gerar e depois clica no botão gerar relatório.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem8.jpg)![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem9.jpg)
 
***

**Configurações**

**Trocar senha**:

**Descrição**:
Nas configurações para trocar senha o sistema possui três campos, um com a senha atual, um com a nova senha e o terceiro para confirmar a senha. 

**Composição**:
Depois do usuário preencher os campos e só clicar no botão alterar a senha, se o usuário não digitar a senha certa ou colocar senhas novas diferente da confirmação o sistema alertará o erro.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem10.jpg)

***

**Gerenciar usuário**:

**Descrição**:
No menu gerenciar usuário o administrador cadastra os usuários com o id do usuário, nome, login, CPF, telefone e suas permissões de acesso ao sistema como registar visita, registrar ocorrência, quantitativo de livros, relatórios e gerenciar usuário.

**Composição**:
No link para adicionar o usuário abre a tela editar usuário, preenchendo os campos o usuário clica na seleção de permissões e depois clica no botão de alterar ou excluir.
![Imagem Xampp](https://github.com/UlyssesWerlich/BibliotecaPHP/blob/master/estilo/imagens/imagem11.jpg)
 
***
# 👶 BabySteps Tutorial: Como Contribuir com a galeria

<p  align="center">
<img  src="https://github.com/elasComputacao/Raio-X/blob/master/assets/logo%20elas.png?raw=true"  heigth="80"  width="180"/>
<p/>


## Olá Baby,

Se você caiu aqui nesse mundo de GIT de paraquedas, temos aqui um pequeno tutorial para você. Comecemos com a contribuição para a pasta [Galeria](https://github.com/elasComputacao/BabySteps/tree/master/galeria).
<br>

## Primeira contribuição
<br>

Caso seja a sua primeira contribuição, vamos entender primeiro os mecanismos de versionamento do git. 
<br>


<p  align="center">
<img  src="https://i.pinimg.com/originals/ca/67/21/ca672185e782068a77eedfb2f07f43c2.jpg"  heigth="500"  width="700"/>
<p/>
<br>
<br>

### 1 - Repositório - lista de arquivos
<br>

Nesse espaço estará listado todas as pastas, arquivos, executáveis e assets que o  projeto que você quer contribuir possui. Aqui você pode navegar entre pastas, verificar o código-fonte dos arquivos e abrir alguns README.
<br>

### 2 - README.md 
<br>

Em alguns projetos, os repositórios possuem instruções para o manuseio do projeto. Essas instruções são escritas com a linguagem de marcação Markdown em um arquivo de pré-visualização de arquitetura git chamado _README_, com a extensão _.md_. Neste arquivo você poderá extrair informações importantes, como por exemplo o código de conduta, formatação necessária, informações sobre o projeto e a execução.
<br>

### 3 - Botão Fork 
<br>

Contribuir com um repositório nem sempre quer dizer que você está participando dele. No caso de repositórios abertos no Git, essa é uma verdade. Para que você possa contribuir com o projeto, o botão fork serve para criar uma ¨cópia¨ exata do projeto no seu github, e a partir daí você pode manipular aquela cópia sem comprometer o repositório original.
<br>

### 4 - Aba de Pull Request
<br>
Como explicado no fork, para contribuir com o repositório você não necessariamente precisa está participando como contribuinte do repositório, porém é necessária a submissão para a avaliação de algum contribuinte. A partir dos arquivos 'copiados' pelo fork, você irá abrir uma avaliação que irá aparecer nessa aba. Como abrir essa avaliação, siga para os próximos passos.
<br>
<br>

### Contribuindo com a Galeria

<br>
Já entendido como funciona alguns mecanismos do git, vamos começar a contribuir! Lembrando que talvez você não faça parte da lista de contribuintes, vamos inicializar fazendo o fork dos arquivos do projeto em nosso repositório. Para isso apenas apertamos o botão fork, como descrito na imagem abaixo:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/58/10/02/581002dce9a8a0d3f5f49555487ad2b6.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Logo após clicar nesse botãozinho, no seu perfil constará uma cópia do repositório do projeto que você quer contribuir. Assim você poderar modificar sem alterar o projeto original. A sua cópia deve aparecer com o link _seu-usuario-git/BabySteps_ , como mostrado na imagem a seguir:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/13/24/e5/1324e5466e2937b4bbdb99c25c8d87bd.jpg"  heigth="500"  width="700"/>
<p/>

<br>

A partir temos 2 opções de como trabalhar com os arquivos: Adicionar e editar diretamente do github ou adicionar e editar arquivos localmente no seu computador! Para usuários linux, utilizaremos o Terminal, para usuários Windows utilizaremos o prompt de comando (Para os passos a partir daqui, será necessário ter o git instalado na máquina).

Iniciaremos fazendo um clone (cópia) dos arquivos para a sua máquina. No seu terminal você irá digitar o seguinte código:
<br>


<code> git clone https://github.com/SEU-USUARIO-GIT/BabySteps</code>
<br>

O link inserido após o comando _git clone_ é o link da sua cópia do repositório, o comando irá carregar todos os arquivos para a sua máquina. Após o download concluir, você pode abrir o projeto em qualquer IDE da sua preferência. No tutorial utilizaremos o Visual Code.
Após aberto na IDE, iremos agora trabalhar com os arquivos. Selecionando a pasta _galeria_, como mostra a imagem. 
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/64/26/8a/64268a9987298a00550b0f6293611848.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Na pasta _galeria_ você vai ver arquivos já criados, contando um pouco da história de mulheres incríveis para a computação. Está na hora de ajudar essa galeria a crescer, vamos adicionar o arquivo com a extensão .md a pasta _galeria_. 
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/34/bf/a3/34bfa34ddd129eb0597c941cd69f9026.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Para ficar bacana a sua contribuição deve ser em linguagem de marcação Markdown. Mas calma! não é necessário conhecer super a linguagem, suas funções e etc. Você pode se basear em alguns arquivos no projeto para ter a base para escrever o seu. O importante é tentar entender um pouco o que cada código Markdown faz (o que pode ser tema de outro repositório). Feito isso, está na hora de uparmos as modificações para o seu repositório!
<br/>

Abra o terminal ou o prompt de comando dentro da sua pasta de arquivos do projeto. Após abrir, digite o seguinte comando:

<code> git status</code>
<br>

O comando _git status_ irá te mostrar quais arquivos você editou no projeto, a saída do comando deverá ser algo como mostrado na imagem: 
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/77/37/6d/77376d119af2056c989e7d78a07eeedc.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Não se assuste com a cor vermelha das letras, está tudo bem, só falta adicionarmos os arquivos para o fluxo de adição, para isso vamos utilizar o seguinte comando:
<br>
<code>git add *</code>

<br>
O comando _git add *_ irá fazer a adição de todos os arquivos modificados no fluxo de adição. Após inserido esse comando, voltaremos a utilizar o _git status_ para verificar se todos os arquivos foram adicionados ao fluxo. A saída do segundo _git status_ deverá ser a seguinte:
<br>
<p  align="center">
<img  src="https://i.pinimg.com/originals/24/68/16/246816f519588a0da6fee775448a3a8d.jpg"  heigth="500"  width="700"/>
<p/>
<br>
Prontinho, tudo verdinho! Porém, nada ainda foi adicionado a sua cópia do repositório. Para isso, vamos confirmar as alterações para o seu repo. Para fazer essa confirmação de preparo de envio, precisamos utilizar o seguinte código:
<br>
<code> git commit -m 'algum comentário bacana sobre a sua alteração'</code>
<br>
O comando _git commit_ irá confirmar as alterações, o _ -m _ utilizado irá te dispor de um espaço para uma mensagem relacionada ao seu commit. É sempre importante sinalizar com uma mensagem o commit para mostrar aos outros colaboradores o que foi modificado e/ou o porquê foi modificado. A mensagem após o _ -m _ deverá ser escrita entre aspas. Após a entrada desse comando, a saída no terminal deverá ser assim:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/ff/75/3a/ff753a6d34253b97d032215fccf3e6d2.jpg"  heigth="500"  width="700"/>
<p/>

<br>

Prontinho, agora tudo está pronto para ser upado. Depois do _git add_ e do _git commit_ precisamos agora ir para o tão esperado upload de modificações! para fazer o upload, vamos utilizar o seguinte comando:
<br>
<code> git push </code>
<br>

O comando _git push_ irá 'empurrar' as suas modificações para o seu repositório, para isso você vai precisar inserir seu Username e seu Password para provar que é realmente o 'dono' daquela cópia do projeto que está inserindo as modificações.
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/22/bb/5e/22bb5e8675907f132368e7f1b519f19b.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Agora sim as suas modificações foram adicionadas a sua cópia do repositório, porém como adicionar ao repositório do projeto? a resposta é simples: _ pull request _.
<br>
<br>

### Abrindo o seu Pull Request
<br>

Agora que todo o trabalho árduo foi feito, está na hora de adicioná-lo ao repositório principal. Para isso iremos acessar o Github. No seu perfil do Github, você irá acessar a sua cópia do projeto e verificar se todas as alterações foram subidas.  Você deve notar que terá a modificação em destaque na tela do repositório, e lá vai contar com o seu comentário enviado no _git commit_, como na imagem a seguir:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/b2/d7/4d/b2d74d8f1452a3e7bb8b5fc0919e2040.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Verificado isso, vamos ao que importa, o _Pull Request_. Nessa mesma tela de repositório, você irá notar um aviso com algo como _This branch is 1 commit ahead of elasComputacao:master._ e logo a frente, um botão de _Pull Request_ . Ao clicar nesse botão, você estará primeiro: comparando as suas modificações da cópia do repositório com o repositório original e segundo: submetendo a suas alterações a uma avaliação, para ser aceita (ou não) como contribuição. Clicando no _Pull Request_ você irá ser redirecionado para essa página:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/e2/7a/46/e27a462f9f0eb9a6a085273b2029b42d.jpg"  heigth="500"  width="700"/>
<p/>
<br>

A página irá mostrar todas as alterações feitas, o resultado da comparação com o repositório original e te dirá se você pode ou não criar o _Pull Request_. Caso esteja com o resultado _Able to merge_ clique no botão _Create pull request_. O git irá te redirecionar para uma página de comentários:
<br>

<p  align="center">
<img  src="https://i.pinimg.com/originals/fe/51/ae/fe51aeeaa9a4dd03874de15f461f9152.jpg"  heigth="500"  width="700"/>
<p/>
<br>

Adicionado um comentário bacana, você pode clicar no botão _Create pull request_ ,como mostrado acima, e está feito o sorvetinho!

<br>
Espero que esse tutorial tenha ajudado e isso é tudo pessoal!

<br>
> tutorial feito por [@ibiaalice](https://github.com/ibiaalice)
## Introdução
Este tutorial ensina como configurar o usuário do Git no seu computador, como clonar este repositório na sua máquina e como trocar para a branch de desenvolvimento.

## Tutorial 
### 1 - Configurando o email no Git Bash
Primeiramente,  **deve se configurar o email e o nome do usuário no Git Bash**.

Abra seu Git Bash e digite os seguintes comandos para definí-los de maneira global (para todos os repositórios no seu computador):

`$ git config --global user.name "Digite seu nome aqui"`

`$ git config --global user.email "email@example.com"`

### 2 - Clonando o repositório no seu computador

Abra o Git Bash na pasta aonde você quer clonar o repositório, depois execute o código abaixo:

`$ git clone https://github.com/chrisderick/ciri-project-frontend`

Após clonar, entre na pasta recém-criada por meio do próprio bash, usando o simples comando:

`$ cd ciri-project-frontend`

### 3 - Trocando de branch

**Este é provavelmente o passo mais importante aqui**. O repositório recém-clonado está com o ponteiro HEAD apontando para a branch (ramo) _master_ do repositório, o que acontece sempre após uma clonagem. Entretanto, **NENHUMA ALTERAÇÃO DEVE SER FEITA DIRETAMENTE NA MASTER!**

![Exemplo ](https://storage.kraken.io/kk8yWPxzXVfBD3654oMN/c67bce46b37a3ed035ab3578caae4721/git-branch-head-master.png)

O Git é muito famoso pelo seu sistema de branchs, por ser de fácil, prático e rápido de usar. No desenvolvimento de projetos em equipe, geralmente são criadas branchs para cada implementação nova no sistema, para que seja evitado conflito de alterações e outras complicações.

Antes de atacar o código, primeiro, **troque para a branch de desenvolvimento**! Mas como? Fácil, basta digitar o seguinte código no seu Bash:

`git checkout desenvolvimento`

O comando `checkout` é utilizado para apontar o HEAD para uma outra branch ou commit da sua escolha. Use a opção `-b` caso você queira criar uma nova branch e dar um checkout automaticamente para ela.

![Exemplo 2](https://storage.kraken.io/kk8yWPxzXVfBD3654oMN/2e1d719f1b70ee891cea0486f745d8ae/git-branch-head-hello.png)

## Conclusão
Pronto! Agora seu repositório local está pronto para quaisquer modificações que você desejar fazer. Lembre-se apenas de se habituar a sempre salvar o seu trabalho no repositório remoto (online), por meio dos commits. Para saber mais sobre como fazer commits e subí-los para o GitHub, clique [aqui](https://github.com/chrisderick/ciri-project-frontend/wiki/Desenvolvendo-no-reposit%C3%B3rio).
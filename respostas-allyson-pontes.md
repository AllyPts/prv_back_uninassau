ALLYSON ALLAN MARTINS PONTES - 01854829

1. Qual a diferença entre `git init` e `git clone`?

Resposta: O git init é usado para criar um novo repositório Git local em uma pasta vazia, iniciando o rastreamento do zero. Já o git clone é usado para baixar uma cópia completa de um repositório que já existe no servidor (como o GitHub) para seu computador.

2. O que faz o comando `git status`?

Resposta: Ele exibe o estado atual do repositório. O comando mostra em qual branch você está, quais arquivos foram modificados, mas ainda não foram salvos, e quais arquivos estão prontos (na staging area) para o próximo commit.

3. Para que serve o `git add` antes do `git commit`?

Resposta: O git add . serve para mover as alterações para a "staging area". isso permite que a pessoa escolha exatamente quais arquivos ou mudanças deseja incluir na próxima versão (commit) do projeto.

4. Qual a diferença entre `git pull` e `git fetch`?

Resposta: O git fetch apenas baixa as novidades do repositório remoto para o seu computador, mas não altera seu código atual. O git pull faz o download e tenta automaticamente mesclar (merge) essas alterações no seu código local.

5. O que é um branch e por que ele é usado?

Resposta: Um branch é uma ramificação ou linha de desenvolvimento separada da principal (Ex. de aula: Linha do tempo dos Vingadores, tendo suas ramificações sendo totalmente diferentes uma das outras). Ele é usado para que o desenvolvedor possa criar novas funcionalidades ou corrigir erros sem o risco de bagunçar ou quebrar a versão oficial (main/develop) do projeto.

6. O que é um Pull Request no GitHub?

Resposta: É uma ferramenta do GitHub que permite solicitar que o dono do projeto original revise as suas alterações e as integre ao código principal. É através do PR que ocorre a revisão de código e a discussão sobre as mudanças feitas.

7. Explique a diferença entre branch de origem e branch de destino em um PR.

Resposta: A branch de origem (head) é aquela que contém as alterações que você fez (ex: prova/allyson-pontes). A branch de destino (base) é a branch para onde você deseja que suas alterações sejam enviadas e integradas (ex: develop).

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?

Resposta: O Git não conseguirá decidir automaticamente qual versão manter gerando um Conflito de Merge. O desenvolvedor terá que abrir o arquivo e escolher manualmente qual alteração deve permanecer antes de concluir o processo.

9. Para que serve o arquivo `.gitignore`?

Resposta: Serve para listar arquivos e pastas que o Git deve ignorar popositalmente. É usado para evitar que arquivos sensíveis (senhas), temporários ou pastas pesadas de bibliotecas (como node_modules) sejam enviados para o servidor.

10. Qual é a função do `README.md` em um projeto?

Resposta: O README.md funciona como a página de introdução e documentação do projeto (Ela é a alma e primeiro contato com o projeto). Ele contém informações essenciais como o que o projeto faz, como instalá-lo, como rodar o código e quais são os seus requisitos.
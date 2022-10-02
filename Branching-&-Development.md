# Dev Flow:
Sujestão de como deve ser feito o processo de desenvolvimento

## 0-Importantes:
Tente manter seu repositorio local sempre atualizado
* Para isso:
                ``$ git pull origin <branch-alvo>``

(não passe o argumento de branch caso queira atualizar todas)
Sempre lembre de mandar suas mudanças para o repositorio remoto
* Comando:
                `$ git push origin <branch-alvo>`
(não passe o argumento de branch caso queira salvar todas)

Em caso de duvidas ou problemas consulte o grupo, alguem irá te ajudar

## 1-Branching:
Para fazer uma alteração no codigo é recomendado usar branchs temporarias 
Com excessão em casos de hotfix deve-se fazer branch a partir da branch fixa development

Vá para a branch desejada
* Para saber em qual branch está e quais branchs existem use:
                `$ git branch`
* Para mudar de branch:
                `$ git checkout <nome-da-branch>`

Crie uma nova branch
* Para criar uma nova branch
                `$ git branch <nome-da-branch>`
* Para mudar de branch criando uma nova:
                `$ git checkout -b <nome-da-branch>`

Vá para a nova branch (caso não tenha usado o ultimo comando) usando o checkout

## 2-desenvolvimento
Apenas faça os commits
Use os comandos add, reset, status e commit nessa fase

Sujestão 1: caso queira faça mensagens de commit semanticas, ajuda a analizar o historico de mudanças
Sujestão 2: faça commits atômicos, commite junto apenas o que está relacionado

## 3-Merging
Parte mais crucial do flow, tem 2 casos:

### Branch alvo ja possui outros commits:
Caso em que outros commits foram para a branch 
Faça um rebase com a branch alvo, resolva os conflitos se houver algum e siga o caso default
* Faça o rebase
                `$ git rebase <branch-alvo>`

Em caso de conflitos:
Edite os aquivos conflitantes, deixando apenas a versão final delas (consulte o autor das mudanças conflitantes para ter certeza do que é importante)
* Apos resolver os conflitos:
                `$ git rebase --continue`
                
(caso tenha problemas para resolver conflitos peça ajuda no grupo do projeto)
Siga os passos do default a seguir

### Default:
Caso padrão, fazer o merge e excluir a branch temporaria
* Vá para a branch que recebera o merge
                `$ git checkout <branch>`
* Faça o merge
                `$ git merge <branch-trabalhada>`
* Exclua a branch (obs, a branch deve existir em upstream para usar essa opção)
                `$ git branch -d <branch-trabalhada>`

## 4-Merge Requests:
Quando estiver com as mudanças prontas e ja na branch development vá no github do projeto e peça um Merge Request (pull request no caso do github) assinalando algum colaborador para revisão
Opcional: preencha as informações como descrição do PR para facilitar o trabalho do revisor

# Estrutura das branchs
## Branchs fixas:
Branchs que não serão excluidas em momento algum do projeto

### main
Branch principal, codigo só entra nela por Merge Request (de preferência vindo da development)
Uso de automação para validar código nessa branch, só entra codigo:
* Sem problemas de compilação
* Passou pelas avaliação do SonarLint

As automações são feitas usando github actions

### development
Protegida de exclusão
É possivel fazer commits direto nessa branch, entretando não é recomendado (usar branchs temporárias e fazer merge)
Terá Analize do SonarLint porém como recomendação (importante que sejam considerados a final o codigo em algum momento deve ir para a Main)

## Branchs temporarias
Branchs que serão usadas para desenvolvimento rapido e após merge com alguma das principais deve ser excluida
As branchs mencionadas a seguir são recomendações com o que ocorre de principal no processo de desenvolvimento, ou seja pode se usar outras maneiras de identificar sua branch (test, chore, etc)

Obs: substituir <...> pelo que foi trabalhado na branch

### feature/...
Adição de funcionalidade

### refactor/...
Mudança/ melhora de um codigo existente

### docs/...
Mudança na documentação do projeto

### hotfix/...
Alterações de codigo com funcionamento errado, bugs ou comportamento inadequado
Medidas urgentes (Unica das temporarias com permição de fazer Merge Request na main)

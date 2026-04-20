# miniguia-git-github
Caderno temático sobre Git e GitHub — Desafio DIO
# 📘 Miniguia de Estudos: Git e GitHub para Devs

> Caderno Temático criado como parte do desafio prático da DIO,
> utilizando o NotebookLM como ferramenta de aprendizagem ativa.

---

## 📌 Contexto e Objetivos

**Tema escolhido:** Git e GitHub para Devs — Do Zero ao Primeiro Repositório

**Por que esse tema?**
Git e GitHub são ferramentas fundamentais para qualquer desenvolvedor.
Saber versionar código e colaborar em projetos é exigido em praticamente
todas as vagas de tecnologia. Este caderno foi criado para construir
uma base sólida nesse assunto partindo do zero.

**Objetivos de Estudo:**
- [x ] Entender o que é Git e para que serve
- [x ] Aprender os principais comandos do Git
- [x ] Compreender o fluxo de trabalho com repositórios
- [ x] Publicar meu primeiro repositório no GitHub
- [x ] Criar um glossário com os termos essenciais

---

## 📚 Curadoria de Fontes

As fontes abaixo foram selecionadas por serem gratuitas,
confiáveis e adequadas para iniciantes:

| # | Título | Link |
|---|--------|------|
| 1 | Documentação Oficial do Git (PT-BR) | [acessar](https://git-scm.com/book/pt-br/v2) |
| 2 | GitHub Docs — Início Rápido | [acessar](https://docs.github.com/pt/get-started/quickstart) |
| 3 | Guia Prático de Git — Roger Dudler | [acessar](https://rogerdudler.github.io/git-guide/index.pt_BR.html) |
| 4 | Atlassian Git Tutorial (PT-BR) | [acessar](https://www.atlassian.com/br/git/tutorials) |
| 5 | GitFluence — Comandos Interativos | [acessar](https://gitfluence.com) |

---

## 🧪 Engenharia de Prompts e Aprendizados

### Prompt 1 — Conceito Inicial
**Pergunta:**
> "O que é Git e qual a diferença entre Git e GitHub?
> Explique como se eu nunca tivesse programado."

**Resposta obtida:** Para entender a diferença entre Git e GitHub, imagine que você está escrevendo um livro:

O Git é como um "super botão de salvar" que fica instalado no seu computador
Diferente de um salvamento comum que apenas sobrescreve o arquivo, o Git é um sistema de controle de versão que registra todo o histórico de alterações que você faz  Ele permite que você tire "fotos" (chamadas de commits) do seu trabalho em diferentes momentos, para que você possa voltar atrás se cometer um erro ou ver exatamente o  que mudou em cada etapa.
O Git funciona de forma local, ou seja, ele cuida dos arquivos que estão dentro da sua própria máquina
O GitHub, por outro lado, é uma plataforma online que funciona como uma "nuvem" para os seus projetos que usam Git
Enquanto o Git é a ferramenta que você usa para organizar seu trabalho sozinho, o GitHub é o serviço de hospedagem onde você coloca esses arquivos para que outras     pessoas possam vê-los ou colaborar com você
É no GitHub que acontece a codificação colaborativa, permitindo que equipes sugiram melhorias e gerenciem projetos juntos através da internet
Em resumo:
Git é a ferramenta de software que você instala para controlar as versões e o histórico dos seus arquivos localmente
GitHub é o site/serviço na nuvem onde você armazena seus projetos e compartilha seu trabalho com o mundo
Você pode usar o Git no seu computador sem nunca precisar do GitHub, mas o GitHub precisa do Git para funcionar, pois ele é construído em torno desse sistema.

**Observações:** *(Todo o conteúdo ficou bem claro e explicado) (Não foi preciso reformular o prompts)*.
---

### Prompt 2 — Comandos Essenciais
**Pergunta:**
> "Liste os 10 comandos Git mais usados com uma explicação simples de cada."

Com base nas fontes fornecidas, aqui estão os 10 comandos de Git mais utilizados no cotidiano, explicados de forma simples para quem está começando:
1. git init: É o ponto de partida. Ele transforma uma pasta comum do seu computador em um repositório Git, permitindo que o sistema comece a monitorar seus arquivos
2. git clone: Cria uma cópia idêntica de um projeto que já existe (normalmente em um servidor como o GitHub) para que você possa trabalhar nele no seu computador
3. git add: Funciona como um "preparador". Antes de salvar suas mudanças definitivamente, você usa este comando para dizer ao Git quais arquivos modificados você deseja incluir no próximo salvamento
4. git commit: É o comando que efetivamente tira uma "foto" do estado atual dos seus arquivos. Ele salva suas alterações no histórico local acompanhadas de uma mensagem explicando o que foi feito
5.git status: Este comando permite inspecionar o que está acontecendo no seu projeto agora. Ele mostra quais arquivos foram alterados, quais estão prontos para serem salvos e o que o Git ainda não está rastreando
6. git push: Envia as suas alterações salvas (commits) do seu computador para um repositório remoto na nuvem, permitindo que outras pessoas vejam seu trabalho
7. git pull: Faz o caminho inverso do push. Ele busca as novidades que outras pessoas enviaram para o servidor e as traz para o seu computador, mantendo seu projeto atualizado
8. git branch: Permite criar "ramos" ou linhas de trabalho paralelas. Isso é útil para testar uma ideia nova ou criar uma funcionalidade sem estragar a versão principal do código
9. git checkout: Serve para você trocar entre os ramos de trabalho. Você pode sair da versão principal e ir para uma funcionalidade específica, ou até recuperar versões antigas de um arquivo
10. git log: Mostra o histórico completo de tudo o que foi salvo. Com ele, você consegue ver a lista de todos os commits feitos, quem os fez e quando
Esses comandos formam o fluxo básico: você prepara as mudanças (add), salva localmente (commit), mantém-se atualizado com a equipe (pull) e compartilha seu progresso (push)

**Observações:** *(Os prompts funcionarm muito bem) precisou reformular? Não)*
---

### Prompt 3 — Fluxo de Trabalho
**Pergunta:**
> "Explique o fluxo básico: do momento que crio um arquivo até ele
> ir para o GitHub."

**Resposta obtida:** *(O fluxo de trabalho básico do Git envolve a movimentação de arquivos por três áreas principais (chamadas de "árvores") no seu computador antes que eles cheguem ao servidor remoto, como o GitHub
.
Aqui está o passo a passo desse processo:
> Criação e Diretório de Trabalho (Working Directory): Tudo começa quando você cria ou edita um arquivo na pasta do seu projeto
> Esta pasta é o seu Diretório de Trabalho, que contém os arquivos vigentes em que você está mexendo no momento
> Para que o Git comece a monitorar essa pasta, você deve primeiro executar o comando git init para criar um novo repositório local
> Adição à Área de Preparação (Index/Staging Area): Após criar ou modificar seu arquivo, você precisa "propor" essa mudança ao Git
> Você faz isso usando o comando git add <arquivo>
> Esse comando move o arquivo para o Index, que funciona como uma área temporária ou de preparação para o que será salvo em seguida
> Confirmação Local (HEAD): Para salvar as alterações permanentemente no seu histórico local, você utiliza o comando git commit -m "mensagem explicativa"
> Nesse momento, as mudanças são enviadas para o HEAD, que aponta para a última confirmação (foto) que você fez no seu computador
> Até aqui, nada saiu da sua máquina; tudo continua apenas no seu repositório local
> Envio para o GitHub (Remote): O passo final é enviar essas fotos salvas no seu HEAD para o repositório remoto no GitHub
> Se você ainda não conectou sua pasta local ao GitHub, primeiro deve adicionar o endereço do servidor com o comando git remote add origin <link-do-repositorio>
> Para enviar efetivamente os arquivos, você executa o comando git push origin master (ou o nome do seu ramo/branch)
> Após o comando push, seus arquivos estarão visíveis e armazenados na nuvem do GitHub, permitindo a colaboração e o backup seguro do seu projeto
.)*

**Observações:** *(Utilizem mais o notebookLM, para aprender mais através de fontes variadas.)*
---
### ⚠️ Dificuldades Encontradas (Troubleshooting)
- *(Não foi preciso reformular o prompts)*

---

## 📖 Miniguia de Estudo — Entrega Final

### 📋 Resumo do Tema

**O que é Git?**
Git é um sistema de controle de versão. Ele registra todas as mudanças
feitas em arquivos ao longo do tempo, permitindo voltar a versões
anteriores e trabalhar em equipe sem conflitos.

**O que é GitHub?**
GitHub é uma plataforma online onde você armazena e compartilha
repositórios Git. Pense nele como uma "nuvem" para seu código.

**Fluxo básico de trabalho:**
Criar/editar arquivo → git add → git commit → git push → GitHub

---

### ⌨️ Comandos Essenciais

| Comando | O que faz |
|---------|-----------|
| `git init` | Inicia um repositório Git na pasta |
| `git clone <url>` | Copia um repositório do GitHub para o seu PC |
| `git add .` | Prepara todos os arquivos para o commit |
| `git commit -m "mensagem"` | Salva as mudanças com uma descrição |
| `git push` | Envia os commits para o GitHub |
| `git pull` | Baixa as atualizações do GitHub |
| `git status` | Mostra o estado atual dos arquivos |
| `git log` | Exibe o histórico de commits |
| `git branch` | Lista ou cria ramificações |
| `git merge` | Une duas branches |

---

### 📖 Glossário

| Termo | Significado |
|-------|-------------|
| **Repositório** | Pasta monitorada pelo Git com todo o histórico do projeto |
| **Commit** | Um "save" com descrição das mudanças feitas |
| **Branch** | Uma ramificação do projeto para trabalhar sem afetar o principal |
| **Merge** | Unir uma branch com outra |
| **Clone** | Cópia local de um repositório remoto |
| **Push** | Enviar commits locais para o GitHub |
| **Pull** | Baixar atualizações do repositório remoto |
| **Fork** | Cópia de um repositório de outra pessoa para a sua conta |
| **Pull Request** | Pedido para incluir suas mudanças no projeto original |
| **README** | Arquivo principal de documentação de um repositório |
| **Stage/Index** | Área de preparação antes do commit |
| **HEAD** | Ponteiro para o commit atual |

---

### 🔁 Prompts Reutilizáveis para Revisão Futura

1. "Explique o conceito de [TERMO] com um exemplo prático."
2. "Qual a diferença entre git merge e git rebase?"
3. "Me faça 5 perguntas de revisão sobre Git para iniciantes."
4. "Crie um mini desafio prático para eu treinar o comando [COMANDO]."
5. "Quais boas práticas devo seguir ao escrever mensagens de commit?"

---

## 🛠️ Ferramentas Utilizadas

- [NotebookLM](https://notebooklm.google.com) — Organização e estudo com IA
- [GitHub](https://github.com) — Hospedagem do projeto
- [DIO](https://dio.me) — Plataforma do desafio

---

*Projeto desenvolvido como parte do desafio prático da DIO 🚀*



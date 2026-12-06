---
title: "Lição 1 - Instale o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do template, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desenvolvimento agêntico. Baseado no GitHub Copilot CLI, ele se integra nativamente ao GitHub, permitindo usar repositórios, branches e pipelines de CI sem configuração adicional. Foi criado para fluxos de trabalho em que você orienta vários agentes em paralelo, cada um em seu próprio espaço de trabalho isolado, em vez de fazer todo o trabalho manualmente, além de automatizar tarefas repetitivas. Com o Node.js instalado e a cópia do projeto pronta, o próximo passo é instalar o aplicativo e conectar esse repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta;
- adicionar o projeto ao aplicativo a partir do repositório GitHub;
- conhecer o espaço de trabalho, incluindo o backlog criado pelo template;
- experimentar um chat rápido para conhecer o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para lidar com um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: escolher issues, executar agentes, revisar alterações e mesclar pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). No Copilot Business ou Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

Para usar o aplicativo GitHub Copilot, primeiro instale-o. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar e adicioná-lo ao repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo depois de instalá-lo.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usar o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe seu nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, conclua primeiro a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de entrada do Enterprise Server][ghes-sign-in].

5. Se o processo inicial oferecer a seleção de repositórios, selecione o repositório Tailspin Toys criado a partir do template. Você também pode pular essa etapa e adicionar o projeto depois.
6. Quando solicitado, escolha um tema e conclua a configuração inicial.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Use o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório, como `tailspin-toys`, ficam agrupadas em **Sessions**, com sessões individuais abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, familiarize-se com o aplicativo. A barra lateral organiza o espaço de trabalho em algumas áreas:

- **New** — inicie uma nova sessão de chat com o Copilot.
- **Pull requests** — acesse seus pull requests pela integração nativa do aplicativo com o GitHub. Aqui você pode navegar e filtrar pull requests, verificar o status de CI e revisá-los sem sair do aplicativo.
- **Issues** — acesse suas issues da mesma forma. Você pode navegar e filtrar issues e iniciar uma sessão a partir de uma issue.
- **Automations** — tarefas salvas de agentes que são executadas conforme uma agenda ou sob demanda. Elas são úteis para gerenciar listas de tarefas, manutenção regular do projeto ou outras tarefas repetitivas que você quer delegar. O resumo faz referência a elas como próximos passos, não como outro exercício do workshop.
- **Customize** — adicione recursos ao aplicativo Copilot, como servidores MCP, plugins, skills e outros componentes. Você usará esta opção para configurar o Playwright MCP.
- **Chats** — conversas leves para perguntas e brainstorming que não precisam de um branch ou espaço de trabalho próprio. Esta seção aparece depois que você inicia o primeiro chat. Se ela não estiver visível, selecione **+** ao lado de **Sessions** para iniciar um chat.
- **Sessions** — agrupa pastas de repositórios e sessões dos agentes. Selecione o nome de um repositório, como `tailspin-toys`, para abrir a exibição do repositório, ou selecione uma sessão abaixo dele para retomar a conversa. Cada sessão é executada em seu próprio espaço de trabalho isolado, então você pode executar várias ao mesmo tempo sem misturar as alterações. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você explorará o espaço de trabalho.

> [!TIP]
> Se tiver dúvidas, pergunte ao Copilot. Se não souber como fazer algo ou se um recurso é possível, peça orientação ao Copilot.

### Encontre o backlog criado pelo template

É difícil encontrar um projeto sem backlog, e a Tailspin Toys não é exceção. Vamos explorar o backlog criado quando você usou o template.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys, não uma sessão individual abaixo dela. Em seguida, selecione **Issues** na navegação superior do repositório.
2. Encontre estas issues pelo título, sem presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de fazer uma primeira alteração rápida.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar somente itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimente um chat rápido

Uma boa maneira de conhecer o aplicativo é usá-lo para aprender sobre o próprio aplicativo. Um **chat rápido** é ideal para isso. Você pode fazer uma pergunta ou trocar ideias sem criar um branch ou uma worktree, o que o torna perfeito para perguntas rápidas e descartáveis — não é necessária uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar o primeiro chat; **Chats** aparecerá depois.
2. Pergunte ao aplicativo como funcionam as próprias sessões:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na exibição da conversa. Você verá que cada sessão é executada em sua própria worktree Git isolada, o que permite executar vários agentes em paralelo sem misturar as alterações. Você pode continuar a conversa ou iniciar outro chat quando quiser.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub;
- adicionar um projeto a partir do repositório GitHub;
- conhecer o espaço de trabalho e encontrar o backlog em **Issues**;
- usar um chat rápido para fazer uma pergunta simples e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e exibirá uma avaliação por estrelas nos cards de jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agentes no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app

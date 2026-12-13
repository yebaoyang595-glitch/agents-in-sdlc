---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não enfrentam dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de funcionalidades que permanecem no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao terminar, ele cria um pull request de rascunho para revisão por um desenvolvedor. Isso permite delegar tarefas repetitivas e concentrar o trabalho em questões maiores.

Neste exercício, você vai explorar como:

- personalizar o ambiente para gerar código.
- garantir que as operações sejam realizadas com segurança.
- definir issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer lidar com uma dívida técnica: os prestadores que criaram a primeira versão do site não incluíram documentação. Como primeira etapa, a equipe quer comentários TSDoc em todas as funções exportadas do aplicativo.

A equipe de design também quer facilitar a descoberta de jogos. A página de detalhes de cada jogo deve mostrar outros títulos da mesma categoria, para que as pessoas continuem navegando. A equipe quer uma implementação inicial para testar a experiência; o trabalho é importante, mas há outras issues prioritárias.

Esses são exemplos de tarefas que podem ser adiadas e que são ideais para delegar ao agente de nuvem. Ele trabalha de forma assíncrona enquanto você cuida de outras tarefas; depois, você pode revisar o trabalho.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano de forma semelhante a uma pessoa desenvolvedora. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão durante a execução ou depois da conclusão. Quando a solução estiver pronta para revisão, o agente marcará você no pull request.

## A importância de instruções com escopo bem definido

Não há mágica no GitHub Copilot: o trabalho de pensar continua sendo necessário. Até tarefas aparentemente simples podem ter detalhes complexos. Por isso, [defina com atenção o escopo das tarefas do agente de nuvem][cloud-agent-best-practices]. Trate-o como um assistente de programação com IA: trabalhe por etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Se você já concluiu a atividade sobre instruções, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para examiná-lo. Antes de atribuir trabalho ao agente de nuvem, leia os arquivos de instruções deste repositório para observar seus efeitos depois.

Abra os arquivos a seguir na interface Web do GitHub ou no Codespace:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que aplica as instruções aos arquivos `**/*.test.ts`.

Quando você atribuir a issue `Code lacks documentation` ao agente no próximo trecho, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos dos arquivos. Essas orientações vêm dos arquivos de instruções que você verá de novo ao revisar os PRs em um exercício posterior.

## Configure o ambiente de desenvolvimento do agente de nuvem

O desenvolvimento de código costuma exigir um ambiente específico e scripts de configuração. O mesmo vale para tarefas do Copilot. O agente de nuvem usa o [GitHub Actions][github-actions] para configurar o ambiente de execução. Crie um [fluxo de trabalho de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml` para disponibilizar as ferramentas e dependências necessárias. Esse fluxo já foi configurado para o laboratório. Ele fornece Node.js, dependências do projeto, navegadores para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido para o aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para *suas etapas*. O Copilot receberá um token próprio para as operações dele.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Se não fizer isso nas etapas de configuração, o Copilot clonará o repositório automaticamente depois que elas terminarem.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do frontend/aplicativo - Node.js (todo o aplicativo agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e preenche o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com outros fluxos de trabalho do GitHub, mas tem alguns pontos importantes:

- Ele contém um único trabalho chamado `copilot-setup-steps`, executado pelo GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente na guia **Actions** do repositório. Isso é útil para testar o fluxo antes de o Copilot usá-lo.

## Adicione documentação

Projetos costumam ter informações desatualizadas ou nenhuma documentação, o que reduz a produtividade e dificulta a manutenção e a integração de novos desenvolvedores. O Copilot pode ajudar a criar documentação, por isso vamos atribuir a ele essa issue. Mais adiante, você revisará o resultado.

1. Em uma nova guia do navegador, acesse o repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a janela de nova issue.
4. Selecione **Blank issue**.
5. Defina **Title** como `Falta documentação no código`.
6. Defina **Description** como:

    ```plaintext
    Nossa organização exige comentários TSDoc em funções e métodos quando forem úteis. Infelizmente, atualizações recentes não seguiram esse padrão. Precisamos atualizar o código existente para incluir comentários quando ajudarem a esclarecer o comportamento.
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir o diálogo de atribuição.

  ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Selecione a guia **Pull Requests**.
11. Abra o pull request gerado, com um título semelhante a `[WIP]: Code lacks documentation`. Se ele ainda não aparecer, aguarde um ou dois minutos e atualize a página.
12. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista pode levar alguns minutos para aparecer. O Copilot está configurando o ambiente com o fluxo de trabalho descrito acima, analisando o projeto e definindo uma abordagem.

13. Revise a lista e as tarefas planejadas.
14. Percorra a linha do tempo do pull request e procure a atualização que indica que o Copilot começou a trabalhar na issue.
15. Selecione **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Acompanhe a sessão em tempo real e veja como o Copilot explora o código, entende o estado do projeto, planeja e cria o código.

Isso pode levar alguns minutos. Uma das principais vantagens do agente de nuvem é executar tarefas de forma assíncrona, deixando você livre para trabalhar em outras coisas. Vamos aproveitar esse recurso: enquanto o agente trabalha, atribua outra tarefa a ele e comece a desenvolver uma funcionalidade.

## Adicione uma seção de jogos relacionados à página de detalhes

Uma das vantagens do agente de nuvem é dividir o trabalho: você pode cuidar de uma tarefa enquanto ele trabalha em outra. Vamos atribuir a ele a criação de uma seção de jogos relacionados para a equipe de design.

1. Volte ao repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir o diálogo de nova issue.
4. Selecione **Blank issue**.
5. Defina **Title** como `Exibir jogos relacionados na página de detalhes do jogo`.
6. Defina **Description** como:

    ```markdown
    Queremos ajudar as pessoas a descobrir mais jogos exibindo jogos relacionados na página de detalhes de cada jogo. A equipe de design quer explorar a experiência do usuário e fazer testes de aceitação. Requisitos:

   - Adicione em `src/lib/` um auxiliar de acesso a dados que retorne outros jogos da mesma categoria que um jogo específico, sem incluir o próprio jogo.
   - Exiba na página de detalhes uma seção "Jogos relacionados" que use esse auxiliar.
   - Trate o caso em que um jogo não tenha jogos relacionados.
   - Crie testes unitários para o novo auxiliar.
   - Antes de criar o PR, confirme que todos os testes passam.
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot**.

  ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, um emoji 👀 deverá aparecer no primeiro comentário da issue, indicando que o Copilot começou a trabalhar.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

Agora o Copilot está trabalhando no segundo pedido. Como o agente de nuvem funciona de maneira assíncrona, você não precisa acompanhá-lo continuamente; revise o resultado quando estiver pronto. Vamos passar à criação e ao uso de agentes personalizados.

## Resumo e próximos passos

Nesta lição, você explorou o [agente de nuvem do GitHub Copilot][copilot-agents]. Você pode atribuir issues ao Copilot para execução assíncrona e delegar dívida técnica, novas funcionalidades ou migrações entre frameworks.

Você explorou estes conceitos:

- personalização do ambiente para geração de código.
- execução segura de operações.
- importância de issues com escopo claro.
- atribuição de issues ao Copilot.

Enquanto o agente trabalha, vamos criar e usar agentes personalizados. O [agente de nuvem do Copilot também pode usar servidores MCP][cloud-agent-mcp] e receber instruções personalizadas, que foram abordadas em módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

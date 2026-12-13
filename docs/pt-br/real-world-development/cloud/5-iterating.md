---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revise o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência e adicionar funcionalidades. Você pediu que o Copilot documentasse o código, criasse uma funcionalidade de jogos relacionados para a equipe de design testar e implementasse recursos de acessibilidade, incluindo alternâncias para os modos de alto contraste e claro. Vamos revisar as mudanças e, se necessário, orientar o Copilot antes de habilitar a revisão para o restante da equipe.

### Cenário

Como já destacamos, os fundamentos de design de software e DevOps não mudam com a chegada da IA generativa. Sempre revise o código gerado e siga o processo normal de DevOps. Antes de habilitar a revisão para a equipe, examine as sugestões do GitHub Copilot para documentação, jogos relacionados e acessibilidade.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem trabalha de forma assíncrona e sem supervisão contínua, existem restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** ao branch usado para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Uma pessoa precisa aprovar a execução de fluxos de trabalho do GitHub Actions.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revise a documentação gerada

Comece pelo primeiro pull request (PR) criado pelo agente de nuvem: o que adiciona documentação ao código. Você fará essa revisão na interface padrão de PRs do GitHub.com.

> [!NOTE]
> O PR pode mostrar um aviso de que o Copilot está bloqueado por um firewall. Isso é **esperado**, pois o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de PRs.
3. Abra o pull request com um título semelhante a **Adicionar documentação ausente**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR estará marcado como **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

4. Quando o PR estiver pronto, selecione a guia **Files changed** e revise as mudanças.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui comentários TSDoc e outra documentação. As mudanças exatas podem variar. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos, de acordo com os arquivos de instruções que você viu no Exercício 2.
6. Depois da revisão, volte à guia **Conversation** e role a página para baixo.
7. Verifique se há fluxos de trabalho aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos de trabalho deverão entrar na fila de verificações do PR. Se tudo der certo, as verificações do projeto para o aplicativo Astro serão aprovadas. Isso pode levar alguns minutos.

## Peça mudanças ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você pode mencionar o Copilot em comentários do PR ou comentários em linha no código. Ele verá os comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não há um texto único a usar. Por exemplo, você pode pedir que o Copilot:

- adicione comentários no início dos arquivos descrevendo sua finalidade.
- adicione comentários TSDoc a arquivos TypeScript e Astro.
- crie um README que descreva a estrutura do aplicativo Astro.

1. Comente solicitando uma mudança na documentação gerada e mencione **@copilot**, como faria com qualquer pessoa da equipe. Use uma das ideias acima ou proponha outra melhoria.
2. Selecione **View Session** para acompanhar o Copilot; ele iniciará uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para voltar ao PR.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as mudanças, deverá aparecer um novo commit no PR.
5. Selecione **Files changed** para revisar as mudanças.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e mescle-o.

![Marcar o PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revise a funcionalidade de jogos relacionados

Agora, volte ao PR criado pelo Copilot para exibir jogos relacionados na página de detalhes de cada jogo.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com um título semelhante a **Exibir jogos relacionados na página de detalhes do jogo**.
4. Selecione **Files changed** para revisar o código.
5. Depois da revisão, volte à guia **Conversation** e role a página para baixo.
6. Verifique se há fluxos de trabalho aguardando aprovação.
7. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Os fluxos de trabalho deverão entrar na fila de verificações do PR. Se tudo der certo, as verificações do projeto para o aplicativo Astro serão aprovadas.
9. **Opcional:** No Codespace, abra o terminal e execute estes comandos para testar manualmente o branch, substituindo `<branch-name>` pelo nome criado pelo Copilot, como `copilot/fix-8`:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou a funcionalidade de jogos relacionados. Você pode pedir novas mudanças adicionando comentários na guia **Conversation**. Por exemplo, solicite que ajuste a quantidade de jogos exibidos ou adicione cabeçalhos e comentários TSDoc. Como essa issue foi atribuída antes de você atualizar as instruções personalizadas, talvez seja necessário pedir isso explicitamente.

## Revise os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado. Esse PR deve incluir o modo de alto contraste pedido no Exercício 3 e o modo claro solicitado no painel de controle do Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Adicionar modo de alto contraste ao site**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR estará marcado como **[WIP]**. Aguarde a conclusão; isso pode levar alguns minutos.

4. Selecione **Files changed** para revisar o código.
5. Examine a implementação, especialmente:
   - os controles de interface para alternar os modos.
   - o uso do armazenamento local do navegador para guardar as preferências.
   - as mudanças de CSS ou estilo para os modos de alto contraste e claro.
   - os atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - o código JavaScript/TypeScript que gerencia a alternância dos modos.

6. Depois da revisão, volte à guia **Conversation** e role a página para baixo.
7. Verifique se há fluxos de trabalho aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Confirme que as verificações do projeto para o aplicativo Astro foram aprovadas.
10. **Opcional:** No Codespace, abra o terminal e execute os comandos abaixo para testar manualmente o branch, substituindo `<branch-name>` pelo nome criado pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicie o aplicativo e teste os modos de alto contraste e claro no navegador. Confirme que funcionam e que as preferências persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot na implementação. Se encontrar problemas ou oportunidades de melhoria, mencione **@copilot** em um comentário para solicitar mudanças, como fez com os PRs anteriores.

## Exercício opcional — continue delegando

O agente de nuvem é mais útil quando você pode delegar itens reais do backlog e trabalhar em outra coisa. Para praticar, crie algumas issues no seu repositório e atribua-as ao Copilot. Por exemplo:

- criar um formulário de interesse para apoiadores na página de detalhes de um jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Nestas lições, você:

- **Inspecionou os arquivos de instruções personalizados** do repositório para ver seus efeitos no trabalho do agente.
- **Atribuiu issues ao agente de nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para acessibilidade, com alternâncias para os modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como painel de controle** para monitorar e orientar a sessão de acessibilidade.
- **Revisou e ajustou pull requests do agente de nuvem**, mencionando `@copilot` e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Para continuar, experimente os outros ambientes:

- 🖥️ **[Percurso de VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Percurso de CLI](../../cli/)** — entregue duas mudanças revisadas do terminal usando Plan e Autopilot, skills, um agente de QA, MCP do Playwright, Agent Merge e a integração opcional `/delegate` com o agente de nuvem.

No seu repositório, experimente:

- atribuir ao agente de nuvem uma issue de refatoração ou de cobertura de testes.
- criar um agente personalizado para outro domínio.
- configurar `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/

<p align="center">
  <img src="./gambiarra.png" alt="Arte da skill Gambiarra" width="280" />
</p><h1 align="center">gambiarra</h1><p align="center">
  <strong>menos complicação. mais solução.</strong><br />
  A solução mais simples que funciona. sem sacrificar qualidade, segurança ou testes.
</p>O que é?
Gambiarra é uma skill para Claude Code que incentiva um jeito pragmático de desenvolver: entender o problema, mexer somente no necessário e verificar se a solução realmente funciona. Sem modinha

A ideia não é escrever código de qualquer jeito. É evitar coisa desnecessária, mudanças fora do escopo, gasto excessivo de contexto e processos que não agregam valor.
Faça o necessário. Faça direito. Não invente trabalho.

Quando usar
Use a Gambiarra em tarefas como:
- Desenvolvimento e implementação de funcionalidades.
- Correção de bugs e investigação de erros.
- Revisão e refatoração de código.
- Planejamento de mudanças técnicas.
- Continuação de tarefas que já estavam em andamento.
Como ela trabalha
1. Entende o objetivo
Resume o pedido em uma frase, identifica os requisitos e define até três critérios objetivos para considerar a tarefa concluída. Só pergunta quando uma informação ausente realmente impede o trabalho ou pode levar a uma decisão irreversível.
2. Investiga sem vasculhar tudo
Inspeciona o estado do Git, as instruções do projeto e apenas os arquivos relacionados ao problema. Prefere buscas direcionadas a despejar o repositório inteiro no contexto.
3. Escolhe o caminho mais simples
Prioriza mudanças pequenas e coesas, reutiliza padrões e dependências existentes e evita criar abstrações, pacotes, arquiteturas ou funcionalidades que não foram solicitadas.
4. Implementa e testa
Corrige a causa raiz e executa as verificações adequadas. Começa por lint, typecheck ou testes direcionados; amplia para a suíte completa ou build quando o risco justificar.
5. Respeita segurança e limites
Tem cuidado especial com autenticação, autorização, RLS, dados pessoais, pagamentos, migrations e produção. Não expõe segredos nem executa operações destrutivas ou mudanças remotas sem a autorização necessária.
6. Deixa o trabalho pronto para continuar
Em tarefas longas, registra um checkpoint curto com o estado atual, arquivos envolvidos, verificações realizadas, bloqueios e próximo passo. Não recomeça etapas que já foram concluídas.
Regras da Gambiarra
- Simplicidade antes de complexidade: a menor mudança correta costuma ser a melhor.
- Nada de escopo inventado: não implemente melhorias que não foram pedidas.
- Sem agentes por esporte: trabalhe sozinho por padrão; delegue apenas tarefas independentes que realmente justifiquem o custo. Use no máximo dois agentes em paralelo como padrão.
- Sem testes de fachada: não remova verificações importantes para economizar tempo.
- Sem segurança improvisada: mantenha permissões no servidor, menor privilégio e segredos fora do código.
- Sem conclusões falsas: diferencie o que foi implementado do que foi efetivamente verificado.
- Saiba parar: quando os critérios forem atendidos, encerre. Não transforme uma correção pequena em uma reforma completa.
Formato de resposta
Ao concluir uma tarefa, a skill deve preferir um resumo direto:
Feito: [o que foi resolvido, em uma frase].
Verificado: [testes ou comandos executados e seus resultados].
Pendente: [somente se existir algum bloqueio real].
Não precisa listar cada arquivo alterado ou cada comando executado, a menos que isso ajude na revisão.
Instalação no Claude Code
Crie uma pasta para a skill no diretório de skills do Claude Code:

Windows
%USERPROFILE%\.claude\skills\gambiarra\
Linux / macOS
~/.claude/skills/gambiarra/
A estrutura deve ficar assim:
gambiarra/
├── SKILL.md
├── README.md
└── gambiarra.png
O README.md é a documentação. As instruções que o Claude Code carrega ficam no SKILL.md.

Importante: para a skill aparecer com o nome correto, confira se o frontmatter do SKILL.md começa com name: gambiarra. O arquivo de instruções enviado originalmente está identificado como claude-code-efficiency; renomear apenas a pasta não altera esse identificador.
Filosofia
A Gambiarra não é sobre fazer malfeito. É sobre resolver sem transformar o simples em complicado.
<p align="center">
  <strong>Se funciona, está seguro e foi verificado, não complique.</strong>
</p>

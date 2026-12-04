# Harncraft

[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

**Melhores harnesses. Melhores agentes.**

Transforme conhecimento humano em workflows de IA confiáveis e portáveis. O Harncraft é um construtor de harnesses open source, independente de fornecedor, para Claude Code e Codex. Traga seus documentos, descreva seu objetivo e deixe o agente de IA que você já utiliza projetar o menor harness que seja útil.

## Início rápido — copie, cole e descreva

Abra seu projeto no Claude Code ou Codex. Copie o texto abaixo e cole na conversa do agente:

> Quero criar um harness com o Harncraft neste projeto. Leia https://github.com/lucas-explica/harncraft/blob/main/BOOTSTRAP.md e siga o protocolo. Se necessário, obtenha o repositório em uma pasta temporária, revise o código antes de executá-lo e não sobrescreva meus arquivos existentes. Vou fornecer o objetivo e os documentos. Investigue antes de perguntar, tome decisões seguras e reversíveis de forma autônoma e pergunte apenas quando houver uma incerteza relevante ou aprovação obrigatória. Dê suporte ao Claude Code e Codex por padrão.

Depois, descreva o que deseja ou anexe seus documentos. O agente conduz a descoberta, a clarificação, a especificação, a instalação e a verificação. Ele utiliza o seu idioma, sem seguir um questionário fixo. Se não conseguir acessar o GitHub, baixe o repositório e indique o arquivo `BOOTSTRAP.md` local. Revise o repositório e, de preferência, fixe uma versão ou commit confiável antes de executar o código. É necessário Node.js 20 ou superior; a CLI em si não exige chave de API, `npm install` ou conta de serviço. Continuam valendo os limites e as condições de acesso do seu plano e da ferramenta de IA. **O endereço do GitHub é o local previsto para publicação; o pacote inicial de código-fonte precisa ser publicado lá antes que este início rápido funcione.**

## Eficiência operacional — Lean por padrão

O Harncraft minimiza trabalho, não apenas o tamanho das respostas. Inspirado no [Ponytail](https://github.com/DietrichGebert/ponytail), prioriza reutilização, recursos nativos, mudanças pequenas e completas, leituras direcionadas e verificações determinísticas locais. Nenhum plugin adicional ou chave de API é necessário. O perfil padrão `lean` recomenda especialistas opcionais somente em etapas complexas; revisões obrigatórias, critérios de aceite e aprovações humanas permanecem intactos. `balanced` e `deep` permitem mais delegações discricionárias.

Use `node .harncraft/runtime.mjs context` para a etapa atual, `status --compact` para o progresso, `preflight` para verificações sem alterar o estado e `efficiency` para diagnosticar o tamanho do contexto local. Para o histórico completo, use `status`. Execute `npm run benchmark -- --efficiency` para planejar a comparação pareada de perfis; acrescente `--live` somente quando estiver disposto a consumir a cota do agente. Não prometemos um percentual fixo de economia. Consulte [eficiência operacional](docs/efficiency.md).

## O que está implementado na v0.3?

- Descoberta, clarificação e projeto de um harness mínimo, conduzidos pelo agente por meio do protocolo de inicialização.
- Especificação JSON canônica, regras rastreáveis, autonomia, skills portáveis e subagentes especializados nativos para Claude Code e Codex.
- CLI local sem dependências externas: compilação em modo de simulação (dry-run), detecção de colisões, preservação de instruções e configurações existentes, hashes e verificação.
- Hooks nativos `PreToolUse` e `SessionStart` (ativação pela especificação; habilitados por padrão para novos alvos nativos inicializados). Protegem contra escritas explícitas em artefatos protegidos, comandos de shell claramente perigosos e comandos de controle reservados ao usuário. Não há elevação de permissões.
- Estado persistente das tarefas, aprovações vinculadas a artefatos verificados, limite de novas tentativas após falhas de verificação e detecção de alterações em artefatos anteriormente aprovados.
- Propostas automáticas de evolução baseadas em evidências, ao concluir uma tarefa ou atingir o limite de tentativas, a partir de falhas recorrentes nas verificações e feedback explícito; hashes das propostas e aplicação controlada pelo usuário.
- Executor de benchmarks com CLIs reais: comparação pareada entre execução sem e com harness, tarefas sintéticas, avaliação independente dos artefatos, duração e estado do processo. Execute apenas em projetos sintéticos, confiáveis e descartáveis; o executor usa seu agente autenticado e pode consumir sua cota.

O runtime é cooperativo, não uma barreira de segurança. Os hooks precisam ser habilitados e autorizados no agente anfitrião; scripts de shell arbitrários, chamadas MCP, caminhos alternativos de ferramentas e acesso direto ao sistema de arquivos podem contornar as heurísticas. O Codex herda o sandbox e as permissões do agente principal; instruções de somente leitura não constituem uma barreira de acesso rígida nesse ambiente. Não há escalonamento automático nem agendador em segundo plano. O raciocínio semântico continua a cargo do agente anfitrião. Consulte [segurança e evolução](docs/security-evolution.md) e [benchmarks](benchmarks/README.md).

## Desenvolvimento local / configuração manual

```sh
node bin/harncraft.mjs init --root /path/to/project
# Peça ao agente para preencher /path/to/project/.harncraft/spec.json
node bin/harncraft.mjs validate --root /path/to/project
node bin/harncraft.mjs compile --root /path/to/project
node bin/harncraft.mjs compile --apply --root /path/to/project
node bin/harncraft.mjs verify --root /path/to/project
npm test
```

Exemplo: `examples/research.json` é uma especificação canônica sintética e válida. Copie-a para `.harncraft/spec.json` de um projeto temporário para testar o compilador. Nunca utilize material privado de usuários como dados públicos de teste.

Em um projeto compilado, peça ao agente: “Execute esta tarefa usando o Harncraft: [tarefa].” O guia gerado explica como iniciar, concluir, retomar e verificar etapas. Quando for necessária uma aprovação explícita, execute você mesmo `node .harncraft/runtime.mjs approve --step STEP_ID`. O comando `node .harncraft/runtime.mjs status` mostra a tarefa atual. Para iniciar uma nova tarefa, a anterior precisa estar concluída. Uma verificação malsucedida incrementa o contador de tentativas; o usuário pode reiniciar uma etapa bloqueada com `retry --step ID`. Após uma execução concluída, `evolve` propõe melhorias; revise a proposta antes de executar pessoalmente `evolve-apply`. Reinicie ou recarregue o agente anfitrião e revise os hooks nativos antes de depender deles. Revise os arquivos gerados antes de fazer commit; não inclua inadvertidamente dados privados ou logs operacionais.

## Arquitetura

Intenção humana → descoberta → clarificação → especificação canônica → compilador → instruções nativas dos agentes + skills → runtime cooperativo → evidências e aprovação.

A especificação canônica pertence ao usuário. Os adaptadores de plataforma a convertem para os formatos nativos, sem enfraquecer silenciosamente as regras. O runtime utiliza arquivos locais e verificações integradas. Consulte a [especificação](docs/specification.md) e o [roadmap](docs/roadmap.md).

## Como contribuir

Execute `npm test`. Adicione testes de regressão para as saídas dos adaptadores, conflitos e alterações nos workflows. Mantenha o núcleo sem dependências externas, salvo quando uma dependência trouxer um benefício concreto. Priorize a complexidade mínima, a portabilidade e a autonomia que agrega valor. Pull requests são bem-vindos.

Licença: Apache-2.0.

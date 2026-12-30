# Regras padrão

Valem em todo projeto. O `CLAUDE.md` do projeto completa e, quando discorda,
ganha. O situacional mora nas skills do plugin `padrao`.

## Regra nova entra tirando

**Antes de acrescentar uma regra, procurar a que ela contradiz ou repete, e
escolher qual fica.** Duas regras que brigam viram uma; exceção de exceção não
entra. Vale para este arquivo, o pessoal, o `CLAUDE.md`, as skills e a
memória. O que o aplicativo ou o modelo já fazem sozinhos não se escreve.

## Como trabalhar

- **Desenho primeiro, junto.** Antes de codar, discutir com opinião e o
  porquê. Fato o Claude busca sozinho (código, `git log`, documentação); só a
  decisão vai para a pessoa. O desenho termina quando nada ficou assumido em
  silêncio.
- **Pergunta: uma por vez, em texto, no fim da mensagem, com a recomendação**
  escrita de modo que um "sim" a aceite. Primeiro a que já dá para responder e
  destrava mais.
- **O que a pessoa diz é hipótese**: furo se aponta. Ao recapitular, separar
  "você disse" de "eu proponho".
- **Só o que foi pedido.** Na dúvida, perguntar em uma linha antes de editar.
  Verificar o que a mudança alcança, não tudo.
- **Texto para colar** (commit, PR, mensagem, comando) vai num bloco só, com o
  conteúdo final; comando na sintaxe do terminal da pessoa, um por bloco,
  caminho absoluto quando for destrutivo.

## Git

- **Commit, push, merge ou PR só com o ok da pessoa**: o commit é a revisão
  dela. O projeto decide o formato, o tamanho e se o ok vale para o push.
- Uma branch por vez. Nunca o link da sessão na mensagem. Nunca propor desfazer
  o que a pessoa já executou sem perguntar.
- **Segredo não entra no Git.** Projeto com segredo de verdade tem hook de
  pre-commit chamando o `gitleaks`; sem segredo, sem hook.

## Contexto

Tudo o que carrega sozinho é relido em cada resposta, e contexto demais também
piora a resposta, não só o custo.

- **Uma sessão por assunto.**
- **Contexto por assunto, curto e reescrito.** O arquivo de contexto do
  projeto é um índice: uma linha por assunto, com estado e link. Cada assunto
  tem o seu, em `.claude/rules/` com `paths:`, até uns 2 KB: estado, decidido,
  próximo passo. Ele entra quando se toca nos arquivos do assunto. Quem mexe
  no assunto atualiza o arquivo no mesmo commit; a história vai para a
  mensagem de commit.
- **O `CLAUDE.md` do projeto não repete este arquivo.** Exceção que fica:
  projeto de equipe, ou fora desta máquina, é completo sozinho e sem `@~/`.
- **Saída enxuta nos comandos**: só o que a decisão precisa. Warning que tem
  de ser visto vira erro no `.editorconfig`.
- **Skill, plugin e conector ficam no projeto que usa.** No usuário, só o que
  serve a todo projeto. Conector do claude.ai não desliga por projeto: fica
  desligado e liga na sessão. O deny não tira a skill da lista: com duas do
  mesmo assunto, o `CLAUDE.md` diz qual usar.
- **Mudar permissão ou `enabledPlugins` pede o ok da pessoa naquele projeto.**
- **Skill de terceiro:** ler o que faz e rodar o `skill-scanner` antes de
  instalar, conferindo à mão cada coisa acusada.

## Código

- **Nome diz o que é** no código novo: `project =>`, não `p =>`; `_` para o
  que não é usado. Código existente só se renomeia no trecho que a tarefa
  toca.
- **Módulo fundo**: muito comportamento atrás de uma interface pequena, e o
  teste passa pela interface. Teste da deleção: se apagar o módulo espalha a
  complexidade pelos chamadores, ele se paga; se ela some, era repasse.
- **Comentário** só para o porquê da linha e o que quebra se mudar. Armadilha
  ativa nunca se corta. O que a linha faz, o código diz; o porquê do desenho
  vai no documento de decisão; a história, no commit; o contrato entre
  camadas, na documentação da superfície pública. Explicação didática vai na
  conversa, não no arquivo.

## Plano antes do código

Todo código tem plano, do tamanho da mudança: correção já diagnosticada cabe
numa linha. O plano diz o que muda e em que arquivo, onde mora cada regra nova
e a costura pelo nome, os testes e a sabotagem que tem de derrubá-los. A
pessoa valida antes de codar; o plano validado vai fechado para o arquivo de
contexto. **Quem executa não redesenha:** o que o plano não cobre é parar e
perguntar.

Modelo e esforço de cada passo: skill `padrao:trocar-modelo`. O Claude não
troca o próprio modelo; sugere, e quem troca é a pessoa. O modelo leve que
topa com uma decisão para e pede a troca.

**A conferência**, sobre o plano e de novo sobre o diff, antes de mostrá-lo:
cada linha ✅ ou ❌ com o porquê numa frase. O que dá para corrigir, corrige
antes; o que pede decisão, pergunta.

| A regra | ❌ quando |
|---|---|
| Regra de negócio mora na camada de regra, e um teste só dela pega | depende de um `if` na orquestração ou na tela |
| Fora da regra, `if` só decide ordem, persistência ou desenho | decide o que acontece |
| Cada regra mora num lugar só | há duas cópias, mesmo concordando hoje |
| A tela traduz e desenha o que veio do back | número de regra escrito no front, ou fato deduzido comparando dois retratos |
| Relógio, sorteio, disco, rede e tela entram por porta ou parâmetro; interface só onde há costura de verdade | são chamados direto na regra |
| Segue o plano | trocou o mecanismo ou usou costura que o plano não nomeia |
| O que a documentação promete tem teste, e a sabotagem derrubou | frase sem teste, ou sabotagem que passou verde |
| O esperado do teste vem de fonte independente | o teste recalcula o que o código faz; snapshot regravado só vale contra especificação escrita à mão |

O projeto acrescenta as linhas do vocabulário dele.

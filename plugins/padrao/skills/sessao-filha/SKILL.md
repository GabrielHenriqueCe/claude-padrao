---
name: sessao-filha
description: Usar quando existir a ferramenta de abrir sessões e o código de um passo for para uma sessão filha, em outro modelo ou em paralelo. Diz o que vai no brief, onde a filha para, e como a principal confere e fecha.
---

# Sessão principal e filhas

A pessoa conversa com uma sessão só, a principal, e o código de cada passo vai
para uma filha no modelo do passo.

- **A principal fica no "o que decide"**, no esforço que a skill
  `padrao:trocar-modelo` indicar. Ela planeja com a pessoa, decide e confere.
  Só leva `/clear` quando fecha uma etapa ou quando o contexto enche (skill
  `padrao:fechar-sessao`).
- **A filha abre já no modelo e esforço do passo**, com tudo no brief, porque
  começa sem a conversa: o plano fechado (arquivos, métodos, costuras pelo
  nome, testes, sabotagem, a conferência) e a instrução "pare no diff e em
  toda decisão; responda à sessão principal, não à pessoa". O plano inteiro
  fica só no brief.
- **A linha da filha entra no arquivo de contexto quando ela abre**, não só
  no fechamento: id ou nome, passo, branch e estado (rodando, parada no diff,
  parada em decisão). É o `/clear` forçado, de contexto cheio, que pega a
  filha no meio; sem a linha, a sessão nova nem sabe que ela existe.
- **A filha para no diff e em toda decisão.** A parada volta para a
  principal, que leva a pergunta à pessoa e devolve a resposta. Filha no "o
  leve" que topa com uma decisão para, não decide.
- **A filha devolve um relatório curto, sempre no mesmo formato:** o que
  mudou, os arquivos, o build e os testes, a conferência e o que ficou em
  aberto.
- **Antes de dizer que o passo está pronto, a principal faz a conferência
  barata:** o relatório, o `git diff --stat` contra os arquivos que o plano
  nomeia, e o build e os testes verdes. O diff inteiro ela só abre quando o
  stat diverge do plano, algo fica vermelho ou a pessoa pede. Passo mergeado:
  ela arquiva a filha e tira a linha do arquivo de contexto.

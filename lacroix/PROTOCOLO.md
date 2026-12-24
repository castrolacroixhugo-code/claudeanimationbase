# Protocolo de trabalho: Claude (chat) + Claude Code

Pasta de troca entre as duas sessões. Branch: `lacroix-reflexo`.

## Papéis
- **Claude (chat):** planeja, escreve o briefing em `briefings/TAREFA-NNN.md` e revisa o resultado.
- **Claude Code (terminal):** lê a tarefa aberta, executa, salva o código em `scripts/` e preenche `STATUS.md`.

## Fluxo
1. Claude (chat) cria `briefings/TAREFA-NNN.md` com o status `ABERTA` e faz o push.
2. No Claude Code: `git pull origin lacroix-reflexo` e depois "execute a tarefa aberta em lacroix/briefings".
3. Claude Code executa, atualiza `STATUS.md` e muda a tarefa para `CONCLUÍDA` ou `BLOQUEADA`, com commit e push.
4. Claude (chat) faz o pull, revisa e abre a próxima tarefa.

## Regras
- Nada de artes do Reflexo, narrações, fotos ou dados pessoais neste repositório: ele é **público**.
  Esses arquivos ficam só no computador.
- Antes de apagar arquivos, sobrescrever algo importante ou publicar externamente, parar e pedir o "OK" do Grão-Mestre.
- Commits pequenos, com mensagem no formato `TAREFA-NNN: o que foi feito`.

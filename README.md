# Semana Leve — versão 1.6

Um planner semanal para celular, instalável como app (PWA). Funciona offline e guarda os dados só no aparelho de cada pessoa (localStorage). Não precisa de servidor nem de login.

## Arquivos

- `index.html`: o app inteiro (HTML, CSS e JS)
- `manifest.webmanifest`: nome, cores e ícones do app instalado
- `sw.js`: service worker, que faz o app abrir offline
- `icon-*.png` / `icon.svg`: ícones

## Testar no seu computador

```bash
npx serve .
# ou
python3 -m http.server 8080
```

Abra `http://localhost:8080`. O service worker só funciona em `localhost` ou `https`.

## Publicar (grátis) para testar no celular

O jeito mais rápido é a **Netlify Drop**: acesse app.netlify.com/drop e arraste a pasta. Você recebe um link `https://`.

Também funcionam:
- **Vercel**: `npx vercel` dentro da pasta
- **GitHub Pages**: suba a pasta num repositório e ative o Pages em Settings → Pages

## Instalar no celular

- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** ou **Adicionar à tela inicial**
- **iPhone (Safari):** abra o link → botão Compartilhar → **Adicionar à Tela de Início**

## Publicar uma atualização

1. Edite os arquivos.
2. Em `sw.js`, troque `semana-leve-v1` por `semana-leve-v2` (e assim por diante).
3. Publique de novo. O app baixa a versão nova na próxima vez que for aberto (às vezes precisa fechar e abrir de novo).

## Como os dados funcionam

Tudo fica na chave `semanaleve-v1` do localStorage (formato v2; dados da 1.0 são convertidos sozinhos):

- `acts`: atividades da semana base (`days`, `t` horário, `goal` vezes por semana ou 0, `remind` só lembrete, `color`)
- `checks`: tarefas marcadas, com chave `AAAA-MM-DD|idDaAtividade`
- `ov`: ajustes de um dia (passado para outro dia, pulado, editado, `ng` = não conta para a meta)
- `extra`: tarefas avulsas de um dia (`g` liga a tarefa a uma meta, como no "+ Fiz hoje")
- `goals`: metas semanais, por semana (`goals["AAAA-MM-DD da segunda"]`)
- `year`: metas do ano (`area`, `due`, `type` steps|num, `steps[]`, `target`/`current`/`unit`, `why`, `doneAt`). Itens levados pra semana ficam em `extra` com `y` (meta) e `ys` (etapa)
- `inbox`: a aba "Anotações"

O backup em Ajustes exporta e importa esse mesmo JSON.

## Ideias para a versão 2

- Sincronização entre aparelhos (Supabase com login por link mágico)
- Liberação automática do acesso depois da compra (webhook da Kiwify ou da Hotmart)
- Lembretes por notificação
- Mais modelos prontos de semana

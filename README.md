# My Extensions

Repositório pessoal de extensões para Anikku/Aniyomi (formato de repositório do Mihon).

## Como usar

No app, vá em **Navegar → Anime extension repos** e adicione:

```
https://raw.githubusercontent.com/kx4x/my-extensions/main/index.min.json
```

Depois, em **Extensões**, atualize a lista e instale a extensão desejada (confirme a confiança na assinatura quando o app perguntar).

Atalho (deep link):

```
aniyomi://add-repo?url=https%3A%2F%2Fraw.githubusercontent.com%2Fkx4x%2Fmy-extensions%2Fmain%2Findex.min.json
```

## Estrutura

- `index.min.json` — índice de extensões
- `repo.json` — metadados e fingerprint da chave de assinatura do repositório
- `apk/` — APKs assinados
- `icon/` — ícones exibidos no app

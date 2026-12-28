# My Extensions

Repositório pessoal de extensões para Anikku/Aniyomi (formato de repositório do Mihon).

## Como usar

No app, vá em **Navegar → Anime extension repos** e adicione:

```
https://raw.githubusercontent.com/kx4x/my-extensions/main/index.min.json
```

Depois, em **Extensões**, atualize a lista e instale a extensão desejada (confirme a confiança na assinatura quando o app perguntar).

> **Índice `.pb`**: este repositório publica os dois formatos. O `repo.json` declara
> `"index_v2": ".../index.pb"` — apps com suporte a `index_v2` (Mihon e forks atuais)
> usam o **`index.pb`** automaticamente ao adicionar o repo pela URL acima, sem
> precisar colar o `.pb` na mão. Apps que ainda só leem `index.min.json`
> (Anikku/Aniyomi atuais) continuam usando o índice JSON normalmente.

Atalho (deep link):

```
aniyomi://add-repo?url=https%3A%2F%2Fraw.githubusercontent.com%2Fkx4x%2Fmy-extensions%2Fmain%2Findex.min.json
```

## Estrutura

- `index.min.json` — índice de extensões (JSON, compatível com Anikku/Aniyomi)
- `index.pb` — índice de extensões em protobuf (gzip), usado via `index_v2` do `repo.json` por apps com suporte ao formato
- `index.json` — índice completo (JSON pretty)
- `repo.json` — metadados, fingerprint da chave de assinatura e URL do `index.pb` (`index_v2`)
- `apk/` — APKs assinados
- `icon/` — ícones exibidos no app

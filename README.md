# Kaha — site dos apps

Site estático da Kaha: uma home para os dois apps (Kaha Trainer e DietCoach), a
landing de cada um e os documentos legais dos dois. HTML e CSS puros, **sem build
e sem dependência**: o que está na pasta é o que vai para o ar.

## Estrutura

```
index.html                           home: os dois apps (em inglês)
trainer/index.html                   landing do Kaha Trainer (em inglês)
dietcoach/index.html                 landing do DietCoach (em inglês)
assets/css/style.css                 folha única, usada por todas as páginas
assets/js/site.js                    só fecha o menu de app aberto ao clicar fora
assets/img/                          ícones e screenshots dos apps (bebe-icon.png: Bebê)

privacy/{en,es,pt-br}/               Kaha Trainer — Política de Privacidade
terms/{en,es,pt-br}/                 Kaha Trainer — Termos de Serviço
user-privacy/{en,es,pt-br}/          Kaha Trainer — Suas escolhas de privacidade
support/{en,es,pt-br}/               Kaha Trainer — Suporte

dietcoach/privacy/{en,es,pt-br}/     DietCoach — Política de Privacidade
dietcoach/user-privacy/{en,es,pt-br}/ DietCoach — Suas escolhas de privacidade
dietcoach/support/{en,es,pt-br}/     DietCoach — Suporte
                                     (termos: o EULA padrão da Apple)

bebe/privacy/{en,es,pt-br}/          Nanu — Política de Privacidade
bebe/user-privacy/{en,es,pt-br}/     Nanu — Suas escolhas de privacidade
bebe/support/{en,es,pt-br}/          Nanu — Suporte
bebe/terms/{en,es,pt-br}/            Nanu — Termos de Uso (EULA da Apple +
                                     aviso médico + assinaturas). Sem landing.

gravidez/index.html                  Nanita — landing (em inglês, com um parágrafo em pt/es)
gravidez/privacy/{en,es,pt-br}/      Nanita — Política de Privacidade
gravidez/user-privacy/{en,es,pt-br}/ Nanita — Suas escolhas de privacidade
gravidez/support/{en,es,pt-br}/      Nanita — Suporte
gravidez/terms/{en,es,pt-br}/        Nanita — Termos de Uso (EULA da Apple +
                                     aviso médico + plano Sem anúncios)

sexlife/index.html                   Lumbre — página simples (inglês + pt/es)
sexlife/privacy/{en,es,pt-br}/       Lumbre — Política de Privacidade
sexlife/user-privacy/{en,es,pt-br}/  Lumbre — Suas escolhas de privacidade
sexlife/support/{en,es,pt-br}/       Lumbre — Suporte
sexlife/terms/{en,es,pt-br}/         Lumbre — Termos de Uso (18+, consentimento,
                                     aviso médico, conexão com o par e Lumbre Plus;
                                     no iPhone vale também o EULA da Apple). É para
                                     onde aponta o `LegalLinks.kt` do Android.
                                     App 18+: cabeçalho próprio, sem menu dos
                                     outros apps, sem link na home e `noindex`.

tiku/index.html                      Tiku — página simples (inglês + pt/es)
tiku/privacy/{en,es,pt-br}/          Tiku — Política de Privacidade
tiku/terms/{en,es,pt-br}/            Tiku — Termos de Uso (EULA da Apple + regras
                                     de conteúdo das competições + prêmios)
tiku/support/{en,es,pt-br}/          Tiku — Suporte. Sem anúncios: sem user-privacy.

manman/index.html                    Mànmàn — página simples (inglês + pt/es)
manman/privacy/{en,es,pt-br}/        Mànmàn — Política de Privacidade (iOS, Android e web)
manman/support/{en,es,pt-br}/        Mànmàn — Suporte (termos: EULA da Apple).
                                     Sem anúncios: sem user-privacy.

_redirects                           redirecionamentos (Netlify)
vercel.json                          os mesmos redirecionamentos (Vercel)
```

Os documentos do Kaha Trainer ficam na raiz porque essas URLs já estão no app
publicado e no App Store Connect — **não mover**. O DietCoach vive debaixo de
`/dietcoach`.

Toda página tem o mesmo cabeçalho: a marca leva à home e há um menu por app
(`<details>`, funciona sem JS). Ao mudar um link do menu, mudar em todas as páginas.

Cada documento tem também um `index.html` na raiz (`/privacy`) que manda para o
idioma do navegador.

### ⚠️ `pt-br` é minúsculo, e isso não é estilo

O disco do Mac **não diferencia maiúsculas**: criar `privacy/pt-br` ao lado de
`privacy/pt-BR` não cria duas pastas, sobrescreve a que existia. Um host estático,
por outro lado, diferencia — `/privacy/pt-BR` daria 404 se a pasta no disco for
minúscula. Por isso há uma grafia só, a minúscula, e a variante com maiúscula
existe apenas como redirecionamento em `_redirects` e `vercel.json`.
`LegalLinks.swift`, no app, monta a URL com `pt-br`. Não recriar a pasta maiúscula.

## URLs que o App Store Connect espera

### Kaha Trainer

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/privacy/pt-br` |
| Opções de privacidade do usuário | `https://kahatrainer.com/user-privacy/en` (`/es`, `/pt-BR`) |
| URL de suporte | `https://kahatrainer.com/support/en` (`/es`, `/pt-BR`) |
| URL de marketing | `https://kahatrainer.com/` |

### DietCoach

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/dietcoach/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/dietcoach/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/dietcoach/privacy/pt-br` |
| Opções de privacidade do usuário | `https://kahatrainer.com/dietcoach/user-privacy/en` (`/es`, `/pt-br`) |
| URL de suporte | `https://kahatrainer.com/dietcoach/support/en` (`/es`, `/pt-br`) |
| URL de marketing | `https://kahatrainer.com/dietcoach/` |

### Nanu

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/bebe/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/bebe/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/bebe/privacy/pt-br` |
| Opções de privacidade do usuário | `https://kahatrainer.com/bebe/user-privacy/en` (`/es`, `/pt-br`) |
| URL de suporte | `https://kahatrainer.com/bebe/support/en` (`/es`, `/pt-br`) |
| Termos de uso (EULA) | `https://kahatrainer.com/bebe/terms/en` (`/es`, `/pt-br`) |

O menu do Nanu no cabeçalho existe só nas páginas de `bebe/` (não há
landing ainda); as demais páginas ainda mostram só Kaha Trainer e DietCoach.

### Nanita (app de gravidez; a pasta continua `gravidez`)

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/gravidez/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/gravidez/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/gravidez/privacy/pt-br` |
| Opções de privacidade do usuário | `https://kahatrainer.com/gravidez/user-privacy/en` (`/es`, `/pt-br`) |
| URL de suporte | `https://kahatrainer.com/gravidez/support/en` (`/es`, `/pt-br`) |
| Termos de uso (EULA) | `https://kahatrainer.com/gravidez/terms/en` (`/es`, `/pt-br`) |
| URL de marketing | `https://kahatrainer.com/gravidez/` |

O menu do Nanita no cabeçalho existe só nas páginas de `gravidez/`.

### Tiku (app de hábitos)

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/tiku/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/tiku/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/tiku/privacy/pt-br` |
| URL de suporte | `https://kahatrainer.com/tiku/support/en` (`/es`, `/pt-br`) |
| Termos de uso (EULA) | `https://kahatrainer.com/tiku/terms/en` (`/es`, `/pt-br`) |
| URL de marketing | `https://kahatrainer.com/tiku/` |

As páginas do Tiku saem de um gerador (texto dos 3 idiomas num arquivo só); ao
mudar o app, conferir que os caminhos citados (Perfil › …) continuam certos.

### Mànmàn (flashcards de mandarim; iOS, Android e manman.com.br)

| campo | URL |
|---|---|
| Política de privacidade (Inglês EUA) | `https://kahatrainer.com/manman/privacy/en` |
| Política de privacidade (Espanhol) | `https://kahatrainer.com/manman/privacy/es` |
| Política de privacidade (Português BR) | `https://kahatrainer.com/manman/privacy/pt-br` |
| URL de suporte | `https://kahatrainer.com/manman/support/en` (`/es`, `/pt-br`) |
| Exclusão de conta (Google Play) | `https://kahatrainer.com/manman/support/en/#delete-account` |
| URL de marketing | `https://kahatrainer.com/manman/` |

O app iOS abre as versões `pt-br/` (com barra no fim). A política descreve a
Turma como ela é hoje (todos com conta veem o placar); quando a Turma passar a
ser por amizade, atualizar a seção 2.4 nos 3 idiomas.

Os apps abrem as mesmas páginas por `LegalLinks.swift`, que monta
`base/documento/idioma`.

## Pendências antes de publicar

1. **HTTPS do domínio** — em 2026-09-24 `https://kahatrainer.com` respondia com o
   certificado do GitHub (`*.github.io`), não com um do domínio: o navegador mostra
   erro de segurança, e o revisor da Apple também. No repositório, *Settings → Pages*:
   conferir o domínio personalizado e marcar **Enforce HTTPS** (o certificado do Let's
   Encrypt sai em alguns minutos depois que o DNS está certo).
2. **Botão de download** — hoje é "Coming soon" apontando para o e-mail. Quando cada
   app sair, trocar por `https://apps.apple.com/app/idXXXXXXXXX` no hero e no CTA final
   da landing dele (`trainer/index.html`, `dietcoach/index.html`) e no card da home.
3. **Screenshots** — cada app tem só as telas de boas-vindas. Faltam as telas de uso
   (Kaha Trainer: treino, ficha, progresso, competição; DietCoach: diário, prato,
   estratégia, progresso).

Já preenchido: a entidade (**CloudArbitration LTDA**) e o foro (**Brasil**) em todos
os documentos, nos três idiomas.

## Rodar localmente

```bash
python3 -m http.server 8765
```

E abrir <http://127.0.0.1:8765>. É preciso servir por HTTP, e não abrir o arquivo
direto, porque os links internos são absolutos (`/privacy/en`).

## Publicar

Qualquer host estático serve. Arrastar a pasta para o Netlify já funciona,
`_redirects` incluso. Na Vercel/Cloudflare Pages, os redirecionamentos do
`_redirects` precisam ser reescritos no formato do host — ou basta confiar nos
`index.html` de redirecionamento, que funcionam em qualquer lugar.

Depois de publicar, apontar o domínio `kahatrainer.com` para o host e conferir as
seis URLs da tabela acima antes de salvar no App Store Connect.

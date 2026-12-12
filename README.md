# Avalon Client

Avalon Client é um launcher desktop não oficial para Minecraft: Java Edition no Windows, desenvolvido no ecossistema CRW Intelligence. Ele organiza perfis de jogo, versões do Minecraft, mods, pacotes de recursos e shaders.

## Estado do projeto

- **Revisão de teste:** R10 (1.0.0-alpha.2). O catálogo inclui o Minecraft 1.8.9 e versões modernas. A presença no catálogo não representa validação completa de cada versão.
- **Conta Microsoft:** o fluxo usa o registro do próprio Avalon. Em um teste, a autorização Microsoft avançou, mas o serviço do Minecraft retornou HTTP 403 na etapa de emissão do token. O login completo permanece pendente da revisão de acesso à API e de um novo teste.
- **Uso da API:** autenticar cada jogador com sua própria conta Microsoft, verificar o acesso ao Minecraft: Java Edition e consultar seu perfil para iniciar o jogo.
- **Modo offline:** usado para testes locais. Serviços online autenticados exigem uma conta com o direito de acesso correspondente.

## Capturas da revisão R10

As imagens foram feitas no aplicativo de teste sem iniciar sessão. O nome **OneClient CRW** ainda aparece no cabeçalho dessa revisão. O aplicativo apresentado e registrado para revisão é **Avalon Client**.

| Boas-vindas | Idioma | Conta |
| --- | --- | --- |
| [![Boas-vindas ao Avalon Client](01-boas-vindas.jpg)](01-boas-vindas.jpg) | [![Seleção de idioma](02-idioma.jpg)](02-idioma.jpg) | [![Tela de conta do Avalon Client](03-conta.jpg)](03-conta.jpg) |

## For reviewers

Avalon Client is an unofficial Windows desktop launcher for Minecraft: Java Edition. It manages game profiles, versions, mods, resource packs and shaders. We are requesting Minecraft Java Game Service API access for Avalon Client's own registered Microsoft application to sign users in with their own accounts, verify entitlement and retrieve their Minecraft profile. The current test build is R10. During testing, Microsoft authorization proceeded, but Minecraft token issuance returned HTTP 403. Full sign-in has yet to be validated.

## Créditos

O launcher incorpora código do [OneLauncher](https://github.com/Polyfrost/OneLauncher). As licenças e atribuições dos componentes originais continuam aplicáveis. Minecraft e suas marcas pertencem aos respectivos titulares. Avalon Client é um projeto não oficial e não é aprovado nem associado à Mojang ou à Microsoft.

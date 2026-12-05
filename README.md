# Green Lantern: Rise of the Manhunters — Portable

<a href="https://recomplauncher.com/game/green-lantern-recomp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>

Launcher portátil para Windows x64 que extrai uma imagem ISO fornecida pelo usuário e inicia a versão recompilada de Green Lantern: Rise of the Manhunters.

## Download

O pacote portátil está em [Green-Lantern-portatil-pessoal-20261014.rar](./Green-Lantern-portatil-pessoal-20261014.rar). Ele inclui o launcher, o executável, as dependências e o extrator.

O suporte ao RecompLauncher está descrito em [recomplauncher.json](./recomplauncher.json). Para a configuração integrada aparecer para jogadores, o manifesto também precisa estar na raiz de um pacote ZIP para Windows publicado em GitHub Releases. O pacote RAR atual não contém esse arquivo.

## Requisitos e uso

- Windows x64 com GPU compatível com DirectX 12.
- Uma cópia própria e uma ISO compatível de Green Lantern: Rise of the Manhunters para Xbox 360. A ISO não é incluída.
- Extraia o RAR e execute `Iniciar Green Lantern.cmd`.
- Na primeira execução, selecione a ISO. Os arquivos extraídos ficam em `game` ao lado do launcher; nas próximas execuções, abra o mesmo `.cmd`.

ISOs criptografadas ou incompatíveis podem falhar. Consulte os logs criados pelo launcher. A compatibilidade não é garantida.

## Licenças e avisos

O extrator adaptado de 360tools está sob MIT; veja `tools/LICENSE-360tools-MIT.txt`. A licença do Python está dentro do pacote, em `tools/python/LICENSE.txt`. Os runtimes Microsoft são distribuídos conforme os termos da Microsoft, indicados no `LEIA-ME.txt` do pacote. As dependências ReXGlue permanecem sujeitas aos termos aplicáveis.

Leia [Avisos legais e condições de uso](./LEGAL.md) para informações sobre direitos, marcas, redistribuição e uso. Projeto de fã, sem afiliação com Warner Bros., DC ou os titulares de Green Lantern. Green Lantern e seus elementos pertencem aos respectivos titulares. O pacote não inclui arquivos de jogo nem remove criptografia de imagens.

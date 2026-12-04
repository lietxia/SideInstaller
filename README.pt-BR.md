<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**Instale o SideStore e o LiveContainer diretamente no seu iPhone. Sem PC necessário.**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#requisitos)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **Instale o SideInstaller apenas pela fonte oficial.**
>
> Este projeto é de código aberto, o que significa que qualquer pessoa pode bifurcar o código, inserir um ladrão de credenciais que
> envia seu Apple ID e sua senha para o próprio servidor, recompilá-lo e redistribuí-lo com o mesmo
> nome e ícone. Uma bifurcação maliciosa é idêntica ao app real por fora.
>
> As **únicas** versões que publico são:
> - **Site:** https://sideinstaller.net/
> - **Repositório:** https://github.com/FrizzleM/SideInstaller
>
> Não instale o SideInstaller de nenhum outro site, fonte do AltStore, canal do Telegram, servidor do Discord,
> repositório de apps ou espelho, não importa quão oficial pareça. Redistribuir minhas versões sem consentimento explícito também é proibido pela
> [licença](LICENSE.md).
>
> Existe um site falso chamado "sideinstaller.com". Esse site **não é legítimo** e provavelmente fornece malware. Certifique-se de
> baixar apenas das **fontes oficiais** listadas acima.

> [!NOTE]
> **Sobre esta bifurcação — apenas documentação.** Esta bifurcação existe somente para traduzir e esclarecer estas
> instruções. Ela compila e distribui **nenhum binário do app**; todos os links de download ainda apontam para as
> fontes oficiais acima. O código-fonte do app aqui está inalterado. Sempre baixe o app real em
> https://sideinstaller.net/ — nunca de uma bifurcação, espelho ou IPA recompilado.

---

## O que é

O SideStore e o LiveContainer são atualmente a melhor forma de fazer sideload no iOS. No entanto, há um grande
problema: instalá-los exige um PC, que muitas pessoas não têm. Foi por isso que criei o SideInstaller,
um app iOS gratuito e de código aberto que os instala diretamente no seu iPhone, sem PC necessário.

O SideInstaller cuida de todo o processo de configuração no próprio dispositivo. Ele se encarrega do pareamento, do
provisionamento e dos passos de instalação que normalmente forçam você a conectar um computador e rodar
ferramentas de desktop, tudo a partir de um único app rodando no próprio celular. Quando termina, você tem uma
instalação completa e funcional do SideStore e do LiveContainer, pronta para fazer sideload dos seus próprios apps.

Tudo foi feito para ser simples. Não há configuração complicada, nem linha de comando, e não é preciso
entender como funciona qualquer uma das peças por trás. Basta abrir o app, seguir alguns passos e deixar
que ele faça o resto. Para quem sempre quis fazer sideload mas não tinha um Mac ou PC, isso remove a
maior barreira para começar.

E, como é de código aberto, você não precisa acreditar apenas na minha palavra. O código completo está disponível para
qualquer pessoa ler, auditar ou contribuir, para que você veja exatamente o que está
rodando no seu dispositivo.

## Requisitos

- Um iPhone ou iPad com iOS 27+ (iOS 17.4+ com um arquivo de pareamento feito em um computador; a partir do
  iOS 26.4, um [arquivo de pareamento remoto](#ios-264-a-26x-um-arquivo-de-pareamento-remoto))
- Wi-Fi (apenas na primeira vez)
- Suas credenciais da conta Apple (não coletadas)

## Como usar

O [siboot](https://github.com/FrizzleM/siboot) instala o SideInstaller a partir do próprio iPhone, assinado
com sua própria conta Apple: sem computador e sem certificado. É um único comando no a-Shell mini (ou
em a-Shell), com o LocalDevVPN conectado. Você precisa do iOS 27 ou posterior, de Wi-Fi e com o Developer Mode
ativado. O site [sideinstaller.net](https://sideinstaller.net/install.html) mostra as mesmas etapas.

1. **Obtenha os apps.** Instale o [a-Shell mini](https://apps.apple.com/app/id1543537943) e
   o [LocalDevVPN](https://apps.apple.com/app/id6755608044), ambos gratuitos na App Store. Também funciona
   o [a-Shell](https://apps.apple.com/app/id1473805438) completo.
2. **Ative o Developer Mode** em Ajustes › Privacidade e Segurança › Developer Mode e depois reinicie.
   Ainda não aparece? Ele aparece quando o siboot estiver esperando parear, então ative-o nesse momento.
3. **Execute o siboot.** Conecte o LocalDevVPN, abra o a-Shell mini, cole isto e pressione Return:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   Ele instala o siboot e abre a página dele no a-Shell. Toque em **Permitir** quando o a-Shell pedir acesso à
   rede local. Escolha o SideInstaller na aba Instalar e toque em **Instalar**. Na primeira vez, ele faz o pareamento
   do iPhone consigo mesmo: toque em **Start pairing** (uma Picture in Picture mantém o siboot em execução e mostra o
   código), abra **Ajustes › Privacidade e Segurança › Developer Mode**, role até o fim, toque em
   **Pair with siboot** e informe sua senha e o código de 6 dígitos. Volte ao a-Shell quando os Ajustes
   disserem que o pareamento foi feito (nas execuções seguintes é usado o pareamento salvo). Em seguida, informe
   o e-mail, a senha e o código de verificação da sua conta Apple. Na primeira vez, confie na sua conta Apple em
   **Ajustes › Geral › VPN & Device Management**. Mantenha o a-Shell aberto enquanto o siboot funciona; depois,
   basta digitar `siboot` nele.
4. **Abra o SideInstaller.** Com o LocalDevVPN conectado, entre com sua conta Apple e toque em
   **Instalar o SideStore** ou em **Instalar o SideStore + LiveContainer**.

### Legado: certificados corporativos

Antes do iOS 27, ou se o siboot não funcionar para você, instale o SideInstaller com um dos certificados corporativos
em [sideinstaller.net/#legacy](https://sideinstaller.net/#legacy) em vez disso, e siga a partir do passo 4.

### Links

O SideInstaller abre três tipos de link `sideinstaller://` e pede confirmação antes de agir sobre qualquer um deles:

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` baixa o IPA como o
  .ipa personalizado e o instala, para instalações com um toque a partir de um site.
- `sideinstaller://pairingFile?data=<base64 pairing file>` importa um arquivo de pareamento. O SideStore envia
  um de volta quando solicitado com `sidestore://pairing?urlname=sideinstaller`, que é o que **Obter do
  SideStore** no cartão Arquivo de pareamento faz.
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` faz o SideInstaller assinar
  com esse certificado a partir de então, assim que a Apple o listar entre os certificados do seu Apple ID.
  **Usar o certificado do SideStore** (no pop-up "Já existe um certificado" e na página Certificados) pede ao SideStore
  o próprio com
  `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)`
  (codificado em porcentagem), para que o único certificado de um Apple ID gratuito sirva aos dois apps. Essa resposta é o
  único link que não pede confirmação de novo: o SideStore acabou de perguntar se poderia exportá-lo.

O Discord e a maioria dos apps de conversa só tornam links `https://` tocáveis, então, para postar um link de instalação lá, use
`https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>`. Essa página mostra
onde o IPA é baixado e o entrega a `sideinstaller://install`, com um botão para quando o iOS não abrir o
app sozinho.

### Shortcuts

As ferramentas do SideInstaller são ações no app Shortcuts, de modo que um atalho, uma automação, o
botão de Ação ou a Siri podem executá-las:

- **Simulação de localização:** Set Location (um lugar escolhido no mapa, um endereço ou uma localização de
  outra ação), Set Location to Coordinates, Set Location to Saved Place, Reset Location, Get
  Spoofed Location, Is Location Spoofed, Play GPX Route, Travel to Place (uma rota planejada sobre
  OpenStreetMap, percorrida a pé, de bicicleta ou de carro no limite de velocidade de cada estrada), Stop Route, Save Place e
  Delete Saved Place.
- **Apps instalados por sideload:** Get Sideloaded Apps (cada um com o dia em que expira e os dias restantes),
  Refresh All Apps e Refresh App.
- **Instalação:** Install App (SideStore, LiveContainer + SideStore, Madeira ou AltStore, estável ou
  nightly), Install IPA e Install IPA from URL. Elas abrem o SideInstaller, pois uma instalação pode
  parar para pedir algo ali.
- **Pareamento e o restante:** Get Pairing File, Import Pairing File, Install Pairing File into Apps,
  Show Developer Mode in Settings, Is LocalDevVPN Connected, Connect LocalDevVPN e Get Activity
  Log.

As outras ações rodam em segundo plano, pelo LocalDevVPN, como as próprias páginas do app, então o túnel dele
precisa estar ativo: conecte-o antes delas (a ação Set VPN dos Atalhos pode) ou ative **Iniciar o LocalDevVPN quando for preciso**, e a ação pede para continuar no SideInstaller a fim de conectá-lo. Uma localização definida por um
atalho permanece definida até Reset Location: o SideInstaller continua rodando em segundo plano para mantê-la,
como quando você define uma no app. A Siri reconhece "Spoof my location to *saved place* with
SideInstaller", "Reset my location with SideInstaller" e "Refresh my apps with SideInstaller".
Os nomes das ações estão em inglês; o que elas dizem quando executadas estão no idioma do SideInstaller.

## Compatibilidade

| iOS | É compatível? |
| --- | --- |
| 27+ | ✅ Sim |
| 26.4 - 26.7 | ⚠️ Sim, mas [é necessário um arquivo de pareamento remoto](#ios-264-a-26x-um-arquivo-de-pareamento-remoto), e isso exige um PC |
| 17.4 - 26.3 | ⚠️ Sim, mas [é necessário um arquivo de pareamento](https://docs.sidestore.io/docs/advanced/alternative#pairing), e isso exige um PC |
| <17.4 | ❌ Não |

### iOS 26.4 a 26.x: um arquivo de pareamento remoto

A partir do iOS 26.4, o iPhone derruba a conexão com arquivos de pareamento lockdown (do jitterbugpair,
`pymobiledevice3 lockdown pair` ou o **Lockdown** do idevice_pair) assim que eles se conectam pelo
LocalDevVPN, então já não podem mais ser usados no iPhone, por mais novos que sejam. Um arquivo de pareamento
remoto (RPPairing) ainda funciona:

1. Num Mac, num PC com Windows ou em um computador Linux, abra [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest)
   e conecte o iPhone. Toque em **Confiar** se ele pedir.
2. Selecione o iPhone, escolha **Pareamento remoto**, clique em **Criar** e mantenha o iPhone desbloqueado até
   terminar.
3. Clique em **Salvar como…** e envie o arquivo ao iPhone por AirDrop, iCloud Drive ou cabo.
4. No SideInstaller, toque em **Importar arquivo de pareamento** (ou em **Substituir**) e escolha-o.

Um arquivo de pareamento exportado do [iLoader](https://github.com/nab138/iloader) (**Manage Pairing File** ›
**Export**) contém os dois tipos e também funciona.

## O SideInstaller é seguro?

O SideInstaller foi criado com segurança e privacidade em mente. O app é totalmente local e de código aberto, o que significa
que qualquer pessoa pode inspecionar exatamente o que ele faz.

**Suas credenciais da Apple nunca saem do seu dispositivo.** Elas são usadas localmente, apenas para assinar e
instalar seus apps, e nunca são transmitidas, registradas em log ou coletadas de qualquer forma.

**Sem servidor, sem analytics, sem conta.** Nada é coletado e não há nada para se cadastrar.

**Totalmente auditável.** Cada linha pode ser verificada no código-fonte.

> [!WARNING]
> Tudo o acima é verdadeiro para **este** repositório e para as versões publicadas a partir dele. **Não** é uma garantia
> que se aplica a bifurcações, IPAs reassinados ou cópias que você encontrar em outro lugar; eles podem ser modificados
> para roubar o Apple ID que você digitar neles. Se você não obteve
> https://sideinstaller.net/, não confie nele com suas
> credenciais.

## Estrutura do projeto

| Caminho | O que contém |
| :-- | :-- |
| `ios-app/` | O app SwiftUI — interface, motor de instalação, tratamento de certificados e traduções |
| `ios-live-activity/` | A extensão do widget que desenha o código de pareamento na Dynamic Island e na Tela de Bloqueio |
| `ios-tests/` | Os testes unitários do app (`SideInstallerTests`) |
| `rust-core/` | O núcleo em Rust compilado em `SideInstallerFFI.xcframework` |
| `scripts/` | Scripts de compilação, verificação e lançamento |
| `.github/` | Fluxos de trabalho que verificam pull requests, compilam o IPA não assinado, o publicam como uma versão e o entregam ao assinador |

As versões assinadas e a página de instalação ficam em [FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed):
ela assina o IPA de cada versão com todos os certificados, anexa os IPAs assinados a uma versão própria e
publica [sideinstaller.net](https://sideinstaller.net/). Nenhum IPA é enviado para qualquer dos dois repositórios.

O siboot, que instala o SideInstaller [a partir do próprio iPhone](#como-usar),
fica em [FrizzleM/siboot](https://github.com/FrizzleM/siboot). Desde a versão 2.0.0 é um programa Python para
a-Shell com seu próprio motor, então uma alteração aqui não chega a ele. A versão descontinuada do rootshell
compilava os crates vendorizados deste repositório por meio de um submódulo fixado em um commit.

## Como contribuir

Issues e pull requests são bem-vindos. Se você estiver relatando um bug, inclua sua versão do iOS, a versão do app
e a etapa em que falhou.

Todo pull request é verificado pelo fluxo `checks`: os testes do Rust e o clippy, uma compilação para simulador com
os testes unitários do app e as traduções (uma string adicionada ao app precisa de uma entrada em cada
`ios-app/*Strings.swift`). As mesmas verificações rodam em um Mac com `scripts/test-rust.sh`,
`scripts/check-ios.sh` (num clone limpo, já que ele gera o projeto Xcode) e
`scripts/check_translations.py`.

## Licença

Veja [LICENSE.md](LICENSE.md). Em resumo: você pode ler, modificar e compartilhar o **código-fonte**, com
atribuição, para fins não comerciais. Redistribuir as versões oficiais (IPAs) ou monetizar o projeto de qualquer
forma exige permissão por escrito.

<div align="center">

**SideInstaller por [FrizzleM](https://github.com/FrizzleM)** · As traduções da documentação nesta bifurcação são contribuições da comunidade; o app permanece © FrizzleM.

</div>

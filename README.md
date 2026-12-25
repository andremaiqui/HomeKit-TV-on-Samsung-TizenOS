# HomeKit TV Remote para TV Samsung (Vetro Shard)

Controle uma TV Samsung (Tizen) pelo **app Casa** e pelo **controle remoto da Central de Controle** do iPhone, sem servidor externo: o plugin roda dentro da própria TV.

Fork modificado do [HomeKit TV Remote](https://github.com/andrearicci93/vetro-plugins/tree/0631c49d2dc72184377ee04a5aabf30484d30110/plugins/homekit-tv-remote), criado por **DevrajGajurel**. Versão 1.0 por **Andre Maiqui**.

> Projeto experimental e não oficial, sem vínculo com Samsung ou Apple. O acessório não é certificado pela Apple. Use por sua conta e risco.

<p align="center">
  <img width="220" alt="App Casa com a TV" src="https://github.com/user-attachments/assets/2c4d9ab4-5e15-4424-8d6f-1df544c1c17a" />
  &nbsp;&nbsp;
  <img width="220" alt="Entradas e informações da TV" src="https://github.com/user-attachments/assets/d0517764-d636-4751-a552-c299c009cf52" />
  &nbsp;&nbsp;
  <img width="220" alt="Controle remoto no iPhone" src="https://github.com/user-attachments/assets/53235de5-4d10-4c13-8653-bd993afec8e2" />
</p>

## Sumário

1. [Como funciona](#como-funciona)
2. [Requisitos](#requisitos)
3. [Passo 1: instalar o Vetro (root)](#passo-1-instalar-o-vetro-root)
4. [Passo 2: instalar o plugin](#passo-2-instalar-o-plugin)
5. [Passo 3: parear com o app Casa](#passo-3-parear-com-o-app-casa)
6. [Como usar](#como-usar)
7. [O que mudou em relação ao original](#o-que-mudou-em-relação-ao-original)
8. [O que foi testado](#o-que-foi-testado)
9. [Solução de problemas](#solução-de-problemas)
10. [Segurança e privacidade](#segurança-e-privacidade)
11. [Desenvolvimento](#desenvolvimento)
12. [Links e créditos](#links-e-créditos)

## Como funciona

- O [Vetro](https://github.com/andrearicci93/vetro) obtém **root** na TV e oferece um painel web.
- Os **Vetro Shards** são plugins que rodam dentro do Vetro.
- Este Shard cria um acessório HomeKit do tipo TV, anunciado na sua rede local.
- O iPhone fala direto com a TV pelo Wi-Fi.

## Requisitos

| Item | Requisito |
|---|---|
| TV | Samsung Tizen em que o Vetro consiga root. Veja a [tabela de compatibilidade](https://github.com/andrearicci93/vetro#compatibility) |
| Vetro | 0.7.6 ou mais novo para o envio rápido de teclas (usado aqui: 0.7.9) |
| Node.js na TV | 18.18.2 ou mais novo (já vem no firmware; o plugin avisa se for antigo) |
| iPhone | Com o app Casa |
| Rede | iPhone e TV no mesmo Wi-Fi, sem rede de convidados |
| Internet | A TV precisa de internet na primeira ativação, para baixar o componente HomeKit |
| Computador | Para instalar o Vetro |

Para acesso fora de casa e automações, a Apple exige uma central (HomePod ou Apple TV). Sem ela, o app Casa mostra "Sem acesso remoto"; o controle em casa funciona normalmente.

## Passo 1: instalar o Vetro (root)

Siga sempre a documentação oficial, que pode mudar: [README](https://github.com/andrearicci93/vetro#install) e [guia de instalação](https://github.com/andrearicci93/vetro/blob/main/app/docs/INSTALLATION.md). Resumo:

> **Atenção:** root altera o sistema da TV. Pode causar falhas, e uma atualização de firmware pode removê-lo. Faça apenas em uma TV sua.

1. **Modo desenvolvedor:** na TV, abra **Apps**, digite **12345** no controle, ative o *Developer Mode*, informe o IP do computador em **Host PC IP** e reinicie a TV.
2. **Instale o pacote do Vetro.** O caminho recomendado pelo projeto é o [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung), que assina o pacote para a sua TV (pede login na conta Samsung na primeira vez). Instale o **Vetro** com a integração root.
3. Na TV, mude **Host PC IP** para `127.0.0.1` e reinicie.
4. Abra o Vetro na TV e aguarde. O root pode levar até 90 segundos.
5. No computador, abra `http://IP_DA_TV:8099`.

Se o painel pedir o **Vetro Root Companion**, instale-o pelo catálogo do Apps2Samsung.

No Vetro, vale manter ligado o bloqueio de atualização de firmware.

## Passo 2: instalar o plugin

1. Baixe [`dist/homekit-tv-remote-1.0.vplugin`](dist/homekit-tv-remote-1.0.vplugin).
2. No painel do Vetro, abra **Vetro Shards**.
3. Abra **Install from a file or develop a Shard** e ligue o **Developer mode**.
4. Clique em **Choose a Shard file** e escolha o arquivo.
5. **Ative** o Shard (ele é instalado desligado).

Se já existe o `homekit-tv-remote` do catálogo, instale por cima: o pareamento é mantido. Não atualize depois pelo catálogo, para não voltar à versão original.

## Passo 3: parear com o app Casa

1. Na TV, ative a opção **ligar pelo celular** (*Power On with Mobile*), se existir.
2. No Vetro, abra a aba **HomeKit TV Remote**. Um QR code aparece.
3. No iPhone, abra o app **Casa** → **+** → **Adicionar Acessório** e leia o QR code.
4. A primeira tela mostra apenas **"TV"**. É a categoria definida pelo iOS; o plugin não consegue mudar.
5. Toque em **Configurar** e em **Adicionar Mesmo Assim**.
6. Escolha o cômodo e o nome.

O nome padrão é `Samsung <modelo>`, lido da própria TV. Para outro nome, use o lápis no painel, salve e desative e ative o Shard.

Para recomeçar do zero: remova a TV no app Casa, **desative e remova** o Shard no Vetro, instale de novo e pareie.

## Como usar

### App Casa

- **Tocar no ícone:** liga ou desliga.
- **Segurar o ícone:** escolhe a entrada (TV, HDMI 1 a 4).
- **Siri:** "Ligar a [nome da TV]" e "Desligar a [nome da TV]".

### Controle remoto do iPhone

Abra a **Central de Controle** → **Controle Remoto da Apple TV** (adicione o controle se não estiver lá) → escolha a TV.

| Ação | Como |
|---|---|
| Setas | deslizar ou tocar nas setas |
| OK | tocar no centro |
| Voltar | botão Voltar |
| Play/pause | botão ▶❙❙ |
| Home da Samsung | botão **i** |
| Volume | botões laterais do iPhone |
| Mudo | botão de alto-falante |
| Ligar/desligar | botão de energia |

## O que mudou em relação ao original

- Uma leitura que falha não deixa mais a TV "Sem Resposta".
- Comando de ligar (`XF86PowerOn` e, se a TV continuar em repouso, a tecla de energia).
- Caminho alternativo para teclas e troca de entrada quando o do Vetro falha.
- Teclas em fila, com resposta imediata ao iPhone, via `ctx.keys` do Vetro.
- Consultas em segundo plano menos frequentes (energia 5 s, mudo 10 s).
- TV marcada como sempre descobrível pelo controle remoto.
- Modelo lido automaticamente pela API local da TV.
- Fabricante "Andre Maiqui" e firmware "1.0".
- Linha **Errors** no painel, para diagnóstico.
- Componente original baixado de um commit fixo e conferido por SHA-256.

## O que foi testado

TV de teste: **Samsung UN43DU8000GXZD** (Tizen 9.0), Vetro 0.7.9.

Funcionou em versões anteriores deste fork: aparecer no app Casa, ligar e desligar (com falha posterior ao ligar pela Siri) e conexão do controle remoto do iPhone.

**Ainda sem confirmação na TV:** a correção final do ligar, a troca de HDMI, a velocidade das teclas, o modelo automático e cada botão do controle remoto. Essas partes foram verificadas apenas em simulação ou no código. Relatos são bem-vindos nas *Issues*.

## Solução de problemas

| Sintoma | O que verificar |
|---|---|
| "Sem Resposta" | TV ligada, Shard *Running*, mesmo Wi-Fi, sem VPN no iPhone |
| Controle remoto em "Buscando…" | Espere o app Casa terminar de atualizar; reinicie o iPhone; pareie de novo |
| Não liga | Ative *ligar pelo celular*. Se a TV desligar o Wi-Fi, o plugin fica inacessível |
| HDMI não troca | Use uma porta com aparelho ligado e veja a linha **Errors** |
| QR code não aparece | O acessório já está pareado, ou o Shard não iniciou |
| Versão antiga no app Casa | Feche o app, aguarde ou reinicie o iPhone |
| Parou após atualizar a TV | Verifique se o Vetro ainda tem root |

### Diagnóstico pelo Mac

```sh
dns-sd -B _hap._tcp local.                      # a TV aparece na lista?
dns-sd -L "NOME_DA_TV" _hap._tcp local.         # mostra host e porta
nc -vz IP_DA_TV PORTA                           # a porta responde?
```

Ao abrir uma *Issue*, informe o modelo da TV, a versão do Tizen e do Vetro e a linha **Errors**. **Não publique** QR code, PIN, `config.json`, DUID ou endereços da sua rede.

## Segurança e privacidade

- O Shard roda **como root**. Instale apenas código em que você confia e leia o [aviso sobre Shards](https://github.com/andrearicci93/vetro-plugins/blob/main/docs/what-a-plugin-can-do.md).
- O painel do Vetro usa HTTP. Não exponha a TV à internet.
- Enquanto não houver pareamento, quem acessar o painel pode ver o QR code.
- Quem tiver controle na sua casa no app Casa pode controlar a TV.

## Desenvolvimento

```
plugin/          código do Shard (index.js e manifest.json)
scripts/pack.py  gera o .vplugin em dist/
dist/            pacote pronto
```

```sh
python3 scripts/pack.py
```

O núcleo HomeKit é o `homekit-remote-0.2.4.cjs` do projeto original. O `index.js` o baixa, confere o hash, aplica as alterações em memória e grava uma cópia corrigida. O código-fonte do núcleo está em [helpers/homekit-remote-source](https://github.com/andrearicci93/vetro-plugins/tree/0631c49d2dc72184377ee04a5aabf30484d30110/helpers/homekit-remote-source).

## Links e créditos

| Projeto | Para quê |
|---|---|
| [Vetro](https://github.com/andrearicci93/vetro) | Root, painel e execução dos Shards |
| [Vetro Shards](https://github.com/andrearicci93/vetro-plugins) | Catálogo e plugin original (DevrajGajurel) |
| [Guia para escrever Shards](https://github.com/andrearicci93/vetro-plugins/blob/main/docs/writing-a-plugin.md) | API dos plugins |
| [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) | Instalação do Vetro |
| [samsung-tv-root](https://github.com/chris-ritsen/samsung-tv-root) | Pesquisa de root, por Chris Ritsen |
| [Guia Samsung de dispositivos](https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html) | Modo desenvolvedor |
| [HAP-NodeJS](https://github.com/homebridge/HAP-NodeJS) | Protocolo HomeKit |
| [ciao](https://github.com/homebridge/ciao) | Anúncio mDNS |
| [noble-ciphers](https://github.com/paulmillr/noble-ciphers) | Criptografia |
| [uqr](https://github.com/unjs/uqr) | QR code |

Licença [MIT](LICENSE). As bibliotecas incluídas no componente baixado mantêm suas próprias licenças.

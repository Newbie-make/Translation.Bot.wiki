# Guia de Instalação (Português)

## 1. Requisitos
*   **Streamer.Bot** (apenas testado na versão mais recente, v1.01)
*   Uma **Chave de API do Google Gemini** (É grátis! Pegue uma [aqui](https://aistudio.google.com/app/apikey)).

## 2. Arquivos de Instalação
1.  Baixe o arquivo `.zip` da **[Página de Lançamentos (Releases)](https://github.com/Newbie-make/Translation.Bot/releases/latest)**.
2.  Descompacte o arquivo. Você verá dois itens:
    *   `TranslationBot.dll`
    *   `TranslationBotFiles` (Pasta)

## 3. Colocando os Arquivos
1.  **A DLL:** Mova o arquivo `TranslationBot.dll` para a pasta `\dlls\` do seu Streamer.Bot.
2.  **A Configuração:** Mova a pasta **inteira** `TranslationBotFiles` para a raiz da pasta do seu Streamer.Bot (o mesmo lugar onde está o `Streamer.Bot.exe`).

## 4. Configurando o Streamer.Bot
1.  **Importe** os códigos de Ação (Action codes) fornecidos na pasta Source deste repositório (ou copie e cole).
2.  Para cada Ação que você criar (`!tr`, `!sl`, etc.), certifique-se de clicar em **Add Reference** (Adicionar Referência) e selecionar o `TranslationBot.dll`.

## 5. Configurando a Chave da API
1.  Vá para **Global Variables** (Variáveis Globais) no seu Streamer.Bot.
2.  Crie uma variável chamada `geminiApiKey`.
3.  Cole a sua Chave do Google Gemini como o valor (value).

## 6. Pronto!
Vá ao seu chat e digite:
`!tr Hello World`

Se o bot responder, está tudo pronto!

### Nota sobre Configuração
Você pode alterar os objetos principais no arquivo JSON de configuração (`translation_config.json`).

*   Se a sua stream for em um idioma diferente do Inglês, você pode mudar o `DefaultBotPersona` dentro de `DefaultSettings` para um código de idioma diferente (ex: `pt-normal`).
*   Logo abaixo, você encontrará `ApiLimits`, onde poderá ajustar os limites da API conforme desejar.
# Shortlink Bypasser

Esta adaptação do userscript da equipe [bypass.city](https://bypass.city) para **Tampermonkey e Violentmonkey** trata links com vários redirecionamentos. A contribuição deste repositório é a leitura local de URLs codificadas em camadas e o ajuste da navegação para evitar que o mesmo destino abra em duas abas.

> **Privacidade.** Parte do processamento ocorre no navegador. O script também se comunica com serviços externos, entre eles `bypass.city` e `adbypass.org`. Evite usá-lo com links privados, convites ou URLs que contenham dados de acesso. Confira o destino antes de fornecer informações pessoais.

[Código da adaptação](bypass.user.js) · [Licença](LICENSE)

---

## Créditos e Agradecimentos (Credits)

Todo o crédito pelo motor principal de resolução de encurtadores (Linkvertise, LootLabs/LootLinks, Work.ink, Shorte.st, Boost.ink, Rekonise, Sub2Unlock, etc.) pertence à equipe do **[bypass.city](https://bypass.city)**:

- **Projeto Original:** [bypass.city](https://bypass.city) / [adbypass.org](https://adbypass.org)
- **Autores Originais:** **bypass.city team** (Release `14.0.2`)
- **Discord Oficial do Bypass.city:** [https://discord.gg/bypass-city](https://discord.gg/bypass-city)
- **Script Upstream Oficial:** `https://api2.adbypass.org/userscript/download/bypass.user.js`
- **Licença:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)

---

## Instalação (Tampermonkey / Violentmonkey)

1. Instale a extensão [Tampermonkey](https://www.tampermonkey.net/) no seu navegador (Microsoft Edge, Chrome, Brave, Firefox).
2. Clique no link abaixo para instalar o script diretamente:
   - **[Instalar `bypass.user.js`](https://raw.githubusercontent.com/victormrreis/shortlink-bypasser/main/bypass.user.js)**

---

## O que foi adicionado/melhorado neste fork

- **Leitura local.** Quando uma URL contém outra codificada em Base64 ou em formato de URL, o navegador pode interpretar as camadas sucessivas. Esse tratamento também se aplica ao endereço devolvido pelo serviço externo.
- **Navegação.** A adaptação remove esperas fixas e uma segunda tentativa de abertura que podia gerar abas duplicadas. O tempo final ainda depende da rede e dos serviços consultados.
- **Compatibilidade.** A lista de domínios em que o script pode ser executado fica nas entradas `@match` do [cabeçalho](bypass.user.js). Revise essa lista e as permissões antes da instalação.

---

## Licença

Distribuído sob a licença **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**, mantendo a atribuição e os termos definidos pelo **bypass.city team**.

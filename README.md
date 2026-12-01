ï»¿# sem-cara-de-ia

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![sem-cara-de-ia](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

Seu site feito com IA tem cara de IA, e o cliente percebe. O **teste da cara de IA** mostra o quêÂª e como corrigir.

## O que êÂ©

Quem faz site com IA costuma receber a mesma pêÂ¡gina: fundo roxo e azul, trêÂªs caixinhas iguais, emoji no lugar de êÂ­cone e frases como "revolucione o seu negêÂ³cio". O visitante jêÂ¡ viu isso mil vezes e liga o seu negêÂ³cio a um modelo pronto. O **teste da cara de IA** êÂ© um kit grêÂ¡tis que lêÂª a sua pêÂ¡gina, procura esses sinais, dêÂ¡ uma nota de 0 a 10 e diz como corrigir cada um. Ele roda no seu computador, sem conta e sem enviar nada para fora. Vem com uma skill para o Claude Code refazer o visual por vocêÂª e com uma lista de bibliotecas abertas conferidas.

O teste mede sinais de site genêÂ©rico; nêÂ£o descobre quem fez o site e uma nota alta nêÂ£o garante um site bom. Funciona com Node.js 18 ou mais novo, sem dependêÂªncias e sem API.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=lQ953BUQMjU êÂ· Short: https://youtube.com/shorts/Nwhl8Xt11us

## Usar em 2 minutos

Com Git e Node.js instalados, rode:

```sh
git clone https://github.com/linnoff88-dev/sem-cara-de-ia
cd sem-cara-de-ia
node checar.js exemplos/com-cara-de-ia --sem-cor
```

SaêÂ­da real desse comando:

```text
Teste da cara de IA ê¢â¬â exemplos/com-cara-de-ia
Nota: 0 de 10   (10 = sem cara de IA êÂ· abaixo de 7 = o visitante percebe)

DISPAROU  1. Gradiente roxo ê¢â â azul  (-1.5)
          medido: linear-gradient(135deg, #7c3aed, #2563eb) em .hero
          onde: .hero
          por quêÂª: êâ° o fundo padrêÂ£o de mil sites gerados; o olho reconhece antes de ler.
          corrija: Use uma cor da marca do negêÂ³cio, fundo liso ou foto real. Gradiente sêÂ³ se tiver motivo, como cêÂ©u ou luz.
DISPAROU  2. Uma fonte sêÂ³  (-1.5)
          medido: Inter
          onde: body
          por quêÂª: A mesma fonte neutra em tudo apaga a hierarquia e a personalidade do negêÂ³cio.
          corrija: Combine têÂ­tulo com personalidade (serifada ou grotesca de display) e corpo legêÂ­vel. Use no mêÂ¡ximo duas famêÂ­lias.
DISPAROU  3. Emoji como êÂ­cone  (-1)
          medido: 3 êÂ­cones: ê°Å¸Å¡â¬ ê¢ÅÂ¨ ê°Å¸âÂ¡
          onde: h3
          por quêÂª: Emojis no lugar de êÂ­cones parecem um enfeite automêÂ¡tico e mudam de aparêÂªncia em cada aparelho.
          corrija: Use êÂ­cones de traêÂ§o de um conjunto sêÂ³, em SVG inline (Lucide ou Tabler), com a mesma espessura, ou nenhum êÂ­cone.
DISPAROU  4. TrêÂªs cards iguais  (-1.5)
          medido: 3 irmêÂ£os em article.card
          onde: article.card
          por quêÂª: A grade de cartêÂµes idêÂªnticos dêÂ¡ o mesmo peso a tudo e lembra um modelo pronto.
          corrija: Quebre a grade: um item maior em destaque, lista com nêÂºmero, foto real ou texto corrido. Nem tudo precisa ser card.
DISPAROU  5. Hero centralizado com dois botêÂµes  (-1.5)
          medido: Comece agora + Saiba mais
          onde: section.hero
          por quêÂª: O bloco centralizado com dois convites vagos poderia pertencer a qualquer empresa.
          corrija: Diga para quem êÂ© e o que a pessoa ganha. Use UM botêÂ£o com prêÂ³ximo passo concreto, como ê¢â¬ÅPedir orêÂ§amento pelo WhatsAppê¢â¬Â, e texto êÂ  esquerda com foto do trabalho.
DISPAROU  6. Frases clichêÂª  (-1)
          medido: 7 ocorrêÂªncias: revolucione; potencialize; solucoes inovadoras; transforme sua; eleve; proximo nivel; solucao completa
          onde: texto visêÂ­vel
          por quêÂª: Promessas vagas ocupam o lugar da informaêÂ§êÂ£o que ajuda o cliente a decidir.
          corrija: Troque por fato concreto do negêÂ³cio: prazo, preêÂ§o, lugar e quem atende. Se faltar informaêÂ§êÂ£o, marque [PREENCHA: ...].
DISPAROU  7. Contraste  (-1)
          medido: #9ca3af sobre #ffffff = 2.54:1 (3 pares medidos; meta: 4.5:1)
          onde: .claro
          por quêÂª: Texto claro sobre fundo claro dificulta a leitura, principalmente em telas pequenas.
          corrija: EscureêÂ§a o texto atêÂ© atingir pelo menos 4.5:1 e confira de novo com o prêÂ³prio checador.
DISPAROU  8. Mesmo raio em tudo  (-1)
          medido: 5 elementos/regras; valores: 16px (pêÂ­lulas e cêÂ­rculos excluêÂ­dos)
          onde: .hero; .botao; .secundario; .card; .faixa
          por quêÂª: Arredondar tudo do mesmo jeito deixa campos, cartêÂµes e painêÂ©is sem funêÂ§êÂ£o visual prêÂ³pria.
          corrija: Use escala com intenêÂ§êÂ£o: 2ê¢â¬â4px em campos e tabelas, 8ê¢â¬â12px em cartêÂµes, pêÂ­lula sêÂ³ em etiqueta; ou cantos retos no estilo editorial.

O que ele nêÂ£o enxerga: pêÂ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estêÂ¡tico/prêÂ©-renderizado do build, por exemplo dist/index.html; um build sêÂ³ com uma div vazia continua sem conteêÂºdo para medir.
```

O cêÂ³digo de saêÂ­da êÂ© 0 para nota >= 7, 1 para nota abaixo de 7 e 2 para erro de uso ou leitura. Portanto, saêÂ­da 1 nesse exemplo êÂ© esperada.

Troque o caminho pelo seu arquivo HTML ou por uma pasta com index.html. TambêÂ©m aceita `http://localhost:PORTA/` ou `http://127.0.0.1:PORTA/`; outras URLs sêÂ£o recusadas. LêÂª estilos inline, blocos style e arquivos CSS locais. Na URL local, lêÂª CSS da mesma origem.

Para salvar uma lista de correêÂ§êÂµes ou obter dados em JSON:

```sh
node checar.js exemplos/com-cara-de-ia --md consertar.md --sem-cor
node checar.js exemplos/com-cara-de-ia --json
```

## Antes e depois

Os exemplos usam a Marcenaria Veio Firme, um negêÂ³cio fictêÂ­cio. Os dados de serviêÂ§o servem apenas para demonstrar a revisêÂ£o. Notas medidas executando os comandos abaixo:

| Exemplo | Comando | Nota real |
|---|---|---|
| com-cara-de-ia | `node checar.js exemplos/com-cara-de-ia --sem-cor` | 0/10 |
| sem-cara | `node checar.js exemplos/sem-cara --sem-cor` | 10/10 |
| tailwind | `node checar.js exemplos/tailwind --sem-cor` | 0/10 |

O antes concentra os oito sinais. O depois usa direêÂ§êÂ£o artesanal editorial, duas fontes, cores prêÂ³prias, um convite concreto e serviêÂ§os em lista. O exemplo Tailwind mostra que o script tambêÂ©m reconhece classes utilitêÂ¡rias sem executar o CDN.

<details>
<summary>SaêÂ­da real do exemplo sem-cara</summary>

```text
Teste da cara de IA ê¢â¬â exemplos/sem-cara
Nota: 10 de 10   (10 = sem cara de IA êÂ· abaixo de 7 = o visitante percebe)

ok        1. Gradiente roxo ê¢â â azul  (nenhum gradiente roxo ê¢â â azul encontrado)
ok        2. Uma fonte sêÂ³  (Source Sans 3, Fraunces)
ok        3. Emoji como êÂ­cone  (0 êÂ­cones: nenhum)
ok        4. TrêÂªs cards iguais  (nenhum grupo de trêÂªs cards com sombra e raio ê¢â°Â¥ 8px)
ok        5. Hero centralizado com dois botêÂµes  (nêÂ£o encontrou dois botêÂµes genêÂ©ricos lado a lado no topo centralizado)
ok        6. Frases clichêÂª  (0 ocorrêÂªncias: nenhuma)
ok        7. Contraste  (#ffffff sobre #354a35 = 9.62:1 (4 pares medidos; meta: 4.5:1))
ok        8. Mesmo raio em tudo  (3 elementos/regras; valores: 2px, 10px (pêÂ­lulas e cêÂ­rculos excluêÂ­dos))

CSS externo ignorado: https://fonts.googleapis.com/css2?family=Fraunces:wght@400;600&family=Source+Sans+3:wght@400;600&display=swap
O que ele nêÂ£o enxerga: pêÂ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estêÂ¡tico/prêÂ©-renderizado do build, por exemplo dist/index.html; um build sêÂ³ com uma div vazia continua sem conteêÂºdo para medir.
```

</details>

<details>
<summary>SaêÂ­da real do exemplo tailwind</summary>

```text
Teste da cara de IA ê¢â¬â exemplos/tailwind
Nota: 0 de 10   (10 = sem cara de IA êÂ· abaixo de 7 = o visitante percebe)

DISPAROU  1. Gradiente roxo ê¢â â azul  (-1.5)
          medido: from-violet-600 to-blue-500 em section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          por quêÂª: êâ° o fundo padrêÂ£o de mil sites gerados; o olho reconhece antes de ler.
          corrija: Use uma cor da marca do negêÂ³cio, fundo liso ou foto real. Gradiente sêÂ³ se tiver motivo, como cêÂ©u ou luz.
DISPAROU  2. Uma fonte sêÂ³  (-1.5)
          medido: sans-serif
          onde: body.font-sans.bg-white.text-gray-800
          por quêÂª: A mesma fonte neutra em tudo apaga a hierarquia e a personalidade do negêÂ³cio.
          corrija: Combine têÂ­tulo com personalidade (serifada ou grotesca de display) e corpo legêÂ­vel. Use no mêÂ¡ximo duas famêÂ­lias.
DISPAROU  3. Emoji como êÂ­cone  (-1)
          medido: 3 êÂ­cones: ê°Å¸Å¡â¬ ê¢ÅÂ¨ ê°Å¸âÂ¡
          onde: h3
          por quêÂª: Emojis no lugar de êÂ­cones parecem um enfeite automêÂ¡tico e mudam de aparêÂªncia em cada aparelho.
          corrija: Use êÂ­cones de traêÂ§o de um conjunto sêÂ³, em SVG inline (Lucide ou Tabler), com a mesma espessura, ou nenhum êÂ­cone.
DISPAROU  4. TrêÂªs cards iguais  (-1.5)
          medido: 3 irmêÂ£os em article.rounded-2xl.shadow-lg.p-6
          onde: article.rounded-2xl.shadow-lg.p-6
          por quêÂª: A grade de cartêÂµes idêÂªnticos dêÂ¡ o mesmo peso a tudo e lembra um modelo pronto.
          corrija: Quebre a grade: um item maior em destaque, lista com nêÂºmero, foto real ou texto corrido. Nem tudo precisa ser card.
DISPAROU  5. Hero centralizado com dois botêÂµes  (-1.5)
          medido: Comece agora + Saiba mais
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          por quêÂª: O bloco centralizado com dois convites vagos poderia pertencer a qualquer empresa.
          corrija: Diga para quem êÂ© e o que a pessoa ganha. Use UM botêÂ£o com prêÂ³ximo passo concreto, como ê¢â¬ÅPedir orêÂ§amento pelo WhatsAppê¢â¬Â, e texto êÂ  esquerda com foto do trabalho.
DISPAROU  6. Frases clichêÂª  (-1)
          medido: 6 ocorrêÂªncias: revolucione; potencialize; solucoes inovadoras; transforme sua; eleve; solucao completa
          onde: texto visêÂ­vel
          por quêÂª: Promessas vagas ocupam o lugar da informaêÂ§êÂ£o que ajuda o cliente a decidir.
          corrija: Troque por fato concreto do negêÂ³cio: prazo, preêÂ§o, lugar e quem atende. Se faltar informaêÂ§êÂ£o, marque [PREENCHA: ...].
DISPAROU  7. Contraste  (-1)
          medido: #9ca3af sobre #ffffff = 2.54:1 (2 pares medidos; meta: 4.5:1)
          onde: p.text-gray-400
          por quêÂª: Texto claro sobre fundo claro dificulta a leitura, principalmente em telas pequenas.
          corrija: EscureêÂ§a o texto atêÂ© atingir pelo menos 4.5:1 e confira de novo com o prêÂ³prio checador.
DISPAROU  8. Mesmo raio em tudo  (-1)
          medido: 6 elementos/regras; valores: 16px (pêÂ­lulas e cêÂ­rculos excluêÂ­dos)
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16; a.rounded-2xl.bg-white.p-4; a.rounded-2xl.bg-white.p-4; article.rounded-2xl.shadow-lg.p-6; article.rounded-2xl.shadow-lg.p-6; article.rounded-2xl.shadow-lg.p-6
          por quêÂª: Arredondar tudo do mesmo jeito deixa campos, cartêÂµes e painêÂ©is sem funêÂ§êÂ£o visual prêÂ³pria.
          corrija: Use escala com intenêÂ§êÂ£o: 2ê¢â¬â4px em campos e tabelas, 8ê¢â¬â12px em cartêÂµes, pêÂ­lula sêÂ³ em etiqueta; ou cantos retos no estilo editorial.

O que ele nêÂ£o enxerga: pêÂ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estêÂ¡tico/prêÂ©-renderizado do build, por exemplo dist/index.html; um build sêÂ³ com uma div vazia continua sem conteêÂºdo para medir.
```

</details>

## Os 8 sinais

A nota comeêÂ§a em 10 e perde o peso de cada sinal disparado uma vez, independentemente da quantidade de ocorrêÂªncias. O resultado êÂ© arredondado para o mêÂºltiplo de 0,5 mais prêÂ³ximo.

| Sinal | Peso | Quando dispara, em resumo |
|---|---|---|
| Gradiente roxo ê¢â â azul | 1.5 | Gradiente CSS com matizes roxo e azul, ou paradas Tailwind dessas famêÂ­lias. |
| Uma fonte sêÂ³ | 1.5 | Uma êÂºnica famêÂ­lia declarada, pertencente êÂ  lista de fontes neutras do teste. |
| Emoji como êÂ­cone | 1 | Dois ou mais emojis no inêÂ­cio de elementos elegêÂ­veis como êÂ­cones ou têÂ­tulos. |
| TrêÂªs cards iguais | 1.5 | TrêÂªs irmêÂ£os com mesma tag e classes, têÂ­tulo, parêÂ¡grafo, sombra e raio aceito. |
| Hero centralizado com dois botêÂµes | 1.5 | Topo centralizado com dois links/botêÂµes genêÂ©ricos no mesmo pai, sem coluna reconhecida. |
| Frases clichêÂª | 1 | Duas ou mais ocorrêÂªncias da lista de expressêÂµes vagas. |
| Contraste | 1 | Algum par texto/fundo medido abaixo de 4.5:1. |
| Mesmo raio em tudo | 1 | Cinco ou mais regras/classes de raio aceitas, todas com um êÂºnico valor normalizado. |

Consulte as [regras exatas, motivos e correêÂ§êÂµes](skill/arckhe-sem-cara-de-ia/referencias/sinais.md). Os sinais orientam uma revisêÂ£o; uma escolha visual pode ter motivo mesmo quando dispara uma regra.

## A skill para o Claude Code

A skill leva o checador junto e orienta o Claude Code a medir, escolher uma direêÂ§êÂ£o, revisar e medir de novo. Instale a partir de uma pasta onde ainda nêÂ£o exista o clone:

```sh
mkdir -p ~/.claude/skills/
git clone https://github.com/linnoff88-dev/sem-cara-de-ia && cp -r arckhe-sem-cara-de-ia/skill/sem-cara-de-ia ~/.claude/skills/
```

Se jêÂ¡ clonou e estêÂ¡ na raiz do kit, basta copiar:

```sh
mkdir -p ~/.claude/skills/
cp -r skill/sem-cara-de-ia ~/.claude/skills/
```

Na sessêÂ£o do Claude Code, peêÂ§a: ê¢â¬ÅTira a cara de IA do meu site usando a skill sem-cara-de-ia. O HTML estêÂ¡ em [caminho].ê¢â¬Â A skill preserva o original numa cêÂ³pia ou branch, mantêÂ©m as funêÂ§êÂµes e marca fatos ausentes com `[PREENCHA: ...]`.

Veja as [instruêÂ§êÂµes da skill](skill/arckhe-sem-cara-de-ia/SKILL.md) e as [cinco direêÂ§êÂµes visuais](skill/arckhe-sem-cara-de-ia/referencias/direcoes.md). A meta da revisêÂ£o êÂ© nota >= 8 e nenhum contraste medido abaixo de 4.5:1, com conferêÂªncia no navegador.

## Bibliotecas de UI

Veja [bibliotecas.md](bibliotecas.md) para instalaêÂ§êÂµes, licenêÂ§as e integraêÂ§êÂµes registradas na pesquisa. Uma biblioteca nêÂ£o escolhe a direêÂ§êÂ£o do site por vocêÂª. Depois de instalar componentes e ajustar o visual, rode o teste de novo.

## O que ele nêÂ£o enxerga

- **PêÂ¡gina montada por JavaScript:** o script nêÂ£o executa React, Vue ou outros cêÂ³digos do navegador. Use HTML estêÂ¡tico ou prêÂ©-renderizado, por exemplo `dist/index.html`. Um build com uma div vazia continua sem conteêÂºdo para medir.
- **Imagens:** nêÂ£o olha pixels, fotos, ilustraêÂ§êÂµes nem texto dentro delas.
- **CSS de CDN externa:** nêÂ£o baixa esses arquivos. LêÂª nomes declarados em links do Google Fonts, mas nêÂ£o confirma que as fontes carregaram. Reconhece somente as classes Tailwind previstas no cêÂ³digo.
- **O resultado completo no navegador:** seletores complexos, cascata, tamanhos de tela e estados de interaêÂ§êÂ£o precisam de inspeêÂ§êÂ£o visual. ê¢â¬ÅNêÂ£o deu para medirê¢â¬Â contraste nêÂ£o significa aprovaêÂ§êÂ£o.

Uma nota alta nêÂ£o comprova acessibilidade completa, qualidade do conteêÂºdo ou resultado para o negêÂ³cio.

## O processo, do inêÂ­cio ao fim

1. **ê°Å¸Â§Â  vocêÂª ê¢â¬â indique o site e preserve o original.** Trabalhe numa cêÂ³pia ou, em um repositêÂ³rio Git, use `git switch -c revisao-visual`. Separe fatos confirmados, fotos prêÂ³prias e o prêÂ³ximo passo que a pessoa deve dar. Se o site depende de JavaScript, obtenha HTML prêÂ©-renderizado pelo processo do projeto.
2. **ê¢Å¡â¢ê¯Â¸Â script ê¢â¬â meêÂ§a o antes.** Rode `node checar.js caminho/do/site --md consertar.md --sem-cor`. Substitua o caminho pelo seu HTML ou pasta. Guarde a nota e leia as mediêÂ§êÂµes; nota baixa produz saêÂ­da 1.
3. **ê°Å¸Â§Â  vocêÂª êÂ· ê°Å¸Â¤â Claude Code com a skill ê¢â¬â escolha uma direêÂ§êÂ£o.** Na sessêÂ£o, peêÂ§a: ê¢â¬ÅUse a skill sem-cara-de-ia no site em [caminho], leia consertar.md e explique qual direêÂ§êÂ£o visual combina com este negêÂ³cio.ê¢â¬Â Escolha uma das cinco direêÂ§êÂµes; se nêÂ£o indicar, a skill escolhe e explica a razêÂ£o.
4. **ê°Å¸Â¤â Claude Code com a skill ê¢â¬â revise a cêÂ³pia.** PeêÂ§a: ê¢â¬ÅAplique essa direêÂ§êÂ£o no visual e nos textos genêÂ©ricos, preserve as funêÂ§êÂµes e marque dados ausentes com [PREENCHA: ...].ê¢â¬Â O agente edita os arquivos e usa `node ~/.claude/skills/arckhe-sem-cara-de-ia/scripts/checar.js caminho/do/site --md consertar.md --sem-cor` para conferir a revisêÂ£o.
5. **ê¢Å¡â¢ê¯Â¸Â script êÂ· ê°Å¸Â¤â Claude Code com a skill ê¢â¬â compare.** Repita o comando do passo anterior apêÂ³s os ajustes, buscando nota >= 8 e nenhum contraste medido < 4.5:1. O agente mostra as notas antes/depois e o que mudou. Se nêÂ£o houver HTML ou contraste mensurêÂ¡vel, registre a lacuna.
6. **ê°Å¸Â§Â  vocêÂª ê¢â¬â confira a pêÂ¡gina real.** Abra o resultado no navegador em celular e desktop; leia, navegue e teste os botêÂµes. Preencha os fatos pendentes. Rode `node checar.js caminho/do/site --sem-cor` apêÂ³s os êÂºltimos ajustes e considere a nota junto com essa conferêÂªncia.

## Testes

Na raiz do kit:

```sh
node --test
```

A suêÂ­te verifica os sinais, os exemplos, o cêÂ¡lculo de contraste e o comportamento da linha de comando. NêÂ£o exige instalaêÂ§êÂ£o de pacotes.

## Kits irmêÂ£os

- [site-inspirado](https://linnoff88-dev.github.io/arckhe-/guia/) ê¢â¬â cria o site com estilo a partir de referêÂªncias.
- [site-que-vende](https://linnoff88-dev.github.io/arckhe-/guia/) ê¢â¬â audita se o site traz cliente.

## LicenêÂ§a MIT

CêÂ³digo sob a [licenêÂ§a MIT](LICENSE). As bibliotecas listadas têÂªm suas prêÂ³prias licenêÂ§as.

ARCKHÉ AI ê¢â¬â https://ARCKHÉ AI

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>
# sem-cara-de-ia

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![sem-cara-de-ia](guia/assets/banner.jpg)](https://inematds.github.io/sem-cara-de-ia/guia/)

Seu site feito com IA tem cara de IA, e o cliente percebe. O **teste da cara de IA** mostra o quÃª e como corrigir.

## O que Ã©

Quem faz site com IA costuma receber a mesma pÃ¡gina: fundo roxo e azul, trÃªs caixinhas iguais, emoji no lugar de Ã­cone e frases como "revolucione o seu negÃ³cio". O visitante jÃ¡ viu isso mil vezes e liga o seu negÃ³cio a um modelo pronto. O **teste da cara de IA** Ã© um kit grÃ¡tis que lÃª a sua pÃ¡gina, procura esses sinais, dÃ¡ uma nota de 0 a 10 e diz como corrigir cada um. Ele roda no seu computador, sem conta e sem enviar nada para fora. Vem com uma skill para o Claude Code refazer o visual por vocÃª e com uma lista de bibliotecas abertas conferidas.

O teste mede sinais de site genÃ©rico; nÃ£o descobre quem fez o site e uma nota alta nÃ£o garante um site bom. Funciona com Node.js 18 ou mais novo, sem dependÃªncias e sem API.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/sem-cara-de-ia/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=lQ953BUQMjU Â· Short: https://youtube.com/shorts/Nwhl8Xt11us

## Usar em 2 minutos

Com Git e Node.js instalados, rode:

```sh
git clone https://github.com/inematds/sem-cara-de-ia
cd sem-cara-de-ia
node checar.js exemplos/com-cara-de-ia --sem-cor
```

SaÃ­da real desse comando:

```text
Teste da cara de IA â€” exemplos/com-cara-de-ia
Nota: 0 de 10   (10 = sem cara de IA Â· abaixo de 7 = o visitante percebe)

DISPAROU  1. Gradiente roxo â†’ azul  (-1.5)
          medido: linear-gradient(135deg, #7c3aed, #2563eb) em .hero
          onde: .hero
          por quÃª: Ã‰ o fundo padrÃ£o de mil sites gerados; o olho reconhece antes de ler.
          corrija: Use uma cor da marca do negÃ³cio, fundo liso ou foto real. Gradiente sÃ³ se tiver motivo, como cÃ©u ou luz.
DISPAROU  2. Uma fonte sÃ³  (-1.5)
          medido: Inter
          onde: body
          por quÃª: A mesma fonte neutra em tudo apaga a hierarquia e a personalidade do negÃ³cio.
          corrija: Combine tÃ­tulo com personalidade (serifada ou grotesca de display) e corpo legÃ­vel. Use no mÃ¡ximo duas famÃ­lias.
DISPAROU  3. Emoji como Ã­cone  (-1)
          medido: 3 Ã­cones: ðŸš€ âœ¨ ðŸ’¡
          onde: h3
          por quÃª: Emojis no lugar de Ã­cones parecem um enfeite automÃ¡tico e mudam de aparÃªncia em cada aparelho.
          corrija: Use Ã­cones de traÃ§o de um conjunto sÃ³, em SVG inline (Lucide ou Tabler), com a mesma espessura, ou nenhum Ã­cone.
DISPAROU  4. TrÃªs cards iguais  (-1.5)
          medido: 3 irmÃ£os em article.card
          onde: article.card
          por quÃª: A grade de cartÃµes idÃªnticos dÃ¡ o mesmo peso a tudo e lembra um modelo pronto.
          corrija: Quebre a grade: um item maior em destaque, lista com nÃºmero, foto real ou texto corrido. Nem tudo precisa ser card.
DISPAROU  5. Hero centralizado com dois botÃµes  (-1.5)
          medido: Comece agora + Saiba mais
          onde: section.hero
          por quÃª: O bloco centralizado com dois convites vagos poderia pertencer a qualquer empresa.
          corrija: Diga para quem Ã© e o que a pessoa ganha. Use UM botÃ£o com prÃ³ximo passo concreto, como â€œPedir orÃ§amento pelo WhatsAppâ€, e texto Ã  esquerda com foto do trabalho.
DISPAROU  6. Frases clichÃª  (-1)
          medido: 7 ocorrÃªncias: revolucione; potencialize; solucoes inovadoras; transforme sua; eleve; proximo nivel; solucao completa
          onde: texto visÃ­vel
          por quÃª: Promessas vagas ocupam o lugar da informaÃ§Ã£o que ajuda o cliente a decidir.
          corrija: Troque por fato concreto do negÃ³cio: prazo, preÃ§o, lugar e quem atende. Se faltar informaÃ§Ã£o, marque [PREENCHA: ...].
DISPAROU  7. Contraste  (-1)
          medido: #9ca3af sobre #ffffff = 2.54:1 (3 pares medidos; meta: 4.5:1)
          onde: .claro
          por quÃª: Texto claro sobre fundo claro dificulta a leitura, principalmente em telas pequenas.
          corrija: EscureÃ§a o texto atÃ© atingir pelo menos 4.5:1 e confira de novo com o prÃ³prio checador.
DISPAROU  8. Mesmo raio em tudo  (-1)
          medido: 5 elementos/regras; valores: 16px (pÃ­lulas e cÃ­rculos excluÃ­dos)
          onde: .hero; .botao; .secundario; .card; .faixa
          por quÃª: Arredondar tudo do mesmo jeito deixa campos, cartÃµes e painÃ©is sem funÃ§Ã£o visual prÃ³pria.
          corrija: Use escala com intenÃ§Ã£o: 2â€“4px em campos e tabelas, 8â€“12px em cartÃµes, pÃ­lula sÃ³ em etiqueta; ou cantos retos no estilo editorial.

O que ele nÃ£o enxerga: pÃ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estÃ¡tico/prÃ©-renderizado do build, por exemplo dist/index.html; um build sÃ³ com uma div vazia continua sem conteÃºdo para medir.
```

O cÃ³digo de saÃ­da Ã© 0 para nota >= 7, 1 para nota abaixo de 7 e 2 para erro de uso ou leitura. Portanto, saÃ­da 1 nesse exemplo Ã© esperada.

Troque o caminho pelo seu arquivo HTML ou por uma pasta com index.html. TambÃ©m aceita `http://localhost:PORTA/` ou `http://127.0.0.1:PORTA/`; outras URLs sÃ£o recusadas. LÃª estilos inline, blocos style e arquivos CSS locais. Na URL local, lÃª CSS da mesma origem.

Para salvar uma lista de correÃ§Ãµes ou obter dados em JSON:

```sh
node checar.js exemplos/com-cara-de-ia --md consertar.md --sem-cor
node checar.js exemplos/com-cara-de-ia --json
```

## Antes e depois

Os exemplos usam a Marcenaria Veio Firme, um negÃ³cio fictÃ­cio. Os dados de serviÃ§o servem apenas para demonstrar a revisÃ£o. Notas medidas executando os comandos abaixo:

| Exemplo | Comando | Nota real |
|---|---|---|
| com-cara-de-ia | `node checar.js exemplos/com-cara-de-ia --sem-cor` | 0/10 |
| sem-cara | `node checar.js exemplos/sem-cara --sem-cor` | 10/10 |
| tailwind | `node checar.js exemplos/tailwind --sem-cor` | 0/10 |

O antes concentra os oito sinais. O depois usa direÃ§Ã£o artesanal editorial, duas fontes, cores prÃ³prias, um convite concreto e serviÃ§os em lista. O exemplo Tailwind mostra que o script tambÃ©m reconhece classes utilitÃ¡rias sem executar o CDN.

<details>
<summary>SaÃ­da real do exemplo sem-cara</summary>

```text
Teste da cara de IA â€” exemplos/sem-cara
Nota: 10 de 10   (10 = sem cara de IA Â· abaixo de 7 = o visitante percebe)

ok        1. Gradiente roxo â†’ azul  (nenhum gradiente roxo â†’ azul encontrado)
ok        2. Uma fonte sÃ³  (Source Sans 3, Fraunces)
ok        3. Emoji como Ã­cone  (0 Ã­cones: nenhum)
ok        4. TrÃªs cards iguais  (nenhum grupo de trÃªs cards com sombra e raio â‰¥ 8px)
ok        5. Hero centralizado com dois botÃµes  (nÃ£o encontrou dois botÃµes genÃ©ricos lado a lado no topo centralizado)
ok        6. Frases clichÃª  (0 ocorrÃªncias: nenhuma)
ok        7. Contraste  (#ffffff sobre #354a35 = 9.62:1 (4 pares medidos; meta: 4.5:1))
ok        8. Mesmo raio em tudo  (3 elementos/regras; valores: 2px, 10px (pÃ­lulas e cÃ­rculos excluÃ­dos))

CSS externo ignorado: https://fonts.googleapis.com/css2?family=Fraunces:wght@400;600&family=Source+Sans+3:wght@400;600&display=swap
O que ele nÃ£o enxerga: pÃ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estÃ¡tico/prÃ©-renderizado do build, por exemplo dist/index.html; um build sÃ³ com uma div vazia continua sem conteÃºdo para medir.
```

</details>

<details>
<summary>SaÃ­da real do exemplo tailwind</summary>

```text
Teste da cara de IA â€” exemplos/tailwind
Nota: 0 de 10   (10 = sem cara de IA Â· abaixo de 7 = o visitante percebe)

DISPAROU  1. Gradiente roxo â†’ azul  (-1.5)
          medido: from-violet-600 to-blue-500 em section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          por quÃª: Ã‰ o fundo padrÃ£o de mil sites gerados; o olho reconhece antes de ler.
          corrija: Use uma cor da marca do negÃ³cio, fundo liso ou foto real. Gradiente sÃ³ se tiver motivo, como cÃ©u ou luz.
DISPAROU  2. Uma fonte sÃ³  (-1.5)
          medido: sans-serif
          onde: body.font-sans.bg-white.text-gray-800
          por quÃª: A mesma fonte neutra em tudo apaga a hierarquia e a personalidade do negÃ³cio.
          corrija: Combine tÃ­tulo com personalidade (serifada ou grotesca de display) e corpo legÃ­vel. Use no mÃ¡ximo duas famÃ­lias.
DISPAROU  3. Emoji como Ã­cone  (-1)
          medido: 3 Ã­cones: ðŸš€ âœ¨ ðŸ’¡
          onde: h3
          por quÃª: Emojis no lugar de Ã­cones parecem um enfeite automÃ¡tico e mudam de aparÃªncia em cada aparelho.
          corrija: Use Ã­cones de traÃ§o de um conjunto sÃ³, em SVG inline (Lucide ou Tabler), com a mesma espessura, ou nenhum Ã­cone.
DISPAROU  4. TrÃªs cards iguais  (-1.5)
          medido: 3 irmÃ£os em article.rounded-2xl.shadow-lg.p-6
          onde: article.rounded-2xl.shadow-lg.p-6
          por quÃª: A grade de cartÃµes idÃªnticos dÃ¡ o mesmo peso a tudo e lembra um modelo pronto.
          corrija: Quebre a grade: um item maior em destaque, lista com nÃºmero, foto real ou texto corrido. Nem tudo precisa ser card.
DISPAROU  5. Hero centralizado com dois botÃµes  (-1.5)
          medido: Comece agora + Saiba mais
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16
          por quÃª: O bloco centralizado com dois convites vagos poderia pertencer a qualquer empresa.
          corrija: Diga para quem Ã© e o que a pessoa ganha. Use UM botÃ£o com prÃ³ximo passo concreto, como â€œPedir orÃ§amento pelo WhatsAppâ€, e texto Ã  esquerda com foto do trabalho.
DISPAROU  6. Frases clichÃª  (-1)
          medido: 6 ocorrÃªncias: revolucione; potencialize; solucoes inovadoras; transforme sua; eleve; solucao completa
          onde: texto visÃ­vel
          por quÃª: Promessas vagas ocupam o lugar da informaÃ§Ã£o que ajuda o cliente a decidir.
          corrija: Troque por fato concreto do negÃ³cio: prazo, preÃ§o, lugar e quem atende. Se faltar informaÃ§Ã£o, marque [PREENCHA: ...].
DISPAROU  7. Contraste  (-1)
          medido: #9ca3af sobre #ffffff = 2.54:1 (2 pares medidos; meta: 4.5:1)
          onde: p.text-gray-400
          por quÃª: Texto claro sobre fundo claro dificulta a leitura, principalmente em telas pequenas.
          corrija: EscureÃ§a o texto atÃ© atingir pelo menos 4.5:1 e confira de novo com o prÃ³prio checador.
DISPAROU  8. Mesmo raio em tudo  (-1)
          medido: 6 elementos/regras; valores: 16px (pÃ­lulas e cÃ­rculos excluÃ­dos)
          onde: section.text-center.bg-linear-to-r.bg-gradient-to-r.from-violet-600.to-blue-500.rounded-2xl.p-16; a.rounded-2xl.bg-white.p-4; a.rounded-2xl.bg-white.p-4; article.rounded-2xl.shadow-lg.p-6; article.rounded-2xl.shadow-lg.p-6; article.rounded-2xl.shadow-lg.p-6
          por quÃª: Arredondar tudo do mesmo jeito deixa campos, cartÃµes e painÃ©is sem funÃ§Ã£o visual prÃ³pria.
          corrija: Use escala com intenÃ§Ã£o: 2â€“4px em campos e tabelas, 8â€“12px em cartÃµes, pÃ­lula sÃ³ em etiqueta; ou cantos retos no estilo editorial.

O que ele nÃ£o enxerga: pÃ¡gina montada por JavaScript, imagens (pixels), CSS de CDN externa. React/Vue sem HTML pronto: use HTML estÃ¡tico/prÃ©-renderizado do build, por exemplo dist/index.html; um build sÃ³ com uma div vazia continua sem conteÃºdo para medir.
```

</details>

## Os 8 sinais

A nota comeÃ§a em 10 e perde o peso de cada sinal disparado uma vez, independentemente da quantidade de ocorrÃªncias. O resultado Ã© arredondado para o mÃºltiplo de 0,5 mais prÃ³ximo.

| Sinal | Peso | Quando dispara, em resumo |
|---|---|---|
| Gradiente roxo â†’ azul | 1.5 | Gradiente CSS com matizes roxo e azul, ou paradas Tailwind dessas famÃ­lias. |
| Uma fonte sÃ³ | 1.5 | Uma Ãºnica famÃ­lia declarada, pertencente Ã  lista de fontes neutras do teste. |
| Emoji como Ã­cone | 1 | Dois ou mais emojis no inÃ­cio de elementos elegÃ­veis como Ã­cones ou tÃ­tulos. |
| TrÃªs cards iguais | 1.5 | TrÃªs irmÃ£os com mesma tag e classes, tÃ­tulo, parÃ¡grafo, sombra e raio aceito. |
| Hero centralizado com dois botÃµes | 1.5 | Topo centralizado com dois links/botÃµes genÃ©ricos no mesmo pai, sem coluna reconhecida. |
| Frases clichÃª | 1 | Duas ou mais ocorrÃªncias da lista de expressÃµes vagas. |
| Contraste | 1 | Algum par texto/fundo medido abaixo de 4.5:1. |
| Mesmo raio em tudo | 1 | Cinco ou mais regras/classes de raio aceitas, todas com um Ãºnico valor normalizado. |

Consulte as [regras exatas, motivos e correÃ§Ãµes](skill/sem-cara-de-ia/referencias/sinais.md). Os sinais orientam uma revisÃ£o; uma escolha visual pode ter motivo mesmo quando dispara uma regra.

## A skill para o Claude Code

A skill leva o checador junto e orienta o Claude Code a medir, escolher uma direÃ§Ã£o, revisar e medir de novo. Instale a partir de uma pasta onde ainda nÃ£o exista o clone:

```sh
mkdir -p ~/.claude/skills/
git clone https://github.com/inematds/sem-cara-de-ia && cp -r sem-cara-de-ia/skill/sem-cara-de-ia ~/.claude/skills/
```

Se jÃ¡ clonou e estÃ¡ na raiz do kit, basta copiar:

```sh
mkdir -p ~/.claude/skills/
cp -r skill/sem-cara-de-ia ~/.claude/skills/
```

Na sessÃ£o do Claude Code, peÃ§a: â€œTira a cara de IA do meu site usando a skill sem-cara-de-ia. O HTML estÃ¡ em [caminho].â€ A skill preserva o original numa cÃ³pia ou branch, mantÃ©m as funÃ§Ãµes e marca fatos ausentes com `[PREENCHA: ...]`.

Veja as [instruÃ§Ãµes da skill](skill/sem-cara-de-ia/SKILL.md) e as [cinco direÃ§Ãµes visuais](skill/sem-cara-de-ia/referencias/direcoes.md). A meta da revisÃ£o Ã© nota >= 8 e nenhum contraste medido abaixo de 4.5:1, com conferÃªncia no navegador.

## Bibliotecas de UI

Veja [bibliotecas.md](bibliotecas.md) para instalaÃ§Ãµes, licenÃ§as e integraÃ§Ãµes registradas na pesquisa. Uma biblioteca nÃ£o escolhe a direÃ§Ã£o do site por vocÃª. Depois de instalar componentes e ajustar o visual, rode o teste de novo.

## O que ele nÃ£o enxerga

- **PÃ¡gina montada por JavaScript:** o script nÃ£o executa React, Vue ou outros cÃ³digos do navegador. Use HTML estÃ¡tico ou prÃ©-renderizado, por exemplo `dist/index.html`. Um build com uma div vazia continua sem conteÃºdo para medir.
- **Imagens:** nÃ£o olha pixels, fotos, ilustraÃ§Ãµes nem texto dentro delas.
- **CSS de CDN externa:** nÃ£o baixa esses arquivos. LÃª nomes declarados em links do Google Fonts, mas nÃ£o confirma que as fontes carregaram. Reconhece somente as classes Tailwind previstas no cÃ³digo.
- **O resultado completo no navegador:** seletores complexos, cascata, tamanhos de tela e estados de interaÃ§Ã£o precisam de inspeÃ§Ã£o visual. â€œNÃ£o deu para medirâ€ contraste nÃ£o significa aprovaÃ§Ã£o.

Uma nota alta nÃ£o comprova acessibilidade completa, qualidade do conteÃºdo ou resultado para o negÃ³cio.

## O processo, do inÃ­cio ao fim

1. **ðŸ§  vocÃª â€” indique o site e preserve o original.** Trabalhe numa cÃ³pia ou, em um repositÃ³rio Git, use `git switch -c revisao-visual`. Separe fatos confirmados, fotos prÃ³prias e o prÃ³ximo passo que a pessoa deve dar. Se o site depende de JavaScript, obtenha HTML prÃ©-renderizado pelo processo do projeto.
2. **âš™ï¸ script â€” meÃ§a o antes.** Rode `node checar.js caminho/do/site --md consertar.md --sem-cor`. Substitua o caminho pelo seu HTML ou pasta. Guarde a nota e leia as mediÃ§Ãµes; nota baixa produz saÃ­da 1.
3. **ðŸ§  vocÃª Â· ðŸ¤– Claude Code com a skill â€” escolha uma direÃ§Ã£o.** Na sessÃ£o, peÃ§a: â€œUse a skill sem-cara-de-ia no site em [caminho], leia consertar.md e explique qual direÃ§Ã£o visual combina com este negÃ³cio.â€ Escolha uma das cinco direÃ§Ãµes; se nÃ£o indicar, a skill escolhe e explica a razÃ£o.
4. **ðŸ¤– Claude Code com a skill â€” revise a cÃ³pia.** PeÃ§a: â€œAplique essa direÃ§Ã£o no visual e nos textos genÃ©ricos, preserve as funÃ§Ãµes e marque dados ausentes com [PREENCHA: ...].â€ O agente edita os arquivos e usa `node ~/.claude/skills/sem-cara-de-ia/scripts/checar.js caminho/do/site --md consertar.md --sem-cor` para conferir a revisÃ£o.
5. **âš™ï¸ script Â· ðŸ¤– Claude Code com a skill â€” compare.** Repita o comando do passo anterior apÃ³s os ajustes, buscando nota >= 8 e nenhum contraste medido < 4.5:1. O agente mostra as notas antes/depois e o que mudou. Se nÃ£o houver HTML ou contraste mensurÃ¡vel, registre a lacuna.
6. **ðŸ§  vocÃª â€” confira a pÃ¡gina real.** Abra o resultado no navegador em celular e desktop; leia, navegue e teste os botÃµes. Preencha os fatos pendentes. Rode `node checar.js caminho/do/site --sem-cor` apÃ³s os Ãºltimos ajustes e considere a nota junto com essa conferÃªncia.

## Testes

Na raiz do kit:

```sh
node --test
```

A suÃ­te verifica os sinais, os exemplos, o cÃ¡lculo de contraste e o comportamento da linha de comando. NÃ£o exige instalaÃ§Ã£o de pacotes.

## Kits irmÃ£os

- [site-inspirado](https://inematds.github.io/site-inspirado/guia/) â€” cria o site com estilo a partir de referÃªncias.
- [site-que-vende](https://inematds.github.io/site-que-vende/guia/) â€” audita se o site traz cliente.

## LicenÃ§a MIT

CÃ³digo sob a [licenÃ§a MIT](LICENSE). As bibliotecas listadas tÃªm suas prÃ³prias licenÃ§as.

INEMA.CLUB â€” https://inema.club

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>
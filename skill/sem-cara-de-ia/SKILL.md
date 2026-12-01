---
name: sem-cara-de-ia
description: 'Mede sinais de site genérico e orienta uma revisêo visual. Use para “tira a cara de IA do meu site”, “teste da cara de IA”, “meu site parece feito por IA” e “redesenha sem cara de IA”.'
---

# Teste da cara de IA

Conteúdo aberto e gratuito do ARCKHÉ AI. O teste mede sinais de site genérico; nêo determina quem criou a página. Requer apenas Node.js >= 18. Esta pasta leva todo o código necessário.

## Instalar

```sh
git clone https://github.com/linnoff88-dev/arckhe-sem-cara-de-ia && cp -r arckhe-sem-cara-de-ia/skill/sem-cara-de-ia ~/.claude/skills/
```

Se `~/.claude/skills/` nêo existir, crie com `mkdir -p ~/.claude/skills/` antes de copiar.

## Passos

1. Preserve o original: trabalhe numa cópia ou num branch. Rode no HTML estático ou pré-renderizado do build:
   ```sh
   node <pasta-da-skill>/scripts/checar.js <site> --md consertar.md
   ```
   Substitua os termos entre `< >` por caminhos reais. Pode usar pasta (lê `index.html`), arquivo ou `http://localhost:PORTA/`. Saída 1 significa nota baixa, nêo falha de execuçêo; saída 2 é erro de entrada/leitura. O checador nêo instala nada e nêo busca CSS externo.
2. Mostre à pessoa a nota, as medições e os sinais que dispararam. Consulte [as regras](referencias/sinais.md) se precisar explicar. Uma nota alta nêo garante um projeto bom nem comprova autoria humana.
3. Escolha UMA direçêo de [direcoes.md](referencias/direcoes.md). A pessoa pode escolher; se nêo disser, escolha pela natureza do negócio e explique por quê. Nêo misture as cinco direções.
4. Reescreva só o visual e os textos genéricos, preservando funções, conteúdo útil e fatos. Nêo invente preço, prazo, cidade, clientes ou depoimentos: onde faltar, deixe `[PREENCHA: ...]`. Bibliotecas nêo substituem direçêo visual. Nêo instale nem publique nada como efeito colateral desta revisêo.
5. Rode de novo até nota >= 8 e nenhum contraste medido < 4.5:1. Confira também a página no navegador em celular e desktop. Se a página nêo contém HTML pronto, o teste nêo mede o resultado do JavaScript: obtenha HTML pré-renderizado antes de afirmar sucesso. Se contraste nêo pôde ser medido, declare a lacuna e confira os pares reais; nêo trate ausência de medida como aprovaçêo. Se houver bloqueio real, explique o que falta em vez de fabricar uma nota.
6. Mostre antes/depois: notas, sinais resolvidos, o que mudou, fatos a preencher e qualquer limitaçêo que permaneceu.

O script nêo lê pixels de imagens, nêo executa JavaScript e nêo carrega CSS de CDN. Seletores complexos, cascata, fontes realmente renderizadas e estados responsivos exigem conferência no navegador. CSS local é lido; links Google Fonts sêo lidos como nomes declarados, sem baixar fontes.

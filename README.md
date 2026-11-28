# Gustavo Alves

**Estudante de Ciência da Computação · Desenvolvimento de software e jogos**

Crio aplicativos desktop e sistemas para jogos. No **Hipernova**, trabalho com comunicação em tempo real. No **Jurassic Builder**, desenvolvo o ciclo de construção, exploração e progressão de um parque de dinossauros no Roblox.

Busco uma oportunidade de estágio em Engenharia de Software.

## Projetos

| Projeto | O que estou construindo |
| :--- | :--- |
| **Hipernova** | Aplicativo para Windows com salas de voz, vídeo, compartilhamento de tela e chat. [Página do projeto](https://github.com/gusuriya/Hipernova-Downloads) |
| **Jurassic Builder** | Tycoon no Roblox em que o jogador explora, choca ovos e expande seu parque. Trabalho com construção, economia e persistência do progresso. |
| **ModPort Studio** | Ferramenta desktop para analisar compatibilidade e aplicar transformações parciais e revisáveis em mods do Minecraft Forge. |
| **Sapeca Kids SystemOS** | Sistema local de estoque para uma loja de produtos infantis, com cadastro, alertas de estoque e cálculo de custo por fralda. |

## Código

Dois exemplos simplificados inspirados nos sistemas dos meus projetos.

**Luau · Jurassic Builder**  
O servidor decide se pode autorizar a construção ao conferir a propriedade do terreno e o saldo do jogador.

```lua
local function podeConstruir(jogador, terreno, saldo, custo)
    if terreno:GetAttribute("OwnerUserId") ~= jogador.UserId then
        return false, "Este terreno pertence a outro jogador."
    end

    if saldo < custo then
        return false, "Saldo insuficiente."
    end

    return true
end
```

**Python · Sapeca Kids SystemOS**  
O alerta prioriza produtos esgotados e indica quando o estoque chega ao mínimo.

```python
def status_estoque(quantidade: int, minimo: int) -> str:
    if quantidade == 0:
        return "esgotado"
    if quantidade <= minimo:
        return "estoque baixo"
    return "disponível"
```

## Tecnologias

![Python](https://img.shields.io/badge/Python-242A3A?style=flat-square&logo=python&logoColor=FFD343)
![JavaScript](https://img.shields.io/badge/JavaScript-242A3A?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Luau](https://img.shields.io/badge/Luau-242A3A?style=flat-square&logo=luau&logoColor=58A6FF)
![Electron](https://img.shields.io/badge/Electron-242A3A?style=flat-square&logo=electron&logoColor=9FEAF9)
![Roblox Studio](https://img.shields.io/badge/Roblox_Studio-242A3A?style=flat-square&logo=robloxstudio&logoColor=58A6FF)
![Git](https://img.shields.io/badge/Git-242A3A?style=flat-square&logo=git&logoColor=F05032)

## Atividade no GitHub

<p>
  <img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=gusuriya&amp;theme=github_dark" alt="Estrelas, commits, pull requests e issues">
  <img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=gusuriya&amp;theme=github_dark" alt="Linguagens nos repositórios públicos">
</p>
<p>
  <img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=gusuriya&amp;theme=github_dark&amp;utcOffset=-3" alt="Horários dos commits no fuso de Brasília">
  <img width="48%" src="https://streak-stats.demolab.com?user=gusuriya&amp;theme=github-dark-blue&amp;hide_border=true" alt="Contribuições e sequência de dias ativos">
</p>

<img width="97%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=gusuriya&amp;theme=github_dark" alt="Histórico anual de contribuições">

[Contribuições no GitHub](https://github.com/gusuriya?tab=overview)

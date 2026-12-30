# EnergyTrack · Planejamento de energia

Compare cenários de uso e estime o custo mensal a partir da potência e da tarifa.

[Abrir demonstração](https://trenkiz17.github.io/portifolio/apps/EnergyTrack/) · [Baixar ZIP](https://github.com/trenkiz17/EnergyTrack/archive/refs/heads/main.zip) · [Portfólio](https://trenkiz17.github.io/portifolio/)

![Tela inicial de EnergyTrack](painel.webp)

## Teste rápido

Extraia o ZIP e abra `index.html` no navegador. Adicione um aparelho de 1000 W por 1 hora ao dia em 30 dias. O consumo deve subir 30 kWh.

O consumo mensal em kWh é a potência em watts multiplicada pelas horas diárias, pelos dias e pela quantidade, dividida por 1.000. A simulação de economia altera o tempo de uso de todos os aparelhos proporcionalmente. A tarifa inicial é fictícia. O cadastro e a meta ficam no localStorage.


## Estrutura

- `app.js` contém as regras da aplicação e eventos da interface.
- `ui.js` e `ui.css` oferecem funções visuais, formatação e tema.
- `index.html` reúne os controles da tela. Use **Imprimir / PDF** para abrir o diálogo de impressão.

A demonstração é individual e usa dados fictícios. Utilize exemplos sem dados pessoais. O armazenamento do navegador, quando usado, depende da origem e das configurações locais. Limpar os dados do site apaga esses registros.

Projeto educacional de [Leonardo Barbosa Silva](https://github.com/trenkiz17).

## Teste de interface

Com Python 3.11 ou superior e um ambiente virtual, execute na raiz do projeto. O teste usa uma sessão descartável do Chromium.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_ui.py
```

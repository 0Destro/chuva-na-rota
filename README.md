# Chuva na Rota 🏍️🌧️

Mostra no mapa em quais trechos de uma viagem de moto há previsão de chuva, considerando o horário em que você deve passar por cada ponto.

**Acesse:** https://0destro.github.io/chuva-na-rota/

## Como usar

1. Informe a cidade de saída e a de destino.
2. Escolha o dia e o horário da saída (se deixar em branco, usa o horário atual).
3. Toque em **Ver rota**.

## Legenda

| No mapa | Significado |
|---|---|
| Linha cinza | Sem chuva prevista |
| Azul claro | Chuva fraca |
| Azul médio | Chuva moderada |
| Azul escuro | Chuva forte |
| Azul tracejado | 50% ou mais de chance, sem volume relevante |

Toque em um trecho azul para ver volume, probabilidade, horário e km. O botão **Radar** mostra a chuva recente.

## Instalar no iPhone

Abra o link no Safari e toque em **Compartilhar → Adicionar à Tela de Início**.

## Tecnologias

HTML, CSS e JavaScript com [Leaflet](https://leafletjs.com/).

- Mapa: © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright)
- Previsão e busca de cidades: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
- Rotas: [OSRM](https://project-osrm.org/) (servidor de demonstração)
- Radar: [RainViewer](https://www.rainviewer.com/)

## Avisos

- Projeto de uso pessoal e não comercial.
- A previsão pode errar. Confira as condições antes de pegar a estrada.
- A estimativa de horário não considera paradas.

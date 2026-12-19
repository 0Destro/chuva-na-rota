# Chuva na Rota 🏍️🌧️

Mostra no mapa em quais trechos de uma viagem de moto há previsão de chuva, considerando o horário em que você deve passar por cada ponto.

**Acesse:** https://0destro.github.io/chuva-na-rota/

## Funcionalidades

- Escolha entre **moto** e **carro**: nota, avisos e checklist mudam conforme o veículo
- **Melhor horário de saída**: compara saídas de 3 h antes a 12 h depois e mostra a nota de cada uma
- **Crepúsculo e noite** no mapa, no horário em que você passa por cada trecho
- **Sol de frente**: trechos em que o sol baixo fica na direção da viagem e atrapalha a visibilidade
- **Postos de combustível** apenas do **lado direito da via** (dados do OpenStreetMap), com botão para mostrar e ocultar
- **Planejar parada**: escolha um posto no mapa ou uma sugestão; os horários e a previsão do resto da viagem se ajustam ao tempo parado
- Clima de agora, sugestão de cidades, localização atual como origem e rotas recentes
- Balões no mapa com o volume (mm) e a chance (%) de chuva
- Radar animado com a chuva das últimas horas
- Tema claro e escuro

## Como usar

1. Escolha moto ou carro, informe a origem (ou use sua localização) e o destino.
2. Escolha a data e o horário da saída.
3. Toque em **Ver rota no mapa**: o resumo da viagem abre com a nota, o melhor horário e as dicas.
4. No mapa, use **Postos** para mostrar ou ocultar os postos e **Planejar parada** para montar as pausas.

## Legenda

| No mapa | Significado |
|---|---|
| Linha cinza | Sem chuva prevista |
| Azul claro | Chuva fraca |
| Azul médio | Chuva moderada |
| Azul escuro | Chuva forte |
| Azul tracejado | 50% ou mais de chance, sem volume relevante |
| Amarelo | Crepúsculo (pouca luz) |
| Roxo | Noite |
| Vermelho | Sol baixo de frente |

Toque em um trecho ou balão para ver volume, probabilidade, horário e km. Aproxime o mapa para ver mais balões.

## Instalar no iPhone

Abra o link no Safari e toque em **Compartilhar → Adicionar à Tela de Início**.

## Instalar no Android

Abra o link no Chrome, toque nos **três pontinhos (⋮)** e depois em **Adicionar à tela inicial** (ou **Instalar app**).

## Tecnologias

HTML, CSS e JavaScript com [Leaflet](https://leafletjs.com/).

- Mapa: © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright)
- Previsão e busca de cidades: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
- Rotas: [OSRM](https://project-osrm.org/) (servidor de demonstração)
- Postos: [OpenStreetMap](https://www.openstreetmap.org/) via [Overpass API](https://overpass-api.de/)
- Radar: [RainViewer](https://www.rainviewer.com/)

## Avisos

- Projeto de uso pessoal e não comercial.
- A previsão pode errar. Confira as condições antes de pegar a estrada.
- A estimativa de horário só considera as paradas que você planejar.
- Os postos vêm do OpenStreetMap e podem estar incompletos ou desatualizados; confira o horário de funcionamento.
- O lado do posto é calculado pela direção da rota; em pistas duplas, postos do outro lado do canteiro não aparecem.
- A nota de 0 a 100 é uma estimativa própria, não um índice oficial.

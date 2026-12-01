# Alecrim Dreams – mapas do refúgio

Site estático (HTML + Leaflet), pronto para o GitHub Pages.

- `index.html` – página inicial (capa, mapas interativos, todos os mapas, contato)
- `marilha.html` – mapa interativo da Chácara Manacá / Ilumina (Leaflet)
- `assets/` – imagens (marca, capa, mapas, foto de drone reprojetada)
- `dados/` – camadas em GeoJSON (WGS84) e limites da foto de drone

## Adicionar um mapa novo na lista "todos os mapas"
1. Exporte o PNG do QGIS e coloque em `assets/`.
2. Em `index.html`, copie um bloco `<article>` da seção `id="mapas"` e troque a imagem, o título, a descrição e os números.

## Atualizar as camadas do mapa interativo
Exporte do QGIS cada camada como GeoJSON em EPSG:4326 e substitua o conteúdo correspondente em `dados/camadas.json`
(chaves: Manaca_poligono, Manaca_ajustado, Ilumina_poligono, sobreposicao_Manaca_Ilumina, Manaca_marcos, Ilumina_vertices).

As páginas têm `noindex` para não aparecer no Google.

# PLATEAU PMTiles Data

国土交通省 [PLATEAU](https://www.mlit.go.jp/plateau/) 3D都市モデル (CityGML) から変換した建物高さデータを PMTiles 形式で配信しています。

## データ仕様

- **フォーマット**: [PMTiles](https://github.com/protomaps/PMTiles) (ベクタータイル)
- **ソースレイヤー**: `bldg`
- **高さプロパティ**: `measuredHeight` (メートル, 実測値)
- **ズームレベル**: 10-16

## 利用方法

GitHub Releases からダウンロードできます。MapLibre GL JS + [pmtiles](https://github.com/protomaps/PMTiles) ライブラリで読み込み可能です。

## 変換ツール

- [nusamai](https://github.com/MIERUNE/plateau-gis-converter) (CityGML → GeoJSON)
- [tippecanoe](https://github.com/felt/tippecanoe) (GeoJSON → PMTiles)

## ライセンス

元データ: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (国土交通省 PLATEAU)

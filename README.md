# TieferPreis.at OSM export (Österreich)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://tieferpreis.at/filialen/) сайта TieferPreis.at: магазины австрийских
сетей (список — `chains.json`), торговые центры и ориентиры (вокзалы, автовокзалы, рынки, ратуши, больницы, почта, церкви, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает выгрузку Австрии с [Geofabrik](https://download.geofabrik.de/europe/austria.html), отбирает нужные объекты
утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по официальной границе, `build.php` пишет файлы в формате ответа Overpass API
(`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages. Магазинам без номера дома дописывается адрес здания.

Если объектов подозрительно мало (продуктовых меньше 2500 или прочих меньше 1500), выгрузка не публикуется и на Pages остаются прежние файлы.

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-at/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.

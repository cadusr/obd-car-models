# obd-car-models

Banco público de modelos 3D de carros (foco no mercado brasileiro) usado pelo app **OBD**
na tela *Meu carro em 3D*. O app lê `catalog.json`, identifica o carro conectado (campo
`match`), pergunta ao usuário se acertou, mostra o tamanho e baixa o `.glb`.

**Versão do app:** cada `models/*.glb` é uma cópia **convertida e otimizada para celular**
(geometria simplificada para no máximo ~150 mil triângulos, compressão Draco, texturas
JPEG 1024 px, materiais opacos corrigidos). O original de alta qualidade está no link do autor.

## Créditos e licenças

Todos os modelos são de terceiros e usados conforme a licença indicada (CC BY / CC BY-SA /
CC0 permitem redistribuir com atribuição; a versão aqui é uma adaptação). Para baixar o
**original**, abra o link da coluna "Original" (Sketchfab, botão *Download 3D Model*).

| Carro | Autor | Licença | Original | Versão do app |
|---|---|---|---|---|
| Chevrolet Astra | Merc_TV | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Opel Astra Bertone G 1998-2013](https://sketchfab.com/3d-models/opel-astra-bertone-g-1998-2013-4935752f09fd4f6b915cb12f0d3340aa) | [1,3 MB](models/gm-astra.glb) |
| Chevrolet Celta | RATODDY | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [low poly celta](https://sketchfab.com/3d-models/low-poly-celta-e6ed28ade18247b6957010933ce518e0) | [0,1 MB](models/gm-celta.glb) |
| Chevrolet Chevette | Laerte.Hubaleque | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Chevrolet Chevette sl 76](https://sketchfab.com/3d-models/chevrolet-chevette-sl-76-2322139894c545b6838000f08d853662) | [0,9 MB](models/gm-chevette.glb) |
| Chevrolet Corsa Sedan | FidwixGamer | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Chevrolet Corsa Sedan 2010 FidwixGamer](https://sketchfab.com/3d-models/chevrolet-corsa-sedan-2010-fidwixgamer-f1b5b562ca874643b98dc81645091ceb) | [0,3 MB](models/gm-corsa.glb) |
| Chevrolet Kadett | denermahlke | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [CHEVROLET KADETT BRASILEIRO](https://sketchfab.com/3d-models/chevrolet-kadett-brasileiro-e551d92e5dd146cbb9a89a1237e88763) | [0,6 MB](models/gm-kadett.glb) |
| Chevrolet Monza | lael.eugenio | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Monza SLE 84 Low Poly](https://sketchfab.com/3d-models/monza-sle-84-low-poly-c3550105f903498eb005510e661f97ef) | [0,1 MB](models/gm-monza.glb) |
| Chevrolet Onix | uzb_rx7 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [chevrolet onix](https://sketchfab.com/3d-models/chevrolet-onix-bfd798c2695847b28ab681d42abc7056) | [0,9 MB](models/gm-onix.glb) |
| Chevrolet S10 | David_Holiday | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Chevrolet S10](https://sketchfab.com/3d-models/chevrolet-s10-5e77a057585d47309d2605934197669f) | [0,3 MB](models/gm-s10.glb) |
| Chevrolet Spin | Nieve5677 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Chevrolet Spin](https://sketchfab.com/3d-models/chevrolet-spin-744aa5e8ca3848b4a0060c2dfe6c3d7b) | [0,6 MB](models/gm-spin.glb) |
| Citroën C3 | tonielpro520 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2015 Citroën C3](https://sketchfab.com/3d-models/2015-citroen-c3-0761dead5baf4775ac929ec0bf4c8708) | [1,2 MB](models/citroen-c3.glb) |
| Fiat 147 | lael.eugenio | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat_147](https://sketchfab.com/3d-models/fiat-147-6c643d284d144dcb8db46ab11285ec0b) | [0,4 MB](models/fiat-147.glb) |
| Fiat Fastback | — | a confirmar | — | [3,4 MB](models/fiat-fastback.glb) |
| Fiat Idea | Merc_TV | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat idea 2005](https://sketchfab.com/3d-models/fiat-idea-2005-f93281a96ac44583822d011a31bf8884) | [0,2 MB](models/fiat-idea.glb) |
| Fiat Marea Weekend | Merc_TV | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat Marea Weekend 1996-2007](https://sketchfab.com/3d-models/fiat-marea-weekend-1996-2007-ba7f8b6a69524683a5fc1f8711bc3413) | [1,1 MB](models/fiat-marea.glb) |
| Fiat Palio | Fall0X | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat Palio 1997](https://sketchfab.com/3d-models/fiat-palio-1997-8a3e71d4b4234110b59b09ef663e9448) | [0,2 MB](models/fiat-palio.glb) |
| Fiat Toro | FreshCanidae1571 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat_toro](https://sketchfab.com/3d-models/fiat-toro-824ea9935afc44d0bbf23b911b4dc6f9) | [0,8 MB](models/fiat-toro.glb) |
| Fiat Uno Mille | B.M.A | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Fiat Uno 2001](https://sketchfab.com/3d-models/cf685e42e7b54f348f6d5c145f1175dc) | [0,6 MB](models/fiat-uno-mille.glb) |
| Ford Corcel II | Nieve5677 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Ford Corcel II](https://sketchfab.com/3d-models/ford-corcel-ii-68ebd70c5c8b4d0bb4f613343a926361) | [0,1 MB](models/ford-corcel.glb) |
| Ford EcoSport | BHP3D | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Ford Ecosport](https://sketchfab.com/3d-models/ford-ecosport-3f06f5bc72274089b06e4bc838ea4223) | [0,4 MB](models/ford-ecosport.glb) |
| Ford Escort XR3 | Ezo | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [1986 Ford Escort XR3](https://sketchfab.com/3d-models/1986-ford-escort-xr3-69eb711566834234b5dfbde3c6d4ee0a) | [0,3 MB](models/ford-escort.glb) |
| Ford Ka | Nieve5677 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2011 Ford Ka](https://sketchfab.com/3d-models/2011-ford-ka-475b693b940d47de9cd24a95da6f7b73) | [0,2 MB](models/ford-ka.glb) |
| Ford Ranger | CursedCrown | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Ford Ranger Offroad](https://sketchfab.com/3d-models/ford-ranger-offroad-7c94a52bf2f14060bd054f51f7b06d19) | [1,1 MB](models/ford-ranger.glb) |
| Honda Civic | tiedtke | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Honda Civic Type R -98 (Free Asset)](https://sketchfab.com/3d-models/honda-civic-type-r-98-free-asset-b9604dd71c6546ec842702682019492a) | [0,7 MB](models/honda-civic.glb) |
| Honda Fit | Nieve5677 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2020 Honda Fit Hybrid](https://sketchfab.com/3d-models/2020-honda-fit-hybrid-974385e940e84fd6bf47ca04c2e69313) | [0,7 MB](models/honda-fit.glb) |
| Hyundai Creta | 007 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2023 Hyundai Creta](https://sketchfab.com/3d-models/2023-hyundai-creta-995cd59ae58b4527b079dc4bf8a36049) | [1,8 MB](models/hyundai-creta.glb) |
| Jeep Compass | Davidson | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Jeep Compass 2022 Lowpoly](https://sketchfab.com/3d-models/jeep-compass-2022-lowpoly-e4087350c4d84d8391de09b405c96488) | [1,1 MB](models/jeep-compass.glb) |
| Jeep Renegade | tonielpro520 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2021 Jeep Renegade](https://sketchfab.com/3d-models/2021-jeep-renegade-9cc773cb7f6e4f10893ea460aa11654b) | [1,8 MB](models/jeep-renegade.glb) |
| Mitsubishi L200 | David_Holiday | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Mitsubishi L200](https://sketchfab.com/3d-models/mitsubishi-l200-372e50454f3246239a5a1551f839f862) | [0,1 MB](models/mitsubishi-l200.glb) |
| Nissan Frontier | David_Holiday | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Nissan Frontier/Navara](https://sketchfab.com/3d-models/nissan-frontiernavara-144b72c190b54463a29e0fe0075824fa) | [0,6 MB](models/nissan-frontier.glb) |
| Nissan Versa | Velrifea | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [[FREE] Nissan Versa 1.8 SL 2010](https://sketchfab.com/3d-models/free-nissan-versa-18-sl-2010-3745e5e9b3ef4bacb1a9476b5f15c2c6) | [0,3 MB](models/nissan-versa.glb) |
| Peugeot 206 | Alvier | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Peugeot 206](https://sketchfab.com/3d-models/peugeot-206-dc25a117378545e7a804c8594aa86938) | [0,6 MB](models/peugeot-206.glb) |
| Peugeot 208 | muha692 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [peugeot 208 low poly](https://sketchfab.com/3d-models/peugeot-208-low-poly-1acd0a4c70ea47888040f0c2cda3f408) | [0,2 MB](models/peugeot-208.glb) |
| Renault Duster | razor24 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2011 Dacia (Renault) Duster](https://sketchfab.com/3d-models/2011-dacia-renault-duster-30bc2e09de66426bb67be72c95fa2476) | [0,2 MB](models/renault-duster.glb) |
| Renault Kwid | rmihir560 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [RENAULT KWID](https://sketchfab.com/3d-models/renault-kwid-e063dedda830453483bb92288acd9033) | [0,1 MB](models/renault-kwid.glb) |
| Renault Logan | Denis Petrushin | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Renault Logan 2004](https://sketchfab.com/3d-models/renault-logan-2004-e4f9463f6e004b90bb977d12f6375b9c) | [2,0 MB](models/renault-logan.glb) |
| VW Amarok | 007 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2017_volkswagen_amarok_v6](https://sketchfab.com/3d-models/2017-volkswagen-amarok-v6-aaad6346e4ef4c8e84102045018053c1) | [1,5 MB](models/vw-amarok.glb) |
| VW Fox | tonielpro520 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2004 Volkswagen Fox](https://sketchfab.com/3d-models/2004-volkswagen-fox-2673fe0f4af14326abbdb5b8d704b4e7) | [1,3 MB](models/vw-fox.glb) |
| VW Fusca | aleksey.matveenko | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [1963 Volkswagen Beetle](https://sketchfab.com/3d-models/1963-volkswagen-beetle-f03e5ba5e81b4562958645fe27565f3a) | [0,5 MB](models/vw-fusca.glb) |
| VW Gol G4 | Nickzin.X7 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2008 Volkswagen Gol G4 Trend](https://sketchfab.com/3d-models/2008-volkswagen-gol-g4-trend-cc47a6a1c2da485bba7c061ab0d5a5c7) | [0,7 MB](models/vw-gol-g4.glb) |
| VW Kombi | Scuderia Morello | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [VW Kombi 1969 LowPoly](https://sketchfab.com/3d-models/vw-kombi-1969-lowpoly-f6a7b54ec6d24d8e95992f68be6c930c) | [0,1 MB](models/vw-kombi.glb) |
| VW Polo | BHP3D | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2016 Volkswagen Polo](https://sketchfab.com/3d-models/2016-volkswagen-polo-bab77902c638427bb85e68b6762a481f) | [2,0 MB](models/vw-polo.glb) |
| VW Saveiro | Mona x Supercars | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Volkswagen Saveiro](https://sketchfab.com/3d-models/volkswagen-saveiro-2830cd9a0fab4d7db1102ca5b3d96580) | [4,7 MB](models/vw-saveiro.glb) |
| VW T-Cross | 007 | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [2021_volkswagen_t-cross_280_tsi](https://sketchfab.com/3d-models/2021-volkswagen-t-cross-280-tsi-e41ebac851714c9bb8fa657c993c1256) | [1,6 MB](models/vw-t-cross.glb) |
| VW up! | esprit3d.website | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [VolksWagen UP!](https://sketchfab.com/3d-models/volkswagen-up-65d0be2f60fe49e6bb7a016efc8e5cb3) | [0,5 MB](models/vw-up.glb) |
| VW Voyage | lael.eugenio | [CC Attribution](http://creativecommons.org/licenses/by/4.0/) | [Voyage GL 1.8](https://sketchfab.com/3d-models/voyage-gl-18-d5527fb1aff24ba0bc785370ffb14fba) | [1,1 MB](models/vw-voyage.glb) |

## Adicionar um carro
1. Só use modelos com licença CC BY, CC BY-SA ou CC0 (nada de NonCommercial, NoDerivatives ou "Standard").
2. Comprimir: `npx @gltf-transform/cli optimize original.glb models/<id>.glb --compress draco`.
3. Acrescentar a entrada em `catalog.json` com `sizeBytes`, `sha256` e os créditos.
   `bodyType`: 0 hatch, 1 sedã, 2 SUV/van, 3 picape.

# Changelog

## [2.2.0](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v2.1.2...v2.2.0) (2026-12-31)


### Features

* open Tempo Planner and show what shed appliances still draw ([#11](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/11)) ([b7e0e38](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/b7e0e38a731eada8794f0ba6203581e0584b152a))

## [2.1.2](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v2.1.1...v2.1.2) (2026-12-20)


### Bug Fixes

* do not call the car unplugged when its plug is unknown ([#9](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/9)) ([ea0d712](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/ea0d712b062d6b716d71715fe0442d152df94a52))

## [2.1.1](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v2.1.0...v2.1.1) (2026-12-20)


### Bug Fixes

* read every grid source, show the running tariff's price, no negative powers ([#7](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/7)) ([be74baf](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/be74baf86ac2ff355733d736ca2ce1d059208102))

## [2.1.0](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v2.0.0...v2.1.0) (2026-12-17)


### Features

* set layout, solar peak, carbon sensors, pictures and car name in the visual editor ([#5](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/5)) ([5dbb6a7](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/5dbb6a7e7e8a0d80289b6af0e8806bd86f1ed6a9))

## [2.0.0](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v1.0.0...v2.0.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* dashboards need type: custom:tempo-planner-card.

### Code Refactoring

* drop the lifelike prefix ([#3](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/3)) ([daaf4f0](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/daaf4f071931619e4dba5fd70f712c6a2d655b47)), refs [#2](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/2)

## [1.0.0](https://github.com/Aarklendoia/ha-tempo-planner-card/compare/v0.16.1...v1.0.0) (2026-12-17)


### Features

* a slightly bigger grid circle (Aarklendoia/ha-lifelike-cards[#68](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/68)) ([12b98d1](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/12b98d16a52e048fdf1b89d21e34a93fc3d35697))
* add Roborock card with 2D and 3D map ([82c594a](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/82c594ae6b12a31641f00b493c19b98712b296ad))
* add the energy card (Aarklendoia/ha-lifelike-cards[#20](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/20)) ([b6148b8](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/b6148b856b948900dc8dfc365ef4d112f128addf))
* card programs, saved as Home Assistant scripts (Aarklendoia/ha-lifelike-cards[#8](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/8)) ([c3d76fe](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/c3d76fefe1f7a1aff8df3ec2ff38136eb315c6c5))
* draw each source's power where it really goes (Aarklendoia/ha-lifelike-cards[#26](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/26)) ([78b7749](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/78b7749aeacdd934ba0b7f9c4f8369f9e73fe4a5))
* give each consumer an icon for its kind of device (Aarklendoia/ha-lifelike-cards[#38](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/38)) ([8df7af1](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/8df7af1f2b04b1dabd381d0872430f48fcd740e7))
* join water and gas to the house in the main diagram (Aarklendoia/ha-lifelike-cards[#41](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/41)) ([74559b1](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/74559b1cb13827d90f8d14412174022b9503fa5e))
* keep idle energy lines in their colour, faded (Aarklendoia/ha-lifelike-cards[#58](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/58)) ([05b3349](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/05b33496b243caa3f6ede46dafb1ca94754f9505))
* legend for the grid's carbon ring (Aarklendoia/ha-lifelike-cards[#66](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/66)) ([7bebc8a](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/7bebc8a426f685fd21a5ba5a9b56328f01e6a831))
* manage the robot's maps from the card (Aarklendoia/ha-lifelike-cards[#12](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/12)) ([4ab9899](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/4ab98998f8e3afd86383268115a479328cb2f9e2))
* put today's totals in the circles (Aarklendoia/ha-lifelike-cards[#49](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/49)) ([e824d9d](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/e824d9dd049e0dc63c47a989eeed792132a9b2bf))
* remember the 2D/3D view and switch every card of the robot at once (Aarklendoia/ha-lifelike-cards[#10](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/10)) ([1188f45](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1188f45a4a05c21c8689e6270060e9d96fc83cf6))
* set the do-not-disturb hours from the card (Aarklendoia/ha-lifelike-cards[#6](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/6)) ([1d90ac0](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1d90ac06a8b87f7fb38fc608d55a87227e7a58db))
* show both directions in the grid and battery circles (Aarklendoia/ha-lifelike-cards[#52](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/52)) ([16499fa](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/16499faea72296562c72e397212c9cb13d62284b))
* show the grid's low-carbon share (Aarklendoia/ha-lifelike-cards[#43](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/43)) ([1ad5d91](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1ad5d91f090e8310aa45d23d5dca60aaee38593b))
* show the solar peak share and centre the energy drawing (Aarklendoia/ha-lifelike-cards[#60](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/60)) ([2854071](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/2854071b7e2b4e2060bf2305d790da7b3b5c823c))
* show today's energy totals (Aarklendoia/ha-lifelike-cards[#46](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/46)) ([93426f7](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/93426f7d4851bed593399a229081d37afd5893c6))
* show water and gas next to the electricity (Aarklendoia/ha-lifelike-cards[#35](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/35)) ([d7178cb](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/d7178cbd38232d44d9d9bd132a288e5f9f50431e))
* Tempo Planner Card, split out of ha-lifelike-cards ([ceef48b](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/ceef48b375ab55010006160b465ef81e9e7a6fa2))
* turn the energy card vertical on narrow screens (Aarklendoia/ha-lifelike-cards[#55](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/55)) ([d6537c3](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/d6537c3084c50a081cb93f8dee4bba6fc9166326))


### Bug Fixes

* curve the flows inward and pace dots by each flow's share (Aarklendoia/ha-lifelike-cards[#29](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/29)) ([85ea82e](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/85ea82e6ab92ad14d9fa9da983387231553bb340))
* move the grid icon away from the carbon ring (Aarklendoia/ha-lifelike-cards[#71](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/71)) ([6f3ef79](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/6f3ef790cffbb479a4127f8ba6e3fc3ae2c10b09))
* one scroll bar in the energy side panel, no battery text (Aarklendoia/ha-lifelike-cards[#63](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/63)) ([1317ed9](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1317ed9ca96b9543358a778ad72e636597cc1465))
* rename maps with names in UTF-8 bytes and drop the old map images (Aarklendoia/ha-lifelike-cards[#15](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/15)) ([1b82234](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1b82234d30f4117c4e30bd6454985ede98ab0e11))
* show the price and range unit once (Aarklendoia/ha-lifelike-cards[#23](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/23)) ([1debcc6](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/1debcc67eeee208768a1a5f6f555107e092fd78f))
* slow the dots and narrow their speed range (Aarklendoia/ha-lifelike-cards[#32](https://github.com/Aarklendoia/ha-tempo-planner-card/issues/32)) ([6dc7dd1](https://github.com/Aarklendoia/ha-tempo-planner-card/commit/6dc7dd1ace833181d90b80272b9347c3f8c45fff))

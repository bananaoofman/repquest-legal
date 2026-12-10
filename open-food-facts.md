---
layout: default
title: "Open Food Facts data"
permalink: /open-food-facts/
---

# Open Food Facts data in RepQuest

_Last updated 10 December 2026_

RepQuest's food diary shows packaged foods from [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products made by its community.

Contains data from Open Food Facts, available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Its individual contents are available under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). Open Food Facts does not endorse RepQuest.

## The shared copy

So that each product is asked of Open Food Facts once, not once for every player, RepQuest's server keeps a copy of the packaged foods its players look up. That copy is a database based on Open Food Facts' database. It is available under the ODbL 1.0, and its contents under the DbCL 1.0. Write to [mujarstudios@gmail.com](mailto:mujarstudios@gmail.com) for a copy of it, in a machine-readable form, free of charge.

How it is made:

- A product is added only after a player looked up its barcode and the copy did not have it. Our server then reads it from Open Food Facts' API (`/api/v3/product/<barcode>`), at most 15 products a minute.
- Only these fields are kept: `code`, `product_name`, `product_name_en`, `generic_name`, `brands`, `quantity`, `product_quantity`, `product_quantity_unit`, `serving_size`, `serving_quantity`, `serving_quantity_unit`, `nutrition_data_per`, and in `nutriments`, `energy-kcal`, `energy-kj`, `energy`, `proteins`, `carbohydrates`, `fat`, `fiber`, `sugars`, `sodium` and `salt`, each per 100 g (`_100g`) and per serving (`_serving`).
- A text is cut to 200 characters, and characters a database cannot store are taken out. A number is kept only if it is finite and at most 30 characters long. A nutrient that was given but cannot be read as a number is kept as `?`, and a blank one as not given.
- A product whose kept fields would take more than 4,096 bytes loses fields until it fits, the least used first, in this order: `generic_name`, `product_name_en`, `quantity`, `nutrition_data_per`, `serving_quantity_unit`, `product_quantity_unit`, `serving_size`, `brands`, `product_quantity`, `serving_quantity`. The code, the name and the nutrients are never dropped.
- A product Open Food Facts does not have is kept as missing, and asked for again after a day. A product it has is read again after 90 days if a player looks it up.
- A product no player has looked up in 180 days is deleted, and no more than the newest 50,000 products are kept.
- Nothing in the copy says who looked a product up.

When you add a packaged food to your diary, the app keeps its name and its nutrition for the amount you ate, in your own diary, as the [privacy policy](../privacy/) says.

Questions: [mujarstudios@gmail.com](mailto:mujarstudios@gmail.com)

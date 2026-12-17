# Threecommerce_NextGenImages: AVIF and WebP images for Magento 2 / Mage-OS

Serve **AVIF** and **WebP** images on Magento 2 and Mage-OS without touching templates or URLs. Next to every JPG/PNG the module writes `<file>.jpg.avif` and `<file>.jpg.webp`; the web server returns them instead of the original to the browsers that accept them (`Accept` header): AVIF first, then WebP, otherwise the original JPG/PNG. It works for product photos, category images, CMS content and theme images, with any theme (Luma, Breeze, Hyvä).

![AVIF and WebP files next to the JPG/PNG originals, with their weight](images/nextgen-images-files.png)

It fixes the Lighthouse / PageSpeed audit *Serve images in next-gen formats* for the images served by the store.

**Compatibility:** Magento Open Source / Adobe Commerce 2.4.4 – 2.4.9 · Mage-OS 1.x / 3.x / 4.x · PHP 8.1 – 8.5 · Apache or nginx
**License:** free · **Current version:** see [Releases](../../releases)

## Features

- **Same URLs**: the HTML keeps pointing to `.jpg` / `.png`; the server answers with the lighter format and `Vary: Accept`, so caches and CDNs keep the variants apart.
- **Cron every 15 minutes**, 300 images per run, on the `pub/media` folders that matter on the storefront: product image cache, categories, WYSIWYG content, Mageplaza blog thumbnails, Threecommerce Slider images. Images already converted are skipped; if the original changes, they are regenerated.
- **Command** `bin/magento threecommerce:nextgen-images:generate [--static [--theme=Vendor/theme ...]] [--limit=N] [--avif-speed=0-10]`: the whole catalog at once on the first run, or the theme images in `pub/static` with `--static` (run it in the deploy, after static content deploy); `--theme` limits it to the themes you use, and with `--static` AVIF is encoded at speed 8 (about 3x faster). Images under 2 KB (icons, sprites) are skipped.
- **Only when it pays off**: a format is kept only if it is smaller than the original (AVIF also smaller than WebP). Otherwise an empty marker file stops the module from trying again.
- Quality WebP 80, AVIF 50 (similar look to WebP 80 at 30–40% less weight). Without AVIF support in GD it writes WebP only.
- More `pub/media` folders can be added from a project `di.xml`.
- Ready-made rules for **Apache** (`.htaccess`) and **nginx** in the module README.

![The console command converts the catalog and the theme images; a cron keeps new images converted](images/nextgen-images-command.png)

![Same URLs, lighter format: AVIF first, then WebP, then the original](images/nextgen-images-browsers.png)

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4+ or Mage-OS
- PHP 8.1 or newer with GD (WebP always; AVIF when GD is built with libavif)
- Apache with `mod_rewrite` and `mod_headers`, or nginx
- Package: `threecommerce/m2-base`

## Installation

The module is free and distributed through our Composer repository at `repo.threecommerce.it`. Request the credentials from the [product page](https://www.threecommerce.it/immagini-webp-avif-magento-2?utm_source=github&utm_medium=readme&utm_campaign=magento2-nextgen-images), then:

```bash
composer config repositories.threecommerce composer https://repo.threecommerce.it
composer require threecommerce/m2-nextgen-images
bin/magento module:enable Threecommerce_NextGenImages
bin/magento setup:upgrade
bin/magento threecommerce:nextgen-images:generate
bin/magento cache:flush
```

Then add the web server rules from the user guide: without them the files are created but nobody serves them.

## Documentation and support

- Product page and user guide (PDF): [threecommerce.it/immagini-webp-avif-magento-2](https://www.threecommerce.it/immagini-webp-avif-magento-2?utm_source=github&utm_medium=readme&utm_campaign=magento2-nextgen-images)
- [Changelog](CHANGELOG.md) (in Italian)
- Support and custom development: [threecommerce.it/contatti](https://www.threecommerce.it/contatti?utm_source=github&utm_medium=readme&utm_campaign=magento2-nextgen-images)

---

*This repository is the public showcase of the module. The source code is kept in a private repository.*

# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [1.1.0] - 2026-11-30

### Added
- Cartella `slider/images` di `threecommerce/m2-slider` tra quelle convertite dal cron: dalla 1.5.0 lo slider non
  genera più i suoi WebP e lascia WebP e AVIF a questo modulo.

### Changed
- README: il comando sull'intero catalogo in produzione va lanciato con `nice -n 19 ionice -c3`.

## [1.0.2] - 2026-11-30

### Fixed
- Niente più soppressione degli errori con `@` (Magento Coding Standard, controllo dell'Adobe Marketplace): i warning
  di GD sulle immagini rovinate sono gestiti a parte, marcatori e file temporanei con controlli espliciti.

## [1.0.1] - 2026-11-30

### Changed
- Dipendenza da `threecommerce/m2-base` (elenco dei moduli Threecommerce nell'admin), come gli altri moduli.
- Licenza nel pacchetto, requisiti fino a PHP 8.5.

## [1.0.0] - 2026-11-30

### Added
- Prima versione come modulo installabile con composer (`threecommerce/m2-nextgen-images`).
- Accanto a ogni JPG/PNG crea `<file>.<ext>.webp` (qualità 80) e `<file>.<ext>.avif` (qualità 50, solo se GD ha
  `imageavif`). Un formato si tiene solo se pesa meno dell'originale (l'AVIF anche meno del WebP); altrimenti un
  marcatore `.nowebp` / `.noavif` evita di riprovarci a ogni giro.
- Cron ogni 15 minuti, 300 immagini per giro, sulle cartelle di `pub/media` configurate in `etc/di.xml`
  (`catalog/product/cache`, `catalog/category`, `wysiwyg`, `mageplaza/blog/post/resize`).
- Comando `bin/magento threecommerce:nextgen-images:generate [--static] [--limit=N]`: con `--static` lavora sugli
  statici di `pub/static/frontend`, da lanciare nel deploy dopo lo static content deploy.
- README con la configurazione per Apache (`.htaccess`) e nginx.

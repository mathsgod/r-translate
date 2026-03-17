# r-translate

A simple PHP library that uses Google Translate to translate text between languages.

## Requirements

- PHP 7.0+
- Composer

## Installation

```bash
composer require mathsgod/r-translate
```

## Usage

```php
require_once __DIR__ . "/vendor/autoload.php";

use R\Translate;

$t = new Translate();

// Translate from auto-detected language to English
$result = $t->translate("你好", "auto", "en");
echo $result; // Hello

// Translate from Traditional Chinese to English
$result = $t->translate("數據中心選擇", "zh-TW", "en");
echo $result;
```

### `translate($text, $from, $to)`

Translates the given text.

| Parameter | Type   | Description                                      |
|-----------|--------|--------------------------------------------------|
| `$text`   | string | The text to translate                            |
| `$from`   | string | Source language code (e.g. `"zh-TW"`, `"auto"`) |
| `$to`     | string | Target language code (e.g. `"en"`, `"ja"`)       |

Returns the translated string.

**Supported language codes:** Use standard BCP 47 language tags such as `en`, `zh-TW`, `zh-CN`, `ja`, `ko`, `fr`, `de`, `es`, etc. Use `"auto"` to let Google detect the source language automatically.

## Running Tests

```bash
vendor/bin/phpunit
```

## Author

Raymond Chong &lt;mathsgod@yahoo.com&gt;

## License

MIT


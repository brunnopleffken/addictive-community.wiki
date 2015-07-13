Feel free to translate Addictive Community to your language!

First of all... All language packs must use the **language_COUNTRY** format as ID, such as `en_US` for American English, `de_DE` for German, `pt_PT` for Portuguese and `pt_BR` for Brazilian Portuguese (an extensive list of locale codes can be seen [here](http://demo.icu-project.org/icu-bin/locexp?d_=en)). When naming languages use **Language (Country/Dialect)**, e.g.: *Portuguese (Brazil)*, not *Brazilian Portuguese*.

Inside the language directory (`/languages/[code]`), you'll find a JSON file named `_language.json`. It contains the basic information to install and use your language pack. It must comply the following structure:

```json
{
	"name": "English (US)",
	"directory": "en_US",
	"author_name": "Addictive Community",
	"author_email": "me@email.com.br"
}
```

Please, keep the structure of the dictionary:

```php
# Do
$t["C_MODERATORS"] = "Moderators";
$t["C_PROTECTED_ROOM"] = "Protected Room";
$t["C_REDIRECT_TO"] = "Redirect to";
```

**Do not** use `array()` language construct:

```php
# Don't
$t = array(
  "C_MODERATORS" => "Moderators",
  "C_PROTECTED_ROOM" => "Protected Room",
  "C_REDIRECT_TO" => "Redirect to"
);
```

And that's all, folks! :)
For example BETWEEN Operator.

It looks like this:

`...where field between ? and ?...`

```php
namespace core;

class SuQLBetweenParam extends SuQLParam
{
  public function getPlaceholder()
  {
      return implode(' and ', $this->getPlaceholderList());
  }

  public function getPlaceholderList()
  {
      $placeholder = parent::getPlaceholderList()[0];
      return [
          ':ph_' . md5($placeholder . '0'),
          ':ph_' . md5($placeholder . '1')
      ];
  }
}
```
```php
//...
public static function mod_between($ofield, $params, $isFilter = false) {
  self::default_where_handler('between', new SuQLBetweenParam($ofield, $params), $isFilter);
}
//...
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Compatibility-with-other-frameworks)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-your-own-placeholders)
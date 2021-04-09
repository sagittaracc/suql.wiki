This is what the real live example looks like:
```php
Files::find()
    ->raw("'project' as filter")
    ->field(['type' => 'version'], ['distrib'])
    ->field(['type' => 'caption'], ['distrib_caption'])
    ->field(['id' => 'cnt'], ['group', 'count'])
  ->join(UniqueStatistic::class)
  ->getRawSql();
```
Now you might wonder what it's doing. Well, it's just unique statistic of downloaded files. The pure sql of it would be like this:
```sql
SELECT
  'project' AS filter,
  files.type AS version,
  CASE
    WHEN files.type = 'stable_distrib' THEN 'Стабильный дистрибутив'
    WHEN files.type = 'beta_distrib' THEN 'Бета дистрибутив'
    ELSE ''
  END AS caption,
  COUNT(files.id) AS cnt
FROM files
JOIN (
  SELECT DISTINCT s.fileId, s.user_id
  FROM `statistic` s
  WHERE s.user_id IS NOT NULL
) unique_statistic ON files.id = unique_statistic.fileId
WHERE files.type <> 'document'
GROUP BY files.id
```
It's a bit more of a lot, isn't it? :)

Let's see how it's done.

We have to define two models: ```Files``` and ```Statistic```. Those are our tables in database.
```php
class Files extends \SuQL
{
  protected function modifierList()
  {
    return array_merge(
      parent::modifierList(),
      [
        'SQLFileTypeModifier'
      ]
    );
  }

  public function table()
  {
    return 'files';
  }

  public function relations()
  {
    return [
      Statistic::class => ['id' => 'fileId'],
      UniqueStatistic::class => ['id' => 'fileId'],
    ];
  }
}
```
```php
class Statistic extends \SuQL
{
  public function table()
  {
    return 'statistic';
  }
}
```
Now to be ready to continue we have to define ```UniqueStatistic``` view just like this:
```php
class UniqueStatistic extends \SuQL
{
  public function view()
  {
    return Statistic::find()->distinct()
                              ->field('fileId')
                              ->field('user_id');
  }
}
```
And before we use SuQL syntax one last thing to to is define modifiers we are going to use:
```php
class SQLFileTypeModifier
{
  /**
   * Since we download not only dists but also documents we filter all the downloads from documents
   * This is what this modifier does
   */
  public static function mod_distrib($ofield, $params)
  {
    $ofield->getOSelect()->addWhere("{$ofield->getField()} <> 'document'");
  }

  /**
   * This modifier just does sql case when job
   */
  public static function mod_distrib_caption($ofield, $params) {
    SQLCaseModifier::mod_case([
      "$ = 'stable_distrib'" => 'Стабильный дистрибутив',
      "$ = 'beta_distrib'"   => 'Бета дистрибутив',
      'default' => '',
    ], $ofield, $params);
  }
}
```
Now we get everything from ```Files``` just like this
```php
Files::find();
```
Filter by file's type modifier we've just made to have distrib only
```php
Files::find()
    ->field(['type' => 'version'], ['distrib']);
```
To be nice looking we add the caption for each type by using the extension of the case modifier we've just created
```php
Files::find()
    ->field(['type' => 'version'], ['distrib'])
    ->field(['type' => 'caption'], ['distrib_caption']);
```
Now join this list of files with the view of unique statistic like this:
```php
Files::find()
    ->field(['type' => 'version'], ['distrib'])
    ->field(['type' => 'caption'], ['distrib_caption']);
  ->join(UniqueStatistic::class);
```
Now to get the actual numbers of downloaded files we have to group by the file's id field and calc the count by using the build-in modifiers ```group``` and ```count``` like this:
```php
Files::find()
    ->raw("'project' as filter")
    ->field(['type' => 'version'], ['distrib'])
    ->field(['type' => 'caption'], ['distrib_caption'])
    ->field(['id' => 'cnt'], ['group', 'count'])
  ->join(UniqueStatistic::class)
  ->getRawSql();
```
And that's how it's done!
SuQL can work by itself, but just in case you are also using some others frameworks it is possible make them work together.

### Yii2
This is how you do it with Yii2. We have the ```Users``` table. We need to print the Yii2 DataGrid with the data and filter it by phone. The problem is a phone can be stored in many different ways, so we need to strip the phone number from trash symbols. For that we create a view called ```SuQLUsersView```.
1. Create ```Users``` model
```php
namespace backend\components;

class Users extends \SuQL
{
  public function table()
  {
    return 'users';
  }
}
```
2. Create ```SuQLUsersView```
```php
namespace backend\components;

class UsersView extends \SuQL
{
  protected function modifierList()
  {
    return array_merge(
      parent::modifierList(),
      [
        SQLStringModifier::class,
        SQLPhoneModifier::class,
      ]
    );
  }

  public function view()
  {
    return Users::find()
             ->field('*')
             ->field(['Phone' => 'Pure_Phone'], ['strip_double_spaces', 'clean_phone']);
  }
}
```
3. Create modifiers to clean the phone from trash simbols and strip double spaces
```php
namespace backend\components;

class SQLPhoneModifier
{
  public static function mod_clean_phone($ofield)
  {
    $ofield->setField("replace(replace(replace(replace({$ofield->getField()}, '(', ''), ')', ''), '-', ''), '  ', ' ')");
    $ofield->delModifier('clean_phone');
  }
}
```
```php
namespace backend\components;

class SQLStringModifier
{
  public static function mod_strip_double_spaces($ofield)
  {
    $ofield->setField("replace(replace(replace({$ofield->getField()}, ' ', '<>'), '><', ''), '<>', '')");
    $ofield->delModifier('strip_double_spaces');
  }
}
```
4. This is Yii2 action code 
```php
public function actionUsers()
{
  $searchModel = new UsersSearch();
  $dataProvider = $searchModel->search(Yii::$app->request->queryParams);

  return $this->render('users', [
    'dataProvider' => $dataProvider,
    'searchModel' => $searchModel,
  ]);
}
```
5. In the ```UsersSearch``` we are going to use the ```SuQLUsersView``` we have just created
```php
public function search($params)
{
  $query = SuQLUsersView::find();

  $this->load($params);

  if (!$this->validate()) {
    return [];
  }

  if ($this->Phone)
    $query->field(['Pure_Phone' => 'Pure_Phone'], [
      'where' => ['$ like :Pure_Phone'],
    ], false);

  return new ArrayDataProvider([
    'allModels' => \Yii::$app->db->createCommand($query->getRawSql())
                                 ->bindValue(':Pure_Phone', "%$this->Phone%")
                                 ->queryAll(),
    'sort' => [],
    'pagination' => [
      'pageSize' => 5,
    ]
  ]);
}
```
6. In the view
```php
GridView::widget([
  'dataProvider' => $dataProvider,
  'filterModel' => $searchModel,
  'columns' => [
    'Address',
    'Phone',
    'Email',
    'Balance'
  ],
]);
```
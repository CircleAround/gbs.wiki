ActiveRecordのような感じでモデルを扱えます。
scaffoldされたコードを見ると下記に近い記述でしたので、
基本こっちのやり方に従ったほうがよいのかなという印象を受けました。
参考はこちら
http://book.cakephp.org/3.0/en/orm/saving-data.html
http://book.cakephp.org/3.0/en/orm/deleting-data.html

'id' => 1 のuserエンティティを取得
```
use Cake\ORM\TableRegistry;
$user = TableRegistry::get('Users')->get(1);
debug($user);
```

新しいuserエンティティを保存する
```
use Cake\ORM\TableRegistry;
$usersTable = TableRegistry::get('Users');
$user = $usersTable->newEntity();
$user->name = 'name2';
$user->uid = 'uid2';
$user->nickname = 'nickname2';
$user->avator = 'avator2';
$user->token = 'token2';
$usersTable->save($user);
debug($user->id); // auto_incrementされています
```
`save()`は直感的だと思いますし、保存直後のエンティティを操作できます。

連想配列を渡すこともできそうです。
```
use Cake\ORM\TableRegistry;
$usersTable = TableRegistry::get('Users');

// newEntity()メソッドにデータをセット
$data = [
    'name' => 'name2',
    'uid' => 'uid2',
    'nickname' => 'nickname2',
    'avator' => 'avator2',
    'access_token' => 'token2',
    'created_at' => new \DateTime() // created_atが必須
];
$user = $usersTable->newEntity($data);
$usersTable->save($user);
debug($user->id);

// set()メソッドにデータをセット
$user = $usersTable->newEntity();
$data = [
    'name' => 'name2',
    'uid' => 'uid2',
    'nickname' => 'nickname2',
    'avator' => 'avator2',
    'access_token' => 'token2'
];
$user->set($data); // created_atを自動でセット
$usersTable->save($user);
debug($user->id);
```
フォームから受け取ったPOSTデータを保存する処理などが簡単に書けそうな予感がします。

updateやdeleteも直感的にいけそうです。
```
use Cake\ORM\TableRegistry;
$usersTable = TableRegistry::get('Users');

// updateする場合
$user = $usersTable->get(2);
$user->nickname = 'new_nickname';
$usersTable->save($user);
debug($user->nickname);

// deleteする場合
$user = $usersTable->get(2);
$result = $usersTable->delete($user);
debug($result); // => true
```
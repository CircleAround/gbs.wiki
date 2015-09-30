ユーザー登録で少しDBに触ったので、CRUDの超ベーシックなところですが、備忘録も兼ねて共有できればと思い記します。
ドキュメントはこちらです。
http://book.cakephp.org/3.0/en/orm/query-builder.html

`/src/Controller/ThreadsController.php` 内で使うと想定します。

## select用のクエリーを発行したい

まずはQueryオブジェクトなるものを準備します。
```
// namespace指定
use Cake\ORM\TableRegistry;

// こうすればQueryオブジェクトが作られる
$users_table = TableRegistry::get('Users');
$query = $users_table->find(); // ここが起点になって、メソッドチェーンできるもよう

// 実際的にはこうすればよいかと思います。
$query = TableRegistry::get('Users')->find();
```
コントローラーとコールしたいモデルが一致していればこう書けます。
```
$query = $this->Threads->find();
```

ユーザーを１件取得します。
```
$user = $query->where(['id' => 1]) // 連想配列で渡します
              ->first();
```

登録が新しいものから全てのユーザーを取得します。
```
$users = $query->order(['id' => 'DESC'])
               ->all();
```

`all()`に代えて`toArray()`でもOK
```
$users = $query->order(['id' => 'DESC'])
               ->toArray();
```

`all()`と`toArray()`の違いは、
`all()`は、Iteratorを実装したResutSetクラスを返すことのようですが、
ドキュメントには下記のように書いてありました。

> Often, there is no need to call all(), you can simply iterate the Query object to get its results.

foreachすればよいようです。
```
foreach ($query as $user) {
    debug($user->name);
}
```

クエリーは、`first()`か`all()`か`toArray()`のいずれかがコールされるまで発行されません。
すなわち、条件句をいくつもチェーンできることを意味します。
railsと一緒ですね。

## insert/update/delete
`find()`に代えて`query()`を使用します。

insert
```
$query = TableRegistry::get('Users')->query();
$query->insert(['name', 'uid'])
      ->values(['name' => 'my_name', 'uid' => '12345678'])
      ->execute();
```

update
```
$query = TableRegistry::get('Users')->query();
$query->update()
      ->set(['name' => 'new_my_name'])
      ->where(['id' => 1])
      ->execute();
```

delete
```
$query = TableRegistry::get('Users')->query();
$query->delete()
      ->where(['id' => 1])
      ->execute();
```

`execute()`がコールされた時点で、SQLが発行されます。
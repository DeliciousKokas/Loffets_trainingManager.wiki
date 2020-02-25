### テスト実施前に、eventページのリファクタリングを実施

以下のコードで新しいworkoutを作成し、空のデータを読み込みエラー発生。

`@new_workout = @record.workout.new`

## 方法1
空のデータを作成する前に、@workoutsを取得する。
前はこれでもよかったけど、renderにして共通化する時の効率が非常に悪い。

## 方法2
インスタンスではなく、シンボルで渡す

`<%= form_for(:workout, url:events_path) do |f| %>`

recordの情報を引き継がないため、hidden_fieldのvalueを指定する
`<%= f.hidden_field :record_id, value: @record.id %>`
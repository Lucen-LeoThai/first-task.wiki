Welcome to the first-task wiki!

Our company does a Japanese project. 
Please proceed with the task by translating the Japanese instructing the following operation with a translator.

### 1.作業を始めるときにLINEで「start task」を送ってください。

### 2.メールアドレスを作成
`leothai.<your name>@gmail.com`

### 3.Githubアカウント作成
１番で作成したGmailを使って、Githubでアカウントを作成してください。

### 4.新規レポジトリー作成(Create a new repository)
* Repository name: `first-task`
* public or private: `public`

|![Create a new repository](https://github.com/Lucen-LeoThai/first-task/blob/main/wiki/firstTask.png)|
|----------------------------------------------------------------------------------------------------|

### 5.Local PCにDockerを設置して、サンプルAPIを作成
以下の２つの中で、１つを選んで作成してください。
２つを全部作成しても大丈夫です。
現在LeoThaiでは１番の「Rails+GraphQL」のプロジェクトをやっています。
1. `Docker, Ruby on rails, PostgreSQL, GraphQL, Altair` <br>⇒ [sample site1](https://jigarius.com/blog/ruby-on-rails-with-docker-compose)、[sample site2](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/rails)、[sample site3](https://alpaca0984.github.io/2017/08/31/nginx-rails-postgres-with-docker-compose)
1. `Docker, PHP Laravel(or Lumen), MySQL, RestAPI, Postman` <br>⇒ [sample site](https://github.com/saada/docker-lumen)
1. `Docker, Node.js(Express), MySQL, RestAPI, Postman` <br>⇒ [sample site](https://www.bezkoder.com/docker-compose-nodejs-mysql)
### 6.簡単なAPI作成
* Master
<pre>
table name: cities
id: 1, 2, 3
name: seoul, tokyo, bankok
</pre>
* User
<pre>
table name: users
id: 1, 2, 3
name: leo, john, lisa
city_id: 1, 2, 3
email: leo@mail.com, john@mail.com, lisa@mail.com
</pre>

### 作業Tool
* vscode

### データの取得
APIに「user_id=1」を渡して、ユーザ情報を取得する
1. `Rails+GraphQL`
<pre>
http://localhost:3100/api/graphql
{
  getUser(id: 1) {
    id
    name
    cityName
    email
  }
}
</pre>
2. `Larabel+RestAPI` or `Node.js+RestAPI`
<pre>
http://localhost:8091/api/getUser/1
{
    "id": 1,
    "name": "leo",
    "cityName": "seoul",
    "Email": "leo@mail.com",
}
</pre>

### 終わったら
* APIから取得したJSONをLINEで送ってください。
* 作業が終わったらGithubにコミットしてください。
* そのGithubのURLをLINEで教えてください。
* 作成したソースを使って同じ作業環境を作る手順をGithubのWikiに分かりやすく説明を作成してください。

### その他
* docker-compose.ymlはインターネット上にあるサンプルを使っても大丈夫です。一番シンプルに作成してください。
* 分からない事があったらLINEで質問してください。その質問は英語または日本語を使ってください。

以上です。
# 前提
.NET Core 3.1以上がインストールしてあること

## Azure Function Core Toolsのインストール
```bash
brew tap azure/functions
brew install azure-functions-core-tools@3
brew link --overwrite azure-functions-core-tools@3
```

上記で`func`コマンドをインストールする。
`func`コマンドを利用してAzure Functionの雛形生成やデプロイができる。

# Azure Functionの雛形作成
```bash
func init[関数プロジェクト名] --dotnet
func new --name [関数名] --template "HTTP trigger" --authlevel "anonymous"
```

上記コマンドでAzure Functionの雛形プロジェクトと関数の雛形を作成できる。

# ローカルでの関数実行
作成した関数プロジェクトの直下（`.csproj`ファイルが存在するディレクトリ）で下記を実行するとローカルで関数が起動する。

```bash
func start
```

ブラウザや`curl`で表示されたURLにリクエストを投げると関数が実行される。

### 参考
https://docs.microsoft.com/ja-jp/azure/azure-functions/create-first-function-cli-csharp?tabs=azure-cli%2Cbrowser
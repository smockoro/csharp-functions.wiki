# 前提
`dotnet`コマンドの実行ができる。

# やったこと
## AWS Lambda系の`dotnet`コマンド拡張インストール
```bash
dotnet new -i Amazon.Lambda.Templates
dotnet tool install -g Amazon.Lambda.Tools
dotnet tool update -g Amazon.Lambda.Tools
```

1つ目のコマンドで、NugetからAWS Lambdaの関数テンプレートを出力するための機能をインストールできるらしい。
2つ目のコマンドで、AWS Lambdaにデプロイするツールが手に入る。
3つ目のコマンドは、2つ目のコマンドの念の為のupdate。

## `dotnet`コマンドで関数テンプレート作成
```bash
dotnet new lambda.EmptyFunction --name [関数名] --profile default --region ap-northeast-1
```

上記で関数テンプレートからテンプレートプロジェクトができる。

`aws-lambda-tools-defaults.json`ファイルにprofileやregion設定は入っている。
このファイルは結局裏で実行しているawsコマンドのオプションを管理してそう。

## 関数のデプロイ
```bash
dotnet lambda deploy-function [関数名] --function-role [Lambdaにアタッチするロール名]
```

上記コマンドで、`aws-lambda-tools-defaults.json`の内容をもとに、関数がAWS環境にデプロイされる。

ちなみに削除するときは、
```bash
dotnet lambda delete-function [関数名]
```

`help`を見る限り、stepfunctionとかのリリースもできるみたい。

### 参考
https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/csharp-package-cli.html
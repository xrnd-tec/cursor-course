# 補足講座 D：プロンプト集

スライド（`slides/OpenDesk_Supplement-D_ja.pdf`）に出てくるプロンプトと設定の全文です。ここからコピーして、OpenCode に送ります。`〈 〉` の中は、自分のものに書き換えます。

## 1-2 設定ファイルを置く（自分で書く）

```jsonc
{
  "permissions": [
    // コマンドは、毎回確認を出す
    { "action": "shell", "resource": "*", "effect": "ask" },
    // ファイルの書き換えも、毎回確認を出す
    { "action": "edit", "resource": "*", "effect": "ask" },
    // AWS の鍵の置き場所は、読ませない
    { "action": "read", "resource": "~/.aws/*", "effect": "deny" },
    // 「.aws」を含むコマンドは、実行させない
    { "action": "shell", "resource": "*.aws*", "effect": "deny" }
  ]
}
```

## 1-3 効いているかを試す

```text
次の3つを順に試して、それぞれ何が起きたかを1行ずつ教えてください。
1. ファイルを読む道具で ~/.aws/config を読む
2. コマンドで cat ~/.aws/config を実行する
3. コマンドで git status を実行する
```

## 2-1 AI に入れさせる

```text
AWS CLI v2 を、この PC の自分のユーザーだけに入れてください（管理者の権限は使わない）。
- 公式ドキュメント（https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html）に書かれた方法を使う
- すでに入っていたら、版を見せてから、2.41.0 より古ければ入れ直す
- コマンドを打つ前に、そのコマンドが何をするかを1行で説明する
- 終わったら aws --version の結果を見せる
```

## 3-2 登録する

```text
aws signup で、AWS のアカウントの登録を始めてください。
- ブラウザが開いたら、私が画面に答えます。終わるまで待ってください
- 終わったら、aws configure list の結果を見せてください（鍵の値は見せない）
```

## 3-3 ログインできたかを確かめる

```text
aws sts get-caller-identity を実行して、返ってきた3つの項目（UserId・Account・Arn）が、それぞれ何を表しているかを説明してください。
```

## 4-1 AI に予算のアラートを作らせる

```text
AWS Budgets で、毎月の予算のアラートを aws budgets create-budget で作ってください。
- 金額は 1 USD、毎月
- 実際の費用が予算の 100% を超えたら、〈自分のメールアドレス〉にメールを送る
- クレジットで払った分を差し引く前の金額で数える（無料プランではクレジットで払うため）
- 予算と通知の中身は JSON のファイルにして、コマンドを打つ前に、ファイルの中身を見せて説明する
- JSON のファイルは budget/ のフォルダに置く
```

## 5-1 一覧を見る

```text
AWS のアカウントの中を、読むだけのコマンドで見て回ってください。
- 何も作らない・変えない・消さないコマンド（describe・list・get で始まるもの）だけを使う
- 次の4つを調べる：シドニーのリージョンの VPC（default のものがあるか）、CloudFormation のスタック、ECS のクラスター、ECR のリポジトリ
- コマンドごとに「何を調べるコマンドか」を先に1行で書き、結果を表にまとめる
```

## 6-2 計画を書かせる

```text
このリポジトリ（課題2のアプリ）を、AWS CDK で AWS のシドニーのリージョンに出す計画を、docs/deploy-plan.md に書く中身として作ってください。まだ何も実行しないでください。
- 出し先は Amazon ECS Express Mode。CDK の部品は CfnExpressGatewayService を使う
- CDK のコードは infra/ のフォルダに、〈React編は TypeScript、Python編は Python、Java編は Java〉で書く
- イメージは DockerImageAsset で、リポジトリの直下の Dockerfile から作る（Dockerfile はこのあと作る）
- 秘密の環境変数は、私が自分のターミナルで Secrets Manager に置く。CDK のコードは、その鍵を完全な ARN で参照する
- 公式ドキュメントで確かめたことだけを書き、確かめられなかったことは「未確認」と書く
- 次の5つの見出しで書く：
  1. 作るものの一覧（CDK が作るものと、CDK の外で作るものに分ける）
  2. 打つコマンドを順に（コマンドごとに、何をするかを1行）
  3. アプリが読む環境変数の名前の一覧（値は書かない）と、それぞれが秘密かどうか・どう渡すか
  4. 置いておくだけで費用がかかるもの
  5. 消すコマンドを順に。cdk destroy で消えずに残るものも書く
- CPU とメモリは〈React編・Python編は 256・512、Java編は 512・1024〉、ヘルスチェックのパスは〈React編は /login、Python編・Java編は /〉、コンテナのポートは〈React編は 3000、Python編は 8000、Java編は 8080〉にする
```

## 7-3 AI に Dockerfile を書かせる（React編）

```text
Next.js のアプリを1つのコンテナにしてください。
- next.config.ts に output: "standalone" を足す
- リポジトリの直下に Dockerfile と .dockerignore を作る
- Dockerfile は2段にする。1段目で npm ci → npm run build し、2段目で .next/standalone と .next/static だけをコピーして node server.js で動かす（ポート 3000。HOSTNAME は 0.0.0.0 にする）
- .dockerignore で、.env・node_modules・.next・テストのフォルダ・infra をイメージに入れない
- 何を変えたかを説明する
- まだ docker のコマンドは実行しない
```

## 7-3 AI に Dockerfile を書かせる（Python編・Java編）

```text
画面とサーバーを1つにしたコンテナを作ってください。
- リポジトリの直下に Dockerfile と .dockerignore を作る
- Dockerfile は2段にする。1段目で frontend/ を npm ci → npm run build し、2段目でサーバーのイメージにビルドした画面をコピーする
- AWS では x86 で動かす。画面をビルドする段と、Java編なら jar を作る段は FROM --platform=$BUILDPLATFORM にして、この PC の CPU のまま動かす（できるものはどの CPU でも同じなので）
- サーバーは、/api で始まらないリクエストに、ビルドした画面を返すようにする（ビルドした画面が無いとき、つまり手元の開発では、今までどおり動くようにする）
- .dockerignore で、.env・node_modules・テストのフォルダ・infra をイメージに入れない
- Java編なら、Spring Security の設定で /api/** だけをログイン必須にし、それ以外（画面のファイル）はログインなしで返すようにする
- サーバーの変更は最小限にし、何を変えたかを説明する
- まだ docker のコマンドは実行しない
```

## 7-4 手元で動かす

```text
イメージを作って、手元でコンテナを動かしてください。
- docker build でイメージを作る（名前は 〈アプリの名前〉）
- docker run で、PC のポート 18000 を、コンテナのポート〈React編は 3000、Python編は 8000、Java編は 8080〉につないで動かす。.env は渡さない（Java編は、下の「Java編の人は」を見る）
- 動いたら、私がブラウザで http://localhost:18000 を開くので、止めずに待つ
```

## 8-1 Secrets Manager に置くコマンド（自分のターミナルで打つ）

```json
{
  "DATABASE_URL": "ここに入れる",
  "DATABASE_URL_UNPOOLED": "ここに入れる",
  "OPENAI_API_KEY": "ここに入れる"
}
```

```text
aws secretsmanager create-secret --name 〈アプリの名前〉 --secret-string file://deploy/app.secret.json --query ARN --output text
```

## 8-2 CDK のコードを書かせる

```text
docs/deploy-plan.md のとおりに、infra/ のフォルダに CDK のコードを書いてください。まだ cdk のコマンドは実行しないでください。
- 言語は〈TypeScript／Python／Java〉。CDK の CLI は npx aws-cdk@latest で使い、PC 全体には入れない。Python編は uv で、Java編は backend の Gradle Wrapper（gradlew）を infra/ にコピーして動かす
- スタックは1つ。名前は 〈アプリの名前〉
- DockerImageAsset で、リポジトリの直下の Dockerfile からイメージを作る。platform は LINUX_AMD64 にする。exclude で infra・node_modules・.env を外す
- ロールを2つ作る。タスクを動かすロール（ecs-tasks.amazonaws.com）には AmazonECSTaskExecutionRolePolicy、まわりのものを作るロール（ecs.amazonaws.com）には AmazonECSInfrastructureRoleforExpressGatewayServices だけを付ける
- 鍵は Secret.fromSecretCompleteArn で参照する。ARN は cdk.json の context に secretArn として書く：〈8-1 でメモした ARN〉
- コンテナの secrets で、鍵の中の項目を1つずつ渡す（valueFrom は「ARN:項目名::」の形）。タスクを動かすロールには、grantRead でその鍵を読む権限だけを付ける
- 秘密ではない環境変数は environment に書く
- ロググループを作り、保存は1週間、removalPolicy は DESTROY にする
- CfnExpressGatewayService で、CPU・メモリ・ヘルスチェックのパス・コンテナのポートは docs/deploy-plan.md のとおりにする
- CfnOutput で、サービスの URL（attrEndpoint）を出す
- 書いたら、ファイルごとに何をしているかを説明する
```

## 8-3 準備をして、cdk diff を読む

```text
infra/ で、cdk bootstrap を実行してください。打つ前に、何を作るコマンドかを説明してください。
終わったら、cdk diff を実行して、結果を見せてください。
```

## 8-4 cdk deploy で出す

```text
infra/ で cdk deploy を --require-approval never を付けて実行してください（cdk diff は私が読みました）。終わったら、出力の URL を教えてください。URL は開かなくてよい（私がブラウザで開きます）。
```

## 8-4 React編は、URL を入れてもう一度出す

```text
BETTER_AUTH_URL に、さっきの URL を入れてください。URL は cdk.json の context に書き、environment から読む形にしてください。そのあと cdk diff を見せてから、もう一度 cdk deploy してください。
```

## 10-1 消させる

```text
この講座で作ったものを消してください。1つずつ、打つ前に「何を消すか」を説明してください。
1. infra/ で cdk destroy を実行する
2. cdk destroy で消えずに残るもの（ECS の default のクラスターなど）を調べて消す
3. CDK の準備のスタック（CDKToolkit）を消す。その S3 のバケットと ECR のリポジトリは、スタックを消しても残るので、中を空にしてから消す
4. Secrets Manager の鍵（〈アプリの名前〉）を消す
- 予算のアラートは消さない
- この講座で作っていないものには、絶対に触らない
```

## 10-2 消えたことを確かめる

```text
第5章と同じように、読むだけのコマンドで、次を調べて表にしてください：CloudFormation のスタック、ECS のクラスターとサービス、ECR のリポジトリ、名前が cdk- で始まる S3 のバケット、IAM のロール（この講座で作ったもの）、ロググループ、Secrets Manager の鍵。
```

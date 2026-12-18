---
title: "アプリの認可判定を主要AI各社のMCPクライアントで検証"
emoji: "🔐"
type: "tech"
topics:
  - mcp
  - oauth
  - cognito
  - agentcore
  - aws
published: false
---

:::message
記事中の認証方式と各サービスの対応状況は、現時点（2026年12月）のものです。
:::

こんにちは。エンジニアの岩波です。

最近は各AIサービスのプラグインやコネクタの仕組み、及びMCP（Model Context Protocol）規格が整いつつあり、AIエージェントと製品・サービスをつなぐ連携が増えています。

ただ、AIを組織内で業務利用したい場合は、誰がどのツールやデータを使えるかといった組織の認可の要件を満たす必要があります。

アプリ側に利用者ごとの認可がなければ、情シスといった管理者がAIサービスの管理画面でアプリごとにアクセス権（ロールやグループ）とツールの許可をいちいち設定しなければなりません。ツールの粒度はアプリごとに左右されがちで、ブラックボックスのツール説明をいちいち読み何ができるのかを推察しながら決定していくことになるので、認知負荷が高いです。

それに対し、アプリ側に利用者ごとの認可を持てば、ロールごとのツールの許可はアプリが判定できるようになります。さらに、部署・本人・申請の状態に応じた権限など、業務ごとの認可もアプリ内で管理できるようになり、設定作業がしやすくなります。

認可はアプリ内で一貫しているため、**外部のAIから操作されても、Web画面と同じ権限で判定される**わけです。これにより、AIサービスの管理者の負担を抑えながら、コンプライアンスに配慮した認可管理ができます。

![認可をAIサービスの管理画面に委ねる場合と、アプリに置く場合の対比](/images/agentcore-gateway-cognito-mcp-public/fig-authz-placement.png)

この記事では、業務の権限をアプリ側で判定する設計と、外部のAIからMCP経由で操作できるように実装した結果を記載します。
自作のアプリにAmazon CognitoとAmazon Bedrock AgentCore Gatewayを組み込み、主要4社が提供する7つのMCPクライアントから呼んで認可通りになることを検証しました。

検証の結果は、次のとおりです。

- 7つのMCPクライアントすべてから、資産の一覧取得と登録ができた
- 承認者以外のトークンで承認のツールを呼ぶと、Gatewayが拒否した
- Cognito特有の課題が見つかり、対処した

## 外部のAIとの連携で高まるアプリケーションの価値

本論へ入る前に、近年のAIサービス連携の状況を見てみましょう。

- toC：ZOZO[^zozo]、Yahoo!ショッピング[^yahoo-shopping]、メルカリ[^mercari]が2026年にChatGPTへ加わり、利用者は会話から出ずに、商品の提案を受けたり出品の準備を済ませたりできる
- toB：Salesforce[^salesforce]、freee[^3]、マネーフォワード クラウド[^4]が公式のMCPサーバーを公開し、外部のAIから請求書の発行や仕訳の登録といった更新操作まで実行できる
- 常駐型AIエージェント：2026年秋に、MetaのMuse[^muse]、OpenAIのdots[^dots]、AnthropicのClaude Duet[^duet]が公開され、利用者は個々のアプリを開かずに業務を任せられる

以上のように、近年はAIサービス連携が次々と拡大しています。
意思決定はさておき、「操作を代行してくれる」のはAIの便利なところで、こうした動きから外部のAIと連携できることは今後もアプリケーションの重要な価値になり続け、あわせて次の2つの変化が進むと考えています。

1. 利用者はいつも使っているMCPクライアントから業務を操作するようになる
2. それに伴い、アプリケーションの価値の置き所は業務知識・データ・業務ルール・権限へと移っていく

一方で、toCのサービスは本人が同意すれば使えるのに対し、toBのアプリケーションでは組織ごとの認可の要件が加わります。外部のAIから操作されてもWeb画面と同じ基準で業務の権限を保ち、業務知識や業務ルールに沿ってデータを正しく扱うことが、アプリケーションの中核の価値になります。

## 題材にするアプリ

この記事では、自作の業務アプリケーション「WorkOps」を題材にします。資産管理と申請管理を扱うアプリで、Next.js、AWS Amplify Hosting、Amazon Cognitoユーザープールで構成しています。

![WorkOpsの資産一覧の画面](/images/agentcore-gateway-cognito-mcp-public/app-assets.png)
*資産一覧。部署・種別・状態でフィルタし、資産を登録・更新します*

| 機能 | できること |
| --- | --- |
| 資産カタログ | 資産の一覧・登録・更新と、資産種別の管理 |
| 申請管理 | 申請の作成・提出・承認・却下・差し戻し・取り下げ |

利用者は部署とロール（閲覧者・担当者・承認者など）を持ち、ロールによってできる操作が変わります。たとえば、申請を承認できるのは承認者だけです。

![WorkOpsの申請一覧の画面](/images/agentcore-gateway-cognito-mcp-public/app-requests.png)
*申請一覧。申請ごとに、下書き・提出済み・承認済み・却下済みといった状態を持ちます*

画面の右下の「**AIに頼む**」から、画面に組み込んだ社内チャットにも資産や申請の操作を頼めます。たとえば「ノートPCの一覧を見せて」と頼むと、承認者が見られる管理部のノートPCの一覧を返します。

![WorkOpsの社内チャットにノートPCの一覧を頼んだ画面](/images/agentcore-gateway-cognito-mcp-public/app-ai-chat.png)
*社内チャット。資産や申請を書き換える前には、必ず内容の確認を求めます*

この記事で目指すのは、同じ操作を外部のAIからも頼めるようにすることです。

- 「WorkOpsのノートPCの一覧を見せて」
- 「WorkOpsに、〈PC名〉を管理部のノートPCとして在庫で登録して」
- 「WorkOpsの申請の一覧を見せて、承認して」

## クライアントの登録方式

まずは、外部のMCPクライアントをアプリの認可サーバーへ登録して接続する必要があります。MCP仕様2026-07-28版[^7]が扱う登録の方式は優先順で次の3つです。各方式の詳細は仕様を参照してください。

- pre-registration：アプリの管理者がクライアントを登録し、発行したIDとシークレットをAIサービス側に入れる
- CIMD：個別の登録作業は要らない。認可サーバーは、受け入れるクライアントのメタデータ文書のURLを管理する
- DCR：クライアントが自動で登録するため、個別の登録作業は要らない。仕様では非推奨になっている

組織向けには、利用者がどのAIサービスとMCPサーバーを使えるかをIdPでまとめて決める公式拡張のEMA[^8]もあり、Claude Team／Enterpriseが対応しています[^ema-claude]。EMAではIdPがポリシーを評価するため、利用者ごとの同意画面は出ません。EMAを取り入れるには、アプリ側にも、IdPが発行したトークン（ID-JAG）の検証と利用者の突き合わせを実装する必要があります。未対応クライアントが多いため今回は実施していません。

以下、現時点でのAIサービスごとの登録方式対応表の検証結果です。個人で使う場合は、多くのAIサービスがDCRとpre-registrationに対応し、Claude、ChatGPT、Claude Code、CodexはCIMDにも対応しています。チームやIdPでの一括管理といった組織で使う場合の対応は、次のとおりです。

| AIサービス | CIMD | DCR | pre-registration |
| --- | --- | --- | --- |
| Claude Team／Enterprise | ○ | ○ | ○ |
| ChatGPT Business／Enterprise | ○ | ○ | ○ |
| Gemini Team／Enterprise | × | × | ○ |
| Microsoft 365 Copilot | × | ○（シークレットつき。エージェントを作るときに1回だけ登録する） | ○ |

組織で使う場合は、AIサービスごとに選べる登録方式が分かれます。Gemini TeamとMicrosoft 365 CopilotはCIMDに対応していないため、アプリ側でCIMDを用意してもAIサービス側でクライアントの接続設定を1回は入れる必要があります。ClaudeでEMAを使うときは、CIMDかAIサービスの提供元が用意したOAuthクライアントが必要です。

## 例：CognitoとAgentCoreでの実装

### 構成

ここまでの設計方針を、アプリに実装しました。

![社内チャットと外部のAIの経路が、どちらもAgentCore Gatewayを通る構成](/images/agentcore-gateway-cognito-mcp-public/fig-architecture.png)
*社内チャットと外部のAIの経路は、どちらもAgentCore Gatewayを通ります*

外部のMCPクライアントは、アプリのドメインの`/mcp`（たとえば`https://example.com/mcp`）にリクエストを送ります。`/mcp`に届いたリクエストは、Amazon Bedrock AgentCore Gatewayへ渡ります。社内チャットも同じAgentCore Gatewayを通るため、どちらから操作されても同じ認可の仕組みを通過します。

AgentCore Gatewayを通ったあとの認可は、**ツール単位の判定と業務データ単位の判定の2段階**で行います。

| 段 | 判定する単位 | 拒否したとき |
| --- | --- | --- |
| AgentCore GatewayのCedar | ツール単位。GatewayにアタッチしたPolicyEngineが判定する | 許されないツールは`tools/list`の応答から除かれる |
| 業務MCPサーバーのドメイン層 | 部署・ロール・本人・申請の状態といった業務データの単位 | ツールの呼び出しを受けたあとで拒否する |

Cedarのポリシーでは、ロールごとに使えるツールを並べて許可します。承認者のツールのポリシーは、次のとおりです。

```cedar:policies.ts が生成する文（承認者のツール。抜粋）
permit(
  principal is AgentCore::OAuthUser,
  action in [
    AgentCore::Action::"workops___delete-asset",
    AgentCore::Action::"workops___create-asset-type",
    AgentCore::Action::"workops___approve-request",
    AgentCore::Action::"workops___reject-request",
    AgentCore::Action::"workops___return-request"
  ],
  resource == AgentCore::Gateway::"arn:aws:bedrock-agentcore:ap-northeast-1:123456789012:gateway/example"
) when {
  principal.hasTag("app_role") && principal.getTag("app_role") == "manager"
};
```

- `app_role`は、トークンを作る前に動くLambda関数（Pre Token Generation）が、所属テーブルから読んでトークンに入れた利用者のロールです。
- 申請の承認（`approve-request`）などのツールは、`app_role`が`manager`（承認者）のトークンにだけ許します。閲覧者や担当者のトークンでは、これらのツールが`tools/list`の応答から除かれます。

JWTとPolicyEngineを使った仕組みは、過去に次の記事で書いています。（当時のプレビュー版の内容ですが、思想は変わっていません）

@[card](https://zenn.dev/kyiwanami/articles/agentcore-policyengine-jwt-authorization)

利用者の所属情報をトークンに入れて渡し、2段目の業務MCPサーバーでは呼び出し時点のロールと業務データも参照して判定します。

![所属をトークンに入れ、Cedarと業務MCPサーバーで判定する流れ](/images/agentcore-gateway-cognito-mcp-public/fig-authorization.png)
*Cedarはトークンを発行した時点のロール、業務MCPサーバーは呼び出した時点のロールで判定します*

続いて、挙げた登録方式をCognitoユーザープールですべて用意しました。

| 方式 | Cognitoでの設定 |
| --- | --- |
| pre-registration | AIサービスの提供元ごとに、アプリクライアントを1つ作る（Gemini用とMicrosoft 365 Copilot用）。シークレットを発行し、戻り先URLを固定する |
| CIMD | CIMDポリシー[^9]に、接続を許すクライアントのメタデータ文書のURLを登録する |
| DCR | 登録エンドポイント[^10]を有効にする。MCPクライアントが登録するたびに、アプリクライアントが作られる |

MCPクライアントがアプリに接続するときは、接続先の情報取得から認可リクエスト、アクセストークン取得、ツール呼び出しという一連の通信手順をたどります。

![クライアントが接続先を見つけてからツールを呼ぶまでの流れ](/images/agentcore-gateway-cognito-mcp-public/fig-connection-flow.png)
*クライアントによって分かれるのは登録の方法だけで、その前後はMCPの認可仕様どおりに共通です*

あらかじめアプリの管理者がアプリクライアントを作っておく必要がないCIMDとDCRですが、MCPクライアントを識別して登録する仕組みが異なります。

![CIMDとDCRの違い](/images/agentcore-gateway-cognito-mcp-public/fig-cimd-dcr.png)
*CIMDとDCRの違い*

CIMDではMCPクライアントのメタデータ文書のURLで識別するため、Cognitoにアプリクライアントが増えません。

一方、DCRではMCPクライアントが登録エンドポイントで登録するたびに、Cognitoのアプリクライアントが動的に作成されます。AIサービス側でコネクタを消しても、アプリクライアントは残ってしまいます。そのため、アプリクライアントの数に上限があるサービスでは、注意が必要です。

Cognitoでは、DCRを有効にしたユーザープールのアプリクライアントは、通常のものと合わせて10,000までです[^10]。上限に達すると、新しい登録もアプリクライアントの作成もできなくなります。Auth0などの主要なIdPにも使われなくなった登録を自動で消す機能はないため[^auth0-dcr]、不要になったものはアプリの管理者があとから掃除する運用や自動化で削除する仕組みなどがあったほうが良いです。

### Cognitoの注意点

CognitoをMCPの認可サーバーとして設定し、外部のMCPクライアントをつないだところ、次の5点の問題が発生しました。

:::details ChatGPTとCodex（Web）がCIMDで接続できない

CIMDでは、MCPクライアントの提供元がメタデータ文書を公開し、トークンエンドポイントでどう認証するか（`token_endpoint_auth_method`）をそこに書きます。認証の方式には、主に次の種類があります。

- `none`：シークレットを持たない公開クライアント。PKCEだけで認可コードをトークンに交換する
- `client_secret_basic`、`client_secret_post`：シークレットで認証する
- `private_key_jwt`：クライアントの秘密鍵で署名したJWTで認証する

CognitoのCIMDは、**`none`の文書しか受け付けません**。ChatGPTとCodex（Web）が使う文書は`private_key_jwt`を指定しているため、この2つはCIMDで接続できず、DCRで接続しました。

##### 対処

今回は対処していません。CognitoがChatGPTの文書を受け付けるよう求める要望は、re:Postに出ています[^repost-cimd]。

:::

:::details Gemini TeamとMicrosoft 365 Copilot（pre-registration）がツールを呼べない

MCPクライアントがCognitoから受け取るアクセストークンの中身（抜粋）は、次のとおりです。

```json
{
  "sub": "<利用者の sub>",
  "client_id": "<アプリクライアントの ID>",
  "token_use": "access",
  "scope": "openid https://example.com/mcp/invoke",
  "aud": "https://example.com/mcp"
}
```

- `aud`はトークンの宛先です。AgentCore Gatewayは、`aud`がGatewayのURL（`https://example.com/mcp`）のトークンだけを受け付けます。
- Cognitoは、MCPクライアントが認可リクエストに付けた`resource`（RFC 8707）の値を、そのまま`aud`に入れます。`resource`がないと、`aud`のないトークンが発行されます。

MCP仕様では、MCPクライアントが`resource`に接続先のMCPサーバーのURLを付けます。しかし、Gemini TeamとMicrosoft 365 Copilot（pre-registration）は`resource`を自動で付けないため、`aud`のないトークンになり、**Gatewayに拒否されてツールを呼べません**。

##### 対処

AIサービス側のOAuthクライアントの設定で、認可リクエストに`resource`が付くようにしました。

- Gemini Team：Gemini管理コンソールでMCPサーバーを追加するときに、「**認可URLパラメータ**」に`&resource=https://example.com/mcp`を入れる
- Microsoft 365 Copilot（pre-registration）：Teams開発者ポータルのOAuthクライアントの登録で、認可エンドポイントを`https://<Cognitoのドメイン>/oauth2/authorize?resource=https://example.com/mcp`にする

:::

:::details ChatGPTが接続できない

アクセストークンで何をしてよいかは、スコープで決まります。今回の構成では、MCPクライアントに次の2種類のスコープが要ります。

- ログインのスコープ（`openid`など）：Cognitoで利用者がサインインする
- Gatewayのスコープ：AgentCore Gatewayのツールを呼び出す

Cognitoでは、アプリクライアントごとに要求してよいスコープが決まっています。DCRの登録でスコープを送らないと、Cognitoは**そのアプリクライアントに`openid`だけを許します**。そのため、登録時にスコープを送らないChatGPTは、認可リクエストが`invalid_scope`で拒否され、接続できませんでした。

##### 対処

登録のあとに、Lambda関数でアプリクライアントの許可スコープを足しました。

![登録のあとにLambdaがアプリクライアントの許可スコープを足す流れ](/images/agentcore-gateway-cognito-mcp-public/fig-scope-client.png)

DCRで成功した登録イベント（CloudTrailの`Register_POST`）をEventBridgeで受け取り、作成されたCognitoのアプリクライアントに、ログインとAgentCore Gatewayの呼び出しに必要なスコープを足します。

```ts:amplify/backend.ts（抜粋）
// DCR の登録は CloudTrail が記録し、EventBridge が受ける。このユーザープールの成功した登録だけを対象にする
new Rule(stack, 'ClientRegistrationRule', {
  eventPattern: {
    source: ['aws.cognito-idp'],
    detailType: ['AWS Service Event via CloudTrail'],
    detail: {
      eventSource: ['cognito-idp.amazonaws.com'],
      eventName: ['Register_POST'],
      additionalEventData: { userPoolId: [userPool.userPoolId], responseParameters: { status: [201] } },
    },
  },
  targets: [new LambdaFunction(app.clientRegistration.resources.lambda)],
});
```

```ts:amplify/functions/client-registration/handler.ts（抜粋）
export const handler: EventBridgeHandler<'AWS Service Event via CloudTrail', object, void> = async (event) => {
  const { userPoolId, clientId } = detailSchema.parse(event.detail).additionalEventData;
  const { UserPoolClient } = await cognito.send(new DescribeUserPoolClientCommand({ UserPoolId: userPoolId, ClientId: clientId }));
  assert(UserPoolClient?.AllowedOAuthScopes);
  // openid・email・Gateway のスコープを足す
  const scopes = [...new Set([...UserPoolClient.AllowedOAuthScopes, ...env.SCOPES.split(' ')])];
  // 更新は指定しなかった設定を既定に戻すため、今の設定を引き継いでスコープだけを変える
  await cognito.send(
    new UpdateUserPoolClientCommand({ ...UserPoolClient, UserPoolId: userPoolId, ClientId: clientId, AllowedOAuthScopes: scopes }),
  );
};
```

登録時にスコープを送らないChatGPTでも、この処理でログインが通るようになりました。

登録からLambda関数がスコープを足すまでには、8〜32秒かかりました。この間に認可リクエストが届くと`invalid_scope`になり、登録から約2分は同じエラーが続きます。ChatGPTは、アプリを作った時点で登録し、利用者が認可へ進んだ時点で認可リクエストを送ります。本番では登録から約55秒後に認可リクエストが届いたため、エラーは起きませんでした。

:::

:::details Microsoft 365 Copilot（DCR）がツールを呼べない

Microsoft 365 Copilot（DCR）は、**認可リクエストにAgentCore Gatewayのスコープを含めません**。そのため、アプリクライアントの許可スコープを足しても、発行されるトークンにはGatewayのスコープが入らず、ツールの実行がスコープ不足（`insufficient_scope`）で拒否されました。

##### 対処

トークンを作る前に、Lambda関数でトークンにGatewayのスコープを足しました。

![トークンを作る前にLambdaがトークンにスコープを足す流れ](/images/agentcore-gateway-cognito-mcp-public/fig-scope-token.png)

トークンを作る前に実行されるPre Token Generationトリガーで、認可リクエストにGatewayのスコープが含まれていなければ`scopesToAdd`で足します。

```ts:amplify/functions/pre-token-generation/handler.ts（抜粋）
export const handler: PreTokenGenerationV2TriggerHandler = async (event) => {
  const membership = await getMembership(db, event.request.userAttributes.sub);
  // 認可の要求に Gateway のスコープがなければ足す
  const addScope = event.request.scopes?.includes(env.GATEWAY_SCOPE) !== true;
  event.response.claimsAndScopeOverrideDetails = {
    accessTokenGeneration: {
      claimsToAddOrOverride: {
        principal_type: 'user',
        ...(membership === null ? {} : { app_role: membership.role, app_admin: String(membership.isAdmin) }),
      },
      ...(addScope ? { scopesToAdd: [env.GATEWAY_SCOPE] } : {}),
    },
  };
  return event;
};
```

この結果、Microsoft 365 Copilot（DCR）からツールを実行するときもスコープ不足にならなくなりました。

この関数は、クライアントを限定せず、Gatewayのスコープのない利用者のトークンすべてにスコープを足します。利用者がログインするアプリクライアントは、どれも設定でGatewayのスコープを許されているため、足しても各クライアントが要求できる範囲は広がりません。マシン間の認可（`client_credentials`）のトークンでは、この関数は動きません。また、Gatewayは`aud`が`https://example.com/mcp`のトークンしか受け付けず、受け付けたあともCedarと業務MCPサーバーが利用者のロールで判定します。

:::

:::details MCPクライアントが認可応答の送り元を確かめられない

認可サーバーは、利用者が認可を終えると、MCPクライアントのリダイレクト先へ戻します（認可応答）。RFC 9207に沿った認可応答と、Cognitoの認可応答は、次のとおりです。

```text
# RFC 9207 に沿った認可応答
https://client.example.com/callback?code=<認可コード>&state=<state>&iss=https%3A%2F%2Fcognito-idp.ap-northeast-1.amazonaws.com%2F<ユーザープール ID>

# Cognito の認可応答
https://client.example.com/callback?code=<認可コード>&state=<state>
```

- `code`は認可コードです。MCPクライアントは、これをトークンと交換します。
- `iss`は、認可応答を返した認可サーバーです。MCPクライアントは、認可リクエストを送った認可サーバーと一致するかを確かめます。

**Cognitoの認可応答には`iss`がなく**、Cognitoが公開する検出文書（`<issuer>/.well-known/openid-configuration`）にも、`iss`を返すことを示す`authorization_response_iss_parameter_supported`がありません。そのため、MCPクライアントは認可応答の送り元を確かめられず、認可サーバーを取り違えさせる攻撃（mix-up攻撃）への備えが弱くなります。

##### 対処

今回は対処していません。Cognitoが`iss`を返すよう求める要望は、CIMDの要望と同じre:Postの投稿に含まれています[^repost-cimd]。

:::

一方、Cognito側でも、MCPとの連携に向けた対処が進んでいます。この記事の執筆中にも、Cognitoは検出文書の`token_endpoint_auth_methods_supported`に`none`を載せ、Claude（Web）はCIMDで接続できるようになりました[^cognito-none]。

## 検証結果

### クライアントごとの検証

実装した構成を動かして確かめるため、主要4社が提供する7つのMCPクライアントを選びました。エンジニア向けのClaude CodeとCodex（Web）、一般向けのClaude（Web）とChatGPTに加え、日本の企業でよく使われている組織向けプランの試用版として、Google WorkspaceのGemini TeamとMicrosoft 365 Copilot（pre-registrationとDCRの2通り）を含めた計7つです。

| クライアント | 登録方式 |
| --- | --- |
| Claude Code、Claude（Web） | CIMD |
| ChatGPT、Codex（Web） | DCR |
| Gemini Team | pre-registration |
| Microsoft 365 Copilot | pre-registration、DCR |

これら7つのMCPクライアントに対して、次の2つの操作を自然言語で依頼しました。

- 一覧取得：「WorkOpsのノートPCの一覧を見せて」
- 資産登録：「WorkOpsに、〈PC名〉を管理部のノートPCとして在庫で登録して」

その結果、**7つのMCPクライアントすべてでアプリからノートPCの一覧が返り、資産が登録されました**。資産の登録前に実行確認の画面が出たのは、Microsoft 365 Copilot（pre-registration）とMicrosoft 365 Copilot（DCR）の2つだけです。

#### ChatGPTでの操作

ChatGPTに「WorkOpsのノートPCの一覧を見せて」と頼むと、アプリから資産種別がノートPCの資産を取得し、状態・部署・担当者の表と状態ごとの台数のグラフで返答しました。

![ChatGPTで資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/chatgpt-list.png)

続けて資産の登録を頼むと、登録ツールが実行され、管理部のノートPCとして在庫で登録されました。担当者は指定しなかったため、未割当で登録されています。

![ChatGPTで資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/chatgpt-create.png)

#### ほかのクライアントでの操作

ほかの6つのMCPクライアントでも、同じ2つの操作を依頼しました。

:::details Claude Code
ノートPCの一覧が返りました。

![Claude Codeで資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/claude-code-list.png)

続けて登録を頼むと、確認の画面を挟まずに管理部の在庫として登録されました。

![Claude Codeで資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/claude-code-create.png)
:::

:::details Claude（Web）
ノートPCの一覧が返りました。

![Claude（Web）で資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/claude-list.png)

続けて登録を頼むと、そのまま資産登録のツールが呼ばれ、管理部の在庫として登録されました。

![Claude（Web）で資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/claude-create.png)
:::

:::details Codex（Web）
アプリからノートPCの一覧が返りました。

![Codex（Web）で資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/codex-list.png)

続けて登録を頼むと、資産がアプリに登録されました。

![Codex（Web）で資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/codex-create.png)
:::

:::details Gemini Team
Geminiの管理コンソールにpre-registrationのOAuthクライアントを入れたコネクタで操作したところ、ノートPCの一覧が返りました。

![Gemini Teamで資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/gemini-list.png)

続けて登録を頼むと、管理部の在庫として登録されました。

![Gemini Teamで資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/gemini-create.png)
:::

:::details Microsoft 365 Copilot（pre-registration）
一覧が返りました。

![Microsoft 365 Copilot（pre-registration）で資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/copilot-static-list.png)

続けて登録を頼むと、実行の前に確認画面が出ました。

![Microsoft 365 Copilot（pre-registration）で登録の前に出た確認の画面](/images/agentcore-gateway-cognito-mcp-public/copilot-static-create-confirm.png)

確認の画面で許可すると登録のツールが実行され、アプリに登録されました。

![Microsoft 365 Copilot（pre-registration）で資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/copilot-static-create.png)
:::

:::details Microsoft 365 Copilot（DCR）
こちらも一覧が返りました。

![Microsoft 365 Copilot（DCR）で資産の一覧を取った画面](/images/agentcore-gateway-cognito-mcp-public/copilot-dcr-list.png)

続けて登録を頼むと、同様に実行の前に確認画面が出ました。

![Microsoft 365 Copilot（DCR）で登録の前に出た確認の画面](/images/agentcore-gateway-cognito-mcp-public/copilot-dcr-create-confirm.png)

確認の画面で許可すると登録のツールが実行され、資産が登録されました。

![Microsoft 365 Copilot（DCR）で資産を登録した画面](/images/agentcore-gateway-cognito-mcp-public/copilot-dcr-create.png)
:::

### ロールと承認の可否

申請を承認するツール（`approve-request`）は、Cedarのポリシーで承認者のトークンにだけ許可しています。閲覧者と担当者のトークンでこのツールを呼んでも、Gatewayはツールを実行せず、次のエラーを返します。**呼び出しは業務MCPサーバーに届かないため、承認は実行されません**。

```json:承認のツール（approve-request）を、閲覧者のトークンで呼んだときの応答
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32002,
    "message": "Tool Execution Denied: Tool call not allowed due to policy enforcement [No policy applies to the request (denied by default).]"
  }
}
```

Gemini Teamで、3つのロールでアプリにログインし、申請の一覧取得と承認を頼んだ結果は次のとおりです。

| アプリのロール | 申請の一覧 | 承認 |
| --- | --- | --- |
| 閲覧者 | 一覧が返った | されなかった |
| 担当者 | 一覧が返った | されなかった |
| 承認者 | 一覧が返った | 承認できた（Gemini Teamの仕様で事前確認あり） |

### MCPクライアントごとのツールの一覧

MCPクライアントによっては、閲覧者の一覧にも承認のツールが出ます。利用者本人のトークンでツールの一覧を取らないMCPクライアントがあるためです。
ただし、Cedarで機械的に認可チェックされているため、一覧に出ていても閲覧者のトークンで承認のツールを呼べばGatewayは`-32002`のエラーを返し、承認は実行されません。

| MCPクライアント | ツールの一覧を取るトークン | 閲覧者の一覧に承認のツールが出るか |
| --- | --- | --- |
| Claude（Web） | 接続のたびに、利用者本人のトークン | 出ない |
| Microsoft 365 Copilot（pre-registration） | 呼び出しのたびに、利用者本人のトークン | 出ない |
| ChatGPT | アプリを作った人のトークン。利用者のトークンでは一覧を取らない | 出る |
| Gemini Team | コネクタを作った管理者のトークン。実行の前に、利用者本人のトークンで取り直す | 出る |

Gemini Teamでは、コネクタを登録できるのが管理者だけです。そのため、Gemini Teamは管理者のトークンで取った一覧が表示されます。ただ、実行しても認可で弾かれます。

### ログ

AgentCore Gatewayのログには、どのMCPクライアントから誰がどのツールを呼んだかが残るため、調査や監査に使用できます。

以下は、Claude Codeから資産種別の一覧取得ツールを呼んだときのログの抜粋です。

```json:GatewayのAPPLICATION_LOGS
{
  "resource_arn": "arn:aws:bedrock-agentcore:ap-northeast-1:123456789012:gateway/example",
  "body": {
    "isError": false,
    "log": "Started processing request",
    "requestBody": {
      "jsonrpc": "2.0",
      "id": 3,
      "method": "tools/call",
      "params": {
        "name": "workops___list-asset-types",
        "arguments": {},
        "_meta": {
          "io.modelcontextprotocol/protocolVersion": "2026-07-28",
          "io.modelcontextprotocol/clientInfo": {
            "name": "claude-code",
            "title": "Claude Code",
            "version": "2.1.316",
            "description": "Anthropic's agentic coding tool",
            "websiteUrl": "https://claude.com/claude-code"
          },
          "progressToken": 3,
          "workops/userSub": "00000000-0000-0000-0000-000000000000"
        }
      }
    }
  },
  "severityText": "INFO"
}
```

- `params.name`と`params.arguments`は呼び出したツールとその引数です。
- `_meta`の`io.modelcontextprotocol/clientInfo`はMCPクライアントの名前とバージョンです。
- `_meta`の`workops/userSub`はツールを呼んだ利用者の`sub`です。
- `requestBody`はログでは1行の文字列のため、展開しています。

:::details clientInfoのnameの値
`clientInfo`の`name`は、MCPクライアントごとに次のとおりです。

| クライアント | `clientInfo` |
| --- | --- |
| Microsoft 365 Copilot（pre-registration、DCR） | `Sydney` |
| ChatGPT | `openai-mcp` |
| Gemini Team | `sobi-remote-cli` |
| Claude Code、Claude（Web） | `claude-code` |
| Codex（Web） | `openai-mcp (Codex)` |
:::

:::details workops/userSubを入れる仕組み
`workops/userSub`は、Gatewayのインターセプター（Lambda関数）がトークンを検証して入れます。GatewayはMCPクライアントのトークンを業務MCPサーバーへ渡さず、Gateway自身の権限で業務MCPサーバーを呼ぶためです。業務MCPサーバーは、この値で利用者を知り、呼び出した時点のロールで2段目の判定をします。MCPクライアントが同じ名前の値を送っても、インターセプターがトークンの利用者で上書きします。

```ts:amplify/functions/gateway-interceptor/handler.ts（抜粋）
const claims = token === undefined ? undefined : await verifier.verify(token).catch(() => undefined);
// トークンを検証できないときは、業務MCPサーバーへ通さずに 401 を返す（省略）
const transformed =
  body.method === 'tools/call'
    ? { ...body, params: { ...body.params, _meta: { ...body.params?._meta, 'workops/userSub': claims.sub } } }
    : body;
```
:::

:::details 接続できないときの切り分け
MCPクライアントが接続できないときは、どこで止まったかを2つのログで確かめられます。

Cognitoでのクライアント登録・ログイン・トークン発行は、CloudTrailに残ります。次は、Microsoft 365 Copilotがトークンを更新したときの記録です。`userAgent`でMCPクライアントを、`responseParameters`の`status`で成否を確かめられます。

```json:CloudTrail（抜粋）
{
  "eventTime": "2026-12-15T05:25:15Z",
  "eventSource": "cognito-idp.amazonaws.com",
  "eventName": "Token_POST",
  "userAgent": "Teams_Platform/1.0",
  "additionalEventData": {
    "sub": "00000000-0000-0000-0000-000000000000",
    "responseParameters": { "status": 200 },
    "requestParameters": {
      "refresh_token": ["HIDDEN_DUE_TO_SECURITY_REASONS"],
      "grant_type": ["refresh_token"],
      "resource": ["https://example.com/mcp"]
    }
  }
}
```

Gatewayで拒否された呼び出しは、GatewayのAPPLICATION_LOGSに残ります。次は、スコープの足りないトークンで呼ばれたときの記録です。

```json:GatewayのAPPLICATION_LOGS（抜粋）
{
  "resource_arn": "arn:aws:bedrock-agentcore:ap-northeast-1:123456789012:gateway/example",
  "body": {
    "isError": true,
    "log": "insufficient_scope - The request requires higher privileges than provided by the access token.",
    "id": "0"
  },
  "severityText": "ERROR"
}
```
:::

## まとめ

今回の設計と実測では、アプリ側に認可の制御を持たせたことで、試した範囲では、どのMCPクライアントから呼ばれても、利用者の権限の範囲内で操作を制御できました。実行ログもAgentCore Gatewayに同じ形で残り、監査に使えます。

認証の規格は進化が早く、昨年話題だったDCRはすでに非推奨となってしまいました。Codex（Web）とChatGPTは未だDCRで接続していますが、今後CIMDが普及すれば、アプリの管理者がクライアントを登録したり、DCRで残った登録を掃除したりする手間がなくなります。

さらにEMAが発展すれば、誰がどのAIサービスからアプリにつないでよいかをIdPの1か所で決められるようになり、AIサービスごとの管理画面で設定する手間もなくなります。外部のAIとアプリケーションをつなぐ作業は、さらに楽になるでしょう。設定を楽にするために、アプリ認可は引き続き実装していきたいですね。

[^zozo]: [ZOZO「ZOZO、「Apps in ChatGPT」に対応し、アプリ連携を開始」](https://corp.zozo.com/news/20260309-007536/)
[^yahoo-shopping]: [LINEヤフー「Yahoo!ショッピング、「Apps in ChatGPT」に対応し、アプリ連携を開始」](https://www.lycorp.co.jp/ja/news/release/020386/)
[^mercari]: [メルカリ「メルカリ、OpenAI「ChatGPT」上で「メルカリ」の商品検索・出品準備が可能に」](https://about.mercari.com/press/news/articles/20260623chatgpt/)
[^3]: [freee「freee、AIエージェントからfreeeの基幹業務を操作可能にするMCPサーバー「freee-mcp」をOSSとして公開」](https://corp.freee.co.jp/news/20260302freee_mcp.html)
[^4]: [マネーフォワード クラウド「マネーフォワード クラウド会計・確定申告でAPIとMCPサーバーの提供を開始しました」](https://biz.moneyforward.com/support/account/news/new-feature/20260326.html)
[^muse]: [Meta「Introducing Muse: The World’s First Personal AI Agent Built for Everyone」](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
[^dots]: [OpenAI「dots のご紹介」](https://openai.com/ja-JP/index/introducing-dots/)
[^duet]: [Claude「Claude Duet の紹介」](https://claude.com/blog/claude-duet)
[^salesforce]: [Salesforce Developers Blog「Salesforce Hosted MCP Servers Are Now Generally Available」](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available)
[^7]: [MCP 仕様 2026-07-28 版「Client Registration」](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration)
[^auth0-dcr]: [Auth0「Model Context Protocol (MCP) Common Questions」](https://support.auth0.com/center/s/article/Model-Context-Protocol-MCP-Common-Questions)
[^8]: [MCP 拡張仕様「Enterprise-Managed Authorization」](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)
[^ema-claude]: [Claude「コネクタ向けのエンタープライズ管理認可が一般提供を開始しました」](https://claude.com/ja/changelog/enterprise-managed-authorization-generally-available)
[^9]: [Amazon Cognito デベロッパーガイド「Client ID metadata documents (CIMD)」](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-client-id-metadata.html)
[^10]: [Amazon Cognito デベロッパーガイド「Dynamic client registration」](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-dynamic-client-registration.html)
[^repost-cimd]: [AWS re:Post「Cognito CIMD: accept public clients that list none in token_endpoint_auth_methods_supported; advertise none; return iss (RFC 9207)」](https://repost.aws/questions/QUHA7_xyNPRbabazb52Osokg/cognito-cimd-accept-public-clients-that-list-none-in-token-endpoint-auth-methods-supported-advertise-none-return-iss-rfc-9207)
[^cognito-none]: [AWS re:Post「Cognito OIDC discovery omits "none" from token_endpoint_auth_methods_supported when CIMD is enabled」](https://repost.aws/questions/QUluNP4YJpRPaPPhaigWuNtg/cognito-oidc-discovery-omits-none-from-token-endpoint-auth-methods-supported-when-cimd-is-enabled)

---
title: 自作MCPサーバーをOAuth対応にする（前編）――認可はWorkOSに任せ、サーバーはトークンを検証するだけ
description: 自作のMCPサーバーを、設定ファイルを編集できない一般の利用者にも使ってもらうためにOAuth対応にした記録の前編です。認可サーバーは自作せず、WorkOSのStandalone Connectに認可とトークン発行だけを任せました。MCPサーバーに足したのは「メタデータ・401・JWTの検証・利用者の照会」の4つで、既存のログイン（NextAuth）には手を入れていません。候補の比較、実装の要点、ログインを1回で済ませる流れを、確かめた事実と未確認の点に分けて整理します。
pubDate: 2026-12-11T03:00:00.000+09:00
author: Yuki Tachi
tags:
  - MCP
  - Model Context Protocol
  - OAuth
  - 認証・認可
  - WorkOS
  - NextAuth
  - Claude Code
draft: true
---

## はじめに

「[ローカルでは繋がらなかったMCPサーバ、その後](/blog/2026-11-22-ローカルでは繋がらなかったmcpサーバその後脆弱性対応のついでに確かめたら直さずに閉じられた/)」で扱った栄養検索サービスNutriSearchのMCPサーバーの続きです。残っていたのは接続方法そのものの敷居です。これまでは `claude_desktop_config.json` を編集し、mcp-remoteと固定トークンを書く必要があり、一般の利用者には高すぎるハードルでした。

目標は「Claudeのカスタムコネクタに URL を入れて、ログインして、許可を押すだけ」です。設計の原則は「[MCPサーバの認証設計](/blog/2026-08-22-mcpサーバの認証設計固定bearerからoauth-2-1へjwt検証でステートレスに保つ/)」で整理済みなので、本記事はそれを実際の構成に当てはめた記録です。前編は方式の検討と実装までを扱います。ホスト名は例示用の値です。

## 背景・課題

### 構成――MCPサーバーはデータを持たない

このMCPサーバーは、自前のデータを持たない薄いプロキシです。利用者とプランの正本はCMSにあり、ログイン画面はNext.jsのフロントエンド（NextAuth v5）が持っています。

```text
MCPクライアント ──(1)──▶ MCPサーバー ──(2)──▶ CMS（利用者・プランの正本）
（Claudeなど）

利用者のブラウザ ───────▶ Next.js（NextAuth v5。ログイン画面）
```

認証は2層あり、今回変えるのは (1) だけです。(2) は従来どおり、MCPサーバー自身の資格情報を使います。

### 仕様とクライアントが求めるもの

MCPの仕様（2026-07-28版）は、保護されたMCPサーバーをOAuthのリソースサーバーと位置づけ、Protected Resource Metadata（RFC 9728）の実装を必須（MUST）としています（Model Context Protocol, 2026）。Claudeのコネクタ側の要件も同じ線上にあり、401に `resource_metadata` を付けること、認可サーバーがメタデータ（RFC 8414。Jones et al., 2018）かOpenID Connect Discoveryを公開すること、S256のPKCEに対応することが挙げられています（Anthropic, 2026）。つまり、どこかに認可サーバー（トークンを発行する役）が要ります。問題は、それを誰が持つかです。

## 本論

### 方式の検討――「NextAuthを認可サーバーにできるか」から

調査は2026-11-21に行いました。最初の問いは「すでに使っているNextAuth v5を認可サーバーにできるか」で、結論は不可です。NextAuthは他のプロバイダで「ログインする側」のライブラリで、トークンを発行する機能を持ちません。ただし、公式に「できない」と明記した箇所は見つけておらず、ドキュメントの内容からの筆者の判断です。CMS側の自作のトークン発行を拡張する案も、ほぼ新規実装になるため採りませんでした。

残った候補は3つです。

| 候補 | 利点 | 難点 |
|------|------|------|
| 外部の認可サービス | 自作のセキュリティ実装が最小 | 利用者情報が外部にも置かれる |
| Better Authへ移行 | 利用者情報が外に出ない | 本体のログインを置き換える |
| MCPサーバー自身 | 追加の依存がない | 認可コードやトークンの保存先とログイン処理を自前で持つ |

3つ目は「データを持たない薄いプロキシ」という設計に反します。Better Authは、Auth.jsのサイトに「The Auth.js project is now part of Better Auth」とあり（Auth.js, 2026a）移行先として自然ですが、移行ガイド自身が、問題なく動いているなら急ぐ必要はないと書いています（Auth.js, 2026b）。なお、Better Authのドキュメントは全文を読んでいません。

決め手は「ログインは1回」という要件でした。ログイン済みの利用者に、接続のためだけに別のログインをさせたくありません。通常の外部サービスはログイン画面も外部が持つので、この要件を満たしません。WorkOSのStandalone Connectは、既存の認証をそのまま使い、AuthKit（WorkOSの認証基盤）をOAuthの認可サーバーとしてだけ使う構成です（WorkOS, 2026a）。これを選びました。

費用は、料金ページでAuthKitが100万ユーザーまで無料であることを確認しました（WorkOS, 2026c）。ただし、Connectに限った料金の明記は見つけられていません。他社（Auth0、Clerk、Stytch）の無料枠は二次情報で見ただけです。代償もあります。利用者のIDとメールアドレスをWorkOSに預けることになり、プライバシーポリシーの改定が必要になりました。

### MCPサーバーに足したのは4つ

実装（2026-11-29）で足したのは次の4つです。

1. **Protected Resource Metadataを返す**。リソースの識別子がパスを含む場合、メタデータのURLは `/.well-known/oauth-protected-resource` の後ろにそのパスを付けた形になります（Jones et al., 2025, 3.1節）。`/mcp` で公開しているので `/.well-known/oauth-protected-resource/mcp` です。中身は、自分のURLと認可サーバーの場所です。
2. **トークンなしの要求に401と `WWW-Authenticate` を返す**。`resource_metadata` パラメータでメタデータのURLを示します（同, 5.1節）。Claudeは200の応答に付いたこのヘッダーを見ないため、401であることが必須です（Anthropic, 2026）。
3. **JWTを検証する**。署名、発行元（`iss`）、宛先（`aud`）、有効期限を確認します。
4. **検証済みの `sub` から、CMSで利用者とプランを引く**。

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource/mcp"
```

検証は、WorkOSのドキュメントの例と同じく `jose` の `jwtVerify` で行います（WorkOS, 2026a）。

```ts
const { payload } = await jwtVerify(token, getJwks(config.jwksUri), {
  issuer: config.issuer,      // 認可サーバーの発行元
  audience: config.resource,  // このMCPサーバー自身のURL
  algorithms: ["RS256"],
  requiredClaims: ["sub", "exp"],
  clockTolerance: 5,
});
```

`aud` の確認は省けません。仕様は、アクセストークンが自分宛てに発行されたものかをMCPサーバーが検証しなければならない（MUST）としています（Model Context Protocol, 2026）。WorkOS側では、MCPサーバーのURLを「Resource Indicator」として登録すると、その値が `aud` に入ります（WorkOS, 2026b）。

4つ目には約束事を1つ置きました。**CMSへの照会に使うのは、検証に通ったトークンの `sub` だけ**です。照会用のAPIは任意の利用者を引けるので、リクエストの値を使うと本人確認が素通しになります。この前提はソースのコメントとテストで固定しました。

### 従来方式との並行運用

固定トークン方式は残しました。届いたトークンがJWTの形をしていればOAuth、そうでなければ従来方式に振り分けます。OAuthは、次の2つが両方設定された環境でだけ有効になります。本番に先に配備しても、設定を入れるまで挙動は変わりません。

```ini
MCP_OAUTH_ISSUER=https://auth.example.com
MCP_OAUTH_RESOURCE=https://mcp.example.com/mcp
```

### ログインを1回にする仕組み

Standalone Connectの流れは次のとおりです（WorkOS, 2026a）。

```text
1. MCPクライアント → WorkOS      認可の開始（/oauth2/authorize）
2. WorkOS → Next.js              Login URI へ external_auth_id 付きで転送
3. Next.js                       NextAuthのログイン状態を確認（未ログインならログイン画面へ）
4. Next.js（サーバー側）→ WorkOS 完了APIに external_auth_id と利用者のID・メールを渡す
5. WorkOS                        許可画面 → トークン発行 → クライアントへ戻す
```

利用者に有効なセッションがあれば、認証の手順は飛ばせます。同意画面はAuthKitが扱うので、アプリケーション側で出す必要もありません（同）。フロントエンド側に足したのは、転送を受けるエンドポイント1つで、既存のログイン処理（NextAuth）は変更していません。

実物で確かめて想定が変わった点があります。当初は「`sub` はWorkOS側の利用者IDで、こちらのIDは別のクレームとして追加する設定が要る」と見込んでいました。実際のトークン（2026-11-29）では、完了APIに渡した利用者のIDがそのまま `sub` に入っていました。追加の設定は不要でした。渡すIDは、試作ではメールアドレス、本番ではCMSの利用者IDにしています。メールアドレスは変更されうるためです。

通し確認は、2026-11-29にmcp-remote 0.16.6から、11-30にClaudeのカスタムコネクタから行い、どちらもツールの呼び出しまで成功しました。

## 実践への応用・考察

今回の構成が成り立ったのは、役割が3つに分かれたからだと筆者は考えています。ログインは既存のサイト、認可とトークン発行はWorkOS、MCPサーバーは検証と照会だけです。フロントエンド側・CMS側への依頼も、「エンドポイントを1つ」「照会APIを1つ」という単位で済みました。

同じ構成を検討する場合の注意点を3つ挙げます。

- **外部に預ける情報を先に確定する**。何が渡るかが決まらないと、規約類の改定の要否を判断できません。
- **セッションと認可は連動しない**。既存の認証側でセッションを失効させても、Connectの認可は自動では取り消されません（WorkOS, 2026a）。退会時の後片付けは別に設計が要ります。
- **クライアント登録の方式は変わりやすい**。仕様はClient ID Metadata Documents（CIMD）を推奨し、Dynamic Client Registration（DCR）を非推奨としています（Model Context Protocol, 2026）。WorkOSではCIMDは既定で無効で、ダッシュボードで有効にします（WorkOS, 2026b）。執筆時点の内容なので、採用時に再確認してください。

なお、検討の整理、実装、検証手順、記録はClaude Codeと進めました。「確認済み」と「未確認」を分けた記録は、本記事の日付の照合にそのまま使えています。

## まとめ

- 認可サーバーを自作しなくても、MCPサーバーのOAuth対応はできる
- 「ログインは1回」の要件で、WorkOSのStandalone Connectを選んだ
- MCPサーバーに足したのは「メタデータ・401・JWTの検証・`sub` での照会」の4つ。CMSへの照会に使うのは検証済みの `sub` だけ
- 既存のログインには手を入れず、フロントエンドにエンドポイントを1つ足した
- 固定トークン方式は残し、設定のある環境でだけOAuthが有効になる

ただし、この時点では、利用者に見える動きはまだ分かっていませんでした。許可画面に何が出るのか、トークンが切れたらどうなるのか。それを確かめた話と本番反映は後編で扱います。次に手を動かすなら、自分のMCPサーバーにトークンなしで要求を送り、401と `WWW-Authenticate` が返るかを見るところからです。

## 参考文献

### 学術論文

本記事は技術トピックのため、査読付き論文ではなく、仕様・公式ドキュメントといった一次資料と、筆者の作業記録・リポジトリを根拠としています。

### 公式ドキュメント

- Anthropic. (2026). *Authentication for connectors*. Claude.ai Documentation. 2026年12月閲覧. https://claude.com/docs/connectors/building/authentication
- Auth.js. (2026a). *Auth.js | Authentication for the Web*. 2026年12月閲覧. https://authjs.dev/
- Auth.js. (2026b). *Migrate to Better Auth*. 2026年12月閲覧. https://authjs.dev/getting-started/migrate-to-better-auth
- Jones, M., Hunt, P., & Parecki, A. (2025). *RFC 9728: OAuth 2.0 Protected Resource Metadata*. IETF. https://doi.org/10.17487/RFC9728
- Jones, M., Sakimura, N., & Bradley, J. (2018). *RFC 8414: OAuth 2.0 Authorization Server Metadata*. IETF. https://doi.org/10.17487/RFC8414
- Model Context Protocol. (2026). *Authorization*（仕様バージョン 2026-07-28）. 2026年12月閲覧. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- WorkOS. (2026a). *Standalone Connect*. WorkOS Docs. 2026年12月閲覧. https://workos.com/docs/authkit/connect/standalone
- WorkOS. (2026b). *Model Context Protocol*. WorkOS Docs. 2026年12月閲覧. https://workos.com/docs/authkit/mcp
- WorkOS. (2026c). *Pricing*. 2026年12月閲覧. https://workos.com/pricing

### 政府・公的資料

該当なし。

### Web記事

該当なし。

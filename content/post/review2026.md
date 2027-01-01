+++
author = "KEY"
title = "2026年の振り返りと2027年の目標"
image = "/img/review2026/horse.png"
date = 2026-12-31
description = "恒例の年間振り返り記事"
tags = ["LookBack"]
categories = ["Daily"]
archives = ["2026/12"]
draft = false
+++

気がつけば6年目、でもいつもギリギリ、今年を振り返る & 来年の目標を立てる。

- [2025年の振り返りと2026年の目標](https://key-logue.com/post/review2025)
- [2024年の振り返りと2025年の目標](https://key-logue.com/post/review2024)
- [2023年の振り返りと2024年の目標](https://key-logue.com/post/review2023)
- [2022年の振り返りと2023年の目標](https://key-logue.com/post/review2022)
- [2021年の振り返りと2022年の目標](https://key-logue.com/post/review2021)

<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
<script async src="https://iframely.net/embed.js"></script>

---

## Summary

### 仕事

引き続き AI Shift で AI Worker Platform の開発責任者。

上半期は基盤整え系タスク、下半期は脆弱性対応 & 新規プロダクト開発に追われた一年。

プロダクトメンバーは新卒含めて4人も増えて、チームとしての成熟度がかなり上がった気がする。

正直上半期はビジネス・プロダクトが難しすぎて個人的に停滞感あったけど、下半期からスタートした新規プロダクトは割とオーナーシップ持ってハンドル出来てるからすごく充実感がある、来年絶対成功させたいな〜〜

技術領域としては去年に引き続きインフラレイヤーが多くて、Ingress から Gateway API に移行したり Argo Rollout で Blue Green Deploy やったり HCP Terraform の IaC 化やったり OCI (Oracle Cloud Infrastructure) を触ったり OCM (Open Cluster Management) とか Crossplane の検証やったり…

AI の勃興でソフトウェアエンジニアとしてバリューをどう出すか難しくなってきてるな〜〜とはご多分に漏れず感じるものの、AI がなかったらここまでいろんなタスクこなせなかっただろうな〜〜とも思い…まあソフトウェアエンジニアとしての知見はまたこの一年で結構深めることが出来たんじゃないかなあ…

来年も組織的・ビジネス的な成長を通じて個人成長に繋げていけたら良いな〜〜

### 個人開発とか OSS とか Certification とか趣味としてのおうちネットワークとか

今年もほそぼそとしたものを作って、こまごまとした Contribute をして、年末駆け込みで KCNA (Kubernetes and Cloud Native Associate) の Certification を取った。

詳細はまあ後述。

あと昔からやってみたいな〜〜と思っていたおうちネットワーク (？) をやってみた。

元々 NURO の ONU 兼 Router の NSD-G1000T で全然ユースケースとしては間に合っていたので完全趣味として。

<blockquote class="twitter-tweet" data-theme="dark"><p lang="ja" dir="ltr">My New Gear
おうちネットワークをやるぞ https://t.co/tbCG9B5hxI</p>&mdash; KEY (@key60228) <a href="https://x.com/key60228/status/2038781385700422036?ref_src=twsrc%5Etfw">March 31, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

メルカリで YAMAHA のルーターを、Amazon で NETGEAR の Switch と Access Point を買って VLAN の設定して、GMKtec の mini PC を買って tailscale subnet router として立てて…出来たのが以下の構成。(グレーのものはまだ未整備)

{{<figure src="/img/review2026/network.png" alt="おうちネットワーク">}}

盆栽感覚だけど結構実用的に出来たんじゃないかな〜〜と結構満足感がある。

来年は Rasberry Pi とかで簡易 Kubernetes クラスタ立てて公開したいな〜〜特に使い道は考えてないんだけどね。

### その他

子供が保育園に入って妻が仕事に復帰した。

保育園入ったら可処分時間増えるかな〜〜と思ってたけど全くそんなことはなく…

月に1回は体調を崩して預けられないし、ちょくちょくお迎えいかねばだしでなんなら可処分時間減ったかも？？って感じだったな〜〜

まあそんな中でも妻 (やチームメンバーや AI 様々) のおかげで今年も GitHub の草は完走。

{{<figure src="/img/review2026/github.png" alt="GitHubの草">}}

---

## 2026年の目標振り返り

### [🌕 Moon Shot] 事業を成功させる！その立役者になる！

上向いて来ているな〜〜とは思うけどまあこれはまだまだこれから。

### [🏠 Roof Shot] チームメンバーが気持ち良く開発できる環境を作る

ガムシャラに機能開発していた頃に比べたらかなり整備された気がする。

PAM とか Datadog とか HCP Terraform、GitHub Repository の Terraform 管理化等々…

新規プロダクトの開発ではこれまでの開発の反省を活かした運用が出来ている気がしているので、今のところ良い感じ。

### [🏠 Roof Shot] 運動習慣を身につける

去年の12月から走り始めて、なんとか最低週一で一年間走り続けることが出来た。

結構楽しくやれていて、広島、香港、ハワイ等々旅行先でもランニングした。

{{<figure src="/img/review2026/run.jpg" alt="Nike Run 2026">}}

来年は 400-500km くらい走りたいな〜〜

### [🏠 Roof Shot] 英語力向上！

Duolingo やってみたり ChatGPT 相手にリスニングしてみたりはしてみたものの、特別向上を実感する機会はなかったな〜〜

リーディング・ライティングはまあそこまで障害ないとは思っているので、引き続きリスニング・スピーキングは向上させていきたい次第。

とはいえ目標曖昧だとやっぱり続かないので、IELTS なりなんなり受けてみよう…かな… (去年も言ってたな)

### [🏠 Roof Shot] 技術記事を定期的に書く

Zenn 5本。

2月に書いた後は9月まで空いちゃったので、もう少しコンスタントに書いても良かったな〜〜

### [余力あれば…] OSSコア部へのコントリビュート！

これは結構当社比では実現できた気がするな〜〜

OCM (Open Cluster Management)、Homebrew、Datadog Chart 等々に PR 出して merge された。

この辺はやっぱり Coding Agent のおかげて実現しやすくなった気がする、とはいえ slop にはならないよう気をつけながら PR を出していきたい次第。

<div class="iframely-embed"><div class="iframely-responsive" style="height: 140px; padding-bottom: 0;"><a href="https://github.com/Homebrew/brew/pull/22408" data-iframely-url="//iframely.net/yftY9oHP?card=small&theme=dark"></a></div></div>

<div class="iframely-embed"><div class="iframely-responsive" style="height: 140px; padding-bottom: 0;"><a href="https://github.com/open-cluster-management-io/lab/pull/247" data-iframely-url="//iframely.net/DphqLwZa?card=small&theme=dark"></a></div></div>

<div class="iframely-embed"><div class="iframely-responsive" style="height: 140px; padding-bottom: 0;"><a href="https://github.com/DataDog/helm-charts/pull/2982" data-iframely-url="//iframely.net/3W796zL1?card=small&theme=dark"></a></div></div>

出したは良いものの全然 merge されないものもいくつか…

<div class="iframely-embed"><div class="iframely-responsive" style="height: 140px; padding-bottom: 0;"><a href="https://github.com/google/go-containerregistry/pull/2442" data-iframely-url="//iframely.net/m7NBmqa2?card=small&theme=dark"></a></div></div>

<div class="iframely-embed"><div class="iframely-responsive" style="height: 140px; padding-bottom: 0;"><a href="https://github.com/DataDog/helm-charts/pull/3068" data-iframely-url="//iframely.net/ciVdNrP9?card=small&theme=dark"></a></div></div>

### [余力あれば…] CfPのあるイベントで登壇する！

CloudNative Days Winter 2026 で LT 登壇！

LT だし、配信 / アーカイブなしだったのでまあ気楽なものではあったけど、一応達成は達成と言うことで…

<div class="iframely-embed"><div class="iframely-responsive" style="padding-bottom: 52.5%; padding-top: 120px;"><a href="https://cloudnativedays.jp/cndw2026/talks/3294" data-iframely-url="//iframely.net/KDJIB4xz?theme=dark"></a></div></div>

GohperCon Japan 2027 にもプロポーザル出してみたけどこちらは不採択。

---

## 2027年の目標

【✍️12 残すもの、外すもの、足すもの。全部続けるなら「据え置き」の一言でも】

### [🌕 Moon Shot] 事業を成功させる！その立役者になる！

### [🏠 Roof Shot] チームメンバーが気持ち良く開発できる環境を作る

### [🏠 Roof Shot] 運動習慣を身につける

### [🏠 Roof Shot] 英語力向上！

### [🏠 Roof Shot] 技術記事を定期的に書く

### [余力あれば…] OSSコア部へのコントリビュート！

### [余力あれば…] CfPのあるイベントで登壇する！

---

## Month by month

最後にメモ的にMonthlyのログ

### January

- 年明け早々に去年の振り返り記事を公開したり
- Neovimから隣のtmux paneにテキストを送るプラグインを作ってみたり
  - [KEY60228/tmux-send-keys.nvim](https://github.com/KEY60228/tmux-send-keys.nvim)

### February

- ZITADELのv4について記事を書いたり
  - [Keycloak Alternative、ZITADELはv4でこう変わる](https://zenn.dev/aishift/articles/0902be43dcdf0c)

### March

- dotfilesを細々と更新したり
  - [KEY60228/dotfiles](https://github.com/KEY60228/dotfiles)

### April

- dotfilesの管理をchezmoiに移行したり
  - [KEY60228/dotfiles](https://github.com/KEY60228/dotfiles)
- 去年作ったreviewthem.nvimをv1としてほぼ作り直したり
  - split diffやファイルツリー、セッション管理を自前で持つようにした
  - [KEY60228/reviewthem.nvim](https://github.com/KEY60228/reviewthem.nvim)

### May

- Linearに紐づくプランニングポーカーを作り始めたり
  - Cloudflare Workers + Hono + Durable Objectsの構成
  - [KEY60228/linear-poker](https://github.com/KEY60228/linear-poker)
- Homebrew本体にPRを出してmergeしてもらったり
  - [cli/parser: don't restrict global options to subcommands](https://github.com/Homebrew/brew/pull/22408)
- 香港に行ったり
  - 旅先でもちゃんと走った

### June

- HelmのBest Practices GuideをもとにChartをレビュー・生成するSkillを作ってみたり
  - [KEY60228/helm-chart-best-practices](https://github.com/KEY60228/helm-chart-best-practices)
- Code w/ Claude Tokyoに参加したり
- 使い始めたGitのTUI、keifuにFeature RequestのIssueを出してみたり
  - [trasta298/keifu#29](https://github.com/trasta298/keifu/issues/29)

### July

- 日本企業のテックブログをまとめるリポジトリを作ったり
  - ここから年末まで、ほぼ毎日1社ペースで追加し続けて100社を超えた
  - [KEY60228/awesome-tech-blogs-ja](https://github.com/KEY60228/awesome-tech-blogs-ja)
- reviewthem.nvimのバグをまとめて直したり

### August

- linear-pokerをMITライセンスにして、UIやREADMEも英語化したり
- OCMのfleetconfig-controllerにPRを3本出してmergeしてもらったり
  - [#246](https://github.com/open-cluster-management-io/lab/pull/246), [#247](https://github.com/open-cluster-management-io/lab/pull/247), [#249](https://github.com/open-cluster-management-io/lab/pull/249)
- 新しいHugoだとこのブログのビルドが通らなかったので直したり

### September

- Platform Engineering Kaigi 2026に参加して、登壇資料をまとめたり
  - [Platform Engineering Kaigi 2026 登壇資料まとめ](https://zenn.dev/key60228/articles/d4f2591a42a876)
- GKEにOCMを入れたときにハマったことを記事にしたり
  - [GKE に Open Cluster Management (OCM) を導入するのにハマったことメモ](https://zenn.dev/aishift/articles/050045247128e9)
- go-containerregistryにもPRを出してみたり (まだopen)
  - [krane: add OCI Container Registry (OCIR) keychain](https://github.com/google/go-containerregistry/pull/2442)

### October

- OCMの記事の英語版を書いてdev.toデビューしたり
- GopherCon Japan 2027にプロポーザルを2件出したり
  - k8s Operatorを実装してみた話と、Goのstdout / stderrの使い分けの話
- Datadogのログレベルを整える記事を書いたり
  - [klog, zap, logrus などで stderr に吐かれるログのレベルを Datadog で良い感じにする](https://zenn.dev/aishift/articles/80c49974f9f6a3)
- tflintのHomebrew周りを直すPRを2本出してmergeしてもらったり
  - [#2680](https://github.com/terraform-linters/tflint/pull/2680), [#2681](https://github.com/terraform-linters/tflint/pull/2681)

### November

- CloudNative Days Winter 2026の「しくじりだってここでなら話せる！配信なしぶっちゃけLT」で登壇したり
  - タイトルは『Kubernetes (GKE) クラスターの載せ替えに失敗した話』
  - 配信なしの枠だったので中身は割愛
  - [セッションページ](https://cloudnativedays.jp/sessions/3294)
- ecspressoにIssueとPRを出してみたり
  - PRはメンテナのfujiwaraさんが手を入れた別PRで取り込んでくれた
  - [#1118](https://github.com/kayac/ecspresso/issues/1118), [#1122](https://github.com/kayac/ecspresso/pull/1122)
- DatadogのHelm Chartに出してたPRがmergeされたり
  - [feat(datadog): add datadog.kubernetesEvents.eventCollectionMode](https://github.com/DataDog/helm-charts/pull/2982)
- Kubernetesのコントリビューター向け練習用リポジトリにPRを出してみたり
  - [kubernetes-sigs/contributor-playground#2861](https://github.com/kubernetes-sigs/contributor-playground/pull/2861)
- 月末から12月頭にかけて、去年に続いて今年もハワイに行ったり

### December

- HCP Terraformのインシデントを受けて、アドカレの記事を書いたり
  - [HCP Terraform のインシデントを受けて、やっておいて良かったこと、やっておけば良かったこと](https://zenn.dev/aishift/articles/4cca1dab7c3ee6)
- Claude Codeと一緒に自宅ネットワークを見直して、設定をGitで管理するようにしたり
- 30日にKCNA (Kubernetes and Cloud Native Associate) を受験したり
  - 合格！

---

【✍️30 締めの2〜3文。2026年はどんな年だったか、2027年をどうしたいか】

---

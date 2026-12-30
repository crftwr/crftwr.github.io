---
layout: default
title: ExoHands
description: "ExoHands: どのデスクトップアプリでも、あなたの代わりではなく、あなたと並んで働く AI エージェント。Windows と macOS に対応。"
icon: /exohands/images/icon.svg
lang_key: craftware-lang
---

<h1 class="logo"><picture>
<source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
<img src="images/logo-light.svg" alt="ExoHands" width="245" height="48">
</picture></h1>

<p class="lead">どのアプリも、キーボードと AI で、自分の手のように。</p>

ExoHands は、あなたのパソコンにあるどのアプリケーションでも AI エージェントが作業できるようにする、Windows と macOS 用のデスクトップアプリです。あなたの代わりにではなく、あなたと並んで働きます。

## ダウンロード

{% assign d = site.data.exohands %}
バージョン {{ d.version }}:
{% if d.store %}
- [Windows、Microsoft Store から]({{ d.store }}){% endif %}{% if d.windows_x64 %}
- [Windows、x64（zip）]({{ d.windows_x64.url }})（{{ d.windows_x64.mb }} MB）{% endif %}{% if d.windows_arm64 %}
- [Windows、ARM64（zip）]({{ d.windows_arm64.url }})（{{ d.windows_arm64.mb }} MB）{% endif %}{% if d.macos %}
- [macOS 14 以降、Apple シリコン（DMG）]({{ d.macos.url }})（{{ d.macos.mb }} MB）{% endif %}

Windows では、zip を展開して `ExoHands.exe` を起動します。zip には署名がないので、Windows が警告を出すことがあります。展開する前に、zip の「プロパティ」で「許可する」を選んでください。

## スクリーンショット

<div class="shots">
<figure><a href="images/plan-ja.png"><img src="images/plan-ja.png" alt="計画を見せて、「開始」を待ちます" width="320" height="213" loading="lazy"></a><figcaption>計画を見せて、「開始」を待ちます</figcaption></figure>
<figure><a href="images/running-ja.png"><img src="images/running-ja.png" alt="手順を追い、一時停止や停止もできます" width="320" height="213" loading="lazy"></a><figcaption>手順を追い、一時停止や停止もできます</figcaption></figure>
<figure><a href="images/files-ja.png"><img src="images/files-ja.png" alt="計画の範囲外のことは、承認を求めます" width="320" height="213" loading="lazy"></a><figcaption>計画の範囲外のことは、承認を求めます</figcaption></figure>
<figure><a href="images/answer-ja.png"><img src="images/answer-ja.png" alt="自分のファイルについて質問できます" width="320" height="213" loading="lazy"></a><figcaption>自分のファイルについて質問できます</figcaption></figure>
</div>

画面のタスクは見本です。

## できること

- してほしいこと、聞きたいこと、見せてほしいことを伝えると、いつも使っているアプリケーションの中で作業します。人と同じように、ウインドウを読み、ボタンを押し、文字を入力し、項目を選びます。
- フォルダの中を調べ、ファイルを扱います。ファイルを読み、スクリプトで処理し、作成、置き換え、移動、名前の変更をします。
- macOS では、メモ、リマインダー、カレンダー、メールのようなスクリプトに対応したアプリケーションの中身を、ウインドウを開かずに読んだり変えたりします。テキスト欄への入力も、あなたからキーボードを取り上げずに行います。
- 学習します。観察がオンのあいだは、あなたが手で行う操作から学びます。うまくいったやり方は、スキルとして次に生かします。

## 決めるのはあなた

- タスクは、まず計画を見せて、あなたが「開始」するのを待ちます。取り消せない操作は、その場面になったときにもう一度確認します。
- ターミナルでは、すべての手順に承認が要ります。実行する前に、コマンド全体を確認できます。
- あなたが指定していないフォルダは、フォルダごとに一度確認します。ファイルを置き換える、移動する、ゴミ箱に入れる前には、対象の一覧を見せて一度確認します。完全に削除することはありません。
- タスクが終わったら、ボタン一つで、変更したテキストやファイルを元に戻せます。
- キー一つで、すべてのタスクを停止できます。

| キー | |
|---|---|
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Space</kbd> | してほしいこと、聞きたいこと、見せてほしいことを伝える |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>J</kbd> | あなたを待っているタスクに移る |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Return</kbd>（長押し）/ <kbd>Backspace</kbd> | 承認 / 却下 |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Escape</kbd> | すべてのタスクを停止 |

Mac では、Alt は Option キー、Backspace は Delete キーです。

## 送るもの、残すもの

- タスクがウインドウやファイルから読んだ内容は、あなたが選んだ AI サービスに送られます。タスクが行ったことの記録は、あなたのパソコンに 30 日間残ります。スキルの学習に使った記録は、そのスキルが必要とするあいだ残ります。
- 観察は、いつでもオフにできます。オンのあいだは、使っているアプリケーション、ウインドウ、ページ、押したもの、入力欄に最終的に入った内容が、学習のためにそのサービスに送られます。数字、キー、トークンは伏せられ、長い値は長さだけが送られます。
- 観察してはいけないもの（パスワード欄、プライベートウインドウ、パスワードマネージャ、銀行や健康に関するサイト、あなたが加えたもの）は、記録しないので、送ることもありません。記録は ExoHands が学習し終えるまでしか残さず、7 日を過ぎたものは ExoHands の起動時に削除します。

詳しくは[プライバシーポリシー](privacy/index.ja.html)をご覧ください。

## 必要なもの

- Windows または macOS。macOS では、アクセシビリティの許可を求めます。ウインドウの画像が初めて必要になったときには、画面収録の許可も求めます。
- ご自身の AI サービス。Claude Code、OpenAI Codex、GitHub Copilot、Google Antigravity のいずれかを、お使いのサインインとプランのまま使うか、Claude API を使います。

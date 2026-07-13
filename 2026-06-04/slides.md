---
# try also 'default' to start simple
theme: light-icons
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: PHPでサンプリングパッドを作った
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min
layout: center
colorSchema: light
twoslash: true
lineNumbers: true
---

# PHPでサンプリングパッドを作った

Natsuki

---

# デモ

とりあえず見てもらった方が

<SlidevVideo src="/2026-06-02 01-22-56.mov" controls style="width: 80%;" />

---

<img src="./github-repo.jpeg" style="width: 80%; position: absolute; inset: 0; border: solid 1px black; margin: auto;" />

---

# なぜ作ろうと思ったか

Inspired By Laravel Live Japan

<!-- ![alt text](/title-marcel.png) -->
<img src="/title-marcel.png" style="width: 80%" />

---
layout: center
---

<iframe
  :width="560 * 1.6"
  :height="315 * 1.6"
  src="https://www.youtube.com/embed/TR25AkhjiRc?si=jsSPP-c2PP_J9Tr1&amp;start=18988"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>

---

# 構成

- SuperCollider
- ReactPHP (valzargaming/php-osc)
- GUI (Vue)

<style>
  li {
    font-size: 1.5em;
  }
</style>

---

# SuperCollider とは

<div style="display: flex; justify-content: space-between;">
  <ul>
    <li>音響合成用プログラミング言語 (IDE)</li>
    <li>OSC(Open Sound Control)というプロトコルでも外部と通信できる</li>
  </ul>
  
</div>
<img
  src="https://supercollider.github.io/assets/img/logo.svg"
  style="width: 5em; position: absolute; top: 1em; right: 2em;"
/>

<img v-click src="/scd-sample.png" />

<style>
  li {
    font-size: 1.5em;
  }
</style>

---

# SuperCollider でOSCを受け取る

<div style="display: flex; justify-content: space-between; align-items: flex-start;">
  <img src="/scd-load-cmd.png" style="width: 48%;" />
  <img src="/scd-play-cmd.png" style="width: 48%;" />
</div>

<p v-click>
  これで <code>/load pad1 [path]</code> でwavファイルを読み込ませて、<code>/play 1</code>というOSCメッセージを受け取ると、サンプルを再生するようになる
</p>

<p v-click>
  これをPHPからUDPで送れれば音が鳴らせる
</p>

<!--
```
/* `/load pad1 /User/samples/abc.wav` を受信 */
OSCdef(\loadSample, { |msg|
    var name = msg[1];
    var path = msg[2].asString;

    Buffer.read(
        s,
        path,
        action: { |buffer|
            ~samples[name] = buffer;
        }
    );
}, '/load');
```
-->

<!--
```scd [boot.scd]
OSCdef(\playSample, { |msg|
    var name = msg[1];
    var buffer;

    buffer = ~samples[name];

    // サンプルを再生する処理
    PlayBuf.ar(
        numChannels: 1,
        bufnum: buffer,
        rate: BufRateScale.kr(buffer),
        doneAction: 2
    );
}, '/play');
```
-->

---

# SuperCollider でOSCを受け取る `/load` コマンド

<div style="position: relative;">
  <img src="./scd-load-cmd.png" style="width: 65%;" />
  <div v-click style="position: absolute; border: solid 4px red; width: 5em; height: 2em; bottom: 1.4em; left: 4em;"></div>
</div>


---

# SuperCollider でOSCを受け取る `/play` コマンド

<img src="./scd-play-cmd.png" style="width: 65%;" />

---

# ReactPHP

OSCを送信するために valzargaming/php-osc を使用

以下を実行すればOSCが送られる

```php [server.php] {all|4-5|7-9|all}
$client = new \PhpOSC\OSCClient($loop);
$client->set_destination('127.0.0.1', 57120);

$promise = $client->sendAsync(
    new \PhpOSC\OSCMessage('/load', ['pad1', __DIR__ . '/samples/346.wav'])
)->then(function () use ($client) {
    $client->sendAsync(
        new \PhpOSC\OSCMessage('/play', ['pad1'])
    );
});
```

<p v-click>
  この処理をWebSocketサーバーにして、GUIから呼び出せるようにする
</p>

<style>
  .slidev-code-wrapper {
    --slidev-code-font-size: 18px;
  }
</style>

---

# 録音時のフロー

<img src="/load-cmd.svg" style="width: 100%;" />

---

# 再生時のフロー

<img src="/play-cmd.svg" style="width: 100%;" />

---

# まとめ

<div class="text">
すごい人たちの熱に触れて、勢いで作ったらできた
</div>

<p v-click class="zen-old-mincho-regular">
すごいぞ、カンファレンス！！！
</p>

<p v-click class="zen-old-mincho-regular">
すごいぞ、PHP！！！！！！！
</p>

<style>
@import url('https://fonts.googleapis.com/css2?family=Zen+Old+Mincho:wght@900&display=swap');

.text {
  font-size: 1.5em;
}

.zen-old-mincho-regular {
  font-family: "Zen Old Mincho", serif;
  font-weight: 900;
  font-style: normal;
  font-size: 3em;
  line-height: 1.2;
}
</style>

---

# そんな素晴らしい機会が明日！！

<div></div>

<div>
ふろぺち
</div>

<img
  src="https://fortee.jp/files/frontend-phpcon-do-2026/image/banner.png"
  style="width: 90%; position: absolute; bottom: -1em; right: 1em;"
/>

---

# 自己紹介

<div>
兵庫県から来ました
</div>

<img src="/port-tower.png" />

---

# なんで今日来たの？

<div></div>

<p>
<p v-click>
  A. たまにお隣の<span>岡山とか広島</span>のカンファレンスに行くので、<span>「えいっ」</span>て足を伸ばしたら届きました。
</p>
<p v-click>
  タイミング的にも<span>「ふろぺち」</span>とタイミングがちょうどよかった。<br>
</p>
<p v-click>
  あと、1-9歳の間、<span>大分県</span>で育ったので、九州に来る理由が欲しい
</p>
</p>

<style>
  p {
    font-size: 1.2em; line-height: 1.5;
  }
  span {
    font-size: 1.5em;
    font-weight: bold;
    white-space: nowrap;
  }
</style>

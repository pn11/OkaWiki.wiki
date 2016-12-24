# ROOT Tips

いずれ ROOT の使い方について学んだことはまとめておきたいのだけど、GitHub の Wiki はやっぱ使いにくいかな。。

## Style

### Stats box

#### 透明にしたい場合

```c++
gStyle->SetStatStyle(0);
```

でできる。

- [Set Title Box and Legend Boxes as Transparent - RootTalk](https://root.cern.ch/phpBB3/viewtopic.php?t=7076)

#### 表示項目を変える

エントリー数だけあればいいでしょってときは

```c++
gStyle->SetOptStat("e");
```

他に表示項目を変えたい場合は

- [ROOT: TPaveStats Class Reference](https://root.cern.ch/doc/master/classTPaveStats.html)

を参照。自分で表示項目を追加するには

- [ROOT: TPaveStats Class Reference](https://root.cern.ch/doc/master/classTPaveStats.html#PS03)

を参照。

#### 移動する

昔以下に書いた。

- [阪大理学部科学計算・開発サークル -Circle for Science Caluculation and Development- - 部門/ROOT/統計ボックスをいじくる](https://www47.atwiki.jp/cscd/pages/235.html)

#### その他リンク

- [統計情報ボックスの設定 - KamonoWiki](http://www-he.scphys.kyoto-u.ac.jp/member/n.kamo/wiki/doku.php?id=study:software:root:main#%E7%B5%B1%E8%A8%88%E6%83%85%E5%A0%B1%E3%83%9C%E3%83%83%E3%82%AF%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A)


### グリッド

<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">gStyle-&gt;SetGridStyle(1);<br>gStyle-&gt;SetGridColor(kGray);<br>で、かなり ROOT 臭さが減る。</p>&mdash; Akira Okumura（奥村 曉） (@AkiraOkumura) <a href="https://twitter.com/AkiraOkumura/status/733193945778266112">2016年5月19日</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>





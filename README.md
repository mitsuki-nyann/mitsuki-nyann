# みつきの実験室

数学・電気・プログラミング。気になった仕組みを、手を動かして確かめる。

[関心](#関心) · [数式](#数式) · [作り方](#作り方) · [立体](#立体) · [実験メモ](#実験メモ)

> [!NOTE]
> GitHubの標準表示を試している、プロフィールの試作版です。

## 関心

| 数学 | 電気 | プログラミング |
| :--- | :--- | :--- |
| 式と具体例をつなぐ | 回路と仕組みを知る | 小さく作って試す |
| 線形代数・微積分 | 電気工事・制御 | アプリ・自動化 |

<details>
<summary>数学の引き出しを開く</summary>

抽象的な定義を、計算できる具体例に戻して理解したい。

- 線形代数：行列・線形写像
- 微積分：極限・微分・積分
- 学んだことをノートにまとめる

</details>

<details>
<summary>電気の引き出しを開く</summary>

式で説明されることと、実物の動きをつなげたい。

- 回路を読む
- 複線図を描く
- 制御の仕組みを学ぶ

</details>

<details>
<summary>プログラミングの引き出しを開く</summary>

思いついたことを、小さく動く形にする。

- 好みを共有するアプリ「kasane」
- 学習や作業の自動化
- 作ったものの仕組みを理解する

</details>

## 数式

複素数と三角関数がつながる式。

```math
e^{i\theta}=\cos\theta+i\sin\theta
```

<details>
<summary>θ = π を代入すると？</summary>

```math
e^{i\pi}+1=0
```

画像を貼らず、数式をGitHubに描画してもらう実験。

</details>

## 作り方

小さく作って、結果から次を考える。

```mermaid
flowchart TD
  A["気になること"] --> B["小さな仮説"]
  B --> C["作って試す"]
  C --> D{"予想どおり？"}
  D -->|はい| E["仕組みを説明する"]
  D -->|いいえ| F["原因を調べる"]
  F --> B
  E --> G["少し変えて試す"]
  G --> C
```

## 立体

三角錐の表示実験。GitHubの3Dビューアが読み込まれたら、ドラッグして回転できます。

```stl
solid tetrahedron
  facet normal 0 0 -1
    outer loop
      vertex 0 0 0
      vertex 0 1 0
      vertex 1 0 0
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 0 0 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 0 1
      vertex 0 1 0
    endloop
  endfacet
  facet normal 0.577350269 0.577350269 0.577350269
    outer loop
      vertex 1 0 0
      vertex 0 1 0
      vertex 0 0 1
    endloop
  endfacet
endsolid tetrahedron
```

## 実験メモ

<details>
<summary>このページで試していること</summary>

| 機能 | 試す操作 |
| :--- | :--- |
| ページ内リンク | 冒頭の「数式」などを押す |
| 折りたたみ | 「引き出しを開く」を押す |
| 数式 | オイラーの公式が組版されるか見る |
| Mermaid | 分岐と循環の図が描画されるか見る |
| STL | 三角錐を回してみる |
| アラート | 冒頭の注記の表示を見る |
| テーマ対応 | GitHubの明暗テーマで見え方を比較する |

Markdownファイルのプレビューとプロフィール本体では、表示をそれぞれ確認する。
3Dなどの埋め込みは、ブラウザや読み込み状況によって表示できない場合がある。

このREADMEは表示実験用。成長記録の集計や自動更新は、この画面にはまだ接続していません。

[図・3Dの公式仕様](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) · [数式の公式仕様](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)

</details>

[ページの先頭へ](#みつきの実験室)

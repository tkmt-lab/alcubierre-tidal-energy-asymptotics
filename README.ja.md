# 有限幅のAlcubierre形状に対するEulerian潮汐制約とエネルギーの一次補正

公開一式：[v1.0.0](https://github.com/tkmt-lab/alcubierre-tidal-energy-asymptotics/releases/tag/v1.0.0)（2026年11月5日）。本文の版は **1.2**。一式の版DOI：[10.5281/zenodo.23965866](https://doi.org/10.5281/zenodo.23965866)。

[English](README.md)

指定したAlcubierre計量で、単調なC²の半径方向形状が両端で内外の定数領域に滑らかにつながるクラスに限り、有限幅の壁に許す潮汐の上限を大きくすると、負のEulerianエネルギーの大きさの下限は調和形状の値に近づく。この論文では、その近づき方の一次係数を求めた。

\[
\eta\left[J_R^*(\eta)-\frac{R}{R-1}\right]
\longrightarrow \frac{1}{3R(R-1)^3}
\quad\text{（}R\in[3/2,3]\text{について一様）}.
\]

[論文（9ページ）](paper.pdf)、[LaTeX原稿](paper.tex)、[主張の一覧](claims.json)を収録する。一式は[公開repo](https://github.com/tkmt-lab/alcubierre-tidal-energy-asymptotics)にある。上のDOIは公開済みの一式v1.0.0を指す。その後のメタデータ補足は[CHANGELOG.md](CHANGELOG.md)のUnreleasedに記す。

## 対象と結果

内半径は1、外半径はRで、壁の幅R−1は1/2から2の間に保つ。形状関数は全体でC²かつ単調で、内外の定数領域へ正確につながる。定常計量のシフトは1成分、速度はv=1/10に固定する。制約は、Eulerian法線に対する**完全なRiemannテンソルの電気部分Eについて、E/v²のユークリッド作用素ノルムを全半径・全角度で抑える**もの。

無次元の指標はJ=∫₁ᴿ r²f′(r)² drで、指定速度での負のEulerian空間積分は−J/1200となる。定理1はη≥128での許容形状の存在、有限ηの明示的な下界、一様な誤差評価を与える。具体的定数は **η₀=128、B₋=5、B₊=61000**。上界は構成した許容族から得ており、最適形状の存在は仮定しない。誤差定数は粗い上界で、収束率の最適性は主張しない。

## 有限計算を再現する

Python 3.11以上とPoppler（`pdftotext`、`pdfinfo`）を使う。既定の検査には追加Pythonパッケージもネットワーク接続も不要。CIとclean cloneで使うものと同じコマンドを、最上位のディレクトリで実行する。

```sh
python3 -B check_all.py
```

終了コード0と`status: PASS`が成功の表示。ファイル一覧・ハッシュ、入力から配布物への対応、PDFの版と文字、主張のメタデータ、保存済み書誌照合を確認する。**18組の厳密有理数区間**と表、書誌、**定数評価の有理数不等式15件**を一時フォルダで作り直す。負の対照では、表の数値変更、行の欠落、有理数端点の変更、およびPythonの最適化実行が拒否されることを確認する。表の検査は、ファイルハッシュとは別に再生成結果と比較する。

既定の検査は追跡ファイルを変更しない。[再現手順](REPRODUCE.md)では、これらの有限検査と、任意の記号計算・120桁積分・PDF組版・Leanの手順を区別している。[形式の説明](FORMAT.md)と[配布物のハッシュ一覧](MANIFEST.sha256)も参照されたい。

## 確かめた範囲

一様定理の根拠は本文の解析的証明である。有限計算は式と具体例の照合であり、無限のパラメータ範囲の定理を計算だけで証明するものではない。保存した記号計算では、Christoffel記号から潮汐テンソルを導き、ADM式と照合した。別方式の数値積分でも18組の質量・エネルギー積分を確認した。

**LeanはL1（主張文のみ）**。付属ファイルは、誤差定数を存在量化した、定理1より弱い帰結を記述する。以前の型検査は成功しているが、証明項はなく、具体的定数5・61000や計量から行列への導出も形式化していない。ファイルは以前と同一であり、今回再実行した記録ではない。AIによる点検は受けているが、**人間の専門家による査読は未実施**。[検証記録](VERIFICATION-RECORD.md)に根拠と限界をまとめた。

結果の範囲は指定した計量・半径方向の形状クラス・観測者・電気部分のノルムに限る。他の曲率成分や観測者の測定値、物質としての実現可能性、量子不等式、安定性、エネルギー条件の成立は結論しない。網羅的な新規性や優先権も主張しない。

## 引用

本文の引用は Tatsuhiko Takimoto (2026), *Sharp first-order energy correction under an Eulerian tidal bound for finite-wall Alcubierre profiles*, version 1.2 とし、[公開commitに固定したPDF](https://github.com/tkmt-lab/alcubierre-tidal-energy-asymptotics/blob/7a6656b21d528c0309733aa9ed6a69a4b269de74/paper.pdf)を参照できる。付属の一式は[release v1.0.0](https://github.com/tkmt-lab/alcubierre-tidal-energy-asymptotics/releases/tag/v1.0.0)、DOI [10.5281/zenodo.23965866](https://doi.org/10.5281/zenodo.23965866)で指定する。機械可読の本文の引用情報は[CITATION.cff](CITATION.cff)にある。

## 先行研究への感謝とライセンス

内容の責任者はTatsuhiko Takimoto（滝本竜彦）。ClaudeとCodexは、数学的探索・導出・計算・文献整理・執筆の道具として用いた。

Alcubierreの計量、LoboとVisserのEulerian体積積分、BobrickとMartireの半径方向の形状変分を土台とした。Natárioの構成とBolívar・Vasilev・Abellánが報告したエネルギー最小化は発散のない別クラスとの比較を与え、Santiago・Schuster・Visserの仕事は曲率と観測者の区別を明確にする。引用した計算・変分研究も背景となっている。これらのモデルと解析を築いた著者の方々に感謝する。これは本論文への査読や推薦を意味しない。[出典と確認した版](SOURCES.md)を付した。

自作コードとCI設定は **Apache-2.0**、論文・独自文書・生成した数値データは **CC BY 4.0**。外部ライブラリや他の論文本文は同梱しない。[LICENSE](LICENSE)と[CITATION.cff](CITATION.cff)を参照されたい。

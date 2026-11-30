# 作業用の元データの控え（公開のページとは別）

このブランチは、アプリの元データ（2次の過去問・テキスト・ドリルの Python の元、検証の結果、1次の模擬試験の元、ビルドの道具）を1つの圧縮ファイルにまとめた控えです。公開のページ（main ブランチ）には影響しません。

- src_backup.tgz：`niji/`（2次の元・build.py・GUIDE.md・VERIFY.md・_status.md・verified.json）、`text/`（図の道具と元）、`review/niji/`（検証の結果）、`mock/`（1次の模擬試験の元・sx.json・verified.json）、`qbank/`・`seed/`・`keys/`（演習の元と過去問の正解・配点）、`qc/*.py`（点検の道具。本試験の PDF とテキスト qc/real は入れない）、`review/` の模擬試験と演習の直し（mk2・mk3・qb_abs など）、`wip/mk2/`（作業の決まりと検証の結果）、作業フォルダ直下のビルドと試験の道具（「テキストで確認」の場所を決める build_anchor.py と、その検証の結果 wip/anchor_* を含む）、全問の点検とテキストの書き足しの記録と道具（wip/tx2/：点検・書き足し・検証・3人目の確かめの結果、問題の直し、中小企業政策の確かめ直しのメモ）、書き足しの図（text/fig_tx2_*.py）とテキストの場所の指定（text/anchor_over*.json）。2026-12-01（v77 の時点）
- 戻し方：作業フォルダで `tar xzf src_backup.tgz`。

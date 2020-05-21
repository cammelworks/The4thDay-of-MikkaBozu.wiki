

# スプリント
「三日坊主の四日目」における1スプリントは**1週間**です

---
# Issues
[Issueのテンプレート](https://github.com/cammelworks/The4thDay-of-MikkaBozu/blob/master/.github/ISSUE_TEMPLATE/backlog-item.md)を元に**バックログアイテム**を記入します。
内容は**スプリントプランニング**の際にチームで話し合い決めます。

- 概要
  - 詳細なTODO : このバックログアイテムを達成するのに必要なタスクを記入します。
  
    タスクはより詳細で具体的であることがのぞまれます。
  - モック画像 : システムの構成やUIの構成を簡単に示す画像を追加します。 

Projectsの項目で[Kanban](https://github.com/cammelworks/The4thDay-of-MikkaBozu/projects/1)と紐付けます

---
# branch
- `master` : リリースされた状態のブランチです。**開発では触りません**
- `develop` : 開発ブランチです。ベースはこのブランチになります。
- `dev/{update-name}` : 各作業を行うブランチです。(例：`dev/modify-UI`)
  
  単語は`-(ハイフン)`で区切ります。
  
  追加でブランチを派生させる場合は、`dev/{update1-name}/{update2-name}`とします。(例：`dev/modify-UI/change-color`)

- `fix/{bug-name}` : バグ修正を行う際のブランチです。

---

# PR(Pull Request)
---
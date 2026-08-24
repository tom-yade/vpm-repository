# YadeCode VPM Listing

tom-yade の VPM パッケージリスティングです。VCC / ALCOM に追加すると、下記のパッケージを導入できます。

## VCCへの追加

**方法1** — リスティングページを開き **Add to VCC** を押します:
<https://tom-yade.github.io/vpm-repository/>

**方法2** — VCC の *Settings > Packages > Add Repository* に次の URL を追加します:

```
https://tom-yade.github.io/vpm-repository/index.json
```

追加後、プロジェクトの *Manage Project* からパッケージを追加します。

## パッケージ

| パッケージ | ID | 説明 |
| --- | --- | --- |
| [EditorOnly Switch](https://github.com/tom-yade/UnitySwitchEditor) | `jp.yadecode.editoronly-switch` | Hierarchy の各行にトグルを追加し、GameObject のタグを `EditorOnly` ⇔ `Untagged` で切り替え。どれが EditorOnly かを一目で把握・管理できます。 |

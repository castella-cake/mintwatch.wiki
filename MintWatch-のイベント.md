MintWatch で待ち受けられるイベントの一覧。
開発段階のため、いつでも変更されることがあります。

## `pmw_actionTrackIdGenerated`
detail: アクショントラックID(string)   

アクショントラックIDの生成時に発火。
actionTrackId を使用する必要があるプラグインで使用します。   
MintWatch は動画の変更時にもアクショントラックIDを再生成します。その際には再度発火します。   

この時点でレンダリングされているコンテンツはブラウザのパフォーマンスによって不確定のため、   
このリスナーがMintWatchのDOMを取得したり書き込んだりすることは推奨されません。   

## `pmw_videoInformationReady`
detail: JSON(`{ videoInfo: VideoDataRootObject, actionTrackId: string }`)   

動画情報の取得が完了したときに発火。動画が変更された場合は再度発火します。   
動画情報のみを使用するプラグインで使用します。

この時点でレンダリングされているコンテンツはブラウザのパフォーマンスによって不確定のため、   
このリスナーがMintWatchのDOMを取得したり書き込んだりすることは推奨されません。   

## `pmw_commentInformationUpdated`
detail: JSON(`{ commentContent: CommentDataRootObject }`)   

コメント情報が取得/更新されたときに発火。   
動画が変更されコメント情報が再取得されたり、ユーザーによるコメント投稿やニコるが行われた場合にも再発火します。   

## `pmw_initialRender`
detail: 空のstring   

ストレージがロードされ、最低限のレンダリングが行われた際に発火。   
プレイヤーに動画情報などに依存しない要素を配置するプラグインなどで使用します。   
一度発火した後に再発火することはありません。   

## `pmw_playerReady`
detail: JSON(`{ videoInfo: VideoDataRootObject, actionTrackId: string }`)   

プレイヤーのレンダリングが完了した際に発火。動画が変更された場合は再度発火します。   
プレイヤーに動画情報に依存する要素を配置するプラグインなどで使用します。   
基本的なプラグインに推奨されるイベントリスナーです。

## `pmw_pageReplaced`
detail: 空のstring   

初期のHTMLリセットが行われた際に発火。   
MintWatchに依存しない要素をオーバーレイする場合に使用できますが、推奨されません。


# CSSフレームワーク

* 前バージョンに続いて[UIKit](https://getuikit.com/)を使用

# UIKitメモ

* `.uk-flex`と`.uk-flex-middle`で高さ合わせしがち
* `.uk-width-expand`と`.uk-text-truncate`はセットでセット
* aタグでブロックするときは`.uk-display-block`と`.uk-link-reset`と`.uk-animation-slide-bottom-small`でいこう
* `.uk-animation-toggle`と`tabindex="0"`は`.uk-animation-XX`の親要素にセット
* paddingの指定方法がすっきりしないので`.uk-padding-small-bottom`など独自で追加するケースあり
* テキストは`.uk-text-lead`と`.uk-text-small`と`.uk-article-meta`で回してる

# 独自のCSSメモ

* リストの左の横線は`.border-left-muted`と`.border-left-success`辺りと`指定なし`で使い分け
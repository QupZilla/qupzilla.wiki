Do you want to customise QupZilla?
If so, take a look at the following files:

* Default bookmarks<br>
[https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/data/data/bookmarks.json](https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/data/data/bookmarks.json)

* Shipping a Website icon for a bookmark
  1. Create a fresh profile
  2. Visit that Website
  3. Ship browsedata.db with your custom QupZilla

* Default speed dial bookmarks<br>
[https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/plugins/speeddial.cpp#L66](https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/plugins/speeddial.cpp#L66)

* Default search engines<br>
[https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/opensearch/searchenginesmanager.cpp#L165](https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/opensearch/searchenginesmanager.cpp#L165) <br>
[https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/data/icons.qrc#L48](https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/data/icons.qrc#L48)

* Toolbar and menu settings (shown/hidden)<br>
[https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/app/browserwindow.cpp#L449](https://github.com/QupZilla/qupzilla/blob/v1.8/src/lib/app/browserwindow.cpp#L449)

* For theming, go to [[Themes]]
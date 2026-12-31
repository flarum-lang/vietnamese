# Gói ngôn ngữ tiếng Việt cho [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/vietnamese?color=success&label=stable)](https://packagist.org/packages/flarum-lang/vietnamese)
[![License](https://img.shields.io/packagist/l/flarum-lang/vietnamese)](https://packagist.org/packages/flarum-lang/vietnamese)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/vietnamese)](https://packagist.org/packages/flarum-lang/vietnamese/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/vietnamese)](https://packagist.org/packages/flarum-lang/vietnamese/stats)

Bản dịch tiếng Việt cho Flarum và các tiện ích mở rộng phổ biến ([danh sách đầy đủ](#trạng-thái-bản-dịch)). Yêu cầu Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> trở lên.

[Read in English](https://github.com/flarum-lang/vietnamese/blob/2.x/README.md)

<!-- flarum-lines-start -->

Bạn đang xem gói ngôn ngữ dành cho **Flarum 2.x**. Bạn có thể kiểm tra phiên bản mà diễn đàn của mình đang dùng ở trang tổng quan của trang quản trị.

Diễn đàn của bạn dùng Flarum 1.x? [Đi đến gói ngôn ngữ dành cho Flarum 1.x](https://github.com/flarum-lang/vietnamese/tree/master).

<!-- flarum-lines-stop -->


## Dịch thuật

**[Dịch sang tiếng Việt trên Weblate](https://weblate.rob006.net/languages/vi/flarum2/)**

Việc dịch được thực hiện trên Weblate, không cần biết lập trình hay Git. Bạn cũng có thể mở pull request tại [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (nhánh `flarum2`, thư mục `translations/vi/`). Đừng chỉnh sửa các tệp bản dịch trong kho lưu trữ này: chúng được tạo tự động và thay đổi của bạn sẽ bị ghi đè.


## Người bảo trì

<!-- maintainers-start -->

Gói ngôn ngữ này được bảo trì bởi [@datlechin](https://github.com/datlechin). Phiên bản mới được phát hành sau khi người bảo trì phê duyệt, hoặc tự động sau khoảng một tuần nếu không có ai phản hồi.

<!-- maintainers-stop -->


## Cài đặt

Bằng [Composer](https://getcomposer.org/), trong thư mục diễn đàn của bạn:

<!-- install-command-start -->

```console
composer require "flarum-lang/vietnamese:*"
```

<!-- install-command-stop -->

Bằng [Extension Manager](https://github.com/flarum/extension-manager): tìm `flarum-lang/vietnamese` trong trang quản trị và cài đặt.

Sau đó, bật gói ngôn ngữ trong trang quản trị. Bạn có thể đặt nó làm ngôn ngữ mặc định tại trang *Cơ bản* (*Basics*).


## Cập nhật

```console
composer update flarum-lang/vietnamese
php flarum cache:clear
```

Extension Manager tự động xóa bộ nhớ đệm.


## Phiên bản không ổn định

Phiên bản không ổn định chứa các bản dịch mới nhất, trước khi chúng được kiểm tra và phát hành. Cài đặt bằng Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/vietnamese:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Để quay lại phiên bản ổn định, hãy chạy lệnh trong phần [Cài đặt](#cài-đặt) và xóa bộ nhớ đệm.


## Vấn đề và góp ý

Hãy báo cáo trên [GitHub](https://github.com/flarum-lang/vietnamese/issues) hoặc trên [diễn đàn](https://discuss.flarum.org/d/28471).


## Trạng thái bản dịch

### Lõi Flarum

| Thành phần | Trạng thái |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/vi/) |
| Validation | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/vi/) |

### Tiện ích mở rộng chính thức

<!-- flarum-extensions-list-start -->

| Tiện ích mở rộng | Trạng thái |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/vi/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/vi/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/vi/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/vi/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/vi/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/vi/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/vi/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/vi/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/vi/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/vi/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/vi/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/vi/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/vi/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/vi/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/vi/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/vi/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/vi/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/vi/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/vi/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/vi/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/vi/) |

<!-- flarum-extensions-list-stop -->

### Tiện ích mở rộng của Friends of Flarum

<!-- fof-extensions-list-start -->

| Tiện ích mở rộng | Trạng thái |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/vi/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/vi/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/vi/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-author-change/vi/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/vi/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/vi/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/vi/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/vi/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/vi/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/vi/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/vi/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/vi/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/vi/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/vi/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/vi/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/vi/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/vi/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/vi/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/vi/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/vi/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/vi/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/vi/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/vi/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/vi/) |
| [`fof/first-post-approval`](https://github.com/FriendsOfFlarum/first-post-approval) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-first-post-approval/vi/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/vi/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/vi/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/vi/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/vi/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-widgets-core/vi/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/vi/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/vi/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/vi/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/vi/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/vi/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/vi/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/vi/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/vi/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/vi/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/vi/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/vi/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/vi/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/vi/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/vi/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/vi/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/vi/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/vi/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/vi/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/vi/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/vi/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/vi/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/vi/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/vi/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/vi/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/vi/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/vi/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/vi/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/vi/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/vi/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/vi/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/vi/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/vi/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/vi/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/vi/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/vi/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/vi/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/vi/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/vi/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/vi/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/vi/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/vi/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/vi/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-top-posters-widget/vi/) |
| [`fof/upgrade-advisor`](https://github.com/FriendsOfFlarum/upgrade-advisor) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-upgrade-advisor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upgrade-advisor/vi/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/vi/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/vi/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/vi/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/vi/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/vi/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/vi/) |

<!-- fof-extensions-list-stop -->

### Tiện ích mở rộng của cộng đồng

<!-- various-extensions-list-start -->

| Tiện ích mở rộng | Trạng thái |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/vi/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/vi/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/vi/) |
| [`anto0102/mailguard`](https://github.com/anto0102/MailGuard) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/anto0102-mailguard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/anto0102-mailguard/vi/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/vi/) |
| [`asyntai/flarum-chatbot`](https://github.com/asyntai/flarum-chatbot) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/asyntai-chatbot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/asyntai-chatbot/vi/) |
| [`captchala/flarum`](https://github.com/Captcha-La/captchala-flarum) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/captchala-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/captchala-flarum/vi/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/vi/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/vi/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/vi/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/vi/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/vi/) |
| [`dashzeveg/flarum-ads-manager`](https://github.com/dashzeveg/flarum-ads-manager) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/dashzeveg-ads-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-ads-manager/vi/) |
| [`dashzeveg/flarum-custom-head`](https://github.com/dashzeveg/flarum-custom-head) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/dashzeveg-custom-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-custom-head/vi/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/vi/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/vi/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/vi/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/vi/) |
| [`datlechin/flarum-debugbar`](https://github.com/datlechin/flarum-debugbar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-debugbar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-debugbar/vi/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/vi/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/vi/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/vi/) |
| [`datlechin/flarum-mermaid`](https://github.com/datlechin/flarum-mermaid) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-mermaid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-mermaid/vi/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/vi/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/vi/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/vi/) |
| [`datlechin/flarum-placements`](https://github.com/datlechin/flarum-placements) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-placements/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-placements/vi/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/vi/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/vi/) |
| [`datlechin/flarum-references`](https://github.com/datlechin/flarum-references) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-references/vi/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/vi/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/vi/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/vi/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/vi/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/vi/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/vi/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/vi/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-inline-audio/vi/) |
| [`ekumanov/flarum-ext-markdown-tables`](https://github.com/ekumanov/flarum-ext-markdown-tables) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ekumanov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-markdown-tables/vi/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-new-posts-notice/vi/) |
| [`ekumanov/flarum-ext-post-search`](https://github.com/ekumanov/flarum-ext-post-search) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ekumanov-post-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-post-search/vi/) |
| [`ernestdefoe/aurora`](https://github.com/ernestdefoe/aurora) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-aurora/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-aurora/vi/) |
| [`ernestdefoe/calendar`](https://github.com/ernestdefoe/calendar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-calendar/vi/) |
| [`ernestdefoe/cascade`](https://github.com/ernestdefoe/cascade) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-cascade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cascade/vi/) |
| [`ernestdefoe/connect`](https://github.com/ernestdefoe/connect) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-connect/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-connect/vi/) |
| [`ernestdefoe/cross-references`](https://github.com/ernestdefoe/cross-references) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cross-references/vi/) |
| [`ernestdefoe/digest-mail`](https://github.com/ernestdefoe/digest-mail) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-digest-mail/vi/) |
| [`ernestdefoe/discussion-participants`](https://github.com/ernestdefoe/discussion-participants) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-discussion-participants/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-discussion-participants/vi/) |
| [`ernestdefoe/federation`](https://github.com/ernestdefoe/federation) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-federation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-federation/vi/) |
| [`ernestdefoe/flarum-facebook-post`](https://github.com/ernestdefoe/flarum-facebook-post) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-facebook-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-facebook-post/vi/) |
| [`ernestdefoe/giveaways`](https://github.com/ernestdefoe/giveaways) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-giveaways/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-giveaways/vi/) |
| [`ernestdefoe/google-fonts`](https://github.com/ernestdefoe/google-fonts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-google-fonts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-google-fonts/vi/) |
| [`ernestdefoe/group-messages`](https://github.com/ernestdefoe/group-messages) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-group-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-group-messages/vi/) |
| [`ernestdefoe/hashtags`](https://github.com/ernestdefoe/hashtags) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-hashtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-hashtags/vi/) |
| [`ernestdefoe/hero-builder`](https://github.com/ernestdefoe/hero-builder) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-hero-builder/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-hero-builder/vi/) |
| [`ernestdefoe/importer`](https://github.com/ernestdefoe/importer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-importer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-importer/vi/) |
| [`ernestdefoe/janitor`](https://github.com/ernestdefoe/janitor) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-janitor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-janitor/vi/) |
| [`ernestdefoe/logo-manager`](https://github.com/ernestdefoe/logo-manager) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-logo-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-logo-manager/vi/) |
| [`ernestdefoe/maintenance`](https://github.com/ernestdefoe/maintenance) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-maintenance/vi/) |
| [`ernestdefoe/marginalia`](https://github.com/ernestdefoe/marginalia) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-marginalia/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-marginalia/vi/) |
| [`ernestdefoe/mobile-tab`](https://github.com/ernestdefoe/mobiletab) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-mobile-tab/vi/) |
| [`ernestdefoe/onair`](https://github.com/ernestdefoe/onair) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-onair/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-onair/vi/) |
| [`ernestdefoe/opensearch`](https://github.com/ernestdefoe/opensearch) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-opensearch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-opensearch/vi/) |
| [`ernestdefoe/respawn`](https://github.com/ernestdefoe/respawn) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-respawn/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-respawn/vi/) |
| [`ernestdefoe/ridge`](https://github.com/ernestdefoe/ridge) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-ridge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-ridge/vi/) |
| [`ernestdefoe/roleplay`](https://github.com/ernestdefoe/roleplay) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-roleplay/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-roleplay/vi/) |
| [`ernestdefoe/scribe`](https://github.com/ernestdefoe/scribe) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-scribe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-scribe/vi/) |
| [`ernestdefoe/since`](https://github.com/ernestdefoe/since) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-since/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-since/vi/) |
| [`ernestdefoe/social-groups`](https://github.com/ernestdefoe/social-groups) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-social-groups/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-social-groups/vi/) |
| [`ernestdefoe/steward`](https://github.com/ernestdefoe/steward) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-steward/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-steward/vi/) |
| [`ernestdefoe/theme-toggle`](https://github.com/ernestdefoe/theme-toggle) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-theme-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-theme-toggle/vi/) |
| [`ernestdefoe/topic-map`](https://github.com/ernestdefoe/topic-map) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-topic-map/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-topic-map/vi/) |
| [`ernestdefoe/tributary`](https://github.com/ernestdefoe/tributary) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-tributary/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-tributary/vi/) |
| [`ernestdefoe/typesense`](https://github.com/ernestdefoe/typesense) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-typesense/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-typesense/vi/) |
| [`ernestdefoe/verbatim`](https://github.com/ernestdefoe/verbatim) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-verbatim/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-verbatim/vi/) |
| [`ernestdefoe/wardrobe`](https://github.com/ernestdefoe/wardrobe) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-wardrobe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-wardrobe/vi/) |
| [`ernestdefoe/warren`](https://github.com/ernestdefoe/warren) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ernestdefoe-warren/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-warren/vi/) |
| [`ffans/bbcode-studio`](https://github.com/FFans/bbcode-studio) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ffans-bbcode-studio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-bbcode-studio/vi/) |
| [`ffans/creator-declarations`](https://github.com/FFans/creator-declarations) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ffans-creator-declarations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-creator-declarations/vi/) |
| [`ffans/geetest`](https://github.com/FFans/geetest) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ffans-geetest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-geetest/vi/) |
| [`ffans/threadmarks`](https://github.com/FFans/threadmarks) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ffans-threadmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-threadmarks/vi/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/vi/) |
| [`forumaker/bento`](https://github.com/forumaker/Bento) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-bento/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-bento/vi/) |
| [`forumaker/friendship`](https://github.com/forumaker/Friendship) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-friendship/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-friendship/vi/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/vi/) |
| [`forumaker/magicdice`](https://github.com/forumaker/magicdice) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-magicdice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicdice/vi/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/vi/) |
| [`forumaker/magicslider`](https://github.com/forumaker/magicslider) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-magicslider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicslider/vi/) |
| [`forumaker/profile-cover`](https://github.com/forumaker/Profile-Cover) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-profile-cover/vi/) |
| [`forumaker/statser`](https://github.com/forumaker/Statser) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-statser/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-statser/vi/) |
| [`forumaker/steam-oauth`](https://github.com/forumaker/Steam-Oauth) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-steam-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-steam-oauth/vi/) |
| [`forumaker/vk-oauth`](https://github.com/forumaker/VK-Oauth) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-vk-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-vk-oauth/vi/) |
| [`forumaker/yandex-oauth`](https://github.com/forumaker/Yandex-Oauth) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-yandex-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-yandex-oauth/vi/) |
| [`forumaker/yandex-smartcaptcha`](https://github.com/forumaker/Yandex-SmartCaptcha) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumaker-yandex-smartcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-yandex-smartcaptcha/vi/) |
| [`forumfortress/flarum`](https://github.com/Forum-Fortress/flarum) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/forumfortress-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumfortress-flarum/vi/) |
| [`gitzaai/cnsearch`](https://github.com/gitzaai/cnsearch) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/gitzaai-cnsearch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/gitzaai-cnsearch/vi/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/vi/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/vi/) |
| [`huoxin/auto-follow-discussion`](https://github.com/huoxin233/flarum-ext-auto-follow-discussion) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huoxin-auto-follow-discussion/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-auto-follow-discussion/vi/) |
| [`huoxin/filter-rule-manager`](https://github.com/huoxin233/flarum-ext-filter-rule-manager) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huoxin-filter-rule-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-filter-rule-manager/vi/) |
| [`huoxin/money-with-history`](https://github.com/huoxin233/flarum-ext-money-with-history) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huoxin-money-with-history/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-money-with-history/vi/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-relative-url/vi/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/vi/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-bump/vi/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-custom-profile-page/vi/) |
| [`huseyinfiliz/discussion-ban`](https://github.com/huseyinfiliz/discussion-ban) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-discussion-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-discussion-ban/vi/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/vi/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-guest/vi/) |
| [`huseyinfiliz/language-detection`](https://github.com/huseyinfiliz/language-detection) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-language-detection/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-language-detection/vi/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/vi/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/vi/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/vi/) |
| [`huseyinfiliz/pickem`](https://github.com/huseyinfiliz/pickem) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-pickem/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-pickem/vi/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/vi/) |
| [`huseyinfiliz/rewind`](https://github.com/huseyinfiliz/rewind) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-rewind/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-rewind/vi/) |
| [`huseyinfiliz/simple-dark-mode`](https://github.com/huseyinfiliz/simple-dark-mode) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-simple-dark-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-simple-dark-mode/vi/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/vi/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/vi/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/vi/) |
| [`huseyinfiliz/traderfeedback`](https://github.com/huseyinfiliz/traderfeedback) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/huseyinfiliz-traderfeedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-traderfeedback/vi/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/vi/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/vi/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/vi/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/vi/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/vi/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/vi/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/vi/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/vi/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/vi/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/vi/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/vi/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/import-ai-webhook-notification/vi/) |
| [`irmmr/flarum-ext-rtl`](https://github.com/irmmr/flarum-ext-rtl) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/irmmr-rtl/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/irmmr-rtl/vi/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/vi/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/vi/) |
| [`kbexit/auto-lock`](https://linkrobins.com/KBExit/flarum-auto-lock.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-auto-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-lock/vi/) |
| [`kbexit/auto-verify`](https://linkrobins.com/KBExit/flarum-auto-verify.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-auto-verify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-verify/vi/) |
| [`kbexit/badge-labels`](https://linkrobins.com/KBExit/flarum-badge-labels.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-badge-labels/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-badge-labels/vi/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-birdseye/vi/) |
| [`kbexit/clipboard`](https://linkrobins.com/KBExit/flarum-clipboard.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-clipboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-clipboard/vi/) |
| [`kbexit/countdown-widget`](https://linkrobins.com/KBExit/flarum-countdown-widget.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-countdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-countdown-widget/vi/) |
| [`kbexit/discussion-banners`](https://linkrobins.com/KBExit/flarum-discussion-banners.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-discussion-banners/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-discussion-banners/vi/) |
| [`kbexit/font-sizer`](https://linkrobins.com/KBExit/flarum-font-sizer.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-font-sizer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-font-sizer/vi/) |
| [`kbexit/html-widget`](https://linkrobins.com/KBExit/flarum-html-widget.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-html-widget/vi/) |
| [`kbexit/link-gate`](https://linkrobins.com/KBExit/flarum-link-gate.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-link-gate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-link-gate/vi/) |
| [`kbexit/markdown-widget`](https://linkrobins.com/KBExit/flarum-markdown-widget.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-markdown-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-markdown-widget/vi/) |
| [`kbexit/mobile-logo`](https://linkrobins.com/KBExit/flarum-mobile-logo.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-mobile-logo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-mobile-logo/vi/) |
| [`kbexit/op`](https://linkrobins.com/KBExit/flarum-op.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-op/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-op/vi/) |
| [`kbexit/referral`](https://linkrobins.com/KBExit/flarum-referral.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-referral/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-referral/vi/) |
| [`kbexit/shoutbox`](https://linkrobins.com/KBExit/flarum-shoutbox.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-shoutbox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-shoutbox/vi/) |
| [`kbexit/support`](https://linkrobins.com/KBExit/flarum-support.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-support/vi/) |
| [`kbexit/toc`](https://linkrobins.com/KBExit/flarum-toc.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-toc/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-toc/vi/) |
| [`kbexit/warble`](https://linkrobins.com/KBExit/flarum-warble.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-warble/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-warble/vi/) |
| [`kbexit/wiki`](https://linkrobins.com/KBExit/flarum-wiki.git) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/kbexit-wiki/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-wiki/vi/) |
| [`lcoy/cipher`](https://github.com/Lcoy2004/Flarum-cipher) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/lcoy-cipher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/lcoy-cipher/vi/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/vi/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/vi/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/vi/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/vi/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/vi/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/vi/) |
| [`peopleinside/fla-powcaptcha`](https://github.com/PeopleInside/fla-powcaptcha) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/peopleinside-fla-powcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/peopleinside-fla-powcaptcha/vi/) |
| [`peopleinside/flarum-ext-antiflood`](https://github.com/PeopleInside/flarum-ext-antiflood) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/peopleinside-antiflood/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/peopleinside-antiflood/vi/) |
| [`pianotell/flarum-ext-flamoji`](https://github.com/PrimateCoder/flarum-flamoji) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/pianotell-flamoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/pianotell-flamoji/vi/) |
| [`proxytracer/flarum-proxytracer`](https://github.com/ProxyTracer/flarum-proxytracer) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/proxytracer-proxytracer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/proxytracer-proxytracer/vi/) |
| [`quasimo/flarum-ext-carousel-grids`](https://github.com/Quasimo/flarum-ext-carousel-grids) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/quasimo-carousel-grids/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-carousel-grids/vi/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-llms-txt/vi/) |
| [`quasimo/flarum-ext-tag-sidebar`](https://github.com/Quasimo/flarum-ext-tag-sidebar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/quasimo-tag-sidebar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-tag-sidebar/vi/) |
| [`ralkage/flarum-ext-account-lockout`](https://github.com/Ralkage/flarum-ext-account-lockout) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-account-lockout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-account-lockout/vi/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-ad-management/vi/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-cap-captcha/vi/) |
| [`ralkage/flarum-ext-civility-filter`](https://github.com/Ralkage/flarum-ext-civility-filter) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-civility-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-civility-filter/vi/) |
| [`ralkage/flarum-ext-linked-accounts`](https://github.com/Ralkage/flarum-ext-linked-accounts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-linked-accounts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-linked-accounts/vi/) |
| [`ralkage/flarum-ext-profile-messages`](https://github.com/Ralkage/flarum-ext-profile-messages) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-profile-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-profile-messages/vi/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-censor/vi/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-counter/vi/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/vi/) |
| [`ramon/auth-modals`](https://github.com/ram0ng1/auth-modals) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-auth-modals/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-auth-modals/vi/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/vi/) |
| [`ramon/backup`](https://github.com/ram0ng1/backup) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-backup/vi/) |
| [`ramon/chat`](https://github.com/ram0ng1/chat) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-chat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-chat/vi/) |
| [`ramon/classifieds`](https://github.com/ram0ng1/classifieds) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-classifieds/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-classifieds/vi/) |
| [`ramon/guest-cta`](https://github.com/ram0ng1/guest-cta) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-guest-cta/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-guest-cta/vi/) |
| [`ramon/mail-reply`](https://github.com/ram0ng1/mail-reply) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-mail-reply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-mail-reply/vi/) |
| [`ramon/point-system`](https://github.com/ram0ng1/point-system) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-point-system/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-point-system/vi/) |
| [`ramon/stickers`](https://github.com/ram0ng1/stickers) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-stickers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-stickers/vi/) |
| [`ramon/verified`](https://github.com/ram0ng1/verified) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/ramon-verified/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-verified/vi/) |
| [`resofire/blog-cards`](https://github.com/ResofireV2/blog-cards) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/resofire-blog-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-blog-cards/vi/) |
| [`resofire/digest-mail`](https://github.com/ResofireV2/digest-mail) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/resofire-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-digest-mail/vi/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-menu-control/vi/) |
| [`resofire/mobile-search`](https://github.com/ResofireV2/mobile-search) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/resofire-mobile-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-mobile-search/vi/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/vi/) |
| [`shebaoting/flarum-avatar`](https://github.com/shebaoting/flarum-avatar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/shebaoting-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-avatar/vi/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/vi/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/vi/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/vi/) |
| [`shebaoting/flarum-rss`](https://github.com/shebaoting/flarum-rss) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/shebaoting-rss/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-rss/vi/) |
| [`stezkoy/flarum-ai-openreply`](https://github.com/Stezkoy/flarum-ai-openreply) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-ai-openreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-ai-openreply/vi/) |
| [`stezkoy/flarum-doorquest`](https://github.com/Stezkoy/flarum-doorquest) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-doorquest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-doorquest/vi/) |
| [`stezkoy/flarum-feed2forum`](https://github.com/Stezkoy/flarum-feed2forum) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-feed2forum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-feed2forum/vi/) |
| [`stezkoy/flarum-modularis`](https://github.com/Stezkoy/flarum-modularis) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-modularis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-modularis/vi/) |
| [`stezkoy/flarum-pagify`](https://github.com/Stezkoy/flarum-pagify) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-pagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-pagify/vi/) |
| [`stezkoy/flarum-telegram-notify`](https://github.com/Stezkoy/flarum-telegram-notify) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-telegram-notify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-telegram-notify/vi/) |
| [`stezkoy/flarum-time-of-magic`](https://github.com/Stezkoy/flarum-time-of-magic) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/stezkoy-time-of-magic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/stezkoy-time-of-magic/vi/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/vi/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/vi/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/vi/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/vi/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/vi/) |
| [`tapao/auto-ai-moderation`](https://github.com/Tapao-NonSen/Auto-AI-Moderation) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tapao-auto-ai-moderation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-auto-ai-moderation/vi/) |
| [`tapao/custom-landing-page`](https://github.com/Tapao-NonSen/Custom-Landing-Page) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tapao-custom-landing-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-custom-landing-page/vi/) |
| [`tapao/line-notification`](https://github.com/Tapao-NonSen/LINE-Notification) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tapao-line-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-line-notification/vi/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/vi/) |
| [`tryhackx/flarum-advanced-pages`](https://github.com/TryHackX/flarum-advanced-pages) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-advanced-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-advanced-pages/vi/) |
| [`tryhackx/flarum-cover-studio`](https://github.com/TryHackX/flarum-cover-studio) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-cover-studio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-cover-studio/vi/) |
| [`tryhackx/flarum-homepage-blocks`](https://github.com/TryHackX/flarum-homepage-blocks) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-homepage-blocks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-homepage-blocks/vi/) |
| [`tryhackx/flarum-magnet-link`](https://github.com/TryHackX/flarum-magnet-link) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-magnet-link/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-magnet-link/vi/) |
| [`tryhackx/flarum-thumb-sliders`](https://github.com/TryHackX/flarum-thumb-sliders) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-thumb-sliders/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-thumb-sliders/vi/) |
| [`tryhackx/flarum-topic-rating`](https://github.com/TryHackX/flarum-topic-rating) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/tryhackx-topic-rating/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tryhackx-topic-rating/vi/) |
| [`u0-ani-nya/ani-nya_i18n`](https://github.com/u0-ani-nya/ani-nya_i18n) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/u0-ani-nya-ani-nya_i18n/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/u0-ani-nya-ani-nya_i18n/vi/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/vlssu-cravatar/vi/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/vi/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/vi/) |
| [`xxb5724/catch-the-fish`](https://github.com/Xiaoxiaobai5724/catch-the-fish) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/xxb5724-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/xxb5724-catch-the-fish/vi/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/vi/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/vi/) |

<!-- various-extensions-list-stop -->

### Tiện ích mở rộng trả phí

<!-- premium-extensions-list-start -->

| Tiện ích mở rộng | Trạng thái |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/vi/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Trạng thái bản dịch](https://weblate.rob006.net/widgets/flarum2/vi/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/vi/) |

<!-- premium-extensions-list-stop -->


## Ghi công

Gói ngôn ngữ này là một phần của [dự án dịch thuật Flarum](https://github.com/rob006-software/flarum-translations).

Bản dịch ngày tháng lấy từ [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/vi.js).

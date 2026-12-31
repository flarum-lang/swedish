# Svenskt språkpaket för [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/swedish?color=success&label=stable)](https://packagist.org/packages/flarum-lang/swedish)
[![License](https://img.shields.io/packagist/l/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish/stats)

Svenska översättningar för Flarum och populära tillägg ([fullständig lista](#översättningsstatus)). Kräver Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> eller senare.

[Read in English](https://github.com/flarum-lang/swedish/blob/2.x/README.md)

<!-- flarum-lines-start -->

Du tittar på språkpaketet för **Flarum 2.x**. Vilken version ditt forum använder ser du på adminpanelens startsida.

Använder ditt forum Flarum 1.x? [Gå till språkpaketet för Flarum 1.x](https://github.com/flarum-lang/swedish/tree/main).

<!-- flarum-lines-stop -->


## Översätta

**[Översätt till svenska på Weblate](https://weblate.rob006.net/languages/sv/flarum2/)**

Översättningarna görs på Weblate, du behöver inte kunna programmera eller använda Git. Du kan också öppna en pull request i [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (grenen `flarum2`, katalogen `translations/sv/`). Redigera inte översättningsfilerna i det här repot: de genereras automatiskt och dina ändringar skulle skrivas över.


## Ansvariga

<!-- maintainers-start -->

Det här språkpaketet underhålls av [@Dzenan](https://github.com/Dzenan), [@gustjoha](https://github.com/gustjoha). Nya versioner publiceras när en ansvarig har godkänt dem, eller automatiskt efter ungefär en vecka om ingen svarar.

<!-- maintainers-stop -->


## Installation

Med [Composer](https://getcomposer.org/), i forumets katalog:

<!-- install-command-start -->

```console
composer require "flarum-lang/swedish:*"
```

<!-- install-command-stop -->

Med [Extension Manager](https://github.com/flarum/extension-manager): sök efter `flarum-lang/swedish` i adminpanelen och installera det.

Aktivera sedan språkpaketet i adminpanelen. På sidan *Grundläggande* (*Basics*) kan du välja det som standardspråk.


## Uppdatering

```console
composer update flarum-lang/swedish
php flarum cache:clear
```

Extension Manager rensar cachen själv.


## Instabil version

Den instabila versionen innehåller de senaste översättningarna, innan de har granskats och släppts. Installera den med Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/swedish:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

För att gå tillbaka till stabila versioner kör du kommandot under [Installation](#installation) och rensar cachen.


## Problem och förslag

Rapportera dem på [GitHub](https://github.com/flarum-lang/swedish/issues) eller i [forumet](https://discuss.flarum.org/d/26393).


## Översättningsstatus

### Flarums kärna

| Komponent | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/sv/) |
| Validation | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/sv/) |

### Officiella tillägg

<!-- flarum-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/sv/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/sv/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/sv/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/sv/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/sv/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/sv/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/sv/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/sv/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/sv/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/sv/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/sv/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/sv/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/sv/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/sv/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/sv/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/sv/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/sv/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/sv/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/sv/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/sv/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/sv/) |

<!-- flarum-extensions-list-stop -->

### Tillägg från Friends of Flarum

<!-- fof-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/sv/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/sv/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/sv/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/sv/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/sv/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/sv/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/sv/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/sv/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/sv/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/sv/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/sv/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/sv/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/sv/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/sv/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/sv/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/sv/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/sv/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/sv/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/sv/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/sv/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/sv/) |

<!-- fof-extensions-list-stop -->

### Tillägg från communityn

<!-- various-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/sv/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/sv/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/sv/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum2/sv/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/sv/) |

<!-- various-extensions-list-stop -->

### Premiumtillägg

<!-- premium-extensions-list-start -->

| Tillägg | Status |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Tack

Det här språkpaketet är en del av [Flarums översättningskollektiv](https://github.com/rob006-software/flarum-translations).

Översättningarna av datum kommer från [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/sv.js).

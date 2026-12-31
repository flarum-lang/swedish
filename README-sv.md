# Svenskt språkpaket för [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/swedish?color=success&label=stable)](https://packagist.org/packages/flarum-lang/swedish)
[![License](https://img.shields.io/packagist/l/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/swedish)](https://packagist.org/packages/flarum-lang/swedish/stats)

Svenska översättningar för Flarum och populära tillägg ([fullständig lista](#översättningsstatus)). Kräver Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> eller senare.

[Read in English](https://github.com/flarum-lang/swedish/blob/main/README.md)

<!-- flarum-lines-start -->

Du tittar på språkpaketet för **Flarum 1.x**. Vilken version ditt forum använder ser du på adminpanelens startsida.

Använder ditt forum Flarum 2.x? [Gå till språkpaketet för Flarum 2.x](https://github.com/flarum-lang/swedish/tree/2.x).

<!-- flarum-lines-stop -->


## Översätta

**[Översätt till svenska på Weblate](https://weblate.rob006.net/languages/sv/flarum/)**

Översättningarna görs på Weblate, du behöver inte kunna programmera eller använda Git. Du kan också öppna en pull request i [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (grenen `master`, katalogen `translations/sv/`). Redigera inte översättningsfilerna i det här repot: de genereras automatiskt och dina ändringar skulle skrivas över.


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

Rensa cachen i adminpanelen efter en uppdatering med Extension Manager: öppna menyn *Verktyg* (*Tools*) på adminpanelens startsida och välj *Rensa cache* (*Clear Cache*).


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
| [Core](https://github.com/flarum/flarum-core) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/sv/) |
| Validation | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/sv/) |

### Officiella tillägg

<!-- flarum-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/sv/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/sv/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-audit/sv/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/sv/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/sv/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/sv/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/sv/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/sv/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/sv/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/sv/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/sv/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/sv/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/sv/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/sv/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/sv/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/sv/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/sv/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/sv/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/sv/) |

<!-- flarum-extensions-list-stop -->

### Tillägg från Friends of Flarum

<!-- fof-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/sv/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-anti-spam/sv/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/sv/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/sv/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/sv/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/sv/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/sv/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/sv/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/sv/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/sv/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/sv/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-move-posts/sv/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/sv/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/sv/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/sv/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/sv/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/sv/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/sv/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/sv/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/sv/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/sv/) |

<!-- fof-extensions-list-stop -->

### Tillägg från communityn

<!-- various-extensions-list-start -->

| Tillägg | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/sv/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/sv/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/sv/) |
| [`nearata/flarum-ext-twofactor`](https://github.com/Nearata/flarum-ext-twofactor) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/nearata-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-twofactor/sv/) |
| [`neoncube/flarum-private-messages`](https://github.com/neoncube2/flarum-private-messages) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/neoncube-private-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/neoncube-private-messages/sv/) |
| [`nosun/reply-to-see`](https://github.com/nosun/flarum-ext-reply2see) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/nosun-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nosun-reply-to-see/sv/) |
| [`nyu8/flarum-email-filter`](https://github.com/nyu8/flarum-email-filter) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/nyu8-email-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nyu8-email-filter/sv/) |
| [`peruguitar/flarum-ext-user-portrait`](https://github.com/Anexsoft/peruguitar-flarum-ext-user-portrait) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/peruguitar-user-portrait/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/peruguitar-user-portrait/sv/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/sv/) |
| [`rehiy/flarum-reply-to-see`](https://github.com/rehiy/flarum-reply-to-see) | [![Översättningsstatus](https://weblate.rob006.net/widgets/flarum/sv/rehiy-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rehiy-reply-to-see/sv/) |

<!-- various-extensions-list-stop -->

### Premiumtillägg

<!-- premium-extensions-list-start -->

| Tillägg | Status |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Tack

Det här språkpaketet är en del av [Flarums översättningskollektiv](https://github.com/rob006-software/flarum-translations).

Översättningarna av datum kommer från [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/sv.js).

# Upgrading Guide

## Table of contents

- [Unreleased](#unreleased)
- [To 4.0.1](#to-401)
- [To 4.0.0](#to-400)
  - [Before you upgrade](#before-you-upgrade)
  - [Notification channels (implementors)](#notification-channels-implementors)
  - [Access records (callers of `getAccessRecords()`)](#access-records-callers-of-getaccessrecords)
  - [Event accessors](#event-accessors)
  - [Configuration keys](#configuration-keys)
  - [Layout](#layout)
  - [Deprecated](#deprecated)
  - [Removed](#removed)
  - [Unchanged in 4.0](#unchanged-in-40)
  - [3.x support](#3x-support)
- [To 3.19.0](#to-3190)
- [To 3.19.0](#to-3190-1)
  - [Preparing for 4.0](#preparing-for-40)
- [To 3.18.0](#to-3180)
  - [Unique route rows (REQ-RUNTIME-003)](#unique-route-rows-req-runtime-003)
  - [DBAL 4 required](#dbal-4-required)
  - [Concurrency behaviour](#concurrency-behaviour)
- [To 3.17.0](#to-3170)
- [To 3.16.1](#to-3161)
- [To 3.16.0](#to-3160)
- [To 3.15.3](#to-3153)
- [To 3.15.2](#to-3152)
- [To 3.15.1](#to-3151)
- [To 3.15.0](#to-3150)
  - [Template contract (REQ-UI-003)](#template-contract-req-ui-003)
  - [Configuration](#configuration)
  - [Literal booleans (security)](#literal-booleans-security)
  - [Other](#other)
- [To 3.14.1](#to-3141)
- [To 3.14.0](#to-3140)
- [To 3.13.0](#to-3130)
- [To 3.12.0](#to-3120)
- [To 3.11.0](#to-3110)
- [To 3.10.0](#to-3100)
- [To 3.9.0](#to-390)
- [To 3.8.0](#to-380)
- [To 3.7.3](#to-373)
- [To 3.7.2](#to-372)
- [To 3.7.1](#to-371)
- [To 3.7.0](#to-370)
- [To 3.6.0](#to-360)
- [To 3.5.2](#to-352)
- [To 3.5.1](#to-351)
- [To 3.5.0](#to-350)
- [To 3.4.8](#to-348)
- [From 3.4.6 to 3.4.7](#from-346-to-347)
- [From 3.4.5 to 3.4.6](#from-345-to-346)
  - [Notes](#notes)
- [From 3.4.4 to 3.4.5](#from-344-to-345)
- [Upgrading to 3.4.4 (2026-08-19)](#upgrading-to-344-2026-08-19)
- [Upgrading to 3.4.3 (2026-08-18)](#upgrading-to-343-2026-08-18)
- [Upgrading to 3.4.2 (2026-08-07)](#upgrading-to-342-2026-08-07)
- [Upgrading to 3.4.1 (2026-08-07)](#upgrading-to-341-2026-08-07)
- [Upgrading to 3.4.0 (2026-08-04)](#upgrading-to-340-2026-08-04)
  - [UiKit composition (REQ-UI-001-kit)](#uikit-composition-req-ui-001-kit)
  - [FormKitBundle (admin forms)](#formkitbundle-admin-forms)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)
- [Upgrading to 3.3.1 (2026-08-03)](#upgrading-to-331-2026-08-03)
- [Upgrading to 3.3.0 (2026-08-03)](#upgrading-to-330-2026-08-03)
  - [Prefer canonical security keys (REQ-UI-002)](#prefer-canonical-security-keys-req-ui-002)
  - [Prefer `dashboard.css_framework` (REQ-UI-001)](#prefer-dashboardcss_framework-req-ui-001)
  - [Integrator checklist](#integrator-checklist)
- [Upgrading to 3.2.2 (2026-07-30)](#upgrading-to-322-2026-07-30)
  - [Optional: use your project layout](#optional-use-your-project-layout)
  - [Template overrides (REQ-TWIG-001)](#template-overrides-req-twig-001)
- [Upgrading to 3.2.1 (2026-07-29)](#upgrading-to-321-2026-07-29)
- [Upgrading to 3.2.0 (2026-07-22)](#upgrading-to-320-2026-07-22)
  - [Breaking: translation domain rename (REQ-I18N-003)](#breaking-translation-domain-rename-req-i18n-003)
- [Upgrading to 3.1.4 (2026-07-16)](#upgrading-to-314-2026-07-16)
  - [Contributors / maintainers](#contributors--maintainers)
  - [Applications](#applications)
- [Upgrading to 3.1.3 (2026-07-16)](#upgrading-to-313-2026-07-16)
- [Upgrading to 3.1.2 (2026-07-14)](#upgrading-to-312-2026-07-14)
  - [Async mode (`async: true`)](#async-mode-async-true)
  - [Custom code](#custom-code)
  - [Query tracking](#query-tracking)
  - [Statistics cache](#statistics-cache)
- [Upgrading to 3.1.1 (2026-07-09)](#upgrading-to-311-2026-07-09)
- [Upgrading to 3.1.0 (2026-07-09)](#upgrading-to-310-2026-07-09)
- [Upgrading to 3.0.1 (2026-07-09)](#upgrading-to-301-2026-07-09)
- [Upgrading to 3.0.0 (2026-06-30)](#upgrading-to-300-2026-06-30)
- [Upgrading to 2.0.21 (2026-06-30)](#upgrading-to-2021-2026-06-30)
- [Upgrading to 2.0.20 (2026-06-09)](#upgrading-to-2020-2026-06-09)
- [Upgrading to 2.0.19 (2026-06-09)](#upgrading-to-2019-2026-06-09)
- [Upgrading to 2.0.18 (2026-04-15)](#upgrading-to-2018-2026-04-15)
- [Upgrading to 2.0.17 (2026-04-13)](#upgrading-to-2017-2026-04-13)
- [Upgrading to 2.0.16 (2026-04-13)](#upgrading-to-2016-2026-04-13)
- [Upgrading to 2.0.15 (2026-03-24)](#upgrading-to-2015-2026-03-24)
- [Upgrading to 2.0.14 (2026-03-09)](#upgrading-to-2014-2026-03-09)
- [Upgrading to 2.0.13 (2026-03-02)](#upgrading-to-2013-2026-03-02)
- [Upgrading to 2.0.12 (2026-02-02)](#upgrading-to-2012-2026-02-02)
- [Upgrading to 2.0.11 (2026-02-12)](#upgrading-to-2011-2026-02-12)
- [Upgrading to 2.0.10 (2026-02-03)](#upgrading-to-2010-2026-02-03)
- [Upgrading to 2.0.9 (2026-02-02)](#upgrading-to-209-2026-02-02)
- [Upgrading to 2.0.8 (2026-01-28)](#upgrading-to-208-2026-01-28)
- [Upgrading to 2.0.7 (2026-01-30)](#upgrading-to-207-2026-01-30)
- [Upgrading to 2.0.6 (2026-01-30)](#upgrading-to-206-2026-01-30)
- [Upgrading to 2.0.5 (2026-01-28)](#upgrading-to-205-2026-01-28)
- [Upgrading to 2.0.4 (2026-01-28)](#upgrading-to-204-2026-01-28)
- [Upgrading to 2.0.3 (2026-01-29)](#upgrading-to-203-2026-01-29)
- [Upgrading to 2.0.2 (2026-01-29)](#upgrading-to-202-2026-01-29)
- [Upgrading to 2.0.1 (2026-01-28)](#upgrading-to-201-2026-01-28)
- [Upgrading to 2.0.0 (2026-01-28)](#upgrading-to-200-2026-01-28)
  - [Also in 2.0.0: Schema sync, drop-obsolete, collector diagnostics](#also-in-200-schema-sync-drop-obsolete-collector-diagnostics)
- [Upgrading to 1.0.8 (2026-01-27)](#upgrading-to-108-2026-01-27)
  - [Default Environments Now Include Production](#default-environments-now-include-production)
- [Upgrading to 1.0.7 (2026-01-27)](#upgrading-to-107-2026-01-27)
  - [Enhanced Debug Logging and Test Coverage](#enhanced-debug-logging-and-test-coverage)
- [Upgrading to 1.0.6 (2026-01-27)](#upgrading-to-106-2026-01-27)
  - [Symfony 7 Compatibility and Test Coverage](#symfony-7-compatibility-and-test-coverage)
- [Upgrading to 1.0.5 (2026-01-27)](#upgrading-to-105-2026-01-27)
  - [Bug Fix](#bug-fix)
- [Upgrading to 1.0.4 (2026-01-27)](#upgrading-to-104-2026-01-27)
  - [Bug Fix and Test Coverage](#bug-fix-and-test-coverage)
- [Upgrading to 1.0.3 (2026-01-27)](#upgrading-to-103-2026-01-27)
  - [Bug Fix](#bug-fix-1)
- [Upgrading to 1.0.2 (2026-01-27)](#upgrading-to-102-2026-01-27)
  - [Bug Fixes and Improvements](#bug-fixes-and-improvements)
- [Upgrading to 1.0.1 (2026-01-27)](#upgrading-to-101-2026-01-27)
  - [Performance Optimizations and Dependency Management](#performance-optimizations-and-dependency-management)
- [Upgrading to 1.0.0 (2026-01-27)](#upgrading-to-100-2026-01-27)
  - [Sub-Request Tracking Support](#sub-request-tracking-support)
- [Upgrading to 0.0.7 (2026-01-27)](#upgrading-to-007-2026-01-27)
  - [Enhanced Environment Detection and Collector Display](#enhanced-environment-detection-and-collector-display)
- [Upgrading to 0.0.6 (2026-01-27)](#upgrading-to-006-2026-01-27)
  - [Test Coverage Improvement](#test-coverage-improvement)
- [Upgrading to 0.0.5 (2026-01-27)](#upgrading-to-005-2026-01-27)
  - [Compatibility Fix](#compatibility-fix)
- [Upgrading to 0.0.4 (2026-01-27)](#upgrading-to-004-2026-01-27)
  - [Bug Fix](#bug-fix-2)
- [Upgrading to 0.0.3 (2026-01-27)](#upgrading-to-003-2026-01-27)
  - [Compatibility Fix](#compatibility-fix-1)
- [Upgrading to 0.0.2 (2026-01-27)](#upgrading-to-002-2026-01-27)
  - [New Features Overview](#new-features-overview)
  - [Database Schema Changes](#database-schema-changes)
  - [New Configuration Options](#new-configuration-options)
  - [Migration Steps](#migration-steps-16)
  - [Breaking Changes](#breaking-changes)
  - [Testing Your Upgrade](#testing-your-upgrade)
  - [Troubleshooting](#troubleshooting-13)
- [Upgrading to 0.0.1 (2026-01-26)](#upgrading-to-001-2026-01-26)
  - [New Features Overview](#new-features-overview-1)
  - [Database Schema Changes](#database-schema-changes-1)
  - [New Configuration Options](#new-configuration-options-1)
  - [New Commands](#new-commands)
  - [Enhanced Command: `nowo:performance:set-route`](#enhanced-command-nowoperformanceset-route)
  - [Dashboard Changes](#dashboard-changes)
  - [Web Profiler Integration](#web-profiler-integration)
  - [Optional Dependencies](#optional-dependencies)
  - [Testing Your Upgrade](#testing-your-upgrade-1)
  - [Troubleshooting](#troubleshooting-14)

## Unreleased

## To 4.0.1

From **4.0.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 4.0.0

```bash
composer require nowo-tech/performance-bundle:^4.0 -W
```

4.0 contains only changes that 3.x announced through deprecations: an application that runs 3.19 without deprecation
notices from this bundle, and does not call the accessors deprecated without a runtime notice (listed below), upgrades
without code changes. Same PHP (8.2–8.5) and Symfony (7.4 / 8.x) ranges, same database matrix, no new feature. After
4.0.0 is released, the 3.x line receives security fixes for 6 months: fixes rated Moderate and above are backported to
the last 3.x minor; Low ones are fixed in 4.x only.

### Before you upgrade

On **3.19.0**, run your test suite and one deploy cycle, then clear every deprecation of this bundle:

| 3.x deprecation notice (exact text, abbreviated) | Since | What to change |
| --- | --- | --- |
| `The notification channel "…" (service "…") implements only NotificationChannelInterface, whose send(PerformanceAlert, RouteData\|AfterMetricsRecordedEvent) form is removed in 4.0. …` (container build) | 3.19.0 | [Notification channels](#notification-channels-implementors) |
| `RouteDataWithAggregates::getAccessRecords() returning a Doctrine Collection is deprecated; use getAccessRecordList() …` | 3.19.0 | [Access records](#access-records-callers-of-getaccessrecords) |
| `The "nowo_performance.dashboard.enabled" option is deprecated, use "nowo_performance.web_ui.enabled" instead (REQ-UI-003).` (and the same for `dashboard.path`, `dashboard.prefix`, `dashboard.layout_template`, `dashboard.css_framework`, `dashboard.template`) | 3.15.0 | [Configuration keys](#configuration-keys) |
| `The "query_tracking_threshold" option at path "nowo_performance.query_tracking_threshold" is deprecated and ignored …` | 3.6.0 | Delete the key. |
| `The layout "…" does not render the UiKit canonical blocks (nowo_ui_page_header, nowo_ui_content, ...); it is wrapped in the deprecated bridge "@NowoPerformanceBundle/Performance/_legacy_layout.html.twig" …` | 3.15.0 | [Layout](#layout) |
| `The option "submit_attr_class" is deprecated and ignored: the delete button is a UiKit Action (theme slots).` | 3.15.0 | Stop passing the option to `DeleteRecordType`. |

These were deprecated **without a runtime notice**: search your code for them.

- `getRouteData()` on `AfterMetricsRecordedEvent`, `BeforeRecordDeletedEvent`, `BeforeRecordReviewedEvent`,
  `AfterRecordReviewedEvent` (since 3.17.0): use `getRouteDataId()`, `getRouteName()`, `getEnv()` or
  `getRouteMetrics()` (a `RouteMetricsSnapshot`).
- `nowo_performance.dashboard.roles` (documented as deprecated, mapped to `security.access_roles`): move the list to
  `security.access_roles`. 3.19's "Preparing for 4.0" did not list this key; the removal follows the rule that 4.0
  removes every 3.x deprecation, and a leftover key fails the build (below).
- The Twig components `nowo_performance.Statistics`, `.Filters`, `.Charts`, `.RoutesTable` (`{{ component(…) }}`,
  since 3.15.0), the form type `Form\ChartFiltersType` (since 3.15.0) and `Helper\LogHelper` (since 3.8).

### Notification channels (implementors)

`Notification\NotificationChannelInterface` is removed. `RouteMetricsNotificationChannelInterface` no longer extends
it: it declares `sendRouteMetrics()`, `isEnabled()` and `getName()` itself, and `send(PerformanceAlert,
RouteData|AfterMetricsRecordedEvent)` is gone. Your channel receives a framework-free `RouteMetricsSnapshot`, never the
`RouteData` entity or the event. The built-in email and webhook (Slack, Teams, JSON) channels moved to the new
interface; their payloads are unchanged.

Before (3.x):

```php
use Nowo\PerformanceBundle\Entity\RouteData;
use Nowo\PerformanceBundle\Event\AfterMetricsRecordedEvent;
use Nowo\PerformanceBundle\Notification\NotificationChannelInterface;
use Nowo\PerformanceBundle\Notification\PerformanceAlert;

final class SlackOpsChannel implements NotificationChannelInterface
{
    public function send(PerformanceAlert $alert, RouteData|AfterMetricsRecordedEvent $context): bool
    {
        $route = $context instanceof AfterMetricsRecordedEvent ? $context->getRouteData() : $context;
        $time  = $context instanceof AfterMetricsRecordedEvent ? $context->getRequestTime() : null;

        return $this->post($alert->getMessage(), $route->getName(), $route->getEnv(), $time);
    }

    public function isEnabled(): bool { return true; }

    public function getName(): string { return 'slack_ops'; }
}
```

After (4.0; also works on 3.17–3.19 if you keep a `send()` delegating to `sendRouteMetrics()` there):

```php
use Nowo\PerformanceBundle\Model\RouteMetricsSnapshot;
use Nowo\PerformanceBundle\Notification\PerformanceAlert;
use Nowo\PerformanceBundle\Notification\RouteMetricsNotificationChannelInterface;

final class SlackOpsChannel implements RouteMetricsNotificationChannelInterface
{
    public function sendRouteMetrics(PerformanceAlert $alert, RouteMetricsSnapshot $route): bool
    {
        // $route->requestTime / totalQueries / memoryUsage / isNew are set when the alert comes from a recording
        return $this->post($alert->getMessage(), $route->routeName, $route->env, $route->requestTime);
    }

    public function isEnabled(): bool { return true; }

    public function getName(): string { return 'slack_ops'; }
}
```

Keep the tag `nowo_performance.notification_channel` on the service. What changes for you:

- move the body of `send()` to `sendRouteMetrics()`, read the snapshot's public properties (`routeDataId`,
  `routeName`, `env`, `httpMethod`, `reviewed`, `reviewedAt`, `reviewedBy`, `queriesImproved`, `timeImproved`,
  `lastAccessedAt`, plus `isNew`, `requestTime`, `totalQueries`, `memoryUsage` for a just-recorded access) instead of
  the entity and the event, and delete `send()` and the `RouteData` / `AfterMetricsRecordedEvent` imports;
- `isEnabled()` and `getName()` stay as they are;
- if the channel changed bundle data through the entity it received, it must now do that itself by
  `$route->routeDataId` (a DQL / DBAL `UPDATE`); nothing the channel does is flushed by the bundle.

**A channel still written for the removed interface fails the container build** (it would otherwise be dropped
silently and its alerts would stop): a tagged service, a class registered by resource autodiscovery
(`App\: resource: ../src/`), a class tagged only by `#[AutoconfigureTag('nowo_performance.notification_channel')]`, an
explicit `services.yaml` override of an autodiscovered class, or a decorator of a channel, when it still implements
`NotificationChannelInterface`. The `LogicException` names the
service and points here. Decorating a built-in channel is unchanged: decorate the service id and implement
`RouteMetricsNotificationChannelInterface`.

`NotificationService::sendAlert(PerformanceAlert, RouteData|AfterMetricsRecordedEvent)` is unchanged (it is called by
the bundle's alert subscriber; it hands every channel one `RouteMetricsSnapshot` of the context).

### Access records (callers of `getAccessRecords()`)

`Model\RouteDataWithAggregates::getAccessRecords()` returns a `list<RouteDataRecord>` (a PHP array) instead of a
Doctrine `Collection`, and no longer triggers a deprecation. `getAccessRecordList()` (3.19) stays and returns the same
list.

| 3.x call on the `Collection` | 4.0 |
| --- | --- |
| `$row->getAccessRecords()->toArray()` | `$row->getAccessRecords()` |
| `$row->getAccessRecords()->count()`, `count($row->getAccessRecords())` | `count($row->getAccessRecords())` |
| `$row->getAccessRecords()->isEmpty()` | `$row->getAccessRecords() === []` |
| `->first()`, `->last()` | `$records[0] ?? null`, `$records === [] ? null : $records[array_key_last($records)]` |
| `->filter($fn)`, `->map($fn)` | `array_values(array_filter($records, $fn))`, `array_map($fn, $records)` |
| `foreach ($row->getAccessRecords() as $record)` | unchanged |
| Twig `row.accessRecords\|length`, `for record in row.accessRecords` | unchanged |

The keys are `0…n-1` (the `Collection` kept the ORM keys). `Entity\RouteData::getAccessRecords()` (the entity itself)
still returns its `Collection`.

### Event accessors

`getRouteData()` is removed from `AfterMetricsRecordedEvent`, `BeforeRecordDeletedEvent`, `BeforeRecordReviewedEvent`
and `AfterRecordReviewedEvent`. Use `getRouteDataId()`, `getRouteName()`, `getEnv()` or `getRouteMetrics()`; the
constructors are unchanged.

### Configuration keys

A removed key now fails the container build with an `InvalidConfigurationException` that names its replacement:

| Removed key | Deprecated since | Use instead |
| --- | --- | --- |
| `query_tracking_threshold` | 3.6.0 | nothing (it never had any effect) |
| `dashboard.enabled` | 3.15.0 | `web_ui.enabled` |
| `dashboard.prefix` + `dashboard.path` | 3.15.0 | `web_ui.path_prefix` (= prefix + path, e.g. `/admin/performance`) |
| `dashboard.layout_template` | 3.15.0 | `web_ui.layout_template` |
| `dashboard.css_framework`, `dashboard.template` | 3.15.0 | `nowo_ui_kit.css_framework` (the bundle no longer copies them to `nowo_ui_kit`) |
| `dashboard.roles` | documented as deprecated in 3.x | `security.access_roles` |

The other `dashboard.*` keys (`enable_record_management`, `enable_review_system`, `date_formats`,
`auto_refresh_interval`, `enable_ranking_queries`) are unchanged. The container parameters
`nowo_performance.dashboard.enabled`, `.path`, `.prefix`, `.roles`, `.layout_template`, `.css_framework`, `.template`
and `nowo_performance.query_tracking_threshold` still exist: the first ones are fed from `web_ui.*` /
`security.access_roles` as in 3.x; `.css_framework` is always `bootstrap5`, `.template` `bootstrap` and
`query_tracking_threshold` `0` (their former defaults).

### Layout

The bridge `Performance/_legacy_layout.html.twig`, which wrapped a 3.14 layout (a project `base.html.twig` with
`body` / `stylesheets` / `javascripts` but no UiKit canonical blocks), is removed, together with
`PerformancePages::LEGACY_LAYOUT_BRIDGE`, `PerformancePages::LEGACY_LAYOUT_VARIABLE`, `PerformancePages::legacyLayout()`
and the Twig variable `nowo_performance_legacy_layout`. A `web_ui.layout_template` that does not render the canonical
blocks now fails with a `LogicException` when a dashboard page renders (instead of a page without content). Render the
canonical blocks (or extend `@NowoUiKit/layout/admin.html.twig`, or a one-file bridge as in UiKit
`layout/_bridge.html.twig`), or set `web_ui.layout_template: null` to use `nowo_ui_kit.layouts.admin`.

### Deprecated

| Deprecated in 4.0 (removed in a future major) | Use instead |
| --- | --- |
| `Repository\RouteDataRepository::deleteById(int $id)` | `Service\RouteDataWriterInterface::delete(int $id)` |
| `Repository\RouteDataRepository::markAsReviewed($id, $queriesImproved, $timeImproved, $reviewedBy, $reviewedAt)` | `Service\RouteDataWriterInterface::markAsReviewed($id, $queriesImproved, $timeImproved, $reviewedBy, $reviewedAt, $saveAccessRecords = null)` |

Both repository methods trigger a deprecation notice and still `flush()` the manager that maps `RouteData` (your default
manager with `connection: default`), committing every change your unit of work holds; the writer (autowire
`RouteDataWriterInterface`) writes through the bundle's private entity manager, so your pending changes stay pending
and your own `flush()` still writes them. If your code relied on the repository method also flushing your own changes,
flush your manager yourself after the call. This is an accepted exception to REQ-ARCH-001 rule 6 (owner decision,
2026-11-23): the methods have been host-callable since 3.x, so removing their flush silently would break hosts.

### Removed

| Removed | Deprecated since | Replacement |
| --- | --- | --- |
| `Notification\NotificationChannelInterface` (and its `send(PerformanceAlert, RouteData\|AfterMetricsRecordedEvent)`) | 3.19.0 (entity form since 3.17.0) | `Notification\RouteMetricsNotificationChannelInterface::sendRouteMetrics(PerformanceAlert, RouteMetricsSnapshot)` |
| `send()` of `EmailNotificationChannel` and `WebhookNotificationChannel` | 3.19.0 | their `sendRouteMetrics()` |
| `RouteDataWithAggregates::getAccessRecords(): Collection` | 3.19.0 | `getAccessRecords(): list<RouteDataRecord>` / `getAccessRecordList()` |
| `getRouteData()` on the four route events | 3.17.0 | `getRouteDataId()`, `getRouteName()`, `getEnv()`, `getRouteMetrics()` |
| Twig components `nowo_performance.Statistics`, `.Filters`, `.Charts`, `.RoutesTable` (`Twig\Component\*Component`, `components/*.html.twig`) | 3.15.0 | the dashboard pages (`web_ui.templates.<page>` overrides, data blocks in [TEMPLATES](TEMPLATES.md)) |
| `Form\ChartFiltersType` | 3.15.0 | none (only the Charts component used it) |
| `Helper\LogHelper` | 3.8 | inject a `Psr\Log\LoggerInterface` |
| Configuration keys above | 3.6.0 / 3.15.0 | see [Configuration keys](#configuration-keys) |
| `DeleteRecordType` option `submit_attr_class` (passing it now throws `UndefinedOptionsException`) | 3.15.0 | none (UiKit Action theme slots) |
| Layout bridge `Performance/_legacy_layout.html.twig` and its `PerformancePages` constants / method | 3.15.0 | see [Layout](#layout) |

`symfony/ux-twig-component` is no longer suggested (nothing in the bundle uses it any more); `DependencyChecker` and
`nowo:performance:check-dependencies` still report whether it is installed.

### Unchanged in 4.0

- **Dashboard and CLI writes.** The dashboard actions (review, delete, the per-route access-record switch) and
  `nowo:performance:rebuild-aggregates` still flush the entity manager named by `connection`, inside their own
  (admin / CLI) request, as in 3.x; metrics recording keeps its private manager. Give the bundle its own manager
  (`connection: performance`) to keep these writes out of your unit of work. 4.0 does not move them: they are
  an accepted exception to REQ-ARCH-001 rule 6 (owner decision, 2026-11-23), because they are the bundle's own
  admin-screen and console-command writes, never called inside your unit of work. Since 4.0 the dashboard delete and
  review write through the bundle's private manager (`RouteDataWriterInterface`).
- `RouteDataRepository::deleteById()` and `markAsReviewed()` keep their 3.x behaviour (they flush the manager that maps
  `RouteData`) and are deprecated: see [Deprecated](#deprecated).
- `NotificationService::sendAlert()`, `RouteMetricsSnapshot::fromRouteData()` / `fromRecordedEvent()` /
  `fromContext()`, `RouteDataWithAggregates::getRouteData()` and the event constructors keep their signatures.
- The Twig globals `nowo_performance_layout_template` and `nowo_performance_css_framework` stay (no bundle page reads
  them); `nowo_performance_css_framework` is now always `bootstrap5`, since its source key `dashboard.css_framework`
  was removed: read `nowo_ui_kit.css_framework` instead.
- The classes listed as open in [USAGE — Extension points](USAGE.md#extension-points-non-final-classes) stay
  non-final.

### 3.x support

The 3.x line (branch `3.x`) receives security fixes for 6 months after 4.0.0: Moderate and higher are backported to
the last 3.x minor as a patch; Low ones are fixed in 4.x only, with the advice to upgrade.

## To 3.19.0

From **3.18.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.19.0

Backwards compatible. 3.19.0 announces what 4.0 removes.

- **Notification channels.** `NotificationChannelInterface` is deprecated. A host channel that implements only it triggers one deprecation notice when the container is built ("The notification channel ... implements only NotificationChannelInterface ..."). Fix: implement `RouteMetricsNotificationChannelInterface` and move the body of `send()` to `sendRouteMetrics(PerformanceAlert, RouteMetricsSnapshot)`. Until 4.0 the inherited `send()` must still exist; delegate it with `RouteMetricsSnapshot::fromContext($context)`.
- **Access records.** `RouteDataWithAggregates::getAccessRecords()` (a Doctrine `Collection`) triggers a deprecation when called. Use `getAccessRecordList()` (a list of `RouteDataRecord`); in 4.0 `getAccessRecords()` returns that list.
- **Host flush.** Performance does not flush the application's pending changes when it records metrics: it writes through its own private entity manager on the same connection, so there is no host-flush probe and nothing to migrate. Only the dashboard actions (delete, mark as reviewed, per-route access-record switch) flush the configured manager, inside the dashboard request.
- **Floor.** `nowo-tech/transaction-doctrine` is now `^1.9`.

### Preparing for 4.0

4.0 contains only the deprecations announced in 3.x (the channel interface, the `Collection` return, event `getRouteData()`, Twig components, `ChartFiltersType`, `LogHelper`, deprecated keys). Run your test suite and a deploy cycle on 3.19.0, fix every deprecation it reports, then upgrade. 1.x-style support continues for the 3.x line for 6 months after 4.0: Moderate and higher security fixes are backported.

## To 3.18.0

From **3.17.0**:

```bash
composer update nowo-tech/performance-bundle
```

### Unique route rows (REQ-RUNTIME-003)

`routes_data` gets the unique constraint `uniq_route_env_name` on (`env`, `name`); it replaces the non-unique index
`idx_route_env_name` on the same columns. Releases up to 3.17 could store one route twice when two workers recorded
its first request at the same time, so existing tables may hold duplicates that must be merged before the constraint
can be created.

Each duplicated route is merged into its oldest row (lowest id):

- the access records of the other rows are moved to it;
- it keeps the latest `last_accessed_at` of the group;
- `save_access_records` is AND-ed over the group: if any row had "do not save access records", the merged route keeps
  it;
- `reviewed` is OR-ed over the group, and `reviewed_at`, `reviewed_by`, `queries_improved` and `time_improved` come
  from the most recently reviewed row;
- its HTTP method and parameters stay as they were, and the other rows are deleted.

**Bundle commands (recommended).** Run `php bin/console nowo:performance:sync-schema` (or
`nowo:performance:create-table --update`):

- Each route is merged in its own transaction, after locking the group's rows in id order (`SELECT … FOR UPDATE`).
  A worker that records a request for a duplicate row meanwhile waits, then fails on the foreign key; the metrics write
  unit then runs again on the kept row. No access record is deleted with a duplicate.
- The commands can still race with live traffic: a new duplicate can be inserted between the merge and
  `CREATE UNIQUE INDEX`. The command then merges and tries once more; if that fails too, it **exits with a failure**.
  Run it again (it resumes), or run it while traffic is low.
- The old `idx_route_env_name` index is left in place (harmless); drop it when convenient.

**Doctrine Migrations.** `doctrine:migrations:diff` generates `DROP INDEX idx_route_env_name` and
`CREATE UNIQUE INDEX uniq_route_env_name ON routes_data (env, name)`. Put the merge **before** the
`CREATE UNIQUE INDEX` in that migration, and run it while traffic is low: the SQL takes no row locks, and until the
unique index exists a new duplicate can still be inserted. Replace `routes_data` / `routes_data_records` if you
configured `table_name`.

```sql
-- MySQL / MariaDB
CREATE TEMPORARY TABLE perf_route_group AS
    SELECT d.id AS member_id, k.keep_id
    FROM routes_data d
    INNER JOIN (SELECT env, name, MIN(id) AS keep_id FROM routes_data
                WHERE env IS NOT NULL AND name IS NOT NULL GROUP BY env, name HAVING COUNT(*) > 1) k
        ON k.env = d.env AND k.name = d.name;
CREATE TEMPORARY TABLE perf_route_review AS
    SELECT keep_id, member_id AS src_id FROM (
        SELECT p.keep_id, p.member_id,
               ROW_NUMBER() OVER (PARTITION BY p.keep_id ORDER BY d.reviewed_at IS NULL, d.reviewed_at DESC, d.id DESC) AS rn
        FROM perf_route_group p INNER JOIN routes_data d ON d.id = p.member_id
        WHERE d.reviewed = 1) ranked
    WHERE rn = 1;
UPDATE routes_data_records r INNER JOIN perf_route_group p ON p.member_id = r.route_data_id AND p.member_id <> p.keep_id
    SET r.route_data_id = p.keep_id;
UPDATE routes_data keep_row
    INNER JOIN (SELECT p.keep_id, MAX(d.last_accessed_at) AS last_at, MIN(d.save_access_records) AS save_all
                FROM perf_route_group p INNER JOIN routes_data d ON d.id = p.member_id GROUP BY p.keep_id) m
        ON m.keep_id = keep_row.id
    SET keep_row.last_accessed_at = m.last_at, keep_row.save_access_records = m.save_all;
UPDATE routes_data keep_row
    INNER JOIN perf_route_review rv ON rv.keep_id = keep_row.id
    INNER JOIN routes_data src ON src.id = rv.src_id
    SET keep_row.reviewed = 1, keep_row.reviewed_at = src.reviewed_at, keep_row.reviewed_by = src.reviewed_by,
        keep_row.queries_improved = src.queries_improved, keep_row.time_improved = src.time_improved;
DELETE d FROM routes_data d INNER JOIN perf_route_group p ON p.member_id = d.id AND p.member_id <> p.keep_id;
DROP TEMPORARY TABLE perf_route_review;
DROP TEMPORARY TABLE perf_route_group;

-- PostgreSQL
CREATE TEMPORARY TABLE perf_route_group AS
    SELECT d.id AS member_id, k.keep_id
    FROM routes_data d
    INNER JOIN (SELECT env, name, MIN(id) AS keep_id FROM routes_data
                WHERE env IS NOT NULL AND name IS NOT NULL GROUP BY env, name HAVING COUNT(*) > 1) k
        ON k.env = d.env AND k.name = d.name;
CREATE TEMPORARY TABLE perf_route_review AS
    SELECT DISTINCT ON (p.keep_id) p.keep_id, p.member_id AS src_id
    FROM perf_route_group p INNER JOIN routes_data d ON d.id = p.member_id
    WHERE d.reviewed
    ORDER BY p.keep_id, d.reviewed_at IS NULL, d.reviewed_at DESC, d.id DESC;
UPDATE routes_data_records r SET route_data_id = p.keep_id
    FROM perf_route_group p WHERE p.member_id = r.route_data_id AND p.member_id <> p.keep_id;
UPDATE routes_data keep_row SET last_accessed_at = m.last_at, save_access_records = m.save_all
    FROM (SELECT p.keep_id, MAX(d.last_accessed_at) AS last_at, BOOL_AND(d.save_access_records) AS save_all
          FROM perf_route_group p INNER JOIN routes_data d ON d.id = p.member_id GROUP BY p.keep_id) m
    WHERE m.keep_id = keep_row.id;
UPDATE routes_data keep_row SET reviewed = TRUE, reviewed_at = src.reviewed_at, reviewed_by = src.reviewed_by,
        queries_improved = src.queries_improved, time_improved = src.time_improved
    FROM perf_route_review rv INNER JOIN routes_data src ON src.id = rv.src_id
    WHERE rv.keep_id = keep_row.id;
DELETE FROM routes_data d USING perf_route_group p WHERE p.member_id = d.id AND p.member_id <> p.keep_id;
DROP TABLE perf_route_review;
DROP TABLE perf_route_group;
```

### DBAL 4 required

`doctrine/dbal` is narrowed to `^4.0`. Earlier releases allowed `^3.8.2`, but the query-tracking middleware only works
with the DBAL 4 driver interface: a DBAL 3 host failed with a fatal error on its first database connection. If you are
still on DBAL 3, Composer keeps you on 3.17 until you upgrade DBAL.

### Concurrency behaviour

- New runtime dependencies: `nowo-tech/transaction-contract` ^1.0 and `nowo-tech/transaction-doctrine` ^1.4. No bundle
  has to be registered; when the host registers `NowoTransactionDoctrineBundle`, its `conflict_response` (409 or 503,
  `retry_after`) also drives the dashboard's conflict answer.
- A dashboard write that meets a database lock conflict now answers **409** (with `Retry-After` and `CONFLICT_001`,
  or `CONFLICT_002` without `Retry-After` after a partial purge) through the host's error page, instead of redirecting
  with an error flash. Customise it with the host's `error409.html.twig` (or `error.html.twig`).
- On the `kernel.terminate` path a lock wait timeout is reported once and not replayed (the worker already waited for
  the lock); deadlocks are replayed. With `async: true` the Messenger handler replays every lock-conflict kind.
- `rebuild-aggregates --batch-size` is capped at 10,000.
- Lost metrics and request-id races are logged at **warning** level even with `enable_logging: false`; filter the
  `performance` channel / `bundle` context if needed.
- `RebuildAggregatesCommand` no longer uses its repository constructor arguments (kept, optional, for backward
  compatibility).

See [CONCURRENCY.md](CONCURRENCY.md).

## To 3.17.0

From **3.16.1**:

```bash
composer update nowo-tech/performance-bundle
```

To the next minor (3.17.0): no action needed; events and notifications behave as before.

- In event listeners, prefer `getRouteDataId()`, `getRouteName()`, `getEnv()` or `getRouteMetrics()` over `getRouteData()` (deprecated, removed in 4.0).
- Custom notification channels: implement `RouteMetricsNotificationChannelInterface` and delegate `send()` to `sendRouteMetrics()` (example in [NOTIFICATIONS](NOTIFICATIONS.md#creating-custom-channels)).
- Rule 6 (unchanged): dashboard writes and `nowo:performance:rebuild-aggregates` flush the manager named by `connection`; set a dedicated manager to keep them out of your unit of work.

## To 3.16.1

From **3.16.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.16.0

From **3.15.3**:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

**The bundle no longer flushes your entity manager.** Up to 3.15.3, sync recording (`async: false`, the default)
persisted the metrics with the entity manager named by `connection` (default: your **default** entity manager) and
flushed it at `kernel.terminate`, which also committed every change your code had left unflushed in that manager.
From 3.16.0 metrics are written through a private entity manager on the same connection, so only the bundle's own
rows are written.

**If you cannot upgrade yet**, avoid the terminate-time flush in older versions either by setting `async: true`
**and routing `Nowo\PerformanceBundle\Message\RecordMetricsMessage` to an asynchronous Messenger transport** (not
`sync://`, and not left unrouted: in both cases the handler runs inside the request and still flushes your entity
manager), or by pointing `connection` at a **dedicated entity manager that maps only the bundle's entities**.

- If some code of yours modified or persisted entities **without calling `flush()`** and the data was nevertheless
  saved, it was saved by this bundle by accident. Those changes are no longer written: add the missing `flush()`.
- The bundle no longer calls `ManagerRegistry::resetManager()` on your entity manager when it is closed.
- `PerformanceMetricsService::getEntityManager()` still returns the configured manager (reads, dashboard actions).
  A new optional last constructor argument `?MetricsEntityManagerFactory $writeEntityManagerFactory` lets you
  customise how the private write manager is created.
- **`AfterMetricsRecordedEvent::getRouteData()` now belongs to the private manager**, which is cleared right after the
  event. Treat it as read-only. A listener that `persist()`s it into your entity manager now inserts a **second
  `routes_data` row** for the same route, and changes to it are no longer saved by your `flush()` (before 3.16.0 the
  entity was managed by your manager). Use the new scalar accessors `getRouteDataId()`, `getRouteName()` and
  `getEnv()`. To change bundle data, run a DQL / DBAL `UPDATE` by id, or dispatch a message that carries
  `getRouteDataId()`. **Never call `flush()` on your application's entity manager from this listener:** it runs at
  `kernel.terminate` in sync mode and would commit the changes the request left pending. See
  [EVENTS.md](EVENTS.md#aftermetricsrecordedevent).
- Doctrine listeners registered on the shared event manager (`onFlush`, `postFlush`, …) now also run for the private
  manager: `$args->getObjectManager()` is the private manager, not the one in the registry. A `postFlush` listener
  that flushes an injected default entity manager would still flush your pending changes. SQL filters enabled on your
  entity manager are not enabled on the private manager (the bundle's own look-ups do not need them).

## To 3.15.3

From **3.15.2**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.15.2

From **3.15.1**:

```bash
composer update nowo-tech/performance-bundle
```

Forms: no action needed. The deprecated `ChartFiltersType` is now a FormKit Type bound to the `performance` profile
(REQ-TWIG-005 rule 11); its fields, ids and markup are unchanged. `nowo-tech/form-kit-bundle` was already a required
dependency; override the dashboard form options through `nowo_form_kit.profiles.performance` (see
[CONFIGURATION.md](CONFIGURATION.md#formkit-profile-performance)).

## To 3.15.1

From **3.15.0**:

```bash
composer update nowo-tech/performance-bundle
```

No action needed when you import `@NowoPerformanceBundle/Resources/config/routes.yaml` (as documented). If the dashboard only appeared through Symfony's default `controllers: { resource: routing.controllers }` (Symfony >= 7.3, without `web_ui.path_prefix`), add that import: the bundle controller is no longer registered there (REQ-SF-004 rule 7).

## To 3.15.0

From **3.14.1**:

```bash
composer update nowo-tech/performance-bundle
```

From **3.14.1**:

```bash
composer update nowo-tech/performance-bundle nowo-tech/ui-kit-bundle
php bin/console assets:install
```

### Template contract (REQ-UI-003)

The dashboard pages now extend the UiKit page scaffolds and take a view model `page`:

| Page | Template | Scaffold |
| --- | --- | --- |
| Routes | `Performance/index.html.twig` | `@NowoUiKit/page/list.html.twig` |
| Advanced statistics | `Performance/statistics.html.twig` | `@NowoUiKit/page/dashboard.html.twig` |
| Access statistics | `Performance/access_statistics.html.twig` | `@NowoUiKit/page/dashboard.html.twig` |
| Access records | `Performance/access_records.html.twig` | `@NowoUiKit/page/list.html.twig` |
| Diagnose | `Performance/diagnose.html.twig` | `@NowoUiKit/page/show.html.twig` |

Data blocks and view-model fields: [TEMPLATES.md](TEMPLATES.md).

- **Removed templates**: `Performance/base.html.twig`, `Performance/layout.html.twig` and
  `Performance/components/_*` (`_statistics_*`, `_filters_*`, `_charts_*`, `_routes_table_*`, `_paginator`,
  `_dependency_modal`). Overrides of these files under `templates/bundles/NowoPerformanceBundle/` are no longer used:
  delete them and theme UiKit once (`nowo_ui_kit.theme`, `nowo_ui_kit.layouts.admin`), or override one data block with
  `web_ui.templates.<page>`.
- **Page overrides** written for 3.14 (`{% block content %}` of `base.html.twig`) must be rewritten: extend
  `@!NowoPerformanceBundle/Performance/<page>.html.twig` and override a data block (`nowo_ui_list_row`,
  `nowo_ui_list_after`, `nowo_ui_dashboard_cards`, `nowo_ui_show_sections`, …).
- **No CDN, no inline JavaScript.** The bundle no longer loads Bootstrap, Tailwind or Chart.js; the host layout loads
  its CSS framework (and `nowo-ui.css` through UiKit). Charts are inline SVG. Confirmations use the UiKit `<dialog>`
  (UiKit scripts must be loaded: the UiKit document layout and `_bridge` do it).
- **Twig components** (`nowo_performance.Statistics`, `.Filters`, `.Charts`, `.RoutesTable`) are deprecated; `.Charts`
  now links to the chart data JSON instead of drawing a Chart.js chart.

### Configuration

| Before (deprecated) | After |
| --- | --- |
| `dashboard.enabled` | `web_ui.enabled` |
| `dashboard.prefix` + `dashboard.path` (e.g. `/admin` + `/performance`) | `web_ui.path_prefix: '/admin/performance'` |
| `dashboard.layout_template` | `web_ui.layout_template` (`null` = `nowo_ui_kit.layouts.admin`) |
| `dashboard.css_framework`, `dashboard.template` | `nowo_ui_kit.css_framework` |

The deprecated keys keep working (with a deprecation) until 4.0. The container parameters
`nowo_performance.dashboard.path` / `.prefix` now hold `web_ui.path_prefix` / `''` (the route prefix is the same).

- **Layout.** With no layout configured the pages use `nowo_ui_kit.layouts.admin` (instead of the bundle CDN shell). If
  you set `dashboard.layout_template` / `web_ui.layout_template` to your 3.14 project layout (blocks `stylesheets`,
  `body`, `javascripts`), it keeps working through the deprecated bridge `Performance/_legacy_layout.html.twig`; move
  it to `nowo_ui_kit.layouts.admin` (a layout or one-file bridge rendering the UiKit canonical blocks, see UiKit
  `layout/_bridge.html.twig`) and drop the bundle key.
- **CSS stack.** The bundle no longer seeds `nowo_ui_kit.css_framework: bootstrap5` / `icon_set: bootstrap-icons` by
  default; set them in `nowo_ui_kit` (only a host that still sets `dashboard.css_framework` / `dashboard.template`
  gets that value copied there).
- **Form classes.** The form types and the FormKit `performance` profile no longer add `form-control`, `form-select`,
  `btn btn-*` or `mb-2`; your form theme (e.g. `bootstrap_5_layout.html.twig`) adds the framework classes.
- **`DeleteRecordType` `submit_attr_class`** is deprecated and ignored.
- **Access records sorting** also accepts the UiKit `sort` (column key) / `direction` query keys; `sort_by` / `order`
  keep working.

### Literal booleans (security)

`nowo_performance.web_ui.enabled` (and the deprecated `dashboard.enabled`) and `security.allow_unauthenticated` must
be literal `true` / `false`. They decide at container compile time which routes, access checker and CSRF checks are
registered, so an `%env(bool:…)%` value now fails the build with an `InvalidConfigurationException` (env
placeholders are no longer accepted for these keys). Switch per environment with `when@prod:` / `when@dev:` blocks instead:

```yaml
nowo_performance:
    web_ui:
        enabled: true
when@prod:
    nowo_performance:
        web_ui:
            enabled: false
```

### Other

- `symfony/clock` is now required (PSR-20 clock, REQ-DI-001); no configuration needed.
- `PerformanceController` takes three new optional constructor arguments at the end (`pageFactory`, `clock`,
  `translator`); a subclass or a manual definition passing positional arguments keeps working.
- With `symfony/ux-twig-component` installed, the (deprecated) `nowo_performance.*` Twig components are now really
  registered (the former check never matched).
- `nowo:performance:create-table --update` on PostgreSQL / SQLite no longer tries the MySQL-only `MODIFY COLUMN` repair
  of `id`; use Doctrine migrations there. Other column changes still use MySQL syntax (unchanged).
- `NowoPerformanceBundle::boot()` no longer replaces the VarDumper handler in CLI debug runs; set your own handler if
  you relied on dumps going to stderr.

## To 3.14.1

From **3.14.0**:

```bash
composer update nowo-tech/performance-bundle
```

- **`track_user` now stores the user:** the security helper used to be injected as `null` (wiring bug), so access
  records never had `user_identifier` / `user_id` even with `nowo_performance.track_user: true`. If you enabled it,
  user identifiers are now recorded as configured; set `track_user: false` if you do not want that.
- **Environment filter uses the kernel environment:** `nowo_performance.environments` is now matched against
  `kernel.environment` (previously, with the kernel injected as `null`, the request/server `APP_ENV` was used). Both
  are normally the same; check the list if your front controller sets a different kernel environment.

## To 3.14.0

From **3.13.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.13.0

From **3.12.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.12.0

From **3.11.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.11.0

From **3.10.0**:

```bash
composer update nowo-tech/performance-bundle
```

```bash
composer update nowo-tech/performance-bundle
```

**Behaviour changes (security):**

- An empty `nowo_performance.security.access_roles` (or deprecated `dashboard.roles: []` mapped into it) used to
  disable the role check, opening the dashboard to everyone reaching its path. It now **denies**, and with
  `dashboard.enabled: true` the container fails to compile. Configure a role, set `security.access_checker`, set
  `dashboard.enabled: false`, or — dev/demo only — `security.allow_unauthenticated: true`.
- With `dashboard.enabled: true` the container no longer compiles without form CSRF protection. Keep
  `framework.csrf_protection` and `framework.form.csrf_protection` enabled. `symfony/security-csrf` is now a required
  dependency (installed by `composer update`).
- Code that instantiates `PerformanceController` without an access checker and with an empty role list (tests) now gets
  `AccessDeniedException`; pass `accessChecker: new AllowAllPerformanceAccessChecker()` or a role list.
- Default configuration (`ROLE_ADMIN`, CSRF on) is unaffected.

## To 3.10.0

From **3.9.0**:

```bash
composer update nowo-tech/performance-bundle
```

- **Template override (REQ-TWIG-005):** the chart filter selects (`chart-metric`, `chart-days`) in `Performance/components/_charts_bootstrap.html.twig`, `_charts_tailwind.html.twig` and `components/Charts.html.twig` are now rendered from the unmapped `ChartFiltersType` form instead of raw `<select>` markup. `PerformanceController::index()` always passes the new `chartFiltersForm` variable; `ChartsComponent` exposes `filtersForm` (it now takes an optional `FormFactoryInterface` constructor argument, autowired). Ids, option values and the chart script are unchanged, so existing overrides keep working; migrate them to `form_start` / `form_widget` / `form_end` when you touch them.

## To 3.9.0

From **3.8.0**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.8.0

From **3.7.3**:

```bash
composer update nowo-tech/performance-bundle
```

- Bundle logs now go to your Monolog / PSR-3 `logger` instead of `error_log()`: diagnostics at `debug` (only with `nowo_performance.enable_logging: true`), notification failures at `warning`. Route the channel or adjust levels if you relied on the PHP error log.
- `Helper\LogHelper` is deprecated (removed in 4.0). Services that you construct yourself accept an optional last `?LoggerInterface $logger` argument.
- The root `docker-compose.yml` (bundle development only) no longer publishes PostgreSQL on host port 5433; use `docker compose exec` to reach it.

## To 3.7.3

From **3.7.2**:

```bash
composer update nowo-tech/performance-bundle
```

## To 3.7.2

From **3.7.1** — dashboard shows only the active advanced-filters toggle label

```bash
composer update nowo-tech/performance-bundle
```

- No breaking changes. No application upgrade steps.

## To 3.7.1

From **3.7.0** — metrics recorded under FrankenPHP worker, UX Icons detection, translated filter options

```bash
composer update nowo-tech/performance-bundle
```

- No breaking changes. No application upgrade steps.

## To 3.7.0

From **3.6.0** — portable LIKE escaping, webhook redirects disabled, PHPStan in CI, Symfony >=7.4.

```bash
composer update nowo-tech/performance-bundle
```

- **Requirements:** Symfony **7.4** or **8.x** is now required (`^7.4 || ^8.0`, was `^7.0 || ^8.0`). Apps on Symfony 7.0–7.3 must upgrade to 7.4 LTS first (`composer update "symfony/*" --with-all-dependencies`).
- **Webhook notifications:** redirects are no longer followed. If your webhook endpoint answers with a 3xx redirect, configure the final URL directly.

## To 3.6.0

From **3.5.2** — security and fixes - same-host redirects, JS-escaped confirms, correct sub-request metrics, complete locales.

```bash
composer update nowo-tech/performance-bundle
```

- **Clear all records** (`POST /clear`) now requires `dashboard.enable_record_management: true`; set it if you use that button (otherwise it is hidden and the action returns 403).
- Dashboard redirects only follow a same-host `Referer`; other referers fall back to the dashboard.
- `query_tracking_threshold` is deprecated and ignored (it never had any effect): remove it from `nowo_performance` config to silence the deprecation.
- If you overrode `Performance/access_statistics_disabled.html.twig`, delete the override: the bundle no longer ships or renders it.

## To 3.5.2

From **3.5.1** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/performance-bundle
```

- No breaking changes. No application upgrade steps.

## To 3.5.1

From **3.5.0** — query timing precision (`hrtime`), query-metrics fallback fix, dependency refresh. No breaking changes. No application upgrade steps.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## To 3.5.0

From **3.4.8** — export row cap + webhook SSRF hardening; Doctrine `SortDirection`.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

- Exports are capped by `export.max_rows` (default **5000**). Raise only if needed (max **50000**).
- Webhook URLs must be public `https://` (http / localhost / private IPs rejected).
- Ensure `doctrine/orm` is `^3.7` (SortDirection).

## To 3.4.8

From **3.4.7** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This guide helps you upgrade between versions of the Performance Bundle.

## From 3.4.6 to 3.4.7

FrankenPHP worker mode with **no kernel reboot** and **no `services_resetter`** (scenario B). See [`docs/FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md).

**No required application changes.** Behaviour notes:

1. `RouteData` and `RouteDataRecord` entities written by `PerformanceMetricsService::recordMetrics()` are detached from the EntityManager after flush. `AfterMetricsRecordedEvent` listeners still receive a managed `RouteData`; code that keeps the entity after `recordMetrics()` returns must re-fetch it before modifying and flushing it.
2. `memoryUsage` is now measured from a peak reset at the start of each main request. In long-running workers values drop to the real per-request figure; review memory thresholds tuned against the old (inflated) values.
3. A `\Throwable` thrown while recording metrics in `kernel.terminate` (e.g. by a listener of the bundle events) is logged and swallowed like `\Exception` already was.
4. Clearing the application's EntityManager identity map between requests (dashboard reads, app entities) remains the host application's responsibility under scenario B; the bundle only detaches its own write path entities.

## From 3.4.5 to 3.4.6

Duplicate metrics listener registration fixed. **No required application changes.**

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

### Notes

1. `PerformanceMetricsSubscriber` registers only via `EventSubscriberInterface`.
2. Host overrides that set `autoconfigure: false` solely to avoid double `kernel.request` / `kernel.terminate` handling can be removed.

## From 3.4.4 to 3.4.5

Docs / QA only. **No application upgrade steps.**

```bash
composer update nowo-tech/performance-bundle
```

## Upgrading to 3.4.4 (2026-08-19)

From **3.4.3** — Review Flex recipe `security_nowo_performance.yaml`: `^/performance` requires `ROLE_ADMIN`. Adjust roles for your app.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.4.3 (2026-08-18)

From **3.4.2** — demos only: Hot Reload Bundle `^1.4`. No config or API changes.

```bash
composer update nowo-tech/performance-bundle
```

## Upgrading to 3.4.2 (2026-08-07)

From **3.4.1** — lockfile content-hash only. No config or API changes.

```bash
composer update nowo-tech/performance-bundle
```

## Upgrading to 3.4.1 (2026-08-07)

From **3.4.0** — FormKit ^2.2 + CI test-kernel fix. No dashboard config migration.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

Requires `nowo-tech/form-kit-bundle` `^2.2`. Hosts that already constrain FormKit to `^2.0` only should allow 2.2. The seeded `performance` FormKit profile disables automatic help/placeholder keys (Submit buttons).

## Upgrading to 3.4.0 (2026-08-04)

From **3.3.x** — FormKit ^2, UiKit ^1.4, Twig Extra (REQ-TWIG-004), and Twig-CS-Fixer.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
php bin/console assets:install
```

### UiKit composition (REQ-UI-001-kit)

Dashboard UI depends on **[UiKitBundle](https://github.com/nowo-tech/UiKitBundle)** (`nowo-tech/ui-kit-bundle` `^1.4`).

1. The package is pulled transitively; run `assets:install`.
2. Dashboard shell loads `asset('css/nowo-ui.css', 'nowo_ui_kit')` and imports `@NowoUiKitBundle/macros/ui.html.twig`.
3. Optional: set `nowo_ui_kit.css_framework` / `icon_set` in the host. If unset, Performance seeds those keys from `dashboard.css_framework`.

### FormKitBundle (admin forms)

Ensure `nowo-tech/form-kit-bundle` ^2.0 is installed (pulled transitively) and `Nowo\FormKitBundle\NowoFormKitBundle` is registered. Form types use profile `performance` via `#[FormKitConfig]`; the bundle prepends that profile when the host has not defined it.

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).

## Upgrading to 3.3.1 (2026-08-03)

Patch release: runtime/unit-test safety for optional DI setters on `PerformanceMetricsService`. **No database, configuration, or public API changes.**

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.3.0 (2026-08-03)

Additive configuration for dashboard access and CSS stack. Existing `dashboard.roles` and `dashboard.template` keep working via BC maps.

### Prefer canonical security keys (REQ-UI-002)

```yaml
nowo_performance:
    security:
        access_roles: ['ROLE_ADMIN']
        # access_checker: App\Security\MyPerformanceAccessChecker
        allow_unauthenticated: false
```

- When `dashboard.enabled` is `true` and `allow_unauthenticated` is `false`, **`symfony/security-bundle` is required** or container compilation fails.
- Deprecated: `dashboard.roles` → mapped to `security.access_roles` when `access_roles` is not set. `%nowo_performance.dashboard.roles%` stays in sync with effective roles.
- Still configure host `access_control` for the dashboard path (e.g. `^/performance`).

### Prefer `dashboard.css_framework` (REQ-UI-001)

```yaml
nowo_performance:
    dashboard:
        css_framework: bootstrap5   # or: bootstrap | bootstrap4 | tabler | tailwind | foundation | custom | none
```

- Deprecated: `dashboard.template` (`bootstrap`|`tailwind`) → mapped to `css_framework` when absent.
- Twig global: `nowo_performance_css_framework`.

### Integrator checklist

1. Keep production `allow_unauthenticated: false` and ensure SecurityBundle is installed.
2. Migrate `dashboard.roles` → `security.access_roles` when convenient.
3. Migrate `dashboard.template` → `dashboard.css_framework` when convenient.
4. Clear cache and smoke-test `/performance` (403 without role; 200 as admin).

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.2.2 (2026-07-30)

No database or DI alias changes. Optional configuration for embedding the dashboard in your app layout.

### Optional: use your project layout

By default the dashboard uses the bundle demo shell (`@NowoPerformanceBundle/Performance/layout.html.twig`). To wrap pages in your app chrome:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    dashboard:
        layout_template: 'base.html.twig'   # or your layout path
```

Your layout should define blocks **`stylesheets`**, **`javascripts`**, and **`body`** (or `nowo_performance_content`). Bundle `Performance/base.html.twig` calls `{{ parent() }}` on asset blocks.

### Template overrides (REQ-TWIG-001)

App copies under `templates/bundles/NowoPerformanceBundle/` take precedence over vendor templates (via `TwigPathsPass`). Prefer `dashboard.layout_template` over copying the full layout when you only need host chrome.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.2.1 (2026-07-29)

No intentional breaking changes for application installs. Continue requiring `nowo-tech/performance-bundle: ^3.2` (or `^3.0`).

- **DBAL 4.4:** Schema/table name helpers no longer call deprecated `AbstractAsset::getName()` / `getQuotedName()`. No config changes required; clear cache after upgrade.
- **Query tracking:** Counters moved to a resettable `QueryTrackingCounters` service (safer under FrankenPHP worker). No public API change for consumers.
- **Portuguese catalogs:** Keys `review.yes` / `review.no` replace invalid YAML boolean keys `review.true` / `review.false`. If you override `NowoPerformanceBundle.pt.yaml`, update those keys.
- **Contributors / demos:** Symfony 8 demo uses FrankenPHP PHP 8.5 and `FRANKENPHP_MODE` (default `worker`). PHPStan loads FrankenPHP classic + worker rulesets. Use `make demo-smoke` / `make down-dev` as needed.

## Upgrading to 3.2.0 (2026-07-22)

### Breaking: translation domain rename (REQ-I18N-003)

The Symfony translation **domain** (and catalog filenames) changed from `nowo_performance` to **`NowoPerformanceBundle`**.

| Before | After |
|--------|--------|
| `\|trans(..., 'nowo_performance')` | `\|trans(..., 'NowoPerformanceBundle')` |
| `translation_domain => 'nowo_performance'` | `translation_domain => 'NowoPerformanceBundle'` |
| `translations/nowo_performance.{locale}.yaml` | `translations/NowoPerformanceBundle.{locale}.yaml` |

**Unchanged:** DI/config alias `nowo_performance`, route names (`nowo_performance.*`), Twig UX component names (`nowo_performance.Filters`, etc.), Twig namespace `@NowoPerformanceBundle`.

#### Migration steps

1. If your app **overrides** bundle translations, rename the files and keep the same keys:

   ```bash
   # example
   mv translations/nowo_performance.es.yaml translations/NowoPerformanceBundle.es.yaml
   ```

2. Search your project for the old domain string and update templates/forms:

   ```bash
   rg -n "nowo_performance" templates/ src/ --glob '*.{twig,php,yaml,yml}'
   ```

3. Clear cache:

   ```bash
   composer update nowo-tech/performance-bundle
   php bin/console cache:clear
   ```

4. Spot-check the dashboard UI locale (labels should resolve again).

## Upgrading to 3.1.4 (2026-07-16)

Patch release for **repository hygiene, docs, and test coverage config**. **No application, configuration, or database changes** for consumers of the bundle.

### Contributors / maintainers

```bash
make setup-hooks
make check-no-cursor-coauthor   # full history; may still fail until trailers are stripped
```

- Do not add `Co-authored-by: Cursor` / `cursoragent@cursor.com` to commit messages.
- CI enforces the rule on **new** commits in each push/PR. Optional full-history cleanup: `make strip-cursor-coauthor-from-history` (rewrites history; coordinate force-push). See [GITHUB_CI.md](GITHUB_CI.md).

### Applications

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

No runtime migration required. PHPUnit coverage exclusions in `phpunit.xml.dist` only affect this repository’s coverage reports.

## Upgrading to 3.1.3 (2026-07-16)

Patch release for **repository demos / documentation only**. **No application, configuration, or database changes.**

- The **`demo/symfony7`** application was removed. Use **`demo/symfony8`** for local FrankenPHP demos (`make -C demo/symfony8 up`).
- Runtime support for **Symfony 7** is unchanged (`symfony/framework-bundle: ^7.0 || ^8.0`).

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

If you maintained a local checkout of `demo/symfony7`, delete or ignore that directory; it is no longer in the package tree (demos are also excluded from the Composer archive).

## Upgrading to 3.1.2 (2026-07-14)

Patch release focused on **runtime performance** and **async metrics correctness**. No database schema or configuration changes.

### Async mode (`async: true`)

1. **Drain the Messenger queue before deploying** if you use an asynchronous transport. `RecordMetricsMessage` gained an optional `statusCode` parameter **after** `httpMethod`; messages already queued with the old payload shape may deserialize incorrectly.
2. After upgrade, verify that metrics and access records appear in the dashboard (especially `statusCode` on access records).

The handler now calls `recordMetricsSync()` directly instead of `recordMetrics()`, so messages are persisted without re-dispatching to the bus.

### Custom code

- **`RecordMetricsMessage` constructor** – if you build messages with **positional** arguments, insert `statusCode` (or `null`) after `httpMethod`:

  ```php
  new RecordMetricsMessage(
      $routeName,
      $env,
      $requestTime,
      $totalQueries,
      $queryTime,
      $params,
      $memoryUsage,
      $httpMethod,
      $statusCode, // new (optional)
      $requestId,
      // ...
  );
  ```

  Named arguments are unaffected.

- **`PerformanceMetricsService::recordMetricsSync()`** is now **public**. Prefer `recordMetrics()` in application code so `BeforeMetricsRecordedEvent`, async routing, and status-code filtering still apply.

### Query tracking

- Middleware is applied **once** on `kernel.request` (no 10 ms retry loop). On cold starts where Doctrine is not ready on the first request, query counts may be missing until the next request. This is rare in normal Symfony apps.

### Statistics cache

- Invalidation uses a **generation counter** (`stats_gen_{env}`) instead of deleting the statistics key on every write. Stale keys expire by TTL (default 1 hour). No action required unless you monitor cache memory closely under very high write rates.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
# If async: true with a queue transport, drain or restart workers after deploy
php bin/console messenger:consume async -vv  # if applicable
```

## Upgrading to 3.1.1 (2026-07-09)

Patch release: test fix for v3.1.0 `dashboard.roles` default and CI dependency bumps. **No application or configuration changes.**

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.1.0 (2026-07-09)

**Behavior change:** the dashboard default `roles` is now **`['ROLE_ADMIN']`** (was `[]`). If you relied on open access without configuring roles, either assign `ROLE_ADMIN` to dashboard users or opt in to unrestricted access:

```yaml
# config/packages/dev/nowo_performance.yaml (local only)
nowo_performance:
    dashboard:
        roles: []
```

**Added:** GitHub Spec Kit baseline ([SPEC-KIT.md](SPEC-KIT.md), `specs/001-baseline/`). No runtime impact on applications that do not use Spec Kit.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.0.1 (2026-07-09)

Patch release: CI and test fixes only. **No database, configuration, or runtime API changes** for applications.

**Note:** if you target **Symfony 8**, use **PHP 8.4+** and `doctrine/doctrine-bundle` **^3.2** (required by the Symfony 8 / Doctrine ecosystem).

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 3.0.0 (2026-06-30)

**Breaking change:** minimum **PHP 8.2** and **Symfony 7.0**. Symfony 6.x and PHP 8.1 are no longer supported. Stay on **v2.0.21** (or earlier 2.x) if your application has not migrated yet.

**Before upgrading**

1. Upgrade your application to PHP 8.2+ and Symfony 7+ (see [Symfony upgrade docs](https://symfony.com/doc/current/setup/upgrade_major.html)).
2. On Symfony 8, ensure `doctrine/doctrine-bundle` `^3.0` is installed.
3. Require the new major explicitly:

```bash
composer require nowo-tech/performance-bundle:^3.0
php bin/console cache:clear
```

If Composer refuses the update, your project still satisfies the previous constraints (`php >=8.1`, Symfony 6). Upgrade the application first, then bump the bundle.

## Upgrading to 2.0.21 (2026-06-30)

Maintenance release: CI matrix (Symfony 7.4 / 8.1), CodeRabbit workflow, Makefile `update-deps` fixes, and documentation URL corrections. **No database, configuration, or runtime API changes** for applications.

**Maintainers / demos**

- `make update-deps` at the bundle root and in demos now runs correctly (requires Docker; updates bundle + demo `composer.lock` files).
- Clone URL in [CONTRIBUTING.md](CONTRIBUTING.md) is `https://github.com/nowo-tech/PerformanceBundle.git`.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.20 (2026-06-09)

Documentation and internal Symfony 8.1 wiring polish. No database, configuration, or runtime API changes for applications.

**Added**

- Maintainer doc [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md) (product scope, user stories, `REQ-*` traceability).

**Changed**

- `NotificationChannelsPass` uses a more reliable check for the Symfony 8.1 `TaggedIteratorArgument` constructor (same behaviour for notification channels).

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.19 (2026-06-09)

Symfony 8.1 compatibility fix for notification channel wiring. No database, configuration, or API changes.

**Fixed**

- Removes the `symfony/dependency-injection` 8.1 deprecation when compiling the container (`TaggedIteratorArgument` / tagged notification channels). Custom channels registered with `nowo_performance.notification_channel` behave as before.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.18 (2026-04-15)

Demo-only maintenance (path `composer.lock` references and Symfony 8 generated `reference.php`). No changes for applications consuming the bundle from Packagist.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.17 (2026-04-13)

Patch release: fixes the Composer `test` script so `composer test` / CI no longer fails with `Test file "color=always" not found`. No database, configuration, or runtime behaviour changes.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.16 (2026-04-13)

Optional UX Twig Component, CI/Docker/demo polish, and GitHub metadata. No database or `nowo_performance` schema changes.

**Composer**

- `symfony/ux-twig-component` is **optional** for consumers. After `composer update nowo-tech/performance-bundle`, Composer may remove that package if nothing else requires it. The dashboard keeps working with Twig includes; to retain Symfony UX component rendering, run:

```bash
composer require symfony/ux-twig-component
```

**Demos / Docker**

- If you use the bundled demos, MySQL is only reachable on the Docker network (no default `3307`/`3308` host mapping). Use `docker compose exec mysql …` or connect from the `php` service using `DATABASE_URL` with host `mysql`.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.15 (2026-03-24)

Documentation refresh, test and coverage tooling, and no breaking changes for applications.

**Added:**
- **Composer** – `composer test-coverage-90` runs the full coverage build and fails if statements or elements are below **90%** (on the metrics PHPUnit reports after applying `<coverage><source>` excludes). **CI** still uses **80%**; see [CHANGELOG](CHANGELOG.md#2015---2026-03-24).

**Changed:**
- **PHPUnit coverage source** – `CreateTableCommand` and `CreateRecordsTableCommand` are **excluded** from the coverage report again so aggregate percentages stay usable; both commands are still covered by unit and integration tests. See `phpunit.xml.dist` comments.

No database or `nowo_performance` configuration changes.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.14 (2026-03-09)

Test coverage and CI improvements. No schema or bundle configuration changes.

**Changed:**
- **CI** – GitHub Actions now fails if code coverage is below 80% (minimum enforced in test and coverage jobs). See [CHANGELOG](CHANGELOG.md#2014---2026-03-09).
- **Coverage (2.0.14)** – At this tag, `CreateTableCommand` and `CreateRecordsTableCommand` were included in the Clover/HTML source; **2.0.15** excludes them again for aggregate reporting (tests still run). See [CHANGELOG](CHANGELOG.md#2015---2026-03-24).

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.13 (2026-03-02)

Docker, CI, and development tooling improvements. No schema or bundle configuration changes for applications using the bundle.

**Changed:**
- **Docker** – Dockerfiles use PHP 8.2 Alpine; docker-compose and demos updated.
- **CI** – GitHub Actions workflow refactored; tests run via main docker-compose.
- **Development** – PHP-CS-Fixer and Makefile improvements; RELEASE.md and SECURITY.md added.

No upgrade steps required for applications. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.12 (2026-02-02)

Behaviour and documentation improvements. No schema or configuration changes.

**Changed:**
- **VarDumper** – In web context the bundle no longer replaces the VarDumper handler; `dump()` / `dd()` output appears in the Web Debug Toolbar. In CLI the fallback (stderr) is still used. See [BEHAVIOUR_AND_CHANGES.md](BEHAVIOUR_AND_CHANGES.md#vardumper-dump--dd-behaviour-in-nowoperformancebundleboot).
- **Documentation** – Docs index and config/installation references are now in English.

**Fixed:**
- **Query tracking** – Repeated execution of the same SQL (e.g. N+1) is now counted correctly; each execution has a unique id.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.11 (2026-02-12)

Documentation and recipe updates. No schema or configuration changes.

**Changed:**
- **Documentation** – README screenshots, CONFIGURATION full example, INSTALLATION verify list, README badges and Requirements. See [CHANGELOG](CHANGELOG.md#2011---2026-02-12).
- **Recipe** – New installs get `web_profiler*` in `ignore_routes` by default. Existing projects can add it manually if desired.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.10 (2026-02-03)

Documentation and demo updates. No schema or configuration changes.

**Changed:**
- **Documentation** – BRANCHING.md and CONTRIBUTING.md updated.
- **Demo** – `bin/console` updated in Symfony 7 and Symfony 8 demos.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.9 (2026-02-02)

Minor release. No schema or configuration changes.

**Changed:**
- **Statistics templates** – Normalized end-of-file in Bootstrap and Tailwind statistics components.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.8 (2026-01-28)

New filters and UX improvements. No schema or configuration changes.

**New:**
- **Access records: Referer and User filters** – Filter access records by Referer (HTTP Referer header) or User (user identifier / user ID). Both use partial match (LIKE). Available in the filter form, pagination, export, and delete-by-filter.
- **Routes table: Scroll preservation** – When you sort by column or change page, the view scrolls to the routes table instead of jumping to the top.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.7 (2026-01-30)

Access records now store route params and path. Schema change required.

**New:**
- **Route params and path in access records** – Each `RouteDataRecord` stores `route_params` (JSON) and `route_path` (VARCHAR 2048, path + query string, e.g. `/user/123?page=2`). The Access Records UI shows a Path column with a link to the exact URL for re-access; CSV/JSON exports include both fields.

**Schema:**
- **`routes_data_records`** – New columns `route_params` (JSON, nullable) and `route_path` (VARCHAR 2048, nullable).

Run schema update after upgrading:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
php bin/console nowo:performance:create-records-table --update
# or: php bin/console nowo:performance:sync-schema
```

## Upgrading to 2.0.6 (2026-01-30)

Cache improvements and dedicated pool. No schema or breaking changes.

**New:**
- **Dedicated cache pool** – The bundle registers `nowo_performance.cache` (filesystem, 1h TTL) by default. `PerformanceCacheService` and `TableStatusChecker` use this pool. Cache is isolated from `cache.app`.
- **Cache config** – Override with `nowo_performance.cache.pool` if you prefer to use `cache.app` or another pool.
- **TableStatusChecker** – `getMissingColumns()` results are cached (5 min) to reduce database introspection queries.

**Fixed:**
- **symfony/yaml** – Added as explicit dependency. Fixes "Unable to load YAML config files as the Symfony Yaml Component is not installed" when the component was not pulled transitively.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.5 (2026-01-28)

New feature: store logged-in user on access records when `track_user` is enabled. Fixes: Security autowiring on Symfony 7/8; translation validation no longer reports false positives for the same key in different YAML blocks. See [CHANGELOG](CHANGELOG.md#205---2026-01-28) for details.

**New:**
- **Access records: logged-in user** – When access records and `track_user` are enabled, each `RouteDataRecord` can store the logged-in user: `user_identifier` (e.g. username, email from `UserInterface::getUserIdentifier()`) and `user_id` (stringified ID from `User::getId()` if present). The Access Records UI shows a User column; CSV and JSON exports include both fields.
- **Makefile** – `make validate-translations` runs translation validation in the PHP container.
- **Translation validation** – Duplicate-key check is now block-aware (same key in different parent blocks is allowed).

**Fixed:**
- **Security autowiring** – The bundle no longer requires `Symfony\Component\Security\Core\Security`; the security helper is injected optionally. Fixes "class was not found" on Symfony 7/8.

**Configuration:**
- **`nowo_performance.track_user`** – New option (boolean, default `false`). When `true` and access records are enabled, the bundle stores user identifier and user ID on each record. Disabled by default for privacy. Requires Symfony Security when enabled.

**Schema:**
- **`routes_data_records`** – New columns `user_identifier` (VARCHAR 255, nullable) and `user_id` (VARCHAR 64, nullable).

Run schema update after upgrading:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
php bin/console nowo:performance:create-table --update
# or: php bin/console nowo:performance:sync-schema
```

To enable user tracking, set in your config:

```yaml
nowo_performance:
    enable_access_records: true
    track_user: true
```

## Upgrading to 2.0.4 (2026-01-28)

New features: HTTP Referer on access records and per-route option to disable saving access records. See [CHANGELOG](CHANGELOG.md#204---2026-01-28) for details.

**New:**
- **Access records: HTTP Referer** – Each `RouteDataRecord` now stores the HTTP `Referer` header when present. The Access Records UI shows a Referer column (with link); CSV and JSON exports include the referer.
- **Per-route: disable saving access records** – When access records are enabled, you can turn off saving access records for individual routes. In the review/config modal for each route (same form as "Mark as reviewed"), a checkbox **"Save access records for this route"** appears. If unchecked, the bundle still updates aggregate metrics (RouteData) for that route but does not create new `RouteDataRecord` rows.

**Schema:**
- **`routes_data`** – New column `save_access_records` (boolean, default true).
- **`routes_data_records`** – New column `referer` (VARCHAR 2048, nullable).

Run schema update after upgrading:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
php bin/console nowo:performance:create-table --update
# or: php bin/console nowo:performance:sync-schema
```

## Upgrading to 2.0.3 (2026-01-29)

Bugfix release. No schema or configuration changes.

**Fixed:**
- **Request ID on sub-requests** – Resolves "undefined method getMainRequest of Request" in environments where `Request::getMainRequest()` is not available. The bundle now uses `RequestStack` to obtain the main request when sharing the request ID with sub-requests.

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.2 (2026-01-29)

Deduplication of access records, translation validation, schema/collector/diagnose improvements. See [CHANGELOG](CHANGELOG.md#202---2026-01-29) for details.

**New:**
- **Request ID deduplication** – The bundle assigns a unique `request_id` per HTTP request (shared between main and sub-requests). When access records are enabled, at most one `RouteDataRecord` is created per logical request, avoiding duplicate entries when multiple `TERMINATE` events fire (e.g. main request + fragment).
- **Translation YAML validation** – Run `composer validate-translations` (or `php scripts/validate-translations-yaml.php src/Resources/translations`) to check translation files for syntax and duplicate keys. CI runs this automatically.
- **Collector & diagnose** – Web Profiler and CLI diagnose now report when the access records table is incomplete (e.g. missing `request_id`) and suggest running `sync-schema` or `create-records-table --update`.

**Schema:**
- **`routes_data_records`** – New optional column `request_id` (VARCHAR 64, nullable, unique). Existing records keep `request_id = NULL`. Run `php bin/console nowo:performance:sync-schema` or your Doctrine migrations after updating.

No configuration changes. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
php bin/console nowo:performance:sync-schema
```

## Upgrading to 2.0.1 (2026-01-28)

Fixes, UI improvements, and review system enhancement; no breaking changes or configuration updates.

**New:**
- **Review system: edit existing review** – Routes already marked as reviewed now show an "Edit review" button. The same modal opens with the form pre-filled; you can change "Queries improved" and "Time improved" and save. Modal title and submit label differ when editing; flash message "Review updated" on save.

**Fixes and changes:**
- **Routes table** – Sort by Memory usage column now orders by the numeric value (bytes).
- **Charts** – Chart.js initialization runs after the DOM is ready; no console errors from missing `Chart` or canvas.
- **Routes table** – Status Codes column no longer shows "Total responses" (see Access Count); Status Codes and Access Count columns are placed next to each other.
- **Routes table** – "View access records" link uses Symfony UX Icons (`bi:eye`) instead of an emoji.

No upgrade steps required. Clear cache after updating:

```bash
composer update nowo-tech/performance-bundle
php bin/console cache:clear
```

## Upgrading to 2.0.0 (2026-01-28)

Version **2.0.0** introduces **breaking changes** due to entity normalization: `RouteData` no longer stores aggregate metrics (requestTime, totalQueries, queryTime, memoryUsage, accessCount, statusCodes, updatedAt); those are derived from `RouteDataRecord` or an aggregates layer. `RouteDataRecord` gains totalQueries, queryTime, memoryUsage per record.

**Before upgrading:**

- Read **[V2_MIGRATION.md](V2_MIGRATION.md)** for the full list of breaking changes and migration steps.
- Read **[ENTITY_NORMALIZATION_PLAN.md](ENTITY_NORMALIZATION_PLAN.md)** for the target data model and implementation phases.

**Summary:**

- Update code that uses `RouteData::getRequestTime()`, `getTotalQueries()`, `getQueryTime()`, `getMemoryUsage()`, `getAccessCount()`, `getStatusCodes()`, `getUpdatedAt()` — in 2.0 these will not exist; use aggregates or records instead.
- Run schema sync (e.g. `nowo:performance:sync-schema --drop-obsolete`) or Doctrine migrations after updating entities.
- Adjust dashboard views, notifications, and exports to use the new data source.

The 1.x branch remains supported without these breaking changes.

### Also in 2.0.0: Schema sync, drop-obsolete, collector diagnostics

2.0.0 adds the sync-schema command, drop-obsolete option, and improves Web Profiler diagnostics when tracking is disabled.

#### Changes

- **`nowo:performance:sync-schema`** – Syncs both `routes_data` and `routes_data_records` with entity metadata (add missing, alter differing, optional drop with `--drop-obsolete`).
- **`--drop-obsolete`** – Available for `create-table`, `create-records-table`, and `sync-schema`. Drops columns that exist in DB but not in the entity; `id` is never dropped.
- **Collector diagnostics when disabled** – The Performance panel in the Web Profiler always shows route, environment, table status, and dependency info when tracking is disabled, so you can see why it's disabled (e.g. `_profiler` in `ignore_routes`).

#### Migration Steps (2.0.0)

1. **Update the bundle**:
   ```bash
   composer require nowo-tech/performance-bundle:^2.0
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Optional**: After entity mapping changes, run `php bin/console nowo:performance:sync-schema` (or add `--drop-obsolete` to remove obsolete columns). See [COMMANDS.md](COMMANDS.md#nowoperformancesync-schema).

No configuration changes required.

## Upgrading to 1.0.8 (2026-01-27)

### Default Environments Now Include Production

This version changes the default value for the `environments` configuration to include production, making the bundle more suitable for production monitoring out of the box.

#### Changes

- **Default environments updated**: Changed from `['dev', 'test']` to `['prod', 'dev', 'test']`
  - The bundle now tracks performance in production by default
  - This is more appropriate for a performance monitoring bundle
  - Only affects new installations or configurations that don't explicitly set `environments`
  - Existing configurations are not affected

#### What This Means

- **Production tracking by default**: New installations will track production environments automatically
- **No breaking changes**: Existing configurations continue to work as before
- **Better defaults**: More sensible default for a performance monitoring tool
- **Easy to override**: Can still be customized via configuration

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Review your configuration** (if you have one):
   - If you have `environments: ['dev', 'test']` explicitly set, it will continue to work
   - If you want to include production, update to: `environments: ['prod', 'dev', 'test']`
   - If you don't have `environments` configured, it will now default to including `prod`

3. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

4. **Verify tracking**: Check that performance data is being recorded in your production environment

#### Configuration Example

If you want to explicitly configure environments (recommended for clarity):

```yaml
nowo_performance:
    environments: ['prod', 'dev', 'test', 'stage']  # Add your custom environments
```

#### Troubleshooting

**Q: I don't want to track production by default**  
A: Explicitly set `environments` in your configuration:
   ```yaml
   nowo_performance:
       environments: ['dev', 'test']  # Only dev and test
   ```

**Q: My production data is not being tracked**  
A: Check that:
   - Your `APP_ENV` is set to `prod`
   - The `environments` configuration includes `prod` (or is not set to use the new default)
   - The bundle is enabled: `enabled: true`
   - Clear the cache: `php bin/console cache:clear`

**Q: I see "env=prod not in allowed environments" in logs**  
A: This means your configuration explicitly excludes `prod`. Either:
   - Remove the `environments` configuration to use the new default
   - Or add `prod` to your `environments` array

## Upgrading to 1.0.7 (2026-01-27)

### Enhanced Debug Logging and Test Coverage

This version adds comprehensive debug logging throughout the performance tracking flow and extensive test coverage to help diagnose issues.

#### Changes

- **Enhanced debug logging**: Added detailed logging at every step of the performance tracking process
  - Logs show collector state, route checks, environment validation, metric calculations, and save attempts
  - All logs include route name and environment for easy filtering
  - Helps diagnose why data might not be saved in production
  - Logs are controlled by `enable_logging` configuration (default: true)
- **Comprehensive test coverage**: Added 33 new tests for logging and edge cases
  - Tests verify all debug logs are generated correctly
  - Tests cover edge cases that could prevent data from being saved
  - Improves reliability and maintainability

#### What This Means

- **Better debugging**: Detailed logs help identify why data might not be saved
- **Better reliability**: More tests mean fewer bugs and better edge case handling
- **No breaking changes**: All changes are backward compatible
- **Production ready**: Logs can be disabled via configuration for production environments

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: The enhanced logging is enabled by default but respects the `enable_logging` configuration

#### Troubleshooting

**Q: I see too many logs in production**  
A: Disable logging in production by setting `enable_logging: false` in your configuration:
   ```yaml
   nowo_performance:
       enable_logging: false
   ```

**Q: How do I filter logs by route or environment?**  
A: All logs include `[PerformanceBundle]` prefix and include route name and environment. You can filter using:
   ```bash
   grep "[PerformanceBundle]" /var/log/app.log | grep "route=app_home"
   grep "[PerformanceBundle]" /var/log/app.log | grep "env=prod"
   ```

**Q: What do the logs tell me?**  
A: The logs show:
   - When tracking is enabled/disabled and why
   - Route and environment checks
   - Metric calculations (request time, query count, memory usage)
   - Save attempts with all details
   - Success/failure of save operations
   - Any errors during the save process

## Upgrading to 1.0.6 (2026-01-27)

### Symfony 7 Compatibility and Test Coverage

This version fixes compatibility with Symfony 7.x and adds comprehensive test coverage.

#### Changes

- **Symfony 7 compatibility fix**: Fixed compatibility issue with Symfony 7.x commands
  - Moved `help` parameter from `#[AsCommand]` attribute to `configure()` method
  - All commands now use `setHelp()` in `configure()` method
  - Compatible with both Symfony 6.x and 7.x
  - Fixes "Unknown named parameter $help" error
- **Test coverage**: Added 60+ new tests for improved reliability
  - Tests for chart data generation
  - Tests for access statistics
  - Tests for subscriber detection
  - Tests for environment filtering
  - Tests for export functionality
  - Tests for filter building

#### What This Means

- **Symfony 7 support**: All commands now work correctly with Symfony 7.x
- **Better reliability**: Comprehensive test coverage ensures edge cases are handled
- **No breaking changes**: All changes are backward compatible with Symfony 6.x
- **Improved code quality**: More tests mean fewer bugs

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: The fix is automatic and backward compatible

#### Troubleshooting

**Q: I still see "Unknown named parameter $help" error**  
A: Make sure you're using v1.0.6 or higher. Clear cache and verify:
   ```bash
   composer show nowo-tech/performance-bundle
   php bin/console cache:clear
   ```

**Q: Commands work but help text is missing**  
A: This should be fixed in v1.0.6. The help text is now set in the `configure()` method. Clear cache and try again.

## Upgrading to 1.0.5 (2026-01-27)

### Bug Fix

This version fixes an issue where the diagnose page incorrectly showed the subscriber as not registered.

#### Changes

- **Subscriber detection fix**: Improved subscriber detection in diagnose page
  - Uses multiple detection methods with fallbacks
  - Checks event dispatcher listeners for REQUEST and TERMINATE events
  - Falls back to container service lookup
  - Final fallback to class existence and interface verification
  - Now correctly detects subscriber in all scenarios
  - Shows detection method in diagnostic output

#### What This Means

- **Better diagnostics**: Diagnose page now correctly shows subscriber status
- **More reliable**: Multiple detection methods ensure accurate reporting
- **Better debugging**: Detection method is shown to help understand how subscriber was detected
- **No breaking changes**: All changes are internal and backward compatible

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Verify**:
   - Visit `/performance/diagnose` (or your configured path)
   - Check that "Registered Subscriber" shows "✓ Yes"
   - Verify that detection method is shown

#### Troubleshooting

**Q: Diagnose still shows subscriber as not registered**  
A: Clear cache and verify the bundle is properly installed:
   ```bash
   php bin/console cache:clear
   php bin/console debug:container PerformanceMetricsSubscriber
   ```
   The subscriber should be listed as a service.

**Q: I see "detection_method" in the diagnostic output**  
A: This is normal. It shows how the subscriber was detected (via event dispatcher, container, or class existence check).

## Upgrading to 1.0.4 (2026-01-27)

### Bug Fix and Test Coverage

This version fixes an issue where the environment filter was empty when no data was recorded, and adds comprehensive test coverage.

#### Changes

- **Environment filter fix**: Fixed issue where environment filter dropdown was empty when no data was recorded
  - Filter now uses `allowedEnvironments` from configuration as fallback
  - Ensures filter always has options even when database is empty
  - Falls back gracefully through multiple levels (database → allowedEnvironments → current env → defaults)
- **Test coverage**: Added 41 new tests for improved reliability
  - Tests for `getAvailableEnvironments()` method
  - Tests for export functionality (CSV/JSON)
  - Tests for filter building from request parameters

#### What This Means

- **Better UX**: Environment filter now always shows options, even when no data is recorded
- **Improved reliability**: Comprehensive test coverage ensures edge cases are handled
- **No breaking changes**: All changes are backward compatible

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: The fix is automatic and uses your existing `allowedEnvironments` configuration

#### Troubleshooting

**Q: Environment filter is still empty**  
A: Make sure you have `allowedEnvironments` configured in your `nowo_performance.yaml`:
   ```yaml
   nowo_performance:
       environments: ['dev', 'test', 'prod', 'stage']
   ```
   The filter will use these environments as fallback when no data is recorded.

**Q: I want to see only environments that have data**  
A: This is the default behavior when data exists. The fallback to `allowedEnvironments` only occurs when the database is empty.

## Upgrading to 1.0.3 (2026-01-27)

### Bug Fix

This version fixes a critical error that occurred when trying to get the driver name from a connection wrapped with middleware.

#### Changes

- **Driver name detection fix**: Fixed error when getting driver name from wrapped drivers
  - Resolves "Attempted to call an undefined method named 'getName' of class 'AbstractDriverMiddleware'" error
  - Created `getDriverName()` helper method that handles drivers wrapped with middleware
  - Uses reflection to access the underlying driver when wrapped
  - Falls back to platform class name inference when direct methods are unavailable
  - Fixes error in `nowo:performance:diagnose` command when using query tracking middleware

#### What This Means

- **Bug fix**: Diagnose command now works correctly with query tracking middleware enabled
- **Better compatibility**: Works with all DBAL versions and middleware configurations
- **No breaking changes**: All changes are internal and backward compatible

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```
   The diagnose command should now work without errors, even when query tracking middleware is enabled.

#### Troubleshooting

**Q: I still see the "getName()" error in diagnose command**  
A: Make sure you're using v1.0.3 or higher. Clear cache and try again:
   ```bash
   php bin/console cache:clear
   php bin/console nowo:performance:diagnose
   ```

**Q: The diagnose command shows "unknown" for driver name**  
A: This is normal if the driver cannot be detected. The bundle will try multiple methods to detect the driver name, and if all fail, it will show "unknown" instead of crashing.

## Upgrading to 1.0.2 (2026-01-27)

### Bug Fixes and Improvements

This version fixes several bugs and improves the reliability of the bundle.

#### Changes

- **Modal dependency display fix**: Fixed issue where Tailwind modal appeared in Bootstrap projects
  - Tailwind modal is now only included when using the Tailwind template
  - Bootstrap modal works correctly in Bootstrap projects
  - Improved automatic detection of Bootstrap vs Tailwind
- **Division by zero fix**: Fixed `DivisionByZeroError` in correlation analysis
  - Improved variance checks before computing correlations
  - Prevents errors when data has zero variance
  - Returns `null` safely when correlation cannot be computed
- **Data Collector status fix**: Fixed "Unknown" status in Web Profiler
  - The collector now correctly shows whether a new record was created or an existing one was updated
  - Improves the accuracy of the status shown in the Web Profiler toolbar and panel

#### What This Means

- **Better UX**: Modals now display correctly according to the active template
- **More reliable**: Correlation analysis no longer crashes with division by zero errors
- **Better diagnostics**: Web Profiler now shows accurate record operation status
- **No breaking changes**: All changes are backward compatible

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: All fixes are automatic and backward compatible

#### Troubleshooting

**Q: I still see the Tailwind modal in my Bootstrap project**  
A: Clear your cache and ensure you're using v1.0.2 or higher. The modal should only appear if you're using Tailwind template.

**Q: I see "Division by zero" errors in statistics page**  
A: This should be fixed in v1.0.2. Update the bundle and clear cache. If the error persists, check that you have enough data points (at least 2 different values) for correlation analysis.

**Q: Web Profiler still shows "Unknown" status**  
A: This should be fixed in v1.0.2. Update the bundle and clear cache. The status should now show correctly whether a new record was created or an existing one was updated.

## Upgrading to 1.0.1 (2026-01-27)

### Performance Optimizations and Dependency Management

This version adds significant performance optimizations, dependency detection, and fixes a critical bug in the table update command.

#### Changes

- **Performance optimizations**: Reduced database queries by ~90-95%
  - Table status caching: Caches table existence and completeness checks (5 minutes TTL)
  - Optional ranking queries: Can be disabled to eliminate 3 queries per request
  - Overall reduction: From ~13 queries per request to 0-1 query per request
- **Dependency detection**: Extended DependencyChecker to detect optional dependencies
  - Detects Messenger, Mailer, and HttpClient availability
  - Provides modal information when dependencies are missing
  - Helps users understand what's needed for specific features
- **Automatic routes file**: Symfony Flex recipe now creates routes file automatically
  - `config/routes/nowo_performance.yaml` is created on installation
  - Routes are automatically imported with configured prefix/path
- **Bug fix**: Fixed DBAL 3.x compatibility issue in CreateTableCommand
  - Fixes error when running `nowo:performance:create-table --update`
  - Resolves "Undefined array key 'name'" error

#### What This Means

- **Better performance**: Significantly fewer database queries per request
- **Better UX**: Clear information about missing dependencies
- **Easier installation**: Routes are automatically configured
- **Bug fix**: Table update command now works correctly with DBAL 3.x
- **No breaking changes**: All changes are backward compatible
- **Optional optimizations**: Ranking queries can be disabled if not needed

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Verify routes file** (if upgrading from 1.0.0):
   - Check if `config/routes/nowo_performance.yaml` exists
   - If not, it will be created automatically on next Flex update
   - Or manually create it:
     ```yaml
     # config/routes/nowo_performance.yaml
     nowo_performance:
         resource: '@NowoPerformanceBundle/Resources/config/routes.yaml'
         prefix: '%nowo_performance.dashboard.prefix%%nowo_performance.dashboard.path%'
     ```

4. **Optional: Disable ranking queries** (to reduce database load):
   ```yaml
   # config/packages/nowo_performance.yaml
   nowo_performance:
       dashboard:
           enable_ranking_queries: false  # Disable ranking queries in WebProfiler
   ```

5. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   php bin/console nowo:performance:check-dependencies
   ```

#### Performance Impact

**Before (v1.0.0)**:
- ~10 queries to `information_schema` per request (table status checks)
- 3 queries for ranking information per request
- 1 query to get/update route data
- **Total: ~14 queries per request**

**After (v1.0.1)**:
- 0 queries to `information_schema` (cached for 5 minutes)
- 0–3 queries for ranking (optional; set `enable_ranking_queries: false` to disable)
- 1 query to get/update route data
- **Total: 1–4 queries per request (90–95% reduction)**

#### Troubleshooting

**Q: I see a modal about missing dependencies when clicking buttons**  
A: This is normal. The bundle detects optional dependencies (Messenger, Mailer, HttpClient) and shows information when they're missing. Install the dependencies if you need those features.

**Q: The routes file wasn't created automatically**  
A: This happens if you installed the bundle before v1.0.1. Create it manually (see Migration Steps above) or wait for the next Flex update.

**Q: I want to disable ranking queries but can't find the option**  
A: Add `enable_ranking_queries: false` to your `nowo_performance.dashboard` configuration. This is a new option in v1.0.1.

**Q: Table update command still fails with DBAL 3.x**  
A: Make sure you're using v1.0.1 or higher. Clear cache and try again:
   ```bash
   php bin/console cache:clear
   php bin/console nowo:performance:create-table --update
   ```

## Upgrading to 1.0.0 (2026-01-27)

### Sub-Request Tracking Support

This version adds support for tracking sub-requests in addition to main requests.

#### Changes

- **New configuration option**: `track_sub_requests`
  - Type: `boolean`
  - Default: `false` (maintains backward compatibility)
  - When enabled, tracks both main requests and sub-requests separately

#### What This Means

- **No breaking changes**: Default behavior unchanged (only main requests tracked)
- **Optional feature**: Enable only if you need to track sub-requests
- **Use cases**: ESI performance, fragment rendering, debugging sub-request bottlenecks
- **Database impact**: Enabling will increase database storage (subject to sampling_rate)

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Enable sub-request tracking** (optional):
   ```yaml
   # config/packages/nowo_performance.yaml
   nowo_performance:
       track_sub_requests: true  # Enable tracking of sub-requests
   ```

4. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

#### Troubleshooting

**Q: I see deprecation warnings when running `nowo:performance:create-table --update`**  
A: These warnings have been fixed in this version. Update to the latest version to eliminate them.

**Q: Should I enable `track_sub_requests`?**  
A: Only if you need to monitor sub-request performance separately. By default, only main requests are tracked to avoid duplicate metrics and reduce database load.

**Q: Will enabling this affect performance?**  
A: There will be a small overhead for tracking sub-requests, and database storage will increase. Use `sampling_rate` to reduce load for high-traffic routes.

## Upgrading to 0.0.7 (2026-01-27)

### Enhanced Environment Detection and Collector Display

This version improves environment detection and adds environment information to the collector for better diagnostics.

#### Changes

- **Environment detection improvements**: Enhanced robustness of environment detection
  - Tries multiple methods to detect environment: kernel, request server, `$_SERVER`, `$_ENV`
  - Added debug logging to show which method was used
  - More reliable fallback chain ensures environment is always detected
- **Collector always visible**: Collector now displays even when disabled
  - Shows status information when tracking is disabled
  - Displays reason for being disabled
  - Helps diagnose configuration issues
- **Environment information in collector**: Added environment configuration display
  - Shows configured environments (where tracking is enabled)
  - Displays current system environment with status indicator
  - Visual indicators show if current environment is enabled or disabled

#### What This Means

- **Better diagnostics**: You can now see why tracking might be disabled
- **Environment visibility**: Clear indication of configured vs. current environment
- **No breaking changes**: All changes are additive and backward compatible
- **No configuration changes required**: No changes to bundle configuration needed
- **No database changes required**: No schema changes

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

4. **Check collector in Web Profiler**:
   - Open any page in development environment
   - Check the Performance collector in the Web Profiler toolbar
   - You should now see:
     - Configured environments (e.g., `dev, test, stage`)
     - Current environment (e.g., `dev`)
     - Status indicator showing if current environment is enabled

#### Troubleshooting

**Issue**: Collector shows "Tracking Disabled" even though `APP_ENV=dev`

**Solution**: 
1. Check the collector panel to see:
   - Configured environments (should include your current environment)
   - Current environment (should match `APP_ENV`)
2. If current environment is not in the configured list, add it to `nowo_performance.environments` in your configuration
3. Check the debug logs for environment detection messages:
   ```
   [PerformanceBundle] Environment detection: kernel=dev, detected_env=dev, allowed=dev, test, stage
   ```

**Issue**: Environment detection shows "null" for kernel

**Solution**: This is normal if the kernel is not injected. The bundle will try other methods (`$_SERVER['APP_ENV']`, `$_ENV['APP_ENV']`) automatically.

## Upgrading to 0.0.6 (2026-01-27)

### Test Coverage Improvement

This version adds comprehensive test coverage for `QueryTrackingConnectionSubscriber`.

#### Changes

- **Test coverage**: Added 6 new tests for `QueryTrackingConnectionSubscriber`
- Tests cover all scenarios including enabled/disabled states, error handling, and query tracking reset
- Improves code quality and reliability

#### What This Means

- **No code changes**: This is a test-only release
- **No configuration changes required**: No changes to bundle configuration
- **No database changes required**: No schema changes
- **Improved reliability**: Better test coverage ensures the middleware application works correctly

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache** (optional, but recommended):
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

## Upgrading to 0.0.5 (2026-01-27)

### Compatibility Fix

This version removes YAML middleware configuration completely to fix compatibility issues across all DoctrineBundle versions.

#### Changes

- **DoctrineBundle middleware configuration**: Removed YAML middleware configuration (`middlewares` and `yamlMiddleware`)
- YAML middleware options are not reliably available across all DoctrineBundle versions
- Some versions (like 2.17.1) do not support these options, causing "Unrecognized option" errors
- Changed to use only reflection-based middleware application via `QueryTrackingConnectionSubscriber`
- This approach works consistently across all DoctrineBundle versions (2.x and 3.x)
- **QueryTrackingConnectionSubscriber**: Added required `getSubscribedEvents()` method for `EventSubscriberInterface` compliance
- Fixes "Class contains 1 abstract method" error

#### What This Means

- **No configuration changes required**: The bundle automatically uses reflection-based middleware application
- **No database changes required**: This is a code-only fix
- **Fixes installation errors**: Resolves "Unrecognized option 'middlewares'" errors when installing the bundle
- **Works across all versions**: No more compatibility issues with different DoctrineBundle versions

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

#### Troubleshooting

**Issue: Still seeing "Unrecognized option 'middlewares'" error**

- **Solution**: Clear Symfony cache and verify the bundle version:
  ```bash
  php bin/console cache:clear
  composer show nowo-tech/performance-bundle
  ```
  Make sure you're using version 0.0.5 or higher.

**Issue: Middleware not being registered**

- **Solution**: Run the diagnose command to check middleware registration:
  ```bash
  php bin/console nowo:performance:diagnose
  ```
  The command will show that middleware is applied via Event Subscriber (Reflection).

**Issue: "Class contains 1 abstract method" error**

- **Solution**: This was fixed in version 0.0.5. Update to the latest version:
  ```bash
  composer update nowo-tech/performance-bundle
  php bin/console cache:clear
  ```

## Upgrading to 0.0.4 (2026-01-27)

### Bug Fix

This version fixes a fatal error that occurred during container compilation.

#### Changes

- **PerformanceDataCollector Throwable import**: Added missing `use Throwable;` import statement
- Fixes "Class 'Nowo\PerformanceBundle\DataCollector\Throwable' not found" error
- Resolves ReflectionException during container compilation

#### What This Means

- **No configuration changes required**: This is a code-only fix
- **No database changes required**: No schema changes
- **Fixes fatal error**: Resolves the error that prevented the application from starting

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

#### Troubleshooting

**Issue: Still seeing the Throwable error**

- **Solution**: Clear Symfony cache and verify the bundle version:
  ```bash
  php bin/console cache:clear
  composer show nowo-tech/performance-bundle
  ```
  Make sure you're using version 0.0.4 or higher.

## Upgrading to 0.0.3 (2026-01-27)

### Compatibility Fix

This version fixes a compatibility issue with DoctrineBundle middleware configuration.

#### Changes

- **DoctrineBundle middleware configuration**: Changed from using `yamlMiddleware` to always using `middlewares` for DoctrineBundle 2.x
- The `yamlMiddleware` option is not reliably available across all DoctrineBundle 2.x versions, even when the version suggests it should be supported
- The `middlewares` option is more widely supported and works consistently across all DoctrineBundle 2.x versions

#### What This Means

- **No configuration changes required**: The bundle automatically uses the correct configuration method
- **No database changes required**: This is a configuration-only fix
- **Fixes installation errors**: Resolves "Unrecognized option 'yamlMiddleware'" errors when installing the bundle

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/performance-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

#### Troubleshooting

**Issue: Still seeing "Unrecognized option 'yamlMiddleware'" error**

- **Solution**: Clear Symfony cache and verify the bundle version:
  ```bash
  php bin/console cache:clear
  composer show nowo-tech/performance-bundle
  ```
  Make sure you're using version 0.0.3 or higher.

**Issue: Middleware not being registered**

- **Solution**: Run the diagnose command to check middleware registration:
  ```bash
  php bin/console nowo:performance:diagnose
  ```
  The command will show which method is being used to register the middleware.

## Upgrading to 0.0.2 (2026-01-27)

### New Features Overview

This version adds HTTP status code tracking, performance alert notifications, sampling for high-traffic routes, configurable query tracking threshold, auto-refresh dashboard, and comprehensive test coverage improvements.

### Database Schema Changes

**IMPORTANT**: You need to update your database schema to include the new `status_codes` field.

#### New Field Added

- `status_codes` (JSON, nullable) - HTTP status codes counts (e.g., {'200': 100, '404': 5, '500': 2})

#### Migration Steps

**Option 1: Using the Bundle Command (Recommended)**

```bash
# Add missing columns without losing data
# Also fixes AUTO_INCREMENT if missing (handles foreign keys automatically)
php bin/console nowo:performance:create-table --update
```

**Note**: This command also automatically fixes the `id` column AUTO_INCREMENT if it's missing, even if there are foreign key constraints. The command temporarily drops and restores foreign keys during the fix.

**Option 2: Using Doctrine Migrations (Recommended for Production)**

```bash
# Generate migration
php bin/console doctrine:migrations:diff

# Review the migration file
# Then apply it
php bin/console doctrine:migrations:migrate
```

**Option 3: Manual SQL**

```sql
ALTER TABLE routes_data 
  ADD COLUMN status_codes JSON NULL;
```

### New Configuration Options

#### HTTP Status Code Tracking

Configure which HTTP status codes to track and calculate ratios for:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    # Status codes to track (default: 200, 404, 500, 503)
    track_status_codes: [200, 404, 500, 503]
```

**Use cases:**
- Monitor success rates (200 vs errors)
- Track error rates (404, 500, 503)
- Identify problematic routes

**Example configuration:**
```yaml
nowo_performance:
    track_status_codes: [200, 201, 400, 404, 500, 503]
```

#### Performance Notifications

Enable automatic notifications when performance thresholds are exceeded:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    notifications:
        enabled: true
        email:
            enabled: true
            from: 'noreply@example.com'
            to: ['admin@example.com']
        slack:
            enabled: true
            webhook_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
```

**See [NOTIFICATIONS.md](NOTIFICATIONS.md) for complete documentation.**

#### Sampling Rate

Reduce database load for frequently accessed routes by tracking only a percentage of requests:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    # Sampling rate: 0.0 to 1.0 (where 1.0 = 100% tracking)
    # Example: 0.1 = only track 10% of requests
    sampling_rate: 1.0  # Default: 1.0 (track all requests)
```

**Use cases:**
- High-traffic production environments
- Routes with thousands of requests per minute
- When database write performance is a concern

**Example configuration for production:**
```yaml
nowo_performance:
    sampling_rate: 0.1  # Track only 10% of requests
```

#### Query Tracking Threshold

Configure minimum query count to track query execution time:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    # Minimum query count to track query execution time
    # Queries below this threshold are counted but not timed individually
    query_tracking_threshold: 0  # Default: 0 (track all queries)
```

**Use cases:**
- Reduce overhead for routes with very few queries
- Focus timing on routes with significant query activity

**Example configuration:**
```yaml
nowo_performance:
    query_tracking_threshold: 5  # Only time queries if route has 5+ queries
```

#### Auto-Refresh Dashboard

Enable automatic dashboard refresh with visual countdown:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    dashboard:
        # Auto-refresh interval in seconds (0 = disabled)
        auto_refresh_interval: 30  # Default: 0 (disabled)
```

**Features:**
- Visual countdown indicator
- Automatically pauses when window loses focus
- Improves real-time monitoring experience

**Example configuration:**
```yaml
nowo_performance:
    dashboard:
        auto_refresh_interval: 30  # Refresh every 30 seconds
```

### Migration Steps

1. **Update database schema** (if upgrading from 0.0.1):
   ```bash
   php bin/console nowo:performance:create-table --update
   ```

2. **Update configuration** (optional):
   ```yaml
   # config/packages/nowo_performance.yaml
   nowo_performance:
       track_status_codes: [200, 404, 500, 503]
       sampling_rate: 1.0
       query_tracking_threshold: 0
       dashboard:
           auto_refresh_interval: 0
       notifications:
           enabled: false  # Enable if you want notifications
   ```

3. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

### Breaking Changes

- **None** - All new features are backward compatible

### Testing Your Upgrade

1. **Verify database schema**:
   ```bash
   php bin/console nowo:performance:diagnose
   # Should show status_codes column exists
   ```

2. **Verify configuration**:
   ```bash
   php bin/console debug:container --parameter=nowo_performance.track_status_codes
   php bin/console debug:container --parameter=nowo_performance.sampling_rate
   php bin/console debug:container --parameter=nowo_performance.query_tracking_threshold
   php bin/console debug:container --parameter=nowo_performance.dashboard.auto_refresh_interval
   ```

3. **Test status code tracking**:
   - Make requests to routes with different status codes (200, 404, 500)
   - Check dashboard to see status code ratios displayed
   - Verify ratios are calculated correctly

4. **Test notifications** (if enabled):
   - Set low thresholds temporarily
   - Make a request that exceeds thresholds
   - Verify notifications are sent

5. **Test sampling**:
   - Set `sampling_rate: 0.5` (track 50% of requests)
   - Make multiple requests to the same route
   - Verify that approximately 50% are recorded

6. **Test auto-refresh**:
   - Set `auto_refresh_interval: 30`
   - Open dashboard and verify countdown appears
   - Verify dashboard refreshes after 30 seconds

### Troubleshooting

**Issue: Error "Field 'id' doesn't have a default value"**

- **Cause**: The `id` column in the `routes_data` table is missing AUTO_INCREMENT
- **Solution**: Run the update command to fix it automatically:
  ```bash
  php bin/console nowo:performance:create-table --update
  ```
  This command will:
  - Detect missing AUTO_INCREMENT on the `id` column
  - Temporarily drop foreign keys that reference the `id` column
  - Add AUTO_INCREMENT to the `id` column
  - Restore all foreign keys with their original rules
- **Note**: If you have foreign keys referencing the `id` column (e.g., from `routes_data_records` table), the command handles them automatically

**Issue: Status codes not being tracked**

- **Solution**: Verify the column exists and configuration is correct:
  ```bash
  php bin/console nowo:performance:create-table --update
  php bin/console debug:container --parameter=nowo_performance.track_status_codes
  ```

**Issue: Notifications not working**

- **Solution**: Verify configuration and dependencies:
  ```bash
  php bin/console debug:container --parameter=nowo_performance.notifications.enabled
  # For email: composer require symfony/mailer
  # For webhooks: composer require symfony/http-client
  ```

**Issue: Sampling not working**

- **Solution**: Clear cache and verify configuration is loaded:
  ```bash
  php bin/console cache:clear
  php bin/console debug:container --parameter=nowo_performance.sampling_rate
  ```

**Issue: Auto-refresh not working**

- **Solution**: Verify JavaScript is enabled and check browser console for errors

## Upgrading to 0.0.1 (2026-01-26)

### New Features Overview

This version adds significant new features including memory tracking, access frequency, record management, review system, data export, and enhanced Web Profiler integration.

### Database Schema Changes

**IMPORTANT**: You need to update your database schema to include the new fields.

#### New Fields Added

- `memory_usage` (BIGINT, nullable) - Peak memory usage in bytes
- `access_count` (INTEGER, default: 1) - Number of times route was accessed
- `last_accessed_at` (DATETIME_IMMUTABLE, nullable) - Last access timestamp
- `reviewed` (BOOLEAN, default: false) - Whether record has been reviewed
- `reviewed_at` (DATETIME_IMMUTABLE, nullable) - Review timestamp
- `queries_improved` (BOOLEAN, nullable) - Whether queries improved after review
- `time_improved` (BOOLEAN, nullable) - Whether time improved after review
- `reviewed_by` (STRING, nullable) - Username of reviewer

#### Migration Steps

**Option 1: Using the Bundle Command (Recommended)**

```bash
# Drop and recreate the table (WARNING: This will delete all data)
php bin/console nowo:performance:create-table --force
```

**Option 2: Using Doctrine Migrations (Recommended for Production)**

```bash
# Generate migration
php bin/console doctrine:migrations:diff

# Review the migration file
# Then apply it
php bin/console doctrine:migrations:migrate
```

**Option 3: Manual SQL**

If you prefer to manually update the schema:

```sql
ALTER TABLE routes_data 
  ADD COLUMN memory_usage BIGINT NULL,
  ADD COLUMN access_count INTEGER NOT NULL DEFAULT 1,
  ADD COLUMN last_accessed_at DATETIME_IMMUTABLE NULL,
  ADD COLUMN reviewed BOOLEAN NOT NULL DEFAULT FALSE,
  ADD COLUMN reviewed_at DATETIME_IMMUTABLE NULL,
  ADD COLUMN queries_improved BOOLEAN NULL,
  ADD COLUMN time_improved BOOLEAN NULL,
  ADD COLUMN reviewed_by VARCHAR(255) NULL;

-- Add indexes
CREATE INDEX idx_route_env_access_count ON routes_data(env, access_count);
CREATE INDEX idx_route_reviewed ON routes_data(reviewed);
CREATE INDEX idx_route_reviewed_at ON routes_data(reviewed_at);
```

### New Configuration Options

#### Record Management

Enable individual record deletion from the dashboard:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    dashboard:
        enable_record_management: true  # Default: false
```

#### Review System

Enable the record review system:

```yaml
# config/packages/nowo_performance.yaml
nowo_performance:
    dashboard:
        enable_review_system: true  # Default: false
```

**Note**: Both features are disabled by default for backward compatibility. Enable them explicitly if needed.

### New Commands

Three new commands are available:

1. **`nowo:performance:create-table`** - Create the database table
   ```bash
   php bin/console nowo:performance:create-table
   php bin/console nowo:performance:create-table --force  # Drop and recreate
   ```

2. **`nowo:performance:diagnose`** - Diagnostic information
   ```bash
   php bin/console nowo:performance:diagnose
   ```

3. **`nowo:performance:check-dependencies`** - Check optional dependencies
   ```bash
   php bin/console nowo:performance:check-dependencies
   ```

### Enhanced Command: `nowo:performance:set-route`

The `set-route` command now supports memory usage:

```bash
php bin/console nowo:performance:set-route app_home \
    --request-time=0.5 \
    --queries=10 \
    --memory=1048576  # New option: memory in bytes
```

### Dashboard Changes

#### New Features

- **Export buttons** - CSV and JSON export in dashboard header
- **Clear All Records** - Button to clear all records (with referer redirect)
- **Access Count column** - Shows how many times each route was accessed
- **Last Accessed At column** - Shows last access timestamp
- **Review Status column** - Shows review status and improvement indicators
- **Action buttons** - Delete and review buttons (when enabled)

#### Breaking Changes

- **None** - All new features are opt-in via configuration

### Web Profiler Integration

The PerformanceDataCollector now shows:
- Access frequency (how many times route was accessed)
- Ranking by request time (position among all routes)
- Ranking by query count (position among all routes)
- Total routes count

This information is automatically collected if the route exists in the database.

### Optional Dependencies

The bundle now optionally uses Symfony UX TwigComponent for better performance. If not installed, it falls back to traditional Twig includes.

To install (optional):
```bash
composer require symfony/ux-twig-component
```

### Testing Your Upgrade

1. **Verify database schema**:
   ```bash
   php bin/console nowo:performance:diagnose
   ```

2. **Check table structure**:
   ```bash
   php bin/console doctrine:schema:validate
   ```

3. **Test dashboard**:
   - Access `/performance` (or your configured path)
   - Verify new columns are visible
   - Test export functionality
   - Test record management (if enabled)

4. **Test commands**:
   ```bash
   php bin/console nowo:performance:create-table --help
   php bin/console nowo:performance:diagnose
   php bin/console nowo:performance:check-dependencies
   ```

### Troubleshooting

**Issue: Missing columns in database**

- **Solution**: Run the migration or use `nowo:performance:create-table --force`

**Issue: Export buttons not visible**

- **Solution**: Clear Symfony cache: `php bin/console cache:clear`

**Issue: Review system not working**

- **Solution**: Enable it in configuration: `enable_review_system: true`

**Issue: Query tracking not working**

- **Solution**: Run `php bin/console nowo:performance:diagnose` to check configuration

**First-time installation:** If you are installing the bundle for the first time, see [INSTALLATION.md](INSTALLATION.md).

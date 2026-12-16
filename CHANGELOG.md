# Changelog

## Unreleased

- Migrate `SettingsRoutes` from the `Yiisoft\Router\Route::get()`/`Route::post()` static
  factories deprecated in `yiisoft/router` 4.1.0 to `new \Yiisoft\Router\Route\Get()` /
  `new \Yiisoft\Router\Route\Post()`. Behavior is identical (same paths, handlers, names,
  middleware order); `yiisoft/router` is now required at `^4.1`, where the replacement
  classes exist.

## 2.0.1 — 2026-11-23

- Require `yiisoft/validator` ^2.6.2 for the fix to [GHSA-c4w6-v59v-38v5](https://github.com/yiisoft/validator/security/advisories/GHSA-c4w6-v59v-38v5).

- Mutation testing now counts code the tests execute without naming it in `#[Covers]`
  (`infection --with-uncovered`), with `PublicVisibility` off as in the monorepo
  template; overall MSI 86% (was 81% with uncovered code counted under the old mutator set). No `src/` or test changes.

## 2.0.0 — 2026-10-17

- Actions read the `{key}` route argument from constructor-injected `Yiisoft\Router\CurrentRoute`
  instead of the `#[RouteArgument]` attribute. The attribute is resolved only when the host app's
  middleware dispatcher carries a parameters resolver (`Yiisoft\Input\Http\HydratorAttributeParametersResolver`
  from `yiisoft/input-http`, the `yiisoft/app` template wiring); without it every route with an
  argument (edit, update, reset) answered 400 because the action was never invoked. `yiisoft/input-http`
  is no longer needed at all. Breaking: `Yii\Edit\Action`, `Yii\Update\Action` and `Yii\Reset\Action`
  take `CurrentRoute` in the constructor and no longer accept a hydrated `$key` parameter.
  The `->action(SomeAction::class)` route form the package ships needs
  `yiisoft/middleware-dispatcher` 5.2+ (invokable class-name definitions); the
  `require-dev` floor now pins it so the suite tests against a dispatcher the
  routes actually work on.
  Fixes #15.

## 1.0.2 — 2026-06-30

- Add `/benchmarks` and `/Makefile` to `.gitattributes` export-ignore.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.0.1 — 2026-06-27

- Migrate test suite from PHPUnit to Testo. Internal change, no public API impact.

## 1.0.0 — 2026-06-19

Initial release: a Bootstrap 5 admin UI for managing `rasuvaeff/yii3-settings`
runtime settings.



# OpsGenie Notifications for Laravel

## Unreleased
##### 2026-XX-YY

- Changed the minimum Laravel versions to v12.77 and v13.46, respectively
- Added PHP 8.6 support

## 1.6.0
##### 2026-12-07

- Removed PHP 8.1 and 8.2 support
- Removed Laravel 10 and 11 support
- Removed the direct Guzzle dependency (illuminate/http handles it internally since Laravel 11)
- Changed the minimum Laravel versions to v12.74 and v13.44.1, respectively

## 1.5.1
##### 2026-12-07

- Allow Guzzle v8 thanks [Johnson Page](https://github.com/jwpage) #6

## 1.5.0
##### 2026-04-22

- Added Laravel 13 support
- Removed Laravel 9 support
- Removed PHP 8.0 support

## 1.4.0
##### 2025-03-11

- Added Laravel 12 support
- Added PHP 8.4 support

## 1.3.0
##### 2024-03-15

- Added Laravel 11 support
- Added PHP 8.3 support

## 1.2.0
##### 2023-04-05

- Added Laravel 10 support
- Added PHP 8.2 support
- Removed Laravel 8 support
- Removed PHP 7.4 support

## 1.1.0
##### 2022-03-18

- Added PHP 8.1 Support
- Added Laravel 9 Support
- Changed the minimum Laravel requirement to 8.22.1, see [CVE-2021-21263](https://blog.laravel.com/security-laravel-62011-7302-8221-released)

## 1.0.2
##### 2021-07-28

- Fixed missing laravel auto-discovery

## 1.0.1
##### 2021-07-28

- Changed Guzzle requirement to allowing v6.5 and v7.0.1+ (it was 7.3+ before)

## 1.0.0
##### 2021-07-28

- Initial release
- Added `CreateAlert` and `PingHeartbeat` commands
- Added OpsGenie [Custom Laravel Notification Channel](https://laravel.com/docs/8.x/notifications#custom-channels)

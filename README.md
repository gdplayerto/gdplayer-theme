# GDPlayer Theme v1

[![PHP](https://img.shields.io/badge/PHP-%3E%3D8.1-blue.svg?logo=php)](https://www.php.net/)
[![PHPStan](https://img.shields.io/badge/PHPStan-level%208-brightgreen.svg)](https://phpstan.org/)
[![PHP-CS-Fixer](https://img.shields.io/badge/PHP--CS--Fixer-clean-brightgreen.svg)](https://cs.symfony.com/)
[![PHPCS](https://img.shields.io/badge/PHPCS-PSR--12-blue.svg)](https://github.com/PHPCSStandards/PHP_CodeSniffer)

Official GDPlayer Theme v1 for the **GDPlayer** application.

## Continuous integration

The quality gates run on PHP 8.1 through 8.6. On PHP 8.6, PHP-CS-Fixer and PHPUnit
currently fail and are therefore not run on that version; the remaining checks
(PHPStan, PHPCS, the security gates and Semgrep) still run.

---

## 📋 Theme Installation Guide

To install and activate **GDPlayer Theme v1** on your GDPlayer installation, follow these steps:

### 1. Extract / Move Theme Files
- Copy/extract all contents from this repository into the following folder on your GDPlayer server:
  ```text
  themes/gdplayer/
  ```

---

### 2. Activate the Theme via General Settings
Activate the theme from the GDPlayer Admin Panel instead of editing configuration files:

1. Log in to the **Admin Panel** and open **Settings → General Settings**.
2. In the **General Settings** card, find the **Active Theme** dropdown.
3. Select **GDPlayer Theme v1** from the list.
4. Save the settings to apply the theme.

---

### 3. Done
The **GDPlayer Theme v1** theme is now successfully installed and active on your GDPlayer application.

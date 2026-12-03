<laravel-boost-guidelines>
# Laravel Application

This repository contains a Laravel application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install the prerequisites with the appropriate command:

macOS:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

Linux:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>

## Environment Variables

This application reads its configuration from environment variables. Check whether the application root contains a `.env.schema` file.

When `.env.schema` exists, the application uses [varlock](https://varlock.dev) to load and validate its environment:

- Read `.env.schema` to learn which variables exist, their types, and which are sensitive. Never read, print, or edit a `.env` file that Git ignores, such as `.env`, `.env.local`, or `.env.production.local`, because it can contain secrets. Committed files, such as `.env.schema`, `.env.example`, and environment files like `.env.staging`, are safe to read.
- Never write a secret value into a committed file. Declare the variable as `@sensitive` and ask the user to set its value, or load it with a varlock plugin function, such as one for 1Password or AWS Secrets Manager.
- Run application commands through varlock, such as `varlock run -- php artisan test`, so they receive the validated environment.
- Run `varlock load` to check that the environment is valid. It masks sensitive values in its output. If the schema sets `@currentEnv=$APP_ENV`, check another environment with `APP_ENV=production varlock load`.
- When you add a variable, declare it in `.env.schema` with decorators such as `@required`, `@sensitive`, and `@type`, and add it to `.env.example` as well, so the application still works without varlock.
- Keep reading variables with `env()` in `config/` files and `config()` everywhere else. Varlock passes every variable to PHP as a regular environment variable, so Laravel loads them as usual.
- If the schema uses `@generatePhpEnv`, varlock generates a typed `Env` class from it on `varlock load`, `varlock run`, and `varlock codegen`. Never edit that class by hand; change `.env.schema` and run `varlock codegen` instead.
- In production, start every PHP process, such as PHP-FPM, Octane, and queue workers, with `varlock run --`. PHP-FPM pools also need `clear_env = no` so the variables reach PHP.

When `.env.schema` doesn't exist, use `.env` and `.env.example` as usual, and don't add varlock unless the user asks for it.

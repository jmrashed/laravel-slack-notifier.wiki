# Laravel Slack Notifier

**Laravel Slack Notifier** is a package designed to send exceptions and variable dumps directly to your Slack channel. It integrates seamlessly with Laravel and provides a variety of customization options to tailor the notifications to your needs.

---

## Table of Contents

- [[Installation](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#installation)](#installation)
- [[Configuration](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#configuration)](#configuration)
  - [[Environment Variables](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#environment-variables)](#environment-variables)
  - [[Config File](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#config-file)](#config-file)
- [[Usage](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#usage)](#usage)
  - [[Sending Notifications](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#sending-notifications)](#sending-notifications)
  - [[Customizing Slack Messages](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#customizing-slack-messages)](#customizing-slack-messages)
- [[Exception Handling](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#exception-handling)](#exception-handling)
- [[Caching Repeated Exceptions](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#caching-repeated-exceptions)](#caching-repeated-exceptions)
- [[Changelog](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#changelog)](#changelog)
- [[Testing](https://chatgpt.com/c/67af0978-fd94-8003-bc8d-7c5a9ec6336b#testing)](#testing)

---

## Installation

To install the package, use Composer:

```bash
composer require jmrashed/slack-notifier
```

---

## Configuration

After installation, publish the configuration file with the following command:

```bash
php artisan vendor:publish --provider="Jmrashed\SlackNotifier\SlackNotifierServiceProvider"
```

This will generate a `slack-notifier.php` file in your `config` directory.

---

### Environment Variables

In your `.env` file, configure the following environment variables:

```env
LOG_SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK
LOG_SLACK_CHANNEL=#your-channel
LOG_SLACK_USERNAME=Your Bot Name
LOG_SLACK_EMOJI=:robot_face:
LOG_SLACK_CACHE_SECONDS=60
```

- `LOG_SLACK_WEBHOOK_URL`: The Slack webhook URL to send notifications to.
- `LOG_SLACK_CHANNEL`: The Slack channel where the message will be posted.
- `LOG_SLACK_USERNAME`: The username of your Slack bot.
- `LOG_SLACK_EMOJI`: The emoji used by your Slack bot.
- `LOG_SLACK_CACHE_SECONDS`: The number of seconds to suppress repeated exceptions.

---

### Config File

The `slack-notifier.php` configuration file is where you can fine-tune your package settings. Some important options include:

- `webhook_urls`: Defines the webhook URL(s) for sending messages.
- `channel`: Default Slack channel to send messages to.
- `username`: Name of the Slack bot.
- `emoji`: Emoji associated with the Slack bot.
- `cache_seconds`: Set a caching duration to suppress repeated exceptions.
- `formatter`: Class to format the message before sending.

---

## Usage

### Sending Notifications

To send a notification to Slack, you can use the `SlackNotifier` facade:

```php
use Jmrashed\SlackNotifier\Facades\SlackNotifier;

SlackNotifier::to('default')
    ->channel('#your-channel')
    ->username('Your Bot')
    ->emoji(':robot_face:')
    ->send($message);
```

Where `$message` can be either a string or an exception that you want to send to Slack.

### Customizing Slack Messages

You can customize the format of Slack messages by providing your own formatter class. You can specify a formatter class in the configuration file.

```php
'formatter' => YourCustomFormatterClass::class,
```

---

## Exception Handling

The package can automatically send exceptions to Slack. For example, when an exception is thrown, you can use the following in your `App\Exceptions\Handler.php` file:

```php
use Jmrashed\SlackNotifier\Facades\SlackNotifier;

public function report(Exception $exception)
{
    if ($exception instanceof SomeSpecificException) {
        SlackNotifier::to('default')->send($exception);
    }

    parent::report($exception);
}
```

This will send the exception directly to the Slack channel.

---

## Caching Repeated Exceptions

To avoid spamming your Slack channel with the same exception, the package supports caching. The configuration option `LOG_SLACK_CACHE_SECONDS` defines how long to suppress identical exceptions. If the same exception occurs within the specified duration, it will not be sent again.

You can modify this setting in the `.env` file.

---

## [Changelog](https://chatgpt.com/c/CHANGELOG.md)

For details on changes and updates to the package, please see the [Changelog](./CHANGELOG.md).

---

## Testing

This package supports unit testing with Pest and Orchestra Testbench. To test the package, you can use the following commands:

```bash
php artisan test
```

Ensure you have set up your `.env` for testing purposes. 
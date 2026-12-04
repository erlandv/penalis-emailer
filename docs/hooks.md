# Hooks Reference

All active filters and actions provided by **Penalis Emailer** (`v3.0.0+`) for customization and integration.

## Filters

### `penalis_logo_url`

Modify the header logo URL rendered in HTML email templates (runs after reading the saved Logo URL setting).

```php
add_filter('penalis_logo_url', function(string $url): string {
    return 'https://example.com/custom-logo.png';
});
```

---

### `penalis_eligible_roles`

Modify the WordPress user roles eligible to appear in the recipients list on the Compose page.

> **Note:** Accounts with `_penalis_account_status` set to `pending` or `suspended` are still excluded by `Penalis_Emailer_Config::get_eligible_user_query_args()`.

**Default:** `['penalis_writer', 'author', 'contributor']`

```php
add_filter('penalis_eligible_roles', function(array $roles): array {
    $roles[] = 'editor';
    return $roles;
});
```

---

### `penalis_users_per_page`

Modify the default users-per-page constant (`Penalis_Emailer_Config::USERS_PER_PAGE`, default `20`).

```php
add_filter('penalis_users_per_page', function(int $per_page): int {
    return 50;
});
```

---

### `penalis_email_recipients`

Modify the array of recipient user IDs before they are validated and enqueued for background sending.

**Parameters:**
- `$user_ids` *(array)* — array of WordPress user IDs

```php
// Exclude a specific user ID from manual sends
add_filter('penalis_email_recipients', function(array $user_ids): array {
    return array_values(array_filter($user_ids, fn($id) => (int) $id !== 42));
});
```

---

### `penalis_email_subject`

Customize the subject line for outgoing queued manual emails before `wp_mail()` is called.

**Parameters:**
- `$subject` *(string)* — current email subject
- `$post_id` *(int)* — always `0` for manual emails (retained for backward compatibility)

```php
add_filter('penalis_email_subject', function(string $subject, int $post_id): string {
    return '[Penalis] ' . $subject;
}, 10, 2);
```

---

### `penalis_email_message`

Modify the rendered HTML body of an outgoing queued manual email before `wp_mail()` is called.

**Parameters:**
- `$message` *(string)* — rendered HTML email body
- `$post_id` *(int)* — always `0` for manual emails

```php
add_filter('penalis_email_message', function(string $message, int $post_id): string {
    return $message;
}, 10, 2);
```

---

### `penalis_email_headers`

Modify the email headers array (e.g. add `Reply-To`) before `wp_mail()` is called.

**Parameters:**
- `$headers` *(array)* — current headers array (includes `Content-Type` and optional `Cc`; the sender email address is delegated to the active WordPress/SMTP mailer while the display name is passed via `wp_mail_from_name`)
- `$post_id` *(int)* — always `0` for manual emails

```php
add_filter('penalis_email_headers', function(array $headers, int $post_id): array {
    $headers[] = 'Reply-To: Redaksi Penalis <redaksi@penalis.com>';
    return $headers;
}, 10, 2);
```

---

## Actions

### `penalis_email_queued`

Fired immediately after a manual email batch is inserted into the send queue and scheduled for WP-Cron processing.

**Parameters:**
- `$data` *(array)* — keys: `job_id`, `subject`, `recipient_count`

```php
add_action('penalis_email_queued', function(array $data): void {
    error_log(sprintf(
        'Penalis Emailer job %s queued for %d recipients (%s)',
        $data['job_id'],
        $data['recipient_count'],
        $data['subject']
    ));
});
```

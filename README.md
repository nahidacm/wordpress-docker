## 🚀 How to Run

```bash
docker compose up -d
```

Now open:

- **WordPress** → [http://localhost:8080](http://localhost:8988)
- **phpMyAdmin** → [http://localhost:8081](http://localhost:8989)

---

## ✏️ Editing WordPress Code (Host Binding)

All WordPress files live on your machine:

```text
wordpress/
├── wp-config.php
├── wp-content/
│   ├── themes/
│   ├── plugins/
│   └── uploads/
```

You can:

- Edit theme PHP files
- Develop plugins
- Add custom MU plugins
- Commit code to Git (recommended)

⚠️ **Tip**: For safety, usually commit only:

```text
wordpress/wp-content/
```

---

## 🧠 Pro Tips (Optional)

### 1️⃣ Enable WP Debug Mode

Edit `wordpress/wp-config.php`:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', true);
```

### 2️⃣ Custom PHP config

If you want custom PHP settings:

```yaml
volumes:
  - ./php.ini:/usr/local/etc/php/php.ini
```

### 3️⃣ Production-ready?

For production:

- Use **nginx + php-fpm**
- Disable phpMyAdmin
- Use secrets instead of `.env`
- Use read-only volumes

# Dam Spam Documentation

Dam Spam is a comprehensive spam protection plugin for WordPress that blocks spam registrations, login attempts, comments, and contact form submissions through multiple layers of protection.

## How Dam Spam Works

Dam Spam runs a series of configurable checks whenever someone tries to register, log in, comment, or submit a form on your WordPress site. Each submission goes through two main stages:

1. **Allow List Checks** - First, Dam Spam checks if the user should be automatically allowed (trusted IPs, payment processors, Google crawlers, etc.)
2. **Block Checks** - If not on the allow list, Dam Spam runs various spam detection checks (disposable emails, known spam IPs, suspicious behavior, etc.)

When a submission is flagged as suspicious, you can either block it outright or present a CAPTCHA challenge. Legitimate users are cached to speed up future submissions, while known spam sources are permanently blocked.

## Summary Settings

The Summary page displays statistics about blocked spam and allows you to clear your statistics.

### Clear Statistics

Reset all spam blocking statistics to zero.

**Why Use This Feature:** Useful for starting fresh after testing or making significant configuration changes.

**What Conflicts This Feature May Cause:** None. This only clears statistics and doesn't affect your protection settings or lists.

## Protections Settings

The Protections page is where you enable or disable specific spam detection methods.

### Form Checking

#### Check for WordPress Forms

Detect and validate standard WordPress registration, login, and comment forms.

**Why Use This Feature:** Ensures spam protection runs on native WordPress forms.

**What Conflicts This Feature May Cause:** None for standard WordPress sites. If you're using custom login/registration plugins, you may need to test compatibility.

#### Only Check Native WordPress Forms

Bypass spam checks for third-party form plugins (Contact Form 7, Gravity Forms, WooCommerce, etc.).

**Why Use This Feature:** Prevents conflicts with ecommerce checkout processes or complex forms that have their own validation.

**What Conflicts This Feature May Cause:** WooCommerce users experiencing checkout issues should enable this. May reduce spam protection on third-party forms.

#### Check Comments

Run spam protection on comment submissions.

**Why Use This Feature:** Blocks spam comments from bots and known spammers.

**What Conflicts This Feature May Cause:** Rare conflicts with comment plugins. If legitimate comments are blocked, adjust your settings or add users to the allow list.

#### Check Registrations

Run spam protection on user registration attempts.

**Why Use This Feature:** Prevents spam bots from creating fake user accounts.

**What Conflicts This Feature May Cause:** May interfere with custom registration plugins or complex membership systems. Test after enabling.

#### Block XML-RPC

Block all XML-RPC requests to your site.

**Why Use This Feature:** Prevents brute force attacks and spam through XML-RPC, which is often exploited.

**What Conflicts This Feature May Cause:** Will break mobile apps, trackbacks, pingbacks, and services like Jetpack that rely on XML-RPC. Only enable if you don't use these features.

#### Block Email Notifications from Comments

Prevent WordPress from sending email notifications for new comments.

**Why Use This Feature:** Reduces email clutter if you receive many comments.

**What Conflicts This Feature May Cause:** You won't receive notifications for legitimate comments either. Not recommended if you need to moderate comments actively.

#### Check Email Addresses

Validate email address format and check against disposable email services.

**Why Use This Feature:** Blocks fake or temporary email addresses commonly used by spammers.

**What Conflicts This Feature May Cause:** May block legitimate users who use privacy-focused email services. Check logs if users report registration issues.

#### Check IP Addresses

Validate IP addresses and check them against various blocklists.

**Why Use This Feature:** Identifies and blocks traffic from known spam sources, VPNs, and hosting providers commonly used by bots.

**What Conflicts This Feature May Cause:** May block legitimate users behind VPNs or corporate networks. Consider adding exceptions to your allow list.

### Private Mode

#### Users Must Be Logged in to View Site

Require authentication to view any part of your site.

**Why Use This Feature:** Creates a private members-only site or protects sites during development.

**What Conflicts This Feature May Cause:** Makes your entire site inaccessible to the public, including search engines. Only use for private communities or development sites.

### Prevent Lockouts

#### Automatically Add Admins to Allow List

Automatically add administrator IP addresses to the allow list upon login.

**Why Use This Feature:** Ensures you won't accidentally lock yourself out when testing strict settings.

**What Conflicts This Feature May Cause:** If an attacker gains admin access, their IP will be whitelisted. Best for single-admin sites or trusted team environments.

#### Check Credentials on All Login Attempts

Verify username and password exist before running other spam checks.

**Why Use This Feature:** Prevents logging failed spam attempts with non-existent credentials.

**What Conflicts This Feature May Cause:** May interfere with 2FA plugins or custom authentication systems. Disable if experiencing 2FA failures.

### Validate Requests

#### Block Missing HTTP_ACCEPT Header

Block requests that don't include an HTTP_ACCEPT header.

**Why Use This Feature:** Most legitimate browsers send this header; bots often don't.

**What Conflicts This Feature May Cause:** May block some legitimate API requests, mobile apps, or older browsers. Monitor logs after enabling.

#### Block Invalid HTTP_REFERER

Block requests with suspicious or invalid referrer headers.

**Why Use This Feature:** Catches bots that spoof or omit proper referrer information.

**What Conflicts This Feature May Cause:** May block users with referrer-blocking browser extensions or privacy tools. Check logs for false positives.

#### Block Disposable Email Addresses

Block registration attempts using temporary/disposable email services.

**Why Use This Feature:** Prevents spam accounts using throwaway email addresses.

**What Conflicts This Feature May Cause:** May block legitimate users who prefer privacy-focused temporary email services. Rare false positives with lesser-known email providers.

#### Check for Long Emails, Usernames, and Passwords

Flag suspiciously long email addresses, usernames, or passwords.

**Why Use This Feature:** Spammers often use extremely long strings to try to break validation.

**What Conflicts This Feature May Cause:** May block legitimate users with very long email addresses (rare). Adjust length thresholds if needed.

#### Check for Short Emails and Usernames

Flag unusually short email addresses or usernames.

**Why Use This Feature:** Catches bots using minimal character combinations.

**What Conflicts This Feature May Cause:** May block users with legitimate short usernames. Consider the minimum length that makes sense for your site.

#### Check for BBCode

Detect BBCode markup in submissions.

**Why Use This Feature:** BBCode in registration forms or comments often indicates spam.

**What Conflicts This Feature May Cause:** Will block submissions from users who use BBCode if your site supports it (like forums). Disable for BBCode-enabled sites.

#### Check for Periods

Flag email addresses with unusual period patterns.

**Why Use This Feature:** Spammers often use multiple periods or period patterns that real users don't.

**What Conflicts This Feature May Cause:** May block some legitimate international email addresses with unusual formatting. Monitor logs.

#### Check for Hyphens

Flag excessive hyphens in usernames or emails.

**Why Use This Feature:** Multiple hyphens are common in spam patterns.

**What Conflicts This Feature May Cause:** May block legitimate users with hyphenated names. Adjust threshold if needed.

#### Check for Quick Responses

Block form submissions that happen too quickly after page load.

**Why Use This Feature:** Humans need time to read and fill forms; bots submit instantly.

**What Conflicts This Feature May Cause:** May block users with form auto-fill tools or very fast typists. May not work with caching plugins. Adjust timeout value if getting false positives.

#### Block 404 Exploit Probing

Block IPs that hit multiple non-existent URLs in a short time.

**Why Use This Feature:** Attackers scan for vulnerable files by trying many URLs; this detects that behavior.

**What Conflicts This Feature May Cause:** May block legitimate users if they repeatedly mistype URLs. Rare false positives.

#### Block IPs Detected by Akismet

Block IPs that Akismet has flagged as spam.

**Why Use This Feature:** Leverages Akismet's spam database for additional protection.

**What Conflicts This Feature May Cause:** Requires Akismet to be installed and configured. May block users who were falsely flagged by Akismet.

#### Check for Exploits

Scan submissions for common exploit patterns (SQL injection, XSS, etc.).

**Why Use This Feature:** Blocks malicious code injection attempts.

**What Conflicts This Feature May Cause:** Very rare false positives with legitimate technical content. May flag code examples in comments.

#### Check for Scripts

Detect and block JavaScript or other script tags in submissions.

**Why Use This Feature:** Prevents XSS attacks and malicious code injection.

**What Conflicts This Feature May Cause:** Will block legitimate users who try to share code examples unless you have syntax highlighting that escapes code.

#### Check for URLs

Detect and evaluate URLs in submissions.

**Why Use This Feature:** Many spam submissions contain multiple URLs.

**What Conflicts This Feature May Cause:** May flag legitimate users who share helpful links. Adjust URL threshold if needed.

#### Check Spam Words

Block submissions containing known spam keywords and phrases.

**Why Use This Feature:** Catches spam with common keywords like pharmaceutical terms, gambling, etc.

**What Conflicts This Feature May Cause:** May block legitimate discussion of blocked topics. Review and customize your spam word list.

### Network and Hosting

#### Block Login Attempts for "admin" Username

Block all login attempts using "admin" as the username.

**Why Use This Feature:** "admin" is the most commonly attacked username; blocking it stops many automated attacks.

**What Conflicts This Feature May Cause:** If you actually have an admin user named "admin", you'll need to create a new admin account with a different username first.

#### Check Ubiquity-Nobis and Other Blacklists

Check against Ubiquity server networks and other hosting provider blocklists.

**Why Use This Feature:** These networks host many spam operations.

**What Conflicts This Feature May Cause:** May block legitimate users on shared hosting from these providers. Rare false positives.

#### Check for Major Hosting Companies and Cloud Services

Flag traffic from major hosting providers and cloud services.

**Why Use This Feature:** Spammers often use hosting/cloud IPs rather than residential connections.

**What Conflicts This Feature May Cause:** May block legitimate users who browse from their work environment if their company uses these services. May block legitimate API requests.

#### Check for VPNs

Detect and block VPN connections.

**Why Use This Feature:** Spammers and attackers commonly use VPNs to hide their real location.

**What Conflicts This Feature May Cause:** Will block legitimate users who use VPNs for privacy. Not recommended for privacy-conscious audiences.

#### Check for Tor

Detect and block Tor exit nodes.

**Why Use This Feature:** Tor is often used by spammers and attackers to hide their identity.

**What Conflicts This Feature May Cause:** Blocks legitimate users who use Tor for privacy. Only enable if Tor users aren't part of your target audience.

#### Check for Repeated Hits

Block IPs that make multiple requests in a short time period.

**Why Use This Feature:** Catches bots that rapidly attempt multiple registrations or submissions.

**What Conflicts This Feature May Cause:** May block legitimate users who refresh pages frequently or submit forms multiple times due to errors.

#### Check for Amazon Cloud

Flag traffic from Amazon AWS IP ranges.

**Why Use This Feature:** AWS hosting is popular with spam operations.

**What Conflicts This Feature May Cause:** May block legitimate services hosted on AWS. Many legitimate sites and services use AWS.

#### Filter Login Requests

Apply spam filtering to login attempts.

**Why Use This Feature:** Protects login page from automated attacks.

**What Conflicts This Feature May Cause:** May interfere with programmatic login systems or mobile apps.

### Block Countries

#### Block Countries via Cloudflare

Use Cloudflare's firewall to block entire countries.

**Why Use This Feature:** Blocks traffic from countries where you have no legitimate users but receive lots of spam.

**What Conflicts This Feature May Cause:** Requires Cloudflare account and API configuration. Blocks all users from selected countries, including legitimate ones.

## Allowed Settings

Manage IP addresses, email addresses, and user IDs that should always be allowed through spam protection.

### Allow List Requests

View and manage requests from blocked users who asked to be added to your allow list.

**Why Use This Feature:** Legitimate users who were blocked can request access, and you can review and approve them.

**What Conflicts This Feature May Cause:** None. This is a manual review process.

### Allow Listed IPs

Manually add IP addresses that should bypass all spam checks.

**Why Use This Feature:** Whitelist your own IP, office IPs, or specific trusted users.

**What Conflicts This Feature May Cause:** Be careful not to whitelist attacker IPs. These IPs will bypass all protection.

### Allow Listed Emails

Add email addresses that should always be approved.

**Why Use This Feature:** Whitelist specific trusted users or email domains (like @yourcompany.com).

**What Conflicts This Feature May Cause:** Spammers who discover whitelisted emails could use them. Don't publicly share whitelisted emails.

### Allow Listed User IDs

Add WordPress user IDs that should bypass spam checks.

**Why Use This Feature:** Ensures registered members can log in and comment without spam checks.

**What Conflicts This Feature May Cause:** None for legitimate users. Don't add suspicious user IDs.

## Blocked Settings

Manage IP addresses, email addresses, and user IDs that should always be blocked.

### Manual Bans

Add specific IP addresses, email addresses, or email domains to permanently block.

**Why Use This Feature:** Manually block persistent spammers that automated checks don't catch.

**What Conflicts This Feature May Cause:** Blocking entire email domains may block legitimate users from those domains. Be specific.

### Automatic Bans

View IP addresses that were automatically banned by various protections (like login attempt limits).

**Why Use This Feature:** Review automated blocks to ensure legitimate users weren't caught.

**What Conflicts This Feature May Cause:** Automatically banned IPs are temporary and auto-cull at 100,000 entries. May include false positives.

## Challenges Settings

Configure how Dam Spam responds when suspicious activity is detected.

### Access Blocked Message

Customize the message shown to blocked users.

**Why Use This Feature:** Provide helpful information or contact details for blocked users.

**What Conflicts This Feature May Cause:** None. This is just the message text.

### Routing and Notifications

#### Send Blocked Users to URL

Redirect blocked users to a specific URL instead of showing a block message.

**Why Use This Feature:** Send users to a custom page with more information or contact form.

**What Conflicts This Feature May Cause:** Users won't see the standard block message. Ensure your redirect URL works.

#### Send Blocked Users to Allow Request Form

Show blocked users a form where they can request to be added to your allow list.

**Why Use This Feature:** Gives legitimate users who were blocked a way to request access.

**What Conflicts This Feature May Cause:** You'll receive requests to review. Spammers may submit fake requests.

#### Email Admin for New Requests

Receive email notifications when blocked users submit allow requests.

**Why Use This Feature:** Stay informed about access requests without checking the dashboard.

**What Conflicts This Feature May Cause:** Can generate many emails if you block many users. May be marked as spam.

#### Email Blocked Users when They're Allowed

Automatically notify users via email when you approve their allow request.

**Why Use This Feature:** Provides good user experience by informing approved users they can now access your site.

**What Conflicts This Feature May Cause:** Emails may be marked as spam. Ensure sender email is properly configured.

### CAPTCHA

#### Second Chance Challenge for Blocked Users

Choose which CAPTCHA system to present to suspicious users instead of blocking them outright.

Options:
- **Off** - No CAPTCHA; block immediately
- **Math Challenge** - Simple arithmetic question
- **Cloudflare Turnstile** - Cloudflare's privacy-friendly CAPTCHA
- **Google reCAPTCHA** - Google's CAPTCHA system
- **hCaptcha** - Privacy-focused alternative to reCAPTCHA

**Why Use This Feature:** Reduces false positives by giving suspicious users a chance to prove they're human.

**What Conflicts This Feature May Cause:** Requires API keys for Turnstile, reCAPTCHA, or hCaptcha. Adds friction to user experience. May not work with aggressive privacy tools.

#### Show CAPTCHA on Login Form

Display CAPTCHA on the WordPress login page.

**Why Use This Feature:** Protects against brute force login attacks.

**What Conflicts This Feature May Cause:** Adds extra step for all users logging in, including admins. May interfere with programmatic logins.

#### Show CAPTCHA on Registration Form

Display CAPTCHA on the registration form.

**Why Use This Feature:** Prevents automated bot registrations.

**What Conflicts This Feature May Cause:** Adds friction to registration process. May reduce registration conversions.

#### Show CAPTCHA on Comment Form

Display CAPTCHA on the comment form.

**Why Use This Feature:** Stops automated comment spam.

**What Conflicts This Feature May Cause:** May reduce comment engagement due to added friction.

## APIs Settings

Configure third-party spam detection services and API keys.

### Cloudflare Integration

#### Cloudflare Email

Your Cloudflare account email address.

**Why Use This Feature:** Required for Cloudflare API access to sync ban lists and block countries.

**What Conflicts This Feature May Cause:** Incorrect email prevents API authentication.

#### Cloudflare Global API Key

Your Cloudflare global API key (found in Cloudflare dashboard).

**Why Use This Feature:** Authenticates API requests to Cloudflare.

**What Conflicts This Feature May Cause:** Keep this key secure; it provides full account access.

#### Cloudflare Zone ID

The Zone ID for your domain (found in Cloudflare dashboard).

**Why Use This Feature:** Identifies which domain to apply rules to.

**What Conflicts This Feature May Cause:** Wrong Zone ID will prevent API operations from affecting your site.

### Blacklist Checking

#### Check DNSBLs (like Spamhaus.org)

Query DNS-based blacklists to check if IPs are known spam sources.

**Why Use This Feature:** Leverages multiple blocklists maintained by anti-spam organizations.

**What Conflicts This Feature May Cause:** Requires DNS queries which may add slight latency. Some false positives possible.

#### Check Stop Forum Spam

Query the Stop Forum Spam database for known spammer IPs, emails, and usernames.

**Why Use This Feature:** Accesses one of the largest spam databases on the internet.

**What Conflicts This Feature May Cause:** Requires API access. Free tier has query limits.

#### StopForumSpam.com API Key

Your API key from Stop Forum Spam (optional; only needed to report spam).

**Why Use This Feature:** Allows you to report confirmed spammers back to the database.

**What Conflicts This Feature May Cause:** Not required for checking; only for reporting.

#### Stop Forum Spam Thresholds

Configure how many incidents and how recent they must be to block.

**Why Use This Feature:** Fine-tune sensitivity. Higher frequency = stricter blocking.

**What Conflicts This Feature May Cause:** Too strict may block reformed users; too lenient may miss spammers.

#### Project Honeypot API Key

Your API key from Project Honeypot.

**Why Use This Feature:** Accesses Project Honeypot's harvester and spammer database.

**What Conflicts This Feature May Cause:** Requires registration and key. DNS queries may add latency.

#### Project Honeypot Thresholds

Set threat level and age thresholds for blocking.

**Why Use This Feature:** Customize sensitivity. Lower threat level = stricter.

**What Conflicts This Feature May Cause:** Too strict may block legitimate users on shared IPs.

#### BotScout API Key

Your API key from BotScout.

**Why Use This Feature:** Checks against BotScout's bot and spammer database.

**What Conflicts This Feature May Cause:** Requires API key. Free tier has daily limits.

#### BotScout Frequency Threshold

Minimum number of incidents before blocking.

**Why Use This Feature:** Control sensitivity of BotScout checks.

**What Conflicts This Feature May Cause:** Too strict may block users on shared IPs.

#### Google Safe Browsing API Key

Your Google Safe Browsing API key.

**Why Use This Feature:** Checks URLs in submissions against Google's malware and phishing database.

**What Conflicts This Feature May Cause:** Requires Google API key setup. Has quota limits.

## Cache Settings

Configure how Dam Spam caches known good and bad IPs.

### Enable Caching

Allow Dam Spam to cache IP addresses for faster processing.

**Why Use This Feature:** Dramatically improves performance by skipping checks for known good/bad IPs.

**What Conflicts This Feature May Cause:** None. Highly recommended to keep enabled.

### Good Cache Duration

How many days to cache known good IPs before rechecking.

**Why Use This Feature:** Balances performance with security. Longer = better performance but slower to catch compromised IPs.

**What Conflicts This Feature May Cause:** Very long cache times may keep compromised IPs whitelisted longer.

### Bad Cache Duration

How many days to cache known bad IPs before removing them.

**Why Use This Feature:** Keeps known spammers blocked without repeated API checks.

**What Conflicts This Feature May Cause:** Very long cache times may keep reformed or reassigned IPs blocked longer.

### Clear Cache

Remove all cached IP addresses.

**Why Use This Feature:** Forces fresh checks on all IPs. Useful after major configuration changes.

**What Conflicts This Feature May Cause:** Temporarily increases API usage and reduces performance while cache rebuilds.

## Logs Settings

View and manage logs of blocked and allowed requests.

### Blocked Attempts Log

View all blocked spam attempts with details (date, IP, email, reason).

**Why Use This Feature:** Review what's being blocked to ensure your settings are working correctly and identify false positives.

**What Conflicts This Feature May Cause:** None. This is read-only viewing.

### Clear Logs

Delete all log entries.

**Why Use This Feature:** Free up database space or start fresh after testing.

**What Conflicts This Feature May Cause:** Permanently deletes historical data.

### Log Retention

How many days of logs to retain before automatic deletion.

**Why Use This Feature:** Balances data retention with database size.

**What Conflicts This Feature May Cause:** Shorter retention means less historical data for troubleshooting.

## Cleanup Settings

Tools for managing users and database maintenance.

### Disable Users

Identify and disable inactive or suspicious user accounts.

**Why Use This Feature:** Clean up spam accounts that got through or remove inactive users.

**What Conflicts This Feature May Cause:** Disabling users prevents them from logging in. Be careful not to disable legitimate accounts.

### Delete Comments

Bulk delete spam comments.

**Why Use This Feature:** Remove spam comments that made it through protection.

**What Conflicts This Feature May Cause:** Deletion is permanent. Review before deleting to avoid removing legitimate comments.

### Database Cleanup

View and manage Dam Spam database options.

**Why Use This Feature:** Advanced troubleshooting and optimization.

**What Conflicts This Feature May Cause:** Modifying database options directly can break plugin functionality. For advanced users only.

## Testing Settings

Test your spam protection settings against sample data.

### Test IP Address

Enter an IP address to test how your current settings would handle it.

**Why Use This Feature:** Verify settings work as expected before going live. Test if specific IPs would be blocked or allowed.

**What Conflicts This Feature May Cause:** None. This is a testing tool only.

### Test Email Address

Test how your settings would respond to a specific email address.

**Why Use This Feature:** Verify email validation rules work correctly.

**What Conflicts This Feature May Cause:** None. Testing only.

### Test Submission Data

Simulate a full form submission to see what checks trigger.

**Why Use This Feature:** Comprehensive testing of all enabled checks.

**What Conflicts This Feature May Cause:** None. Testing only.

## Advanced Settings

Advanced features for server-level protection and custom login forms.

### Server-side Security Rules

Add security rules to your .htaccess file for server-level protection.

**Why Use This Feature:** Blocks common exploits and attacks before they reach WordPress, reducing server load.

**What Conflicts This Feature May Cause:** Incorrect .htaccess rules can break your site. Only enable if you know how to manually edit .htaccess. May conflict with other security plugins.

### Login Settings

#### Limit Login Attempts

Automatically ban IPs after a specified number of failed login attempts within a time window.

**Why Use This Feature:** Protects against brute force password attacks.

**What Conflicts This Feature May Cause:** May lock out legitimate users who forget their password. May conflict with other login protection plugins.

#### Themed Login (disables wp-login.php)

Replace default WordPress login system with custom themed pages.

**Why Use This Feature:** Provides prettier login/registration pages and disables the default wp-login.php (which attackers target).

**What Conflicts This Feature May Cause:** Conflicts with custom login plugins. Disables wp-login.php which some services expect.

#### Login Type

Choose whether users can log in with username, email, or both.

**Why Use This Feature:** Simplify login or increase security by restricting login method.

**What Conflicts This Feature May Cause:** Changing this may confuse existing users. Username-only blocks users who only remember their email.

### Honeypot Settings

#### Contact Form 7 Honeypot

Add invisible honeypot field to Contact Form 7 forms.

**Why Use This Feature:** Catches bots that fill all form fields including hidden ones.

**What Conflicts This Feature May Cause:** Requires Contact Form 7 plugin installed.

#### bbPress Honeypot

Add honeypot protection to bbPress forums.

**Why Use This Feature:** Protects forum registrations and posts.

**What Conflicts This Feature May Cause:** Requires bbPress plugin installed.

#### Elementor Honeypot

Add honeypot to Elementor forms.

**Why Use This Feature:** Protects Elementor form submissions.

**What Conflicts This Feature May Cause:** Requires Elementor Pro plugin installed.

#### Divi Honeypot

Add honeypot to Divi forms.

**Why Use This Feature:** Protects Divi form submissions.

**What Conflicts This Feature May Cause:** Requires Divi theme or builder installed.

### Shortcodes

Dam Spam provides several shortcodes for adding forms and user info to pages:

- `[dam-spam-contact-form]` - Display the Dam Spam contact form
- `[dam-spam-login]` - Display custom login form
- `[dam-spam-show-displayname-as]` - Show logged-in user's display name
- `[dam-spam-show-fullname-as]` - Show logged-in user's first and last name
- `[dam-spam-show-email-as]` - Show logged-in user's email address

**Why Use This Feature:** Create custom page layouts with login forms and user information.

**What Conflicts This Feature May Cause:** None. Shortcodes only display content on pages where you add them.

### Export Settings

Download your Dam Spam settings as a JSON file for backup or transfer to another site.

**Why Use This Feature:** Back up your configuration or replicate settings across multiple sites.

**What Conflicts This Feature May Cause:** None. This is a backup/export feature.

### Import Settings

Upload a Dam Spam settings JSON file to restore configuration.

**Why Use This Feature:** Restore backed-up settings or apply settings from another site.

**What Conflicts This Feature May Cause:** Overwrites current settings. Make sure to export current settings first if you want to keep them.

### Reset Settings

Reset all Dam Spam settings to defaults.

**Why Use This Feature:** Start over with a clean configuration if settings become problematic.

**What Conflicts This Feature May Cause:** Permanently deletes all custom settings. Export first if you want to preserve current configuration.
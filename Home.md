\definecolor{gold}{HTML}{c6ac40}
\definecolor{green}{HTML}{6f9c3d}
\definecolor{orange}{HTML}{ff8829}

{\color{gold}# Dam Spam Documentation}

Dam Spam is a comprehensive spam protection plugin for WordPress that blocks spam registrations, login attempts, comments, and contact form submissions through multiple layers of protection.

{\color{gold}## How Dam Spam Works}

Dam Spam runs a series of configurable checks whenever someone tries to register, log in, comment, or submit a form on your WordPress site. Each submission goes through two main stages:

1. **Allow Checks** - First, Dam Spam checks if the user should be automatically allowed (trusted IPs, payment processors, Google crawlers, etc.)
2. **Block Checks** - If not on the allow list, Dam Spam runs various spam detection checks (disposable emails, known spam IPs, suspicious behavior, etc.)

When a submission is flagged as suspicious, you can either block it outright or present a CAPTCHA challenge. Legitimate users are cached to speed up future submissions, while known spam sources are permanently blocked.

{\color{gold}## Summary}

The Summary page displays statistics about blocked spam and allows you to clear your statistics.

{\color{gold}### Clear Statistics}

Reset all spam blocking statistics to zero.

{\color{green}**Why Use:**} Useful for starting fresh after testing or making significant configuration changes.

{\color{orange}**Why Not:**} None. This only clears statistics and doesn't affect your protection settings or lists.

{\color{gold}## Protections}

The Protections page is where you enable or disable specific spam detection methods.

{\color{gold}### Form Checking}

{\color{gold}#### Check for WordPress Forms}

Detect and validate standard WordPress registration, login, and comment forms.

{\color{green}**Why Use:**} Ensures spam protection runs on native WordPress forms.

{\color{orange}**Why Not:**} None for standard WordPress sites. If you're using custom login/registration plugins, you may need to test compatibility.

{\color{gold}#### Only Check Native WordPress Forms}

Bypass spam checks for third-party form plugins (Contact Form 7, Gravity Forms, WooCommerce, etc.).

{\color{green}**Why Use:**} Prevents conflicts with ecommerce checkout processes or complex forms that have their own validation.

{\color{orange}**Why Not:**} WooCommerce users experiencing checkout issues should enable this. May reduce spam protection on third-party forms.

{\color{gold}#### Check Comments}

Run spam protection on comment submissions.

{\color{green}**Why Use:**} Blocks spam comments from bots and known spammers.

{\color{orange}**Why Not:**} Rare conflicts with comment plugins. If legitimate comments are blocked, adjust your settings or add users to the allow list.

{\color{gold}#### Check Registrations}

Run spam protection on user registration attempts.

{\color{green}**Why Use:**} Prevents spam bots from creating fake user accounts.

{\color{orange}**Why Not:**} May interfere with custom registration plugins or complex membership systems. Test after enabling.

{\color{gold}#### Block XML-RPC}

Block all XML-RPC requests to your site.

{\color{green}**Why Use:**} Prevents brute force attacks and spam through XML-RPC, which is often exploited.

{\color{orange}**Why Not:**} Will break mobile apps, trackbacks, pingbacks, and services like Jetpack that rely on XML-RPC. Only enable if you don't use these features.

{\color{gold}#### Block Email Notifications from Comments}

Prevent WordPress from sending email notifications for new comments.

{\color{green}**Why Use:**} Reduces email clutter if you receive many comments.

{\color{orange}**Why Not:**} You won't receive notifications for legitimate comments either. Not recommended if you need to moderate comments actively.

{\color{gold}#### Check Email Addresses}

Validate email address format and check against disposable email services.

{\color{green}**Why Use:**} Blocks fake or temporary email addresses commonly used by spammers.

{\color{orange}**Why Not:**} May block legitimate users who use privacy-focused email services. Check logs if users report registration issues.

{\color{gold}#### Check IP Addresses}

Validate IP addresses and check them against various blocklists.

{\color{green}**Why Use:**} Identifies and blocks traffic from known spam sources, VPNs, and hosting providers commonly used by bots.

{\color{orange}**Why Not:**} May block legitimate users behind VPNs or corporate networks. Consider adding exceptions to your allow list.

{\color{gold}### Private Mode}

{\color{gold}#### Users Must Be Logged in to View Site}

Require authentication to view any part of your site.

{\color{green}**Why Use:**} Creates a private members-only site or protects sites during development.

{\color{orange}**Why Not:**} Makes your entire site inaccessible to the public, including search engines. Only use for private communities or development sites.

{\color{gold}### Prevent Lockouts}

{\color{gold}#### Automatically Add Admins to Allow List}

Automatically add administrator IP addresses to the allow list upon login.

{\color{green}**Why Use:**} Ensures you won't accidentally lock yourself out when testing strict settings.

{\color{orange}**Why Not:**} If an attacker gains admin access, their IP will be whitelisted. Best for single-admin sites or trusted team environments.

{\color{gold}#### Check Credentials on All Login Attempts}

Verify username and password exist before running other spam checks.

{\color{green}**Why Use:**} Prevents logging failed spam attempts with non-existent credentials.

{\color{orange}**Why Not:**} May interfere with 2FA plugins or custom authentication systems. Disable if experiencing 2FA failures.

{\color{gold}### Validate Requests}

{\color{gold}#### Block Missing HTTP_ACCEPT Header}

Block requests that don't include an HTTP_ACCEPT header.

{\color{green}**Why Use:**} Most legitimate browsers send this header; bots often don't.

{\color{orange}**Why Not:**} May block some legitimate API requests, mobile apps, or older browsers. Monitor logs after enabling.

{\color{gold}#### Block Invalid HTTP_REFERER}

Block requests with suspicious or invalid referrer headers.

{\color{green}**Why Use:**} Catches bots that spoof or omit proper referrer information.

{\color{orange}**Why Not:**} May block users with referrer-blocking browser extensions or privacy tools. Check logs for false positives.

{\color{gold}#### Block Disposable Email Addresses}

Block registration attempts using temporary/disposable email services.

{\color{green}**Why Use:**} Prevents spam accounts using throwaway email addresses.

{\color{orange}**Why Not:**} May block legitimate users who prefer privacy-focused temporary email services. Rare false positives with lesser-known email providers.

{\color{gold}#### Check for Long Emails, Usernames, and Passwords}

Flag suspiciously long email addresses, usernames, or passwords.

{\color{green}**Why Use:**} Spammers often use extremely long strings to try to break validation.

{\color{orange}**Why Not:**} May block legitimate users with very long email addresses (rare). Adjust length thresholds if needed.

{\color{gold}#### Check for Short Emails and Usernames}

Flag unusually short email addresses or usernames.

{\color{green}**Why Use:**} Catches bots using minimal character combinations.

{\color{orange}**Why Not:**} May block users with legitimate short usernames. Consider the minimum length that makes sense for your site.

{\color{gold}#### Check for BBCode}

Detect BBCode markup in submissions.

{\color{green}**Why Use:**} BBCode in registration forms or comments often indicates spam.

{\color{orange}**Why Not:**} Will block submissions from users who use BBCode if your site supports it (like forums). Disable for BBCode-enabled sites.

{\color{gold}#### Check for Periods}

Flag email addresses with unusual period patterns.

{\color{green}**Why Use:**} Spammers often use multiple periods or period patterns that real users don't.

{\color{orange}**Why Not:**} May block some legitimate international email addresses with unusual formatting. Monitor logs.

{\color{gold}#### Check for Hyphens}

Flag excessive hyphens in usernames or emails.

{\color{green}**Why Use:**} Multiple hyphens are common in spam patterns.

{\color{orange}**Why Not:**} May block legitimate users with hyphenated names. Adjust threshold if needed.

{\color{gold}#### Check for Quick Responses}

Block form submissions that happen too quickly after page load.

{\color{green}**Why Use:**} Humans need time to read and fill forms; bots submit instantly.

{\color{orange}**Why Not:**} May block users with form auto-fill tools or very fast typists. May not work with caching plugins. Adjust timeout value if getting false positives.

{\color{gold}#### Block 404 Exploit Probing}

Block IPs that hit multiple non-existent URLs in a short time.

{\color{green}**Why Use:**} Attackers scan for vulnerable files by trying many URLs; this detects that behavior.

{\color{orange}**Why Not:**} May block legitimate users if they repeatedly mistype URLs. Rare false positives.

{\color{gold}#### Block IPs Detected by Akismet}

Block IPs that Akismet has flagged as spam.

{\color{green}**Why Use:**} Leverages Akismet's spam database for additional protection.

{\color{orange}**Why Not:**} Requires Akismet to be installed and configured. May block users who were falsely flagged by Akismet.

{\color{gold}#### Check for Exploits}

Scan submissions for common exploit patterns (SQL injection, XSS, etc.).

{\color{green}**Why Use:**} Blocks malicious code injection attempts.

{\color{orange}**Why Not:**} Very rare false positives with legitimate technical content. May flag code examples in comments.

{\color{gold}#### Check for Scripts}

Detect and block JavaScript or other script tags in submissions.

{\color{green}**Why Use:**} Prevents XSS attacks and malicious code injection.

{\color{orange}**Why Not:**} Will block legitimate users who try to share code examples unless you have syntax highlighting that escapes code.

{\color{gold}#### Check for URLs}

Detect and evaluate URLs in submissions.

{\color{green}**Why Use:**} Many spam submissions contain multiple URLs.

{\color{orange}**Why Not:**} May flag legitimate users who share helpful links. Adjust URL threshold if needed.

{\color{gold}#### Check Spam Words}

Block submissions containing known spam keywords and phrases.

{\color{green}**Why Use:**} Catches spam with common keywords like pharmaceutical terms, gambling, etc.

{\color{orange}**Why Not:**} May block legitimate discussion of blocked topics. Review and customize your spam word list.

{\color{gold}### Network and Hosting}

{\color{gold}#### Block Login Attempts for "admin" Username}

Block all login attempts using "admin" as the username.

{\color{green}**Why Use:**} "admin" is the most commonly attacked username; blocking it stops many automated attacks.

{\color{orange}**Why Not:**} If you actually have an admin user named "admin", you'll need to create a new admin account with a different username first.

{\color{gold}#### Check Ubiquity-Nobis and Other Blacklists}

Check against Ubiquity server networks and other hosting provider blocklists.

{\color{green}**Why Use:**} These networks host many spam operations.

{\color{orange}**Why Not:**} May block legitimate users on shared hosting from these providers. Rare false positives.

{\color{gold}#### Check for Major Hosting Companies and Cloud Services}

Flag traffic from major hosting providers and cloud services.

{\color{green}**Why Use:**} Spammers often use hosting/cloud IPs rather than residential connections.

{\color{orange}**Why Not:**} May block legitimate users who browse from their work environment if their company uses these services. May block legitimate API requests.

{\color{gold}#### Check for VPNs}

Detect and block VPN connections.

{\color{green}**Why Use:**} Spammers and attackers commonly use VPNs to hide their real location.

{\color{orange}**Why Not:**} Will block legitimate users who use VPNs for privacy. Not recommended for privacy-conscious audiences.

{\color{gold}#### Check for Tor}

Detect and block Tor exit nodes.

{\color{green}**Why Use:**} Tor is often used by spammers and attackers to hide their identity.

{\color{orange}**Why Not:**} Blocks legitimate users who use Tor for privacy. Only enable if Tor users aren't part of your target audience.

{\color{gold}#### Check for Repeated Hits}

Block IPs that make multiple requests in a short time period.

{\color{green}**Why Use:**} Catches bots that rapidly attempt multiple registrations or submissions.

{\color{orange}**Why Not:**} May block legitimate users who refresh pages frequently or submit forms multiple times due to errors.

{\color{gold}#### Check for Amazon Cloud}

Flag traffic from Amazon AWS IP ranges.

{\color{green}**Why Use:**} AWS hosting is popular with spam operations.

{\color{orange}**Why Not:**} May block legitimate services hosted on AWS. Many legitimate sites and services use AWS.

{\color{gold}#### Filter Login Requests}

Apply spam filtering to login attempts.

{\color{green}**Why Use:**} Protects login page from automated attacks.

{\color{orange}**Why Not:**} May interfere with programmatic login systems or mobile apps.

{\color{gold}### Block Countries}

{\color{gold}#### Block Countries via Cloudflare}

Use Cloudflare's firewall to block entire countries.

{\color{green}**Why Use:**} Blocks traffic from countries where you have no legitimate users but receive lots of spam.

{\color{orange}**Why Not:**} Requires Cloudflare account and API configuration. Blocks all users from selected countries, including legitimate ones.

{\color{gold}## Allowed}

Manage IP addresses, email addresses, and user IDs that should always be allowed through spam protection.

{\color{gold}### Allow List Requests}

View and manage requests from blocked users who asked to be added to your allow list.

{\color{green}**Why Use:**} Legitimate users who were blocked can request access, and you can review and approve them.

{\color{orange}**Why Not:**} None. This is a manual review process.

{\color{gold}### Allow Listed IPs}

Manually add IP addresses that should bypass all spam checks.

{\color{green}**Why Use:**} Whitelist your own IP, office IPs, or specific trusted users.

{\color{orange}**Why Not:**} Be careful not to whitelist attacker IPs. These IPs will bypass all protection.

{\color{gold}### Allow Listed Emails}

Add email addresses that should always be approved.

{\color{green}**Why Use:**} Whitelist specific trusted users or email domains (like @yourcompany.com).

{\color{orange}**Why Not:**} Spammers who discover whitelisted emails could use them. Don't publicly share whitelisted emails.

{\color{gold}### Allow Listed User IDs}

Add WordPress user IDs that should bypass spam checks.

{\color{green}**Why Use:**} Ensures registered members can log in and comment without spam checks.

{\color{orange}**Why Not:**} None for legitimate users. Don't add suspicious user IDs.

{\color{gold}## Blocked}

Manage IP addresses, email addresses, and user IDs that should always be blocked.

{\color{gold}### Manual Bans}

Add specific IP addresses, email addresses, or email domains to permanently block.

{\color{green}**Why Use:**} Manually block persistent spammers that automated checks don't catch.

{\color{orange}**Why Not:**} Blocking entire email domains may block legitimate users from those domains. Be specific.

{\color{gold}### Automatic Bans}

View IP addresses that were automatically banned by various protections (like login attempt limits).

{\color{green}**Why Use:**} Review automated blocks to ensure legitimate users weren't caught.

{\color{orange}**Why Not:**} Automatically banned IPs are temporary and auto-cull at 100,000 entries. May include false positives.

{\color{gold}## Challenges}

Configure how Dam Spam responds when suspicious activity is detected.

{\color{gold}### Access Blocked Message}

Customize the message shown to blocked users.

{\color{green}**Why Use:**} Provide helpful information or contact details for blocked users.

{\color{orange}**Why Not:**} None. This is just the message text.

{\color{gold}### Routing and Notifications}

{\color{gold}#### Send Blocked Users to URL}

Redirect blocked users to a specific URL instead of showing a block message.

{\color{green}**Why Use:**} Send users to a custom page with more information or contact form.

{\color{orange}**Why Not:**} Users won't see the standard block message. Ensure your redirect URL works.

{\color{gold}#### Send Blocked Users to Allow Request Form}

Show blocked users a form where they can request to be added to your allow list.

{\color{green}**Why Use:**} Gives legitimate users who were blocked a way to request access.

{\color{orange}**Why Not:**} You'll receive requests to review. Spammers may submit fake requests.

{\color{gold}#### Email Admin for New Requests}

Receive email notifications when blocked users submit allow requests.

{\color{green}**Why Use:**} Stay informed about access requests without checking the dashboard.

{\color{orange}**Why Not:**} Can generate many emails if you block many users. May be marked as spam.

{\color{gold}#### Email Blocked Users when They're Allowed}

Automatically notify users via email when you approve their allow request.

{\color{green}**Why Use:**} Provides good user experience by informing approved users they can now access your site.

{\color{orange}**Why Not:**} Emails may be marked as spam. Ensure sender email is properly configured.

{\color{gold}### CAPTCHA}

{\color{gold}#### Second Chance Challenge for Blocked Users}

Choose which CAPTCHA system to present to suspicious users instead of blocking them outright.

Options:
- **Off** - No CAPTCHA; block immediately
- **Math Challenge** - Simple arithmetic question
- **Cloudflare Turnstile** - Cloudflare's privacy-friendly CAPTCHA
- **Google reCAPTCHA** - Google's CAPTCHA system
- **hCaptcha** - Privacy-focused alternative to reCAPTCHA

{\color{green}**Why Use:**} Reduces false positives by giving suspicious users a chance to prove they're human.

{\color{orange}**Why Not:**} Requires API keys for Turnstile, reCAPTCHA, or hCaptcha. Adds friction to user experience. May not work with aggressive privacy tools.

{\color{gold}#### Show CAPTCHA on Login Form}

Display CAPTCHA on the WordPress login page.

{\color{green}**Why Use:**} Protects against brute force login attacks.

{\color{orange}**Why Not:**} Adds extra step for all users logging in, including admins. May interfere with programmatic logins.

{\color{gold}#### Show CAPTCHA on Registration Form}

Display CAPTCHA on the registration form.

{\color{green}**Why Use:**} Prevents automated bot registrations.

{\color{orange}**Why Not:**} Adds friction to registration process. May reduce registration conversions.

{\color{gold}#### Show CAPTCHA on Comment Form}

Display CAPTCHA on the comment form.

{\color{green}**Why Use:**} Stops automated comment spam.

{\color{orange}**Why Not:**} May reduce comment engagement due to added friction.

{\color{gold}## APIs}

Configure third-party spam detection services and API keys.

{\color{gold}### Cloudflare Integration}

{\color{gold}#### Cloudflare Email}

Your Cloudflare account email address.

{\color{green}**Why Use:**} Required for Cloudflare API access to sync ban lists and block countries.

{\color{orange}**Why Not:**} Incorrect email prevents API authentication.

{\color{gold}#### Cloudflare Global API Key}

Your Cloudflare global API key (found in Cloudflare dashboard).

{\color{green}**Why Use:**} Authenticates API requests to Cloudflare.

{\color{orange}**Why Not:**} Keep this key secure; it provides full account access.

{\color{gold}#### Cloudflare Zone ID}

The Zone ID for your domain (found in Cloudflare dashboard).

{\color{green}**Why Use:**} Identifies which domain to apply rules to.

{\color{orange}**Why Not:**} Wrong Zone ID will prevent API operations from affecting your site.

{\color{gold}### Blacklist Checking}

{\color{gold}#### Check DNSBLs (like Spamhaus.org)}

Query DNS-based blacklists to check if IPs are known spam sources.

{\color{green}**Why Use:**} Leverages multiple blocklists maintained by anti-spam organizations.

{\color{orange}**Why Not:**} Requires DNS queries which may add slight latency. Some false positives possible.

{\color{gold}#### Check Stop Forum Spam}

Query the Stop Forum Spam database for known spammer IPs, emails, and usernames.

{\color{green}**Why Use:**} Accesses one of the largest spam databases on the internet.

{\color{orange}**Why Not:**} Requires API access. Free tier has query limits.

{\color{gold}#### StopForumSpam.com API Key}

Your API key from Stop Forum Spam (optional; only needed to report spam).

{\color{green}**Why Use:**} Allows you to report confirmed spammers back to the database.

{\color{orange}**Why Not:**} Not required for checking; only for reporting.

{\color{gold}#### Stop Forum Spam Thresholds}

Configure how many incidents and how recent they must be to block.

{\color{green}**Why Use:**} Fine-tune sensitivity. Higher frequency = stricter blocking.

{\color{orange}**Why Not:**} Too strict may block reformed users; too lenient may miss spammers.

{\color{gold}#### Project Honeypot API Key}

Your API key from Project Honeypot.

{\color{green}**Why Use:**} Accesses Project Honeypot's harvester and spammer database.

{\color{orange}**Why Not:**} Requires registration and key. DNS queries may add latency.

{\color{gold}#### Project Honeypot Thresholds}

Set threat level and age thresholds for blocking.

{\color{green}**Why Use:**} Customize sensitivity. Lower threat level = stricter.

{\color{orange}**Why Not:**} Too strict may block legitimate users on shared IPs.

{\color{gold}#### BotScout API Key}

Your API key from BotScout.

{\color{green}**Why Use:**} Checks against BotScout's bot and spammer database.

{\color{orange}**Why Not:**} Requires API key. Free tier has daily limits.

{\color{gold}#### BotScout Frequency Threshold}

Minimum number of incidents before blocking.

{\color{green}**Why Use:**} Control sensitivity of BotScout checks.

{\color{orange}**Why Not:**} Too strict may block users on shared IPs.

{\color{gold}#### Google Safe Browsing API Key}

Your Google Safe Browsing API key.

{\color{green}**Why Use:**} Checks URLs in submissions against Google's malware and phishing database.

{\color{orange}**Why Not:**} Requires Google API key setup. Has quota limits.

{\color{gold}## Cache}

Configure how Dam Spam caches known good and bad IPs.

{\color{gold}### Enable Caching}

Allow Dam Spam to cache IP addresses for faster processing.

{\color{green}**Why Use:**} Dramatically improves performance by skipping checks for known good/bad IPs.

{\color{orange}**Why Not:**} None. Highly recommended to keep enabled.

{\color{gold}### Good Cache Duration}

How many days to cache known good IPs before rechecking.

{\color{green}**Why Use:**} Balances performance with security. Longer = better performance but slower to catch compromised IPs.

{\color{orange}**Why Not:**} Very long cache times may keep compromised IPs whitelisted longer.

{\color{gold}### Bad Cache Duration}

How many days to cache known bad IPs before removing them.

{\color{green}**Why Use:**} Keeps known spammers blocked without repeated API checks.

{\color{orange}**Why Not:**} Very long cache times may keep reformed or reassigned IPs blocked longer.

{\color{gold}### Clear Cache}

Remove all cached IP addresses.

{\color{green}**Why Use:**} Forces fresh checks on all IPs. Useful after major configuration changes.

{\color{orange}**Why Not:**} Temporarily increases API usage and reduces performance while cache rebuilds.

{\color{gold}## Logs}

View and manage logs of blocked and allowed requests.

{\color{gold}### Blocked Attempts Log}

View all blocked spam attempts with details (date, IP, email, reason).

{\color{green}**Why Use:**} Review what's being blocked to ensure your settings are working correctly and identify false positives.

{\color{orange}**Why Not:**} None. This is read-only viewing.

{\color{gold}### Clear Logs}

Delete all log entries.

{\color{green}**Why Use:**} Free up database space or start fresh after testing.

{\color{orange}**Why Not:**} Permanently deletes historical data.

{\color{gold}### Log Retention}

How many days of logs to retain before automatic deletion.

{\color{green}**Why Use:**} Balances data retention with database size.

{\color{orange}**Why Not:**} Shorter retention means less historical data for troubleshooting.

{\color{gold}## Cleanup}

Tools for managing users and database maintenance.

{\color{gold}### Disable Users}

Identify and disable inactive or suspicious user accounts.

{\color{green}**Why Use:**} Clean up spam accounts that got through or remove inactive users.

{\color{orange}**Why Not:**} Disabling users prevents them from logging in. Be careful not to disable legitimate accounts.

{\color{gold}### Delete Comments}

Bulk delete spam comments.

{\color{green}**Why Use:**} Remove spam comments that made it through protection.

{\color{orange}**Why Not:**} Deletion is permanent. Review before deleting to avoid removing legitimate comments.

{\color{gold}### Database Cleanup}

View and manage Dam Spam database options.

{\color{green}**Why Use:**} Advanced troubleshooting and optimization.

{\color{orange}**Why Not:**} Modifying database options directly can break plugin functionality. For advanced users only.

{\color{gold}## Testing}

Test your spam protection settings against sample data.

{\color{gold}### Test IP Address}

Enter an IP address to test how your current settings would handle it.

{\color{green}**Why Use:**} Verify settings work as expected before going live. Test if specific IPs would be blocked or allowed.

{\color{orange}**Why Not:**} None. This is a testing tool only.

{\color{gold}### Test Email Address}

Test how your settings would respond to a specific email address.

{\color{green}**Why Use:**} Verify email validation rules work correctly.

{\color{orange}**Why Not:**} None. Testing only.

{\color{gold}### Test Submission Data}

Simulate a full form submission to see what checks trigger.

{\color{green}**Why Use:**} Comprehensive testing of all enabled checks.

{\color{orange}**Why Not:**} None. Testing only.

{\color{gold}## Advanced}

Advanced features for server-level protection and custom login forms.

{\color{gold}### Server-side Security Rules}

Add security rules to your .htaccess file for server-level protection.

{\color{green}**Why Use:**} Blocks common exploits and attacks before they reach WordPress, reducing server load.

{\color{orange}**Why Not:**} Incorrect .htaccess rules can break your site. Only enable if you know how to manually edit .htaccess. May conflict with other security plugins.

{\color{gold}### Login Settings}

{\color{gold}#### Limit Login Attempts}

Automatically ban IPs after a specified number of failed login attempts within a time window.

{\color{green}**Why Use:**} Protects against brute force password attacks.

{\color{orange}**Why Not:**} May lock out legitimate users who forget their password. May conflict with other login protection plugins.

{\color{gold}#### Themed Login (disables wp-login.php)}

Replace default WordPress login system with custom themed pages.

{\color{green}**Why Use:**} Provides prettier login/registration pages and disables the default wp-login.php (which attackers target).

{\color{orange}**Why Not:**} Conflicts with custom login plugins. Disables wp-login.php which some services expect.

{\color{gold}#### Login Type}

Choose whether users can log in with username, email, or both.

{\color{green}**Why Use:**} Simplify login or increase security by restricting login method.

{\color{orange}**Why Not:**} Changing this may confuse existing users. Username-only blocks users who only remember their email.

{\color{gold}### Honeypot Settings}

{\color{gold}#### Contact Form 7 Honeypot}

Add invisible honeypot field to Contact Form 7 forms.

{\color{green}**Why Use:**} Catches bots that fill all form fields including hidden ones.

{\color{orange}**Why Not:**} Requires Contact Form 7 plugin installed.

{\color{gold}#### bbPress Honeypot}

Add honeypot protection to bbPress forums.

{\color{green}**Why Use:**} Protects forum registrations and posts.

{\color{orange}**Why Not:**} Requires bbPress plugin installed.

{\color{gold}#### Elementor Honeypot}

Add honeypot to Elementor forms.

{\color{green}**Why Use:**} Protects Elementor form submissions.

{\color{orange}**Why Not:**} Requires Elementor Pro plugin installed.

{\color{gold}#### Divi Honeypot}

Add honeypot to Divi forms.

{\color{green}**Why Use:**} Protects Divi form submissions.

{\color{orange}**Why Not:**} Requires Divi theme or builder installed.

{\color{gold}### Shortcodes}

Dam Spam provides several shortcodes for adding forms and user info to pages:

- `[dam-spam-contact-form]` - Display the Dam Spam contact form
- `[dam-spam-login]` - Display custom login form
- `[dam-spam-show-displayname-as]` - Show logged-in user's display name
- `[dam-spam-show-fullname-as]` - Show logged-in user's first and last name
- `[dam-spam-show-email-as]` - Show logged-in user's email address

{\color{green}**Why Use:**} Create custom page layouts with login forms and user information.

{\color{orange}**Why Not:**} None. Shortcodes only display content on pages where you add them.

{\color{gold}### Export Settings}

Download your Dam Spam settings as a JSON file for backup or transfer to another site.

{\color{green}**Why Use:**} Back up your configuration or replicate settings across multiple sites.

{\color{orange}**Why Not:**} None. This is a backup/export feature.

{\color{gold}### Import Settings}

Upload a Dam Spam settings JSON file to restore configuration.

{\color{green}**Why Use:**} Restore backed-up settings or apply settings from another site.

{\color{orange}**Why Not:**} Overwrites current settings. Make sure to export current settings first if you want to keep them.

{\color{gold}### Reset Settings}

Reset all Dam Spam settings to defaults.

{\color{green}**Why Use:**} Start over with a clean configuration if settings become problematic.

{\color{orange}**Why Not:**} Permanently deletes all custom settings. Export first if you want to preserve current configuration.
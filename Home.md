# $\color{#c6ac40}{\text{Dam Spam Documentation}}$

Dam Spam is a comprehensive spam protection plugin for WordPress that blocks spam registrations, login attempts, comments, and contact form submissions through multiple layers of protection.

## $\color{#c6ac40}{\textsf{How Dam Spam Works}}$

Dam Spam runs a series of configurable checks whenever someone tries to register, log in, comment, or submit a form on your WordPress site. Each submission goes through two main stages:

1. **Allow Checks** - First, Dam Spam checks if the user should be automatically allowed (trusted IPs, payment processors, Google crawlers, etc.)
2. **Block Checks** - If not on the allow list, Dam Spam runs various spam detection checks (disposable emails, known spam IPs, suspicious behavior, etc.)

When a submission is flagged as suspicious, you can either block it outright or present a CAPTCHA challenge. Legitimate users are cached to speed up future submissions, while known spam sources are permanently blocked.

## $\color{#c6ac40}{\textsf{Summary}}$

The Summary page displays statistics about blocked spam and allows you to clear your statistics.

### $\color{#c6ac40}{\textsf{Clear Statistics}}$

Reset all spam blocking statistics to zero.

$\color{green}{\textsf{**Why Use:**}}$  Useful for starting fresh after testing or making significant configuration changes.

**Why Not:** None. This only clears statistics and doesn't affect your protection settings or lists.

## $\color{#c6ac40}{\textsf{Protections}}$

The Protections page is where you enable or disable specific spam detection methods.

### $\color{#c6ac40}{\textsf{Form Checking}}$

#### $\color{#c6ac40}{\textsf{Check for WordPress Forms}}$

Detect and validate standard WordPress registration, login, and comment forms.

**Why Use:** Ensures spam protection runs on native WordPress forms.

**Why Not:** None for standard WordPress sites. If you're using custom login/registration plugins, you may need to test compatibility.

#### $\color{#c6ac40}{\textsf{Only Check Native WordPress Forms}}$

Bypass spam checks for third-party form plugins (Contact Form 7, Gravity Forms, WooCommerce, etc.).

**Why Use:** Prevents conflicts with ecommerce checkout processes or complex forms that have their own validation.

**Why Not:** WooCommerce users experiencing checkout issues should enable this. May reduce spam protection on third-party forms.

#### $\color{#c6ac40}{\textsf{Check Comments}}$

Run spam protection on comment submissions.

**Why Use:** Blocks spam comments from bots and known spammers.

**Why Not:** Rare conflicts with comment plugins. If legitimate comments are blocked, adjust your settings or add users to the allow list.

#### $\color{#c6ac40}{\textsf{Check Registrations}}$

Run spam protection on user registration attempts.

**Why Use:** Prevents spam bots from creating fake user accounts.

**Why Not:** May interfere with custom registration plugins or complex membership systems. Test after enabling.

#### $\color{#c6ac40}{\textsf{Block XML-RPC}}$

Block all XML-RPC requests to your site.

**Why Use:** Prevents brute force attacks and spam through XML-RPC, which is often exploited.

**Why Not:** Will break mobile apps, trackbacks, pingbacks, and services like Jetpack that rely on XML-RPC. Only enable if you don't use these features.

#### $\color{#c6ac40}{\textsf{Block Email Notifications from Comments}}$

Prevent WordPress from sending email notifications for new comments.

**Why Use:** Reduces email clutter if you receive many comments.

**Why Not:** You won't receive notifications for legitimate comments either. Not recommended if you need to moderate comments actively.

#### $\color{#c6ac40}{\textsf{Check Email Addresses}}$

Validate email address format and check against disposable email services.

**Why Use:** Blocks fake or temporary email addresses commonly used by spammers.

**Why Not:** May block legitimate users who use privacy-focused email services. Check logs if users report registration issues.

#### $\color{#c6ac40}{\textsf{Check IP Addresses}}$

Validate IP addresses and check them against various blocklists.

**Why Use:** Identifies and blocks traffic from known spam sources, VPNs, and hosting providers commonly used by bots.

**Why Not:** May block legitimate users behind VPNs or corporate networks. Consider adding exceptions to your allow list.

### $\color{#c6ac40}{\textsf{Private Mode}}$

#### $\color{#c6ac40}{\textsf{Users Must Be Logged in to View Site}}$

Require authentication to view any part of your site.

**Why Use:** Creates a private members-only site or protects sites during development.

**Why Not:** Makes your entire site inaccessible to the public, including search engines. Only use for private communities or development sites.

### $\color{#c6ac40}{\textsf{Prevent Lockouts}}$

#### $\color{#c6ac40}{\textsf{Automatically Add Admins to Allow List}}$

Automatically add administrator IP addresses to the allow list upon login.

**Why Use:** Ensures you won't accidentally lock yourself out when testing strict settings.

**Why Not:** If an attacker gains admin access, their IP will be whitelisted. Best for single-admin sites or trusted team environments.

#### $\color{#c6ac40}{\textsf{Check Credentials on All Login Attempts}}$

Verify username and password exist before running other spam checks.

**Why Use:** Prevents logging failed spam attempts with non-existent credentials.

**Why Not:** May interfere with 2FA plugins or custom authentication systems. Disable if experiencing 2FA failures.

### $\color{#c6ac40}{\textsf{Validate Requests}}$

#### $\color{#c6ac40}{\textsf{Block Missing HTTP_ACCEPT Header}}$

Block requests that don't include an HTTP_ACCEPT header.

**Why Use:** Most legitimate browsers send this header; bots often don't.

**Why Not:** May block some legitimate API requests, mobile apps, or older browsers. Monitor logs after enabling.

#### $\color{#c6ac40}{\textsf{Block Invalid HTTP_REFERER}}$

Block requests with suspicious or invalid referrer headers.

**Why Use:** Catches bots that spoof or omit proper referrer information.

**Why Not:** May block users with referrer-blocking browser extensions or privacy tools. Check logs for false positives.

#### $\color{#c6ac40}{\textsf{Block Disposable Email Addresses}}$

Block registration attempts using temporary/disposable email services.

**Why Use:** Prevents spam accounts using throwaway email addresses.

**Why Not:** May block legitimate users who prefer privacy-focused temporary email services. Rare false positives with lesser-known email providers.

#### $\color{#c6ac40}{\textsf{Check for Long Emails, Usernames, and Passwords}}$

Flag suspiciously long email addresses, usernames, or passwords.

**Why Use:** Spammers often use extremely long strings to try to break validation.

**Why Not:** May block legitimate users with very long email addresses (rare). Adjust length thresholds if needed.

#### $\color{#c6ac40}{\textsf{Check for Short Emails and Usernames}}$

Flag unusually short email addresses or usernames.

**Why Use:** Catches bots using minimal character combinations.

**Why Not:** May block users with legitimate short usernames. Consider the minimum length that makes sense for your site.

#### $\color{#c6ac40}{\textsf{Check for BBCode}}$

Detect BBCode markup in submissions.

**Why Use:** BBCode in registration forms or comments often indicates spam.

**Why Not:** Will block submissions from users who use BBCode if your site supports it (like forums). Disable for BBCode-enabled sites.

#### $\color{#c6ac40}{\textsf{Check for Periods}}$

Flag email addresses with unusual period patterns.

**Why Use:** Spammers often use multiple periods or period patterns that real users don't.

**Why Not:** May block some legitimate international email addresses with unusual formatting. Monitor logs.

#### $\color{#c6ac40}{\textsf{Check for Hyphens}}$

Flag excessive hyphens in usernames or emails.

**Why Use:** Multiple hyphens are common in spam patterns.

**Why Not:** May block legitimate users with hyphenated names. Adjust threshold if needed.

#### $\color{#c6ac40}{\textsf{Check for Quick Responses}}$

Block form submissions that happen too quickly after page load.

**Why Use:** Humans need time to read and fill forms; bots submit instantly.

**Why Not:** May block users with form auto-fill tools or very fast typists. May not work with caching plugins. Adjust timeout value if getting false positives.

#### $\color{#c6ac40}{\textsf{Block 404 Exploit Probing}}$

Block IPs that hit multiple non-existent URLs in a short time.

**Why Use:** Attackers scan for vulnerable files by trying many URLs; this detects that behavior.

**Why Not:** May block legitimate users if they repeatedly mistype URLs. Rare false positives.

#### $\color{#c6ac40}{\textsf{Block IPs Detected by Akismet}}$

Block IPs that Akismet has flagged as spam.

**Why Use:** Leverages Akismet's spam database for additional protection.

**Why Not:** Requires Akismet to be installed and configured. May block users who were falsely flagged by Akismet.

#### $\color{#c6ac40}{\textsf{Check for Exploits}}$

Scan submissions for common exploit patterns (SQL injection, XSS, etc.).

**Why Use:** Blocks malicious code injection attempts.

**Why Not:** Very rare false positives with legitimate technical content. May flag code examples in comments.

#### $\color{#c6ac40}{\textsf{Check for Scripts}}$

Detect and block JavaScript or other script tags in submissions.

**Why Use:** Prevents XSS attacks and malicious code injection.

**Why Not:** Will block legitimate users who try to share code examples unless you have syntax highlighting that escapes code.

#### $\color{#c6ac40}{\textsf{Check for URLs}}$

Detect and evaluate URLs in submissions.

**Why Use:** Many spam submissions contain multiple URLs.

**Why Not:** May flag legitimate users who share helpful links. Adjust URL threshold if needed.

#### $\color{#c6ac40}{\textsf{Check Spam Words}}$

Block submissions containing known spam keywords and phrases.

**Why Use:** Catches spam with common keywords like pharmaceutical terms, gambling, etc.

**Why Not:** May block legitimate discussion of blocked topics. Review and customize your spam word list.

### $\color{#c6ac40}{\textsf{Network and Hosting}}$

#### $\color{#c6ac40}{\textsf{Block Login Attempts for "admin" Username}}$

Block all login attempts using "admin" as the username.

**Why Use:** "admin" is the most commonly attacked username; blocking it stops many automated attacks.

**Why Not:** If you actually have an admin user named "admin", you'll need to create a new admin account with a different username first.

#### $\color{#c6ac40}{\textsf{Check Ubiquity-Nobis and Other Blacklists}}$

Check against Ubiquity server networks and other hosting provider blocklists.

**Why Use:** These networks host many spam operations.

**Why Not:** May block legitimate users on shared hosting from these providers. Rare false positives.

#### $\color{#c6ac40}{\textsf{Check for Major Hosting Companies and Cloud Services}}$

Flag traffic from major hosting providers and cloud services.

**Why Use:** Spammers often use hosting/cloud IPs rather than residential connections.

**Why Not:** May block legitimate users who browse from their work environment if their company uses these services. May block legitimate API requests.

#### $\color{#c6ac40}{\textsf{Check for VPNs}}$

Detect and block VPN connections.

**Why Use:** Spammers and attackers commonly use VPNs to hide their real location.

**Why Not:** Will block legitimate users who use VPNs for privacy. Not recommended for privacy-conscious audiences.

#### $\color{#c6ac40}{\textsf{Check for Tor}}$

Detect and block Tor exit nodes.

**Why Use:** Tor is often used by spammers and attackers to hide their identity.

**Why Not:** Blocks legitimate users who use Tor for privacy. Only enable if Tor users aren't part of your target audience.

#### $\color{#c6ac40}{\textsf{Check for Repeated Hits}}$

Block IPs that make multiple requests in a short time period.

**Why Use:** Catches bots that rapidly attempt multiple registrations or submissions.

**Why Not:** May block legitimate users who refresh pages frequently or submit forms multiple times due to errors.

#### $\color{#c6ac40}{\textsf{Check for Amazon Cloud}}$

Flag traffic from Amazon AWS IP ranges.

**Why Use:** AWS hosting is popular with spam operations.

**Why Not:** May block legitimate services hosted on AWS. Many legitimate sites and services use AWS.

#### $\color{#c6ac40}{\textsf{Filter Login Requests}}$

Apply spam filtering to login attempts.

**Why Use:** Protects login page from automated attacks.

**Why Not:** May interfere with programmatic login systems or mobile apps.

### $\color{#c6ac40}{\textsf{Block Countries}}$

#### $\color{#c6ac40}{\textsf{Block Countries via Cloudflare}}$

Use Cloudflare's firewall to block entire countries.

**Why Use:** Blocks traffic from countries where you have no legitimate users but receive lots of spam.

**Why Not:** Requires Cloudflare account and API configuration. Blocks all users from selected countries, including legitimate ones.

## $\color{#c6ac40}{\textsf{Allowed}}$

Manage IP addresses, email addresses, and user IDs that should always be allowed through spam protection.

### $\color{#c6ac40}{\textsf{Allow List Requests}}$

View and manage requests from blocked users who asked to be added to your allow list.

**Why Use:** Legitimate users who were blocked can request access, and you can review and approve them.

**Why Not:** None. This is a manual review process.

### $\color{#c6ac40}{\textsf{Allow Listed IPs}}$

Manually add IP addresses that should bypass all spam checks.

**Why Use:** Whitelist your own IP, office IPs, or specific trusted users.

**Why Not:** Be careful not to whitelist attacker IPs. These IPs will bypass all protection.

### $\color{#c6ac40}{\textsf{Allow Listed Emails}}$

Add email addresses that should always be approved.

**Why Use:** Whitelist specific trusted users or email domains (like @yourcompany.com).

**Why Not:** Spammers who discover whitelisted emails could use them. Don't publicly share whitelisted emails.

### $\color{#c6ac40}{\textsf{Allow Listed User IDs}}$

Add WordPress user IDs that should bypass spam checks.

**Why Use:** Ensures registered members can log in and comment without spam checks.

**Why Not:** None for legitimate users. Don't add suspicious user IDs.

## $\color{#c6ac40}{\textsf{Blocked}}$

Manage IP addresses, email addresses, and user IDs that should always be blocked.

### $\color{#c6ac40}{\textsf{Manual Bans}}$

Add specific IP addresses, email addresses, or email domains to permanently block.

**Why Use:** Manually block persistent spammers that automated checks don't catch.

**Why Not:** Blocking entire email domains may block legitimate users from those domains. Be specific.

### $\color{#c6ac40}{\textsf{Automatic Bans}}$

View IP addresses that were automatically banned by various protections (like login attempt limits).

**Why Use:** Review automated blocks to ensure legitimate users weren't caught.

**Why Not:** Automatically banned IPs are temporary and auto-cull at 100,000 entries. May include false positives.

## $\color{#c6ac40}{\textsf{Challenges}}$

Configure how Dam Spam responds when suspicious activity is detected.

### $\color{#c6ac40}{\textsf{Access Blocked Message}}$

Customize the message shown to blocked users.

**Why Use:** Provide helpful information or contact details for blocked users.

**Why Not:** None. This is just the message text.

### $\color{#c6ac40}{\textsf{Routing and Notifications}}$

#### $\color{#c6ac40}{\textsf{Send Blocked Users to URL}}$

Redirect blocked users to a specific URL instead of showing a block message.

**Why Use:** Send users to a custom page with more information or contact form.

**Why Not:** Users won't see the standard block message. Ensure your redirect URL works.

#### $\color{#c6ac40}{\textsf{Send Blocked Users to Allow Request Form}}$

Show blocked users a form where they can request to be added to your allow list.

**Why Use:** Gives legitimate users who were blocked a way to request access.

**Why Not:** You'll receive requests to review. Spammers may submit fake requests.

#### $\color{#c6ac40}{\textsf{Email Admin for New Requests}}$

Receive email notifications when blocked users submit allow requests.

**Why Use:** Stay informed about access requests without checking the dashboard.

**Why Not:** Can generate many emails if you block many users. May be marked as spam.

#### $\color{#c6ac40}{\textsf{Email Blocked Users when They're Allowed}}$

Automatically notify users via email when you approve their allow request.

**Why Use:** Provides good user experience by informing approved users they can now access your site.

**Why Not:** Emails may be marked as spam. Ensure sender email is properly configured.

### $\color{#c6ac40}{\textsf{CAPTCHA}}$

#### $\color{#c6ac40}{\textsf{Second Chance Challenge for Blocked Users}}$

Choose which CAPTCHA system to present to suspicious users instead of blocking them outright.

Options:
- **Off** - No CAPTCHA; block immediately
- **Math Challenge** - Simple arithmetic question
- **Cloudflare Turnstile** - Cloudflare's privacy-friendly CAPTCHA
- **Google reCAPTCHA** - Google's CAPTCHA system
- **hCaptcha** - Privacy-focused alternative to reCAPTCHA

**Why Use:** Reduces false positives by giving suspicious users a chance to prove they're human.

**Why Not:** Requires API keys for Turnstile, reCAPTCHA, or hCaptcha. Adds friction to user experience. May not work with aggressive privacy tools.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Login Form}}$

Display CAPTCHA on the WordPress login page.

**Why Use:** Protects against brute force login attacks.

**Why Not:** Adds extra step for all users logging in, including admins. May interfere with programmatic logins.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Registration Form}}$

Display CAPTCHA on the registration form.

**Why Use:** Prevents automated bot registrations.

**Why Not:** Adds friction to registration process. May reduce registration conversions.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Comment Form}}$

Display CAPTCHA on the comment form.

**Why Use:** Stops automated comment spam.

**Why Not:** May reduce comment engagement due to added friction.

## $\color{#c6ac40}{\textsf{APIs}}$

Configure third-party spam detection services and API keys.

### $\color{#c6ac40}{\textsf{Cloudflare Integration}}$

#### $\color{#c6ac40}{\textsf{Cloudflare Email}}$

Your Cloudflare account email address.

**Why Use:** Required for Cloudflare API access to sync ban lists and block countries.

**Why Not:** Incorrect email prevents API authentication.

#### $\color{#c6ac40}{\textsf{Cloudflare Global API Key}}$

Your Cloudflare global API key (found in Cloudflare dashboard).

**Why Use:** Authenticates API requests to Cloudflare.

**Why Not:** Keep this key secure; it provides full account access.

#### $\color{#c6ac40}{\textsf{Cloudflare Zone ID}}$

The Zone ID for your domain (found in Cloudflare dashboard).

**Why Use:** Identifies which domain to apply rules to.

**Why Not:** Wrong Zone ID will prevent API operations from affecting your site.

### $\color{#c6ac40}{\textsf{Blacklist Checking}}$

#### $\color{#c6ac40}{\textsf{Check DNSBLs (like Spamhaus.org)}}$

Query DNS-based blacklists to check if IPs are known spam sources.

**Why Use:** Leverages multiple blocklists maintained by anti-spam organizations.

**Why Not:** Requires DNS queries which may add slight latency. Some false positives possible.

#### $\color{#c6ac40}{\textsf{Check Stop Forum Spam}}$

Query the Stop Forum Spam database for known spammer IPs, emails, and usernames.

**Why Use:** Accesses one of the largest spam databases on the internet.

**Why Not:** Requires API access. Free tier has query limits.

#### $\color{#c6ac40}{\textsf{StopForumSpam.com API Key}}$

Your API key from Stop Forum Spam (optional; only needed to report spam).

**Why Use:** Allows you to report confirmed spammers back to the database.

**Why Not:** Not required for checking; only for reporting.

#### $\color{#c6ac40}{\textsf{Stop Forum Spam Thresholds}}$

Configure how many incidents and how recent they must be to block.

**Why Use:** Fine-tune sensitivity. Higher frequency = stricter blocking.

**Why Not:** Too strict may block reformed users; too lenient may miss spammers.

#### $\color{#c6ac40}{\textsf{Project Honeypot API Key}}$

Your API key from Project Honeypot.

**Why Use:** Accesses Project Honeypot's harvester and spammer database.

**Why Not:** Requires registration and key. DNS queries may add latency.

#### $\color{#c6ac40}{\textsf{Project Honeypot Thresholds}}$

Set threat level and age thresholds for blocking.

**Why Use:** Customize sensitivity. Lower threat level = stricter.

**Why Not:** Too strict may block legitimate users on shared IPs.

#### $\color{#c6ac40}{\textsf{BotScout API Key}}$

Your API key from BotScout.

**Why Use:** Checks against BotScout's bot and spammer database.

**Why Not:** Requires API key. Free tier has daily limits.

#### $\color{#c6ac40}{\textsf{BotScout Frequency Threshold}}$

Minimum number of incidents before blocking.

**Why Use:** Control sensitivity of BotScout checks.

**Why Not:** Too strict may block users on shared IPs.

#### $\color{#c6ac40}{\textsf{Google Safe Browsing API Key}}$

Your Google Safe Browsing API key.

**Why Use:** Checks URLs in submissions against Google's malware and phishing database.

**Why Not:** Requires Google API key setup. Has quota limits.

## $\color{#c6ac40}{\textsf{Cache}}$

Configure how Dam Spam caches known good and bad IPs.

### $\color{#c6ac40}{\textsf{Enable Caching}}$

Allow Dam Spam to cache IP addresses for faster processing.

**Why Use:** Dramatically improves performance by skipping checks for known good/bad IPs.

**Why Not:** None. Highly recommended to keep enabled.

### $\color{#c6ac40}{\textsf{Good Cache Duration}}$

How many days to cache known good IPs before rechecking.

**Why Use:** Balances performance with security. Longer = better performance but slower to catch compromised IPs.

**Why Not:** Very long cache times may keep compromised IPs whitelisted longer.

### $\color{#c6ac40}{\textsf{Bad Cache Duration}}$

How many days to cache known bad IPs before removing them.

**Why Use:** Keeps known spammers blocked without repeated API checks.

**Why Not:** Very long cache times may keep reformed or reassigned IPs blocked longer.

### $\color{#c6ac40}{\textsf{Clear Cache}}$

Remove all cached IP addresses.

**Why Use:** Forces fresh checks on all IPs. Useful after major configuration changes.

**Why Not:** Temporarily increases API usage and reduces performance while cache rebuilds.

## $\color{#c6ac40}{\textsf{Logs}}$

View and manage logs of blocked and allowed requests.

### $\color{#c6ac40}{\textsf{Blocked Attempts Log}}$

View all blocked spam attempts with details (date, IP, email, reason).

**Why Use:** Review what's being blocked to ensure your settings are working correctly and identify false positives.

**Why Not:** None. This is read-only viewing.

### $\color{#c6ac40}{\textsf{Clear Logs}}$

Delete all log entries.

**Why Use:** Free up database space or start fresh after testing.

**Why Not:** Permanently deletes historical data.

### $\color{#c6ac40}{\textsf{Log Retention}}$

How many days of logs to retain before automatic deletion.

**Why Use:** Balances data retention with database size.

**Why Not:** Shorter retention means less historical data for troubleshooting.

## $\color{#c6ac40}{\textsf{Cleanup}}$

Tools for managing users and database maintenance.

### $\color{#c6ac40}{\textsf{Disable Users}}$

Identify and disable inactive or suspicious user accounts.

**Why Use:** Clean up spam accounts that got through or remove inactive users.

**Why Not:** Disabling users prevents them from logging in. Be careful not to disable legitimate accounts.

### $\color{#c6ac40}{\textsf{Delete Comments}}$

Bulk delete spam comments.

**Why Use:** Remove spam comments that made it through protection.

**Why Not:** Deletion is permanent. Review before deleting to avoid removing legitimate comments.

### $\color{#c6ac40}{\textsf{Database Cleanup}}$

View and manage Dam Spam database options.

**Why Use:** Advanced troubleshooting and optimization.

**Why Not:** Modifying database options directly can break plugin functionality. For advanced users only.

## $\color{#c6ac40}{\textsf{Testing}}$

Test your spam protection settings against sample data.

### $\color{#c6ac40}{\textsf{Test IP Address}}$

Enter an IP address to test how your current settings would handle it.

**Why Use:** Verify settings work as expected before going live. Test if specific IPs would be blocked or allowed.

**Why Not:** None. This is a testing tool only.

### $\color{#c6ac40}{\textsf{Test Email Address}}$

Test how your settings would respond to a specific email address.

**Why Use:** Verify email validation rules work correctly.

**Why Not:** None. Testing only.

### $\color{#c6ac40}{\textsf{Test Submission Data}}$

Simulate a full form submission to see what checks trigger.

**Why Use:** Comprehensive testing of all enabled checks.

**Why Not:** None. Testing only.

## $\color{#c6ac40}{\textsf{Advanced}}$

Advanced features for server-level protection and custom login forms.

### $\color{#c6ac40}{\textsf{Server-side Security Rules}}$

Add security rules to your .htaccess file for server-level protection.

**Why Use:** Blocks common exploits and attacks before they reach WordPress, reducing server load.

**Why Not:** Incorrect .htaccess rules can break your site. Only enable if you know how to manually edit .htaccess. May conflict with other security plugins.

### $\color{#c6ac40}{\textsf{Login Settings}}$

#### $\color{#c6ac40}{\textsf{Limit Login Attempts}}$

Automatically ban IPs after a specified number of failed login attempts within a time window.

**Why Use:** Protects against brute force password attacks.

**Why Not:** May lock out legitimate users who forget their password. May conflict with other login protection plugins.

#### $\color{#c6ac40}{\textsf{Themed Login (disables wp-login.php)}}$

Replace default WordPress login system with custom themed pages.

**Why Use:** Provides prettier login/registration pages and disables the default wp-login.php (which attackers target).

**Why Not:** Conflicts with custom login plugins. Disables wp-login.php which some services expect.

#### $\color{#c6ac40}{\textsf{Login Type}}$

Choose whether users can log in with username, email, or both.

**Why Use:** Simplify login or increase security by restricting login method.

**Why Not:** Changing this may confuse existing users. Username-only blocks users who only remember their email.

### $\color{#c6ac40}{\textsf{Honeypot Settings}}$

#### $\color{#c6ac40}{\textsf{Contact Form 7 Honeypot}}$

Add invisible honeypot field to Contact Form 7 forms.

**Why Use:** Catches bots that fill all form fields including hidden ones.

**Why Not:** Requires Contact Form 7 plugin installed.

#### $\color{#c6ac40}{\textsf{bbPress Honeypot}}$

Add honeypot protection to bbPress forums.

**Why Use:** Protects forum registrations and posts.

**Why Not:** Requires bbPress plugin installed.

#### $\color{#c6ac40}{\textsf{Elementor Honeypot}}$

Add honeypot to Elementor forms.

**Why Use:** Protects Elementor form submissions.

**Why Not:** Requires Elementor Pro plugin installed.

#### $\color{#c6ac40}{\textsf{Divi Honeypot}}$

Add honeypot to Divi forms.

**Why Use:** Protects Divi form submissions.

**Why Not:** Requires Divi theme or builder installed.

### $\color{#c6ac40}{\textsf{Shortcodes}}$

Dam Spam provides several shortcodes for adding forms and user info to pages:

- `[dam-spam-contact-form]` - Display the Dam Spam contact form
- `[dam-spam-login]` - Display custom login form
- `[dam-spam-show-displayname-as]` - Show logged-in user's display name
- `[dam-spam-show-fullname-as]` - Show logged-in user's first and last name
- `[dam-spam-show-email-as]` - Show logged-in user's email address

**Why Use:** Create custom page layouts with login forms and user information.

**Why Not:** None. Shortcodes only display content on pages where you add them.

### $\color{#c6ac40}{\textsf{Export Settings}}$

Download your Dam Spam settings as a JSON file for backup or transfer to another site.

**Why Use:** Back up your configuration or replicate settings across multiple sites.

**Why Not:** None. This is a backup/export feature.

### $\color{#c6ac40}{\textsf{Import Settings}}$

Upload a Dam Spam settings JSON file to restore configuration.

**Why Use:** Restore backed-up settings or apply settings from another site.

**Why Not:** Overwrites current settings. Make sure to export current settings first if you want to keep them.

### $\color{#c6ac40}{\textsf{Reset Settings}}$

Reset all Dam Spam settings to defaults.

**Why Use:** Start over with a clean configuration if settings become problematic.

**Why Not:** Permanently deletes all custom settings. Export first if you want to preserve current configuration.
# $\color{#c6ac40}{\textsf{Dam Spam Documentation}}$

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

$\color{#6f9c3d}{\textsf{Why Use:}}$ Useful for starting fresh after testing or making significant configuration changes.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This only clears statistics and doesn't affect your protection settings or lists.

## $\color{#c6ac40}{\textsf{Protections}}$

The Protections page is where you enable or disable specific spam detection methods.

### $\color{#c6ac40}{\textsf{Form Checking}}$

#### $\color{#c6ac40}{\textsf{Check for WordPress Forms}}$

Detect and validate standard WordPress registration, login, and comment forms.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Ensures spam protection runs on native WordPress forms.

$\color{#ff8829}{\textsf{Why Not:}}$ None for standard WordPress sites. If you're using custom login/registration plugins, you may need to test compatibility.

#### $\color{#c6ac40}{\textsf{Only Check Native WordPress Forms}}$

Bypass spam checks for third-party form plugins (Contact Form 7, Gravity Forms, WooCommerce, etc.).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents conflicts with ecommerce checkout processes or complex forms that have their own validation.

$\color{#ff8829}{\textsf{Why Not:}}$ WooCommerce users experiencing checkout issues should enable this. May reduce spam protection on third-party forms.

#### $\color{#c6ac40}{\textsf{Check Comments}}$

Run spam protection on comment submissions.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Blocks spam comments from bots and known spammers.

$\color{#ff8829}{\textsf{Why Not:}}$ Rare conflicts with comment plugins. If legitimate comments are blocked, adjust your settings or add users to the allow list.

#### $\color{#c6ac40}{\textsf{Check Registrations}}$

Run spam protection on user registration attempts.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents spam bots from creating fake user accounts.

$\color{#ff8829}{\textsf{Why Not:}}$ May interfere with custom registration plugins or complex membership systems. Test after enabling.

#### $\color{#c6ac40}{\textsf{Block XML-RPC}}$

Block all XML-RPC requests to your site.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents brute force attacks and spam through XML-RPC, which is often exploited.

$\color{#ff8829}{\textsf{Why Not:}}$ Will break mobile apps, trackbacks, pingbacks, and services like Jetpack that rely on XML-RPC. Only enable if you don't use these features.

#### $\color{#c6ac40}{\textsf{Block Email Notifications from Comments}}$

Prevent WordPress from sending email notifications for new comments.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Reduces email clutter if you receive many comments.

$\color{#ff8829}{\textsf{Why Not:}}$ You won't receive notifications for legitimate comments either. Not recommended if you need to moderate comments actively.

#### $\color{#c6ac40}{\textsf{Check Email Addresses}}$

Validate email address format and check against disposable email services.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Blocks fake or temporary email addresses commonly used by spammers.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users who use privacy-focused email services. Check logs if users report registration issues.

#### $\color{#c6ac40}{\textsf{Check IP Addresses}}$

Validate IP addresses and check them against various blocklists.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Identifies and blocks traffic from known spam sources, VPNs, and hosting providers commonly used by bots.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users behind VPNs or corporate networks. Consider adding exceptions to your allow list.

### $\color{#c6ac40}{\textsf{Private Mode}}$

#### $\color{#c6ac40}{\textsf{Users Must Be Logged in to View Site}}$

Require authentication to view any part of your site.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Creates a private members-only site or protects sites during development.

$\color{#ff8829}{\textsf{Why Not:}}$ Makes your entire site inaccessible to the public, including search engines. Only use for private communities or development sites.

### $\color{#c6ac40}{\textsf{Prevent Lockouts}}$

#### $\color{#c6ac40}{\textsf{Automatically Add Admins to Allow List}}$

Automatically add administrator IP addresses to the allow list upon login.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Ensures you won't accidentally lock yourself out when testing strict settings.

$\color{#ff8829}{\textsf{Why Not:}}$ If an attacker gains admin access, their IP will be whitelisted. Best for single-admin sites or trusted team environments.

#### $\color{#c6ac40}{\textsf{Check Credentials on All Login Attempts}}$

Verify username and password exist before running other spam checks.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents logging failed spam attempts with non-existent credentials.

$\color{#ff8829}{\textsf{Why Not:}}$ May interfere with 2FA plugins or custom authentication systems. Disable if experiencing 2FA failures.

### $\color{#c6ac40}{\textsf{Validate Requests}}$

#### $\color{#c6ac40}{\textsf{Block Missing HTTP_ACCEPT Header}}$

Block requests that don't include an HTTP_ACCEPT header.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Most legitimate browsers send this header; bots often don't.

$\color{#ff8829}{\textsf{Why Not:}}$ May block some legitimate API requests, mobile apps, or older browsers. Monitor logs after enabling.

#### $\color{#c6ac40}{\textsf{Block Invalid HTTP_REFERER}}$

Block requests with suspicious or invalid referrer headers.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Catches bots that spoof or omit proper referrer information.

$\color{#ff8829}{\textsf{Why Not:}}$ May block users with referrer-blocking browser extensions or privacy tools. Check logs for false positives.

#### $\color{#c6ac40}{\textsf{Block Disposable Email Addresses}}$

Block registration attempts using temporary/disposable email services.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents spam accounts using throwaway email addresses.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users who prefer privacy-focused temporary email services. Rare false positives with lesser-known email providers.

#### $\color{#c6ac40}{\textsf{Check for Long Emails, Usernames, and Passwords}}$

Flag suspiciously long email addresses, usernames, or passwords.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Spammers often use extremely long strings to try to break validation.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users with very long email addresses (rare). Adjust length thresholds if needed.

#### $\color{#c6ac40}{\textsf{Check for Short Emails and Usernames}}$

Flag unusually short email addresses or usernames.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Catches bots using minimal character combinations.

$\color{#ff8829}{\textsf{Why Not:}}$ May block users with legitimate short usernames. Consider the minimum length that makes sense for your site.

#### $\color{#c6ac40}{\textsf{Check for BBCode}}$

Detect BBCode markup in submissions.

$\color{#6f9c3d}{\textsf{Why Use:}}$ BBCode in registration forms or comments often indicates spam.

$\color{#ff8829}{\textsf{Why Not:}}$ Will block submissions from users who use BBCode if your site supports it (like forums). Disable for BBCode-enabled sites.

#### $\color{#c6ac40}{\textsf{Check for Periods}}$

Flag email addresses with unusual period patterns.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Spammers often use multiple periods or period patterns that real users don't.

$\color{#ff8829}{\textsf{Why Not:}}$ May block some legitimate international email addresses with unusual formatting. Monitor logs.

#### $\color{#c6ac40}{\textsf{Check for Hyphens}}$

Flag excessive hyphens in usernames or emails.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Multiple hyphens are common in spam patterns.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users with hyphenated names. Adjust threshold if needed.

#### $\color{#c6ac40}{\textsf{Check for Quick Responses}}$

Block form submissions that happen too quickly after page load.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Humans need time to read and fill forms; bots submit instantly.

$\color{#ff8829}{\textsf{Why Not:}}$ May block users with form auto-fill tools or very fast typists. May not work with caching plugins. Adjust timeout value if getting false positives.

#### $\color{#c6ac40}{\textsf{Block 404 Exploit Probing}}$

Block IPs that hit multiple non-existent URLs in a short time.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Attackers scan for vulnerable files by trying many URLs; this detects that behavior.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users if they repeatedly mistype URLs. Rare false positives.

#### $\color{#c6ac40}{\textsf{Block IPs Detected by Akismet}}$

Block IPs that Akismet has flagged as spam.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Leverages Akismet's spam database for additional protection.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Akismet to be installed and configured. May block users who were falsely flagged by Akismet.

#### $\color{#c6ac40}{\textsf{Check for Exploits}}$

Scan submissions for common exploit patterns (SQL injection, XSS, etc.).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Blocks malicious code injection attempts.

$\color{#ff8829}{\textsf{Why Not:}}$ Very rare false positives with legitimate technical content. May flag code examples in comments.

#### $\color{#c6ac40}{\textsf{Check for Scripts}}$

Detect and block JavaScript or other script tags in submissions.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents XSS attacks and malicious code injection.

$\color{#ff8829}{\textsf{Why Not:}}$ Will block legitimate users who try to share code examples unless you have syntax highlighting that escapes code.

#### $\color{#c6ac40}{\textsf{Check for URLs}}$

Detect and evaluate URLs in submissions.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Many spam submissions contain multiple URLs.

$\color{#ff8829}{\textsf{Why Not:}}$ May flag legitimate users who share helpful links. Adjust URL threshold if needed.

#### $\color{#c6ac40}{\textsf{Check Spam Words}}$

Block submissions containing known spam keywords and phrases.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Catches spam with common keywords like pharmaceutical terms, gambling, etc.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate discussion of blocked topics. Review and customize your spam word list.

### $\color{#c6ac40}{\textsf{Network and Hosting}}$

#### $\color{#c6ac40}{\textsf{Block Login Attempts for "admin" Username}}$

Block all login attempts using "admin" as the username.

$\color{#6f9c3d}{\textsf{Why Use:}}$ "admin" is the most commonly attacked username; blocking it stops many automated attacks.

$\color{#ff8829}{\textsf{Why Not:}}$ If you actually have an admin user named "admin", you'll need to create a new admin account with a different username first.

#### $\color{#c6ac40}{\textsf{Check Ubiquity-Nobis and Other Blacklists}}$

Check against Ubiquity server networks and other hosting provider blocklists.

$\color{#6f9c3d}{\textsf{Why Use:}}$ These networks host many spam operations.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users on shared hosting from these providers. Rare false positives.

#### $\color{#c6ac40}{\textsf{Check for Major Hosting Companies and Cloud Services}}$

Flag traffic from major hosting providers and cloud services.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Spammers often use hosting/cloud IPs rather than residential connections.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users who browse from their work environment if their company uses these services. May block legitimate API requests.

#### $\color{#c6ac40}{\textsf{Check for VPNs}}$

Detect and block VPN connections.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Spammers and attackers commonly use VPNs to hide their real location.

$\color{#ff8829}{\textsf{Why Not:}}$ Will block legitimate users who use VPNs for privacy. Not recommended for privacy-conscious audiences.

#### $\color{#c6ac40}{\textsf{Check for Tor}}$

Detect and block Tor exit nodes.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Tor is often used by spammers and attackers to hide their identity.

$\color{#ff8829}{\textsf{Why Not:}}$ Blocks legitimate users who use Tor for privacy. Only enable if Tor users aren't part of your target audience.

#### $\color{#c6ac40}{\textsf{Check for Repeated Hits}}$

Block IPs that make multiple requests in a short time period.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Catches bots that rapidly attempt multiple registrations or submissions.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate users who refresh pages frequently or submit forms multiple times due to errors.

#### $\color{#c6ac40}{\textsf{Check for Amazon Cloud}}$

Flag traffic from Amazon AWS IP ranges.

$\color{#6f9c3d}{\textsf{Why Use:}}$ AWS hosting is popular with spam operations.

$\color{#ff8829}{\textsf{Why Not:}}$ May block legitimate services hosted on AWS. Many legitimate sites and services use AWS.

#### $\color{#c6ac40}{\textsf{Filter Login Requests}}$

Apply spam filtering to login attempts.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects login page from automated attacks.

$\color{#ff8829}{\textsf{Why Not:}}$ May interfere with programmatic login systems or mobile apps.

### $\color{#c6ac40}{\textsf{Block Countries}}$

#### $\color{#c6ac40}{\textsf{Block Countries via Cloudflare}}$

Use Cloudflare's firewall to block entire countries.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Blocks traffic from countries where you have no legitimate users but receive lots of spam.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Cloudflare account and API configuration. Blocks all users from selected countries, including legitimate ones.

## $\color{#c6ac40}{\textsf{Allowed}}$

Manage IP addresses, email addresses, and user IDs that should always be allowed through spam protection.

### $\color{#c6ac40}{\textsf{Allow List Requests}}$

View and manage requests from blocked users who asked to be added to your allow list.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Legitimate users who were blocked can request access, and you can review and approve them.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This is a manual review process.

### $\color{#c6ac40}{\textsf{Allow Listed IPs}}$

Manually add IP addresses that should bypass all spam checks.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Whitelist your own IP, office IPs, or specific trusted users.

$\color{#ff8829}{\textsf{Why Not:}}$ Be careful not to whitelist attacker IPs. These IPs will bypass all protection.

### $\color{#c6ac40}{\textsf{Allow Listed Emails}}$

Add email addresses that should always be approved.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Whitelist specific trusted users or email domains (like @yourcompany.com).

$\color{#ff8829}{\textsf{Why Not:}}$ Spammers who discover whitelisted emails could use them. Don't publicly share whitelisted emails.

### $\color{#c6ac40}{\textsf{Allow Listed User IDs}}$

Add WordPress user IDs that should bypass spam checks.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Ensures registered members can log in and comment without spam checks.

$\color{#ff8829}{\textsf{Why Not:}}$ None for legitimate users. Don't add suspicious user IDs.

## $\color{#c6ac40}{\textsf{Blocked}}$

Manage IP addresses, email addresses, and user IDs that should always be blocked.

### $\color{#c6ac40}{\textsf{Manual Bans}}$

Add specific IP addresses, email addresses, or email domains to permanently block.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Manually block persistent spammers that automated checks don't catch.

$\color{#ff8829}{\textsf{Why Not:}}$ Blocking entire email domains may block legitimate users from those domains. Be specific.

### $\color{#c6ac40}{\textsf{Automatic Bans}}$

View IP addresses that were automatically banned by various protections (like login attempt limits).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Review automated blocks to ensure legitimate users weren't caught.

$\color{#ff8829}{\textsf{Why Not:}}$ Automatically banned IPs are temporary and auto-cull at 100,000 entries. May include false positives.

## $\color{#c6ac40}{\textsf{Challenges}}$

Configure how Dam Spam responds when suspicious activity is detected.

### $\color{#c6ac40}{\textsf{Access Blocked Message}}$

Customize the message shown to blocked users.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Provide helpful information or contact details for blocked users.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This is just the message text.

### $\color{#c6ac40}{\textsf{Routing and Notifications}}$

#### $\color{#c6ac40}{\textsf{Send Blocked Users to URL}}$

Redirect blocked users to a specific URL instead of showing a block message.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Send users to a custom page with more information or contact form.

$\color{#ff8829}{\textsf{Why Not:}}$ Users won't see the standard block message. Ensure your redirect URL works.

#### $\color{#c6ac40}{\textsf{Send Blocked Users to Allow Request Form}}$

Show blocked users a form where they can request to be added to your allow list.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Gives legitimate users who were blocked a way to request access.

$\color{#ff8829}{\textsf{Why Not:}}$ You'll receive requests to review. Spammers may submit fake requests.

#### $\color{#c6ac40}{\textsf{Email Admin for New Requests}}$

Receive email notifications when blocked users submit allow requests.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Stay informed about access requests without checking the dashboard.

$\color{#ff8829}{\textsf{Why Not:}}$ Can generate many emails if you block many users. May be marked as spam.

#### $\color{#c6ac40}{\textsf{Email Blocked Users when They're Allowed}}$

Automatically notify users via email when you approve their allow request.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Provides good user experience by informing approved users they can now access your site.

$\color{#ff8829}{\textsf{Why Not:}}$ Emails may be marked as spam. Ensure sender email is properly configured.

### $\color{#c6ac40}{\textsf{CAPTCHA}}$

#### $\color{#c6ac40}{\textsf{Second Chance Challenge for Blocked Users}}$

Choose which CAPTCHA system to present to suspicious users instead of blocking them outright.

Options:
- **Off** - No CAPTCHA; block immediately
- **Math Challenge** - Simple arithmetic question
- **Cloudflare Turnstile** - Cloudflare's privacy-friendly CAPTCHA
- **Google reCAPTCHA** - Google's CAPTCHA system
- **hCaptcha** - Privacy-focused alternative to reCAPTCHA

$\color{#6f9c3d}{\textsf{Why Use:}}$ Reduces false positives by giving suspicious users a chance to prove they're human.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires API keys for Turnstile, reCAPTCHA, or hCaptcha. Adds friction to user experience. May not work with aggressive privacy tools.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Login Form}}$

Display CAPTCHA on the WordPress login page.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects against brute force login attacks.

$\color{#ff8829}{\textsf{Why Not:}}$ Adds extra step for all users logging in, including admins. May interfere with programmatic logins.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Registration Form}}$

Display CAPTCHA on the registration form.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Prevents automated bot registrations.

$\color{#ff8829}{\textsf{Why Not:}}$ Adds friction to registration process. May reduce registration conversions.

#### $\color{#c6ac40}{\textsf{Show CAPTCHA on Comment Form}}$

Display CAPTCHA on the comment form.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Stops automated comment spam.

$\color{#ff8829}{\textsf{Why Not:}}$ May reduce comment engagement due to added friction.

## $\color{#c6ac40}{\textsf{APIs}}$

Configure third-party spam detection services and API keys.

### $\color{#c6ac40}{\textsf{Cloudflare Integration}}$

#### $\color{#c6ac40}{\textsf{Cloudflare Email}}$

Your Cloudflare account email address.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Required for Cloudflare API access to sync ban lists and block countries.

$\color{#ff8829}{\textsf{Why Not:}}$ Incorrect email prevents API authentication.

#### $\color{#c6ac40}{\textsf{Cloudflare Global API Key}}$

Your Cloudflare global API key (found in Cloudflare dashboard).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Authenticates API requests to Cloudflare.

$\color{#ff8829}{\textsf{Why Not:}}$ Keep this key secure; it provides full account access.

#### $\color{#c6ac40}{\textsf{Cloudflare Zone ID}}$

The Zone ID for your domain (found in Cloudflare dashboard).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Identifies which domain to apply rules to.

$\color{#ff8829}{\textsf{Why Not:}}$ Wrong Zone ID will prevent API operations from affecting your site.

### $\color{#c6ac40}{\textsf{Blacklist Checking}}$

#### $\color{#c6ac40}{\textsf{Check DNSBLs (like Spamhaus.org)}}$

Query DNS-based blacklists to check if IPs are known spam sources.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Leverages multiple blocklists maintained by anti-spam organizations.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires DNS queries which may add slight latency. Some false positives possible.

#### $\color{#c6ac40}{\textsf{Check Stop Forum Spam}}$

Query the Stop Forum Spam database for known spammer IPs, emails, and usernames.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Accesses one of the largest spam databases on the internet.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires API access. Free tier has query limits.

#### $\color{#c6ac40}{\textsf{StopForumSpam.com API Key}}$

Your API key from Stop Forum Spam (optional; only needed to report spam).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Allows you to report confirmed spammers back to the database.

$\color{#ff8829}{\textsf{Why Not:}}$ Not required for checking; only for reporting.

#### $\color{#c6ac40}{\textsf{Stop Forum Spam Thresholds}}$

Configure how many incidents and how recent they must be to block.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Fine-tune sensitivity. Higher frequency = stricter blocking.

$\color{#ff8829}{\textsf{Why Not:}}$ Too strict may block reformed users; too lenient may miss spammers.

#### $\color{#c6ac40}{\textsf{Project Honeypot API Key}}$

Your API key from Project Honeypot.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Accesses Project Honeypot's harvester and spammer database.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires registration and key. DNS queries may add latency.

#### $\color{#c6ac40}{\textsf{Project Honeypot Thresholds}}$

Set threat level and age thresholds for blocking.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Customize sensitivity. Lower threat level = stricter.

$\color{#ff8829}{\textsf{Why Not:}}$ Too strict may block legitimate users on shared IPs.

#### $\color{#c6ac40}{\textsf{BotScout API Key}}$

Your API key from BotScout.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Checks against BotScout's bot and spammer database.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires API key. Free tier has daily limits.

#### $\color{#c6ac40}{\textsf{BotScout Frequency Threshold}}$

Minimum number of incidents before blocking.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Control sensitivity of BotScout checks.

$\color{#ff8829}{\textsf{Why Not:}}$ Too strict may block users on shared IPs.

#### $\color{#c6ac40}{\textsf{Google Safe Browsing API Key}}$

Your Google Safe Browsing API key.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Checks URLs in submissions against Google's malware and phishing database.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Google API key setup. Has quota limits.

## $\color{#c6ac40}{\textsf{Cache}}$

Configure how Dam Spam caches known good and bad IPs.

### $\color{#c6ac40}{\textsf{Enable Caching}}$

Allow Dam Spam to cache IP addresses for faster processing.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Dramatically improves performance by skipping checks for known good/bad IPs.

$\color{#ff8829}{\textsf{Why Not:}}$ None. Highly recommended to keep enabled.

### $\color{#c6ac40}{\textsf{Good Cache Duration}}$

How many days to cache known good IPs before rechecking.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Balances performance with security. Longer = better performance but slower to catch compromised IPs.

$\color{#ff8829}{\textsf{Why Not:}}$ Very long cache times may keep compromised IPs whitelisted longer.

### $\color{#c6ac40}{\textsf{Bad Cache Duration}}$

How many days to cache known bad IPs before removing them.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Keeps known spammers blocked without repeated API checks.

$\color{#ff8829}{\textsf{Why Not:}}$ Very long cache times may keep reformed or reassigned IPs blocked longer.

### $\color{#c6ac40}{\textsf{Clear Cache}}$

Remove all cached IP addresses.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Forces fresh checks on all IPs. Useful after major configuration changes.

$\color{#ff8829}{\textsf{Why Not:}}$ Temporarily increases API usage and reduces performance while cache rebuilds.

## $\color{#c6ac40}{\textsf{Logs}}$

View and manage logs of blocked and allowed requests.

### $\color{#c6ac40}{\textsf{Blocked Attempts Log}}$

View all blocked spam attempts with details (date, IP, email, reason).

$\color{#6f9c3d}{\textsf{Why Use:}}$ Review what's being blocked to ensure your settings are working correctly and identify false positives.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This is read-only viewing.

### $\color{#c6ac40}{\textsf{Clear Logs}}$

Delete all log entries.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Free up database space or start fresh after testing.

$\color{#ff8829}{\textsf{Why Not:}}$ Permanently deletes historical data.

### $\color{#c6ac40}{\textsf{Log Retention}}$

How many days of logs to retain before automatic deletion.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Balances data retention with database size.

$\color{#ff8829}{\textsf{Why Not:}}$ Shorter retention means less historical data for troubleshooting.

## $\color{#c6ac40}{\textsf{Cleanup}}$

Tools for managing users and database maintenance.

### $\color{#c6ac40}{\textsf{Disable Users}}$

Identify and disable inactive or suspicious user accounts.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Clean up spam accounts that got through or remove inactive users.

$\color{#ff8829}{\textsf{Why Not:}}$ Disabling users prevents them from logging in. Be careful not to disable legitimate accounts.

### $\color{#c6ac40}{\textsf{Delete Comments}}$

Bulk delete spam comments.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Remove spam comments that made it through protection.

$\color{#ff8829}{\textsf{Why Not:}}$ Deletion is permanent. Review before deleting to avoid removing legitimate comments.

### $\color{#c6ac40}{\textsf{Database Cleanup}}$

View and manage Dam Spam database options.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Advanced troubleshooting and optimization.

$\color{#ff8829}{\textsf{Why Not:}}$ Modifying database options directly can break plugin functionality. For advanced users only.

## $\color{#c6ac40}{\textsf{Testing}}$

Test your spam protection settings against sample data.

### $\color{#c6ac40}{\textsf{Test IP Address}}$

Enter an IP address to test how your current settings would handle it.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Verify settings work as expected before going live. Test if specific IPs would be blocked or allowed.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This is a testing tool only.

### $\color{#c6ac40}{\textsf{Test Email Address}}$

Test how your settings would respond to a specific email address.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Verify email validation rules work correctly.

$\color{#ff8829}{\textsf{Why Not:}}$ None. Testing only.

### $\color{#c6ac40}{\textsf{Test Submission Data}}$

Simulate a full form submission to see what checks trigger.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Comprehensive testing of all enabled checks.

$\color{#ff8829}{\textsf{Why Not:}}$ None. Testing only.

## $\color{#c6ac40}{\textsf{Advanced}}$

Advanced features for server-level protection and custom login forms.

### $\color{#c6ac40}{\textsf{Server-side Security Rules}}$

Add security rules to your .htaccess file for server-level protection.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Blocks common exploits and attacks before they reach WordPress, reducing server load.

$\color{#ff8829}{\textsf{Why Not:}}$ Incorrect .htaccess rules can break your site. Only enable if you know how to manually edit .htaccess. May conflict with other security plugins.

### $\color{#c6ac40}{\textsf{Login Settings}}$

#### $\color{#c6ac40}{\textsf{Limit Login Attempts}}$

Automatically ban IPs after a specified number of failed login attempts within a time window.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects against brute force password attacks.

$\color{#ff8829}{\textsf{Why Not:}}$ May lock out legitimate users who forget their password. May conflict with other login protection plugins.

#### $\color{#c6ac40}{\textsf{Themed Login (disables wp-login.php)}}$

Replace default WordPress login system with custom themed pages.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Provides prettier login/registration pages and disables the default wp-login.php (which attackers target).

$\color{#ff8829}{\textsf{Why Not:}}$ Conflicts with custom login plugins. Disables wp-login.php which some services expect.

#### $\color{#c6ac40}{\textsf{Login Type}}$

Choose whether users can log in with username, email, or both.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Simplify login or increase security by restricting login method.

$\color{#ff8829}{\textsf{Why Not:}}$ Changing this may confuse existing users. Username-only blocks users who only remember their email.

### $\color{#c6ac40}{\textsf{Honeypot Settings}}$

#### $\color{#c6ac40}{\textsf{Contact Form 7 Honeypot}}$

Add invisible honeypot field to Contact Form 7 forms.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Catches bots that fill all form fields including hidden ones.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Contact Form 7 plugin installed.

#### $\color{#c6ac40}{\textsf{bbPress Honeypot}}$

Add honeypot protection to bbPress forums.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects forum registrations and posts.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires bbPress plugin installed.

#### $\color{#c6ac40}{\textsf{Elementor Honeypot}}$

Add honeypot to Elementor forms.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects Elementor form submissions.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Elementor Pro plugin installed.

#### $\color{#c6ac40}{\textsf{Divi Honeypot}}$

Add honeypot to Divi forms.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Protects Divi form submissions.

$\color{#ff8829}{\textsf{Why Not:}}$ Requires Divi theme or builder installed.

### $\color{#c6ac40}{\textsf{Shortcodes}}$

Dam Spam provides several shortcodes for adding forms and user info to pages:

- `[dam-spam-contact-form]` - Display the Dam Spam contact form
- `[dam-spam-login]` - Display custom login form
- `[dam-spam-show-displayname-as]` - Show logged-in user's display name
- `[dam-spam-show-fullname-as]` - Show logged-in user's first and last name
- `[dam-spam-show-email-as]` - Show logged-in user's email address

$\color{#6f9c3d}{\textsf{Why Use:}}$ Create custom page layouts with login forms and user information.

$\color{#ff8829}{\textsf{Why Not:}}$ None. Shortcodes only display content on pages where you add them.

### $\color{#c6ac40}{\textsf{Export Settings}}$

Download your Dam Spam settings as a JSON file for backup or transfer to another site.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Back up your configuration or replicate settings across multiple sites.

$\color{#ff8829}{\textsf{Why Not:}}$ None. This is a backup/export feature.

### $\color{#c6ac40}{\textsf{Import Settings}}$

Upload a Dam Spam settings JSON file to restore configuration.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Restore backed-up settings or apply settings from another site.

$\color{#ff8829}{\textsf{Why Not:}}$ Overwrites current settings. Make sure to export current settings first if you want to keep them.

### $\color{#c6ac40}{\textsf{Reset Settings}}$

Reset all Dam Spam settings to defaults.

$\color{#6f9c3d}{\textsf{Why Use:}}$ Start over with a clean configuration if settings become problematic.

$\color{#ff8829}{\textsf{Why Not:}}$ Permanently deletes all custom settings. Export first if you want to preserve current configuration.
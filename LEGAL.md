# Legal

## Proofline

Proofline and Proofline Veil are paid subscription products sold by **Bolt Service B.V.** (registered in Hardinxveld-Giessendam, the Netherlands; KvK 83348999; establishment number 000049520555), trading as **ESMP** / **ESMP Plugins** (`esmp.fun`).

Using Proofline is governed by these canonical documents (last updated December 1, 2026):

* [Terms of Service](https://esmp.fun/plugins/terms.php)
* [End User License Agreement (EULA)](https://esmp.fun/plugins/eula.php)
* [Refund Policy](https://esmp.fun/plugins/refunds.php)

How personal data is handled:

* [Privacy Policy](https://esmp.fun/plugins/privacy.php)
* [Data Processing Agreement (DPA)](https://esmp.fun/plugins/dpa.php)
* [Data request form](https://esmp.fun/plugins/data-request.php)

If anything on this page disagrees with those documents, those documents win.

## Licensing, subscriptions, and free trials

* **Subscription only:** Proofline (**Proofline** and **Proofline Veil** plans) is sold as a monthly or yearly subscription via Stripe (cryptocurrency payments are not available for subscriptions). There is no perpetual licence; when your subscription ends, your licence ends and Proofline stops receiving checks.
* **One licence, one server:** Each licence authorises use on one (1) Minecraft server you own or administer (monetised servers are permitted). A rolling 7-day grace window of up to two (2) distinct server fingerprints covers legitimate host migrations.
* **Free trial (yearly plans):** A new yearly subscription may start with a free trial. Your card is collected at checkout and charged the full yearly price when the trial ends unless you cancel beforehand. Trials are limited to one per person, payment card, Minecraft server, and machine, are unavailable to prior Proofline licence holders, and exclude prepaid cards. Any attempt to evade trial limits may result in immediate termination of the trial, full billing, licence hold or revocation, and refusal of future licences.
* **Online delivery and lease:** Each downloaded JAR contains an embedded licence key and a per-buyer cryptographic watermark. Proofline requires PacketEvents, a supported server version (Paper, Purpur, or Folia as listed on the product page), and outbound connectivity to `api.esmp.fun` at startup (for encrypted detection logic delivery) and while running (to renew a 2-hour lease and receive server-side verdicts).
* **Updates and support:** All updates are included while your subscription is active. Support is provided on a best-effort basis via email and Discord. We give at least 90 days' notice before discontinuing support for a Minecraft version.
* **Fingerprint management and revocation:** You can revoke individual server fingerprints from your [licence dashboard](https://esmp.fun/plugins/dashboard.php) (contact support to restore one). We may place a licence on hold (`on_hold`) or revoke it (`revoked`) for multi-server abuse, tampering, trial evasion, fraud, or chargebacks.

## Restrictions and trade secrets

Proofline (both the loader and server-delivered detection logic) is proprietary closed-source software, and customer-only documentation (`docs.prooflineac.fun`) is confidential material supplied under licence. You may not:

* Share, resell, sublicence, or redistribute your licence key or JAR.
* Bypass, disable, or tamper with licence checks, obfuscation, attestation, or watermarks.
* Decompile, deobfuscate, disassemble, or reverse-engineer the plugin, except to the limited extent mandatory law (such as Directive 2009/24/EC) expressly permits.
* Capture, decrypt, store, or forward Proofline's detection logic or server verdicts, run that logic outside its loader, or build/share tools to bypass Proofline's protections or detections.
* Copy, scrape, publish, or share access to `docs.prooflineac.fun`, dashboard sign-in links, check descriptions, replays, or verdict outputs.
* Use the plugin, its network traffic, its verdicts, or customer-only documentation for automated analysis, cheat-bypass development, or training, fine-tuning, or prompting AI or machine-learning tools.

## Refunds and cancellation

* **Cancellation:** Cancel any time from the Billing Portal on your dashboard. You keep access through the end of the period already paid for; periods already begun or served are non-refundable for change of mind.
* **7-day refund window:** Contact [support@esmp.fun](mailto:support@esmp.fun) within 7 days of purchase if we failed to deliver your licence within 48 hours, you bought an accidental duplicate that has not been deployed on a live server, or Proofline is fundamentally broken on a listed supported setup and we cannot fix it in reasonable time.
* **Service outages:** If `api.esmp.fun` is unreachable for a meaningful part of a billing period so your server cannot fetch checks or renew its lease, contact us for a credit or refund for that period.
* **Chargebacks:** Opening a chargeback while continuing to use Proofline breaches the EULA and results in licence revocation.
* **Statutory rights:** Mandatory consumer rights remain unaffected. Under EU/UK distance-selling rules, the 14-day withdrawal right ends once immediate digital delivery or service begins with your prior express consent and acknowledgement at checkout.

## Privacy and data rights

* **What Proofline collects:** Buyer email; Stripe transaction ID, amount, and currency (never card numbers, CVCs, or expiries); free-trial anti-abuse signals (Stripe card identifier/funding type, normalised email, checkout network identifier); licence key; one-way server and machine fingerprints; coarse network code and ISO country code (no raw server IPs in activation records); plugin version; watermark and served-build records; runtime integrity signals; daily per-check flag counts without player identities (deleted after 90 days); rolling opaque per-player check scores keyed with an HMAC secret that never leaves your server (expires within 30 minutes); optional Discord account link; and short-lived OAuth tokens for `docs.prooflineac.fun`.
* **What Proofline does not collect:** Player names, player UUIDs, player IP addresses, chat messages, world or inventory data, or your local `config.yml`.
* **Retention:** Billing records are kept for 7 years under Dutch tax law (*fiscale bewaarplicht*); activation, build, and revocation records for up to 5 years after expiry or revocation; trial anti-abuse records while free trials are offered; closed Discord support tickets are stored encrypted and deleted after 1 year.
* **Your rights (GDPR):** You can request access, correction, deletion (subject to statutory billing retention), portability, or restriction via the [Data request form](https://esmp.fun/plugins/data-request.php) or by emailing [privacy@esmp.fun](mailto:privacy@esmp.fun) (we aim to reply within 30 days). EEA residents may also lodge a complaint with the Dutch supervisory authority (*Autoriteit Persoonsgegevens*) or their local authority.
* **Data Processing Agreement:** Proofline does not transmit player identities to ESMP. If your organisation still needs a signed DPA, see the [Data Processing Agreement](https://esmp.fun/plugins/dpa.php) and email [privacy@esmp.fun](mailto:privacy@esmp.fun) (signed free of charge).

## This repository

This repository exists so users can report bugs and problems. It does not contain the Proofline plugin or its source code. Files in this repository are covered by the licence in [LICENSE](LICENSE).

## What you post here

Issues and comments on this repository are public and visible to anyone. Before posting:

* Remove licence keys, passwords, dashboard links, and Discord tokens.
* Remove player IP addresses.
* Do not post customer-only documentation from `docs.prooflineac.fun`, check descriptions, or full replay/verdict exports in public issues.
* Consider whether player names in logs should be redacted before sharing.

By posting, you allow us to use what you wrote to fix and improve Proofline. We may edit or delete posts that include private data, confidential material, or break GitHub's rules. Ask us on Discord if you want a post removed.

## Names, logos, and Minecraft notice

"ESMP", "ESMP Plugins", "Proofline", "Proofline Veil", and associated logos are trademarks of **Bolt Service B.V.** Do not use them without written permission or in a way that suggests we made or endorse your product.

Proofline is not an official Minecraft product and is not approved by or associated with Mojang AB or Microsoft Corporation. "Minecraft" is a trademark of Mojang AB.

## Warranty, liability, and governing law

Proofline is provided "as is" and "as available", without warranties of any kind to the maximum extent permitted by law. No anti-cheat can catch every cheat or guarantee zero false flags across all server setups and latency conditions. Proofline starts in alert-only watch mode by default; taking backups, enabling active blocking or punishments, and reviewing staff actions remain your responsibility.

To the maximum extent permitted by law, Bolt Service B.V.'s total aggregate liability for Proofline is capped at the subscription fees you actually paid during the 12 months preceding the event giving rise to the claim (excluding liability that cannot be limited by law, such as intent or deliberate recklessness).

These terms are governed by the laws of **the Netherlands**. Business disputes go to the competent court for Hardinxveld-Giessendam, the Netherlands; consumers retain mandatory protections and court options under the laws of their country of residence.

## Contact

* **Product support & refunds:** [support@esmp.fun](mailto:support@esmp.fun) or [Discord](https://discord.gg/Dgh2DTKHCS)
* **Legal questions & disputes:** [legal@esmp.fun](mailto:legal@esmp.fun)
* **Privacy, GDPR & DPA requests:** [privacy@esmp.fun](mailto:privacy@esmp.fun) or the [Data request form](https://esmp.fun/plugins/data-request.php)
* **Security vulnerabilities:** [security@prooflineac.fun](mailto:security@prooflineac.fun) or the [Security tab](https://github.com/prooflineac/prooflineac/security) for private reports
* **Company:** Bolt Service B.V., trading as ESMP, Hardinxveld-Giessendam, the Netherlands (KvK 83348999, establishment number 000049520555)

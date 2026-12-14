# MailLingo Privacy Policy / 隐私政策

[简体中文 · 1.1.0](#zh-110) · [English · 1.1.0](#en-110) · [1.0.2 及更早版本 / 1.0.2 and earlier](#legacy)

<a id="zh-110"></a>

## 简体中文 · MailLingo 1.1.0

更新于 2026 年 12 月 15 日。本节适用于 MailLingo 的 Mac App Store 版 1.1.0。更新前的版本适用下方保留的原政策。

### 邮件翻译

默认使用 **Apple 系统翻译**。当你请求翻译时，Mail 扩展使用 macOS 的翻译框架和已下载的语言资源处理邮件正文。如果启用了主题译文，也会处理邮件主题。使用此模式无需 API 密钥，邮件内容不会发往第三方翻译服务。语言资源下载、系统诊断等由 Apple 管理，详见 [Apple 翻译文档](https://developer.apple.com/documentation/translation/translationsession)和 [Apple 隐私政策](https://www.apple.com/legal/privacy/)。

### 可选的第三方服务

你可以自行配置其他翻译服务。服务费用由提供商另行收取。MailLingo 没有开发者运营的翻译或中转服务器。

- 只有你明确授权后，扩展才会向所选服务直接发送待译正文的纯文本。**邮件主题需要单独授权**。只有在显示主题译文和该服务的主题授权都已开启时，主题才会随翻译请求发送。升级时保留的正文授权不包含主题。
- 文字中可能包含姓名、地址、链接及其他个人信息。扩展不会另行发送其他邮件头、附件文件或完整邮件源文件。服务商的隐私政策决定其如何处理、保留数据及将请求与账号关联。
- 使用大语言模型服务时，请求还包含目标语言、翻译指令（包括你设置的自定义指令）及分段标记。API 密钥直接用于所选服务的身份验证。获取模型列表不会发送邮件内容。更换服务地址后需要重新授权。本机或局域网地址可能触发 macOS 本地网络访问提示。
- 使用火山翻译时，扩展会把获准翻译的文字及目标语言直接发往 `translate.volcengineapi.com`，使用你配置的访问密钥对请求签名。
- 在「翻译服务」中可单独关闭主题授权并保存，也可在「隐私与缓存」中撤销该服务的授权。撤销对之后发起的新任务生效。已发送的请求无法收回，进行中的任务可另行停止。

### 本机存储与升级

主应用和扩展通过 App Group 共享语言、阅读偏好、服务地址、模型、自定义指令及授权记录等设置。API 密钥与火山翻译凭据保存在 macOS 钥匙串中。加载旧配置时，应用会尝试将其中的凭据转入钥匙串，成功后重写配置文件以移除明文凭据。若迁移或重写失败，旧文件仍可能保留这些凭据。

新版磁盘缓存包含译文、相关服务和语言等信息，使用 CryptoKit 的 AES-GCM 加密，密钥保存在本机钥匙串中。默认保留期为 30 天，可改为 7 天、仅当前会话或关闭缓存。应用读取缓存时检查有效期，并按最近使用时间清理超出 500 条或 50 MiB 上限的条目。在「隐私与缓存」中可立即清空新版缓存。仅更改保留设置不会立即删除所有旧条目。

**从 1.0.2 升级时**，旧扩展沙盒内未加密的缓存文件可能仍保留在本机。新版使用单独的缓存目录，不会迁移这些旧文件，新版的清空操作也不涵盖它们。

### 购买、诊断与联系

领取免费 7 天试用、一次性永久解锁、恢复购买及授权验证由 Apple StoreKit 处理。试用从首次主动领取时开始，不自动续费。应用使用 Apple 验证的交易记录判断资格，包括商品标识、原始购买时间和撤销状态。开发者不接收支付卡信息。

应用没有广告、跟踪或分析 SDK，也不会把邮件、配置、密钥或缓存上传到开发者服务器。系统诊断日志可能记录运行状态与错误。隐私问题请通过 [MailLingo 支持页面](https://github.com/AllenYGY/MailTranslator/issues)联系开发者。请勿在公开问题中附上邮件内容、凭据或购买凭证。

<a id="en-110"></a>

## English · MailLingo 1.1.0

Updated December 15, 2026. This section covers version 1.1.0 of MailLingo for the Mac App Store. The earlier policies below continue to apply to earlier versions.

### Translating mail

**Apple Translation** is the default. When you request a translation, the Mail extension uses the macOS translation framework and downloaded language resources to process the message body and, if enabled, the subject. This mode requires no API key and sends no message content to third-party translation services. Apple manages language downloads and system diagnostics. See [Apple’s Translation documentation](https://developer.apple.com/documentation/translation/translationsession) and [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/).

### Optional translation services

You can configure another provider. Its fees are separate from the app purchase. The developer operates no translation or relay server.

- The extension sends plain text from the message body directly to the selected service only after you grant permission. **Subject lines require separate permission.** They are included only when you enable subject translation and allow that service to receive them. Existing body permissions do not cover subject lines when you upgrade.
- The text may contain names, addresses, links or other personal information. The extension does not separately send other headers, attachment files or the full message source. Each provider sets its own policies for processing, retaining and associating requests with your account.
- Language model requests also include the target language, translation instructions (including any custom instructions) and segment markers. Your API key authenticates requests directly with the selected service. Fetching the model list sends no message content. Changing the endpoint requires fresh permission. Local and LAN endpoints may trigger a macOS local network prompt.
- Volcengine Translation receives the approved text and target language directly at `translate.volcengineapi.com`. The extension signs requests using your credentials.
- You can turn off subject sharing in the service settings and save your changes, or revoke the service’s access in Privacy & Cache. Revocation applies to new tasks. You can stop an ongoing task separately. Requests already sent cannot be recalled.

### On-device storage and upgrades

The app and extension share preferences, endpoints, models, custom instructions and consent records using an App Group. API keys and Volcengine credentials are stored in macOS Keychain. When loading an older configuration, the app attempts to move its credentials into Keychain, then rewrites the configuration to remove plaintext credentials. If migration or rewriting fails, the old file may still contain them.

New disk cache entries contain translations and related information such as the service and language. CryptoKit encrypts them using AES-GCM with a key stored in the local Keychain. The default retention period is 30 days. You can choose 7 days, keep entries in memory for the session or disable caching. The app checks expiration when reading entries and evicts the least recently used files when the cache exceeds 500 entries or 50 MiB. Use Privacy & Cache to clear the new cache immediately. Changing the retention setting alone does not immediately remove all existing files.

**When upgrading from 1.0.2**, unencrypted cache files may remain in the old extension sandbox on your Mac. The new cache uses a separate directory. The app does not migrate the old files, and clearing the new cache does not remove them.

### Purchases, diagnostics and contact

Apple StoreKit handles the free seven-day trial, one-time permanent unlock, purchase restoration and entitlement verification. The trial starts when first claimed and does not renew automatically. The app checks Apple-verified transaction details such as product ID, original purchase date and revocation status. The developer receives no payment card details.

The app includes no advertising, tracking or analytics SDKs. It does not upload mail, settings, credentials or cached translations to developer servers. System diagnostics may record operating status and errors. For privacy questions, visit [MailLingo Support](https://github.com/AllenYGY/MailTranslator/issues). Please keep message content, credentials and receipts out of public issues.

---

<a id="legacy"></a>

## MailLingo 1.0.2 及更早版本 / MailLingo 1.0.2 and earlier

以下为 1.0.2 的原政策及更早版本的历史说明。有关新版的凭据存储、缓存和主题授权，请参阅上方 1.1.0 政策。

The original 1.0.2 policy and earlier notices follow. See the 1.1.0 policy above for updated credential storage, caching and subject permissions.

# MailLingo Privacy Policy / 隐私政策

Effective date / 生效日期：2026-10-28（适用于包含可选 LLM 的新构建 / for the new build with optional LLM support）

## 简体中文

本政策适用于 MailLingo（原 MailTranslator）的 **Mac App Store 版**的新构建。默认使用 Apple 系统翻译，也可由用户显式选择自带 API Key 的 第三方 LLM 服务。

### 邮件与 Apple 系统翻译

当你请求翻译时，扩展会处理邮件正文，并使用 macOS 的 Apple Translation 框架及已安装的源语言、目标语言资源生成译文。请先在 **系统设置 > 通用 > 语言与地区 > 翻译语言** 中下载这两种语言。

选择 Apple 系统翻译时，不向第三方 LLM 服务发送邮件正文，也无需 API Key。

### 可选 LLM 翻译

选择 LLM、配置服务地址和模型，并明确允许向该地址发送邮件正文后，扩展会将待翻译正文的纯文本、分段编号、目标语言及翻译指令直接发送到用户指定的 API 服务。邮件正文中可能包含姓名、邮箱、链接或其他个人信息；应用不会另行发送邮件头、附件或完整邮件源文件。翻译服务的处理、留存及账号关联规则由所选服务商决定，应用无法保证服务商不保存这些请求。

API Key 作为认证凭据直接发送到所选服务。点击获取模型时，仅向该服务请求模型目录并提供认证凭据，不发送邮件正文。本机或局域网服务可能触发系统的本地网络访问许可。修改 API 地址后需要重新允许发送邮件正文。

应用没有开发者中转服务器，不将邮件或密钥发给开发者；第三方服务费用由用户承担，不包含在应用内的永久解锁价格中。配置 API Key 不会替代应用的试用或内购授权。

Apple 翻译属于系统服务。Apple 的框架文档说明其可能收集 API 使用与性能指标；本政策不承诺 Apple 不处理任何系统服务数据。语言资源下载、系统诊断及其他 Apple 服务的数据处理由 Apple 控制，参见 [Apple Translation 文档](https://developer.apple.com/documentation/translation/translationsession)及 [Apple 隐私政策](https://www.apple.com/legal/privacy/)。

### 可选火山翻译

选择火山翻译并明确授权后，邮件正文纯文本和目标语言直接发送至 `translate.volcengineapi.com`，使用 Access Key ID 和 Secret Access Key 对请求签名。服务商控制数据处理、留存及账号关联，费用由用户承担，不包含在应用解锁价格中。密钥保存在本机受限 JSON，未使用钥匙串加密。旧配置不会自动获得正文发送授权。

### 本地配置与缓存

主应用和 Mail 扩展通过专用 **App Group** 共享语言、阅读样式和翻译服务配置。服务地址、模型目录、每个服务独立的 API Key 及发送正文授权保存在本机 JSON 文件中，使用受限文件权限；当前**未使用钥匙串加密**。

译文保存在扩展沙盒内的本地缓存中，以便再次打开邮件时使用。缓存按邮件标识、翻译引擎、服务地址、模型和目标语言区分，文件名使用哈希，内容包含译文及引擎、目标语言信息。文件名使用哈希不等于缓存内容已加密。缓存当前**没有自动过期清理机制**。

应用不向开发者服务器上传配置或译文缓存。系统诊断日志可能记录运行状态和错误信息。

### 免费试用与购买

免费 7 天试用由用户明确领取免费非消耗型 App 内购买后开始；永久解锁为另行进行的一次性非消耗型购买，无订阅或自动续费。

商品查询、领取试用、购买、恢复购买与授权验证通过 **Apple StoreKit / App Store** 处理。应用使用 Apple 验证的应用及购买交易信息，包括商品标识、原始购买时间和撤销状态，以判断试用期限和永久解锁资格。付款及 Apple 账户信息由 Apple 按其政策处理；应用不收集支付卡信息，也没有开发者购买验证服务器。

### 分析、控制与联系

本版本不集成广告、跟踪或分析 SDK，也不运行开发者数据收集或翻译服务器。此说明不排除 Apple 系统服务自身的数据处理。

你可以选择 Apple 翻译、取消某服务的正文发送授权、更改目标语言、停止翻译任务或切换回原文。取消授权会阻止后续新建翻译任务；已经提交到服务的请求无法撤回，正在执行的任务请另行点击停止。停止任务或显示原文不会删除已有译文缓存；重新安装或恢复购买不会重置 Apple 交易记录中的试用起始时间。

隐私问题或本地数据删除协助，请通过 [MailLingo 支持页面](https://github.com/AllenYGY/MailTranslator/issues)联系开发者。请不要在公开 issue 中提交邮件正文、购买凭证或其他私人信息。通过 GitHub 联系时，你主动提供的信息也由 GitHub 按其政策处理。

## English

This policy applies to the new **Mac App Store build** of MailLingo (formerly MailTranslator). Apple Translation is the default. Users can explicitly select an third-party LLM service with their own API key.

### Optional Volcengine Translation

After selecting Volcengine and explicitly granting consent, plain message text and the target language are sent directly to `translate.volcengineapi.com`. Requests are signed using the configured Access Key ID and Secret Access Key. Provider processing, retention, and account association policies apply; provider fees are separate from the app unlock. Credentials are stored in local permission-restricted JSON, not encrypted in Keychain. Legacy settings do not automatically grant consent.

### Messages and Apple Translation

When you request translation, the extension processes message body text using the macOS Apple Translation framework and installed source- and target-language resources. Download both languages first in **System Settings > General > Language & Region > Translation Languages**.

When Apple Translation is selected, message bodies are not sent to third-party LLM services and no API key is needed.

### Optional LLM Translation

After you select an LLM, configure an endpoint and model, and explicitly allow sending message text to that endpoint, the extension sends the selected message body's plain text, segment identifiers, target language and translation instructions directly to your configured API service. Message text may contain names, addresses, links or other personal information. The app does not separately send message headers, attachments or the entire raw message. The selected provider controls processing, retention and account association; the app cannot guarantee that the provider does not retain requests.

Your API key is sent directly to the selected service for authentication. Fetching models sends an authenticated model-catalog request, not message content. Local or LAN endpoints may require macOS local-network permission. Changing the API endpoint requires new approval to send message content.

There is no developer-operated relay server. The app does not send messages or API keys to the developer. Provider charges are separate from the app's permanent unlock. An API key does not replace the app's trial or in-app purchase authorization.

Apple Translation is a system service. Apple's framework documentation describes possible collection of API usage and performance metrics; this policy does not promise that Apple processes no system-service data. Apple controls data handling for language downloads, system diagnostics and other Apple services. See the [Apple Translation documentation](https://developer.apple.com/documentation/translation/translationsession) and [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### Local Configuration and Cache

The app and Mail extension share language, reading-style and service settings locally through a dedicated **App Group**. Endpoints, model catalogs, per-service API keys and message-sharing approvals are stored as JSON with restricted file permissions. Keys are currently **not encrypted in Keychain**.

Translations are cached locally inside the extension's sandbox for reuse. Caches distinguish message identifiers, engines, endpoints, models and target languages. Cache filenames use hashes; contents include translations, engine and target-language information. Hashed filenames do not mean the contents are encrypted. The cache currently has **no automatic expiry cleanup**.

The app does not upload configuration or translation caches to developer servers. System diagnostic logs may record operational status and errors.

### Free Trial and Purchases

The free 7-day trial begins when you explicitly claim a free non-consumable in-app purchase. Permanent unlock is a separate one-time non-consumable purchase, with no subscription or automatic renewal.

Product queries, trial claims, purchases, restoration and authorization checks use **Apple StoreKit / App Store**. The app uses Apple-verified app and purchase transaction information, including product identifiers, original purchase dates and revocation status, to determine trial and permanent-unlock eligibility. Apple handles payment and Apple Account information under its policies. The app does not collect payment-card information or use a developer-operated purchase-verification server.

### Analytics, Controls and Contact

This edition includes no advertising, tracking or analytics SDKs and operates no developer data-collection or translation server. This does not exclude data handling by Apple's own system services.

You can select Apple Translation, revoke a provider's message-sharing approval, change the target language, stop translation or return to the original-only view. Revoking approval prevents new translation tasks. Requests already submitted cannot be recalled; stop an active task separately. Stopping a task or displaying the original does not delete cached translations. Reinstalling or restoring purchases does not reset the trial's original claim date in Apple transaction records.

For privacy questions or help removing local data, contact the developer through [MailLingo Support](https://github.com/AllenYGY/MailTranslator/issues). Do not post message content, purchase receipts or other private information in public issues. Information you choose to provide through GitHub is also handled by GitHub under its policies.

---

# Previous Apple-only versions / 旧版 Apple 翻译专用版本

The following policy continues to apply to the previously released Apple Translation-only version until users update to MailLingo. / 在用户更新到 MailLingo 前，下列政策继续适用于此前发布的 Apple 系统翻译专用版本。

# MailTranslator Privacy Policy / 隐私政策

Effective date / 生效日期：2026-10-19

## 简体中文

本政策适用于 MailTranslator 的 **Mac App Store 版**。此版本仅使用 Apple 系统翻译；本政策不适用于支持多种翻译服务的独立分发版。

### 邮件与 Apple 系统翻译

当你请求翻译时，扩展会处理邮件正文，并使用 macOS 的 Apple Translation 框架及已安装的源语言、目标语言资源生成译文。请先在 **系统设置 > 通用 > 语言与地区 > 翻译语言** 中下载这两种语言。

本版本仅使用 Apple 系统翻译，不连接第三方翻译服务端点、不请求模型目录，也不要求或保存 API 密钥。邮件正文不会发送到第三方 LLM 或火山引擎翻译服务，也不会上传到开发者服务器。

Apple 翻译属于系统服务。Apple 的框架文档说明其可能收集 API 使用与性能指标；本政策不承诺 Apple 不处理任何系统服务数据。语言资源下载、系统诊断及其他 Apple 服务的数据处理由 Apple 控制，参见 [Apple Translation 文档](https://developer.apple.com/documentation/translation/translationsession)及 [Apple 隐私政策](https://www.apple.com/legal/privacy/)。

### 本地配置与缓存

主应用和 Mail 扩展通过专用 **App Group** 共享本机的目标语言配置。配置为 JSON 文件，使用受限文件权限；本版本不保存第三方服务地址、模型目录或服务密钥。

译文保存在扩展沙盒内的本地缓存中，以便再次打开邮件时使用。缓存文件名由邮件标识、翻译引擎和目标语言的哈希生成，缓存内容包含译文及引擎、目标语言信息。文件名使用哈希不等于缓存内容已加密。缓存当前**没有自动过期清理机制**。

应用不向开发者服务器上传配置或译文缓存。系统诊断日志可能记录运行状态和错误信息。

### 免费试用与购买

免费 7 天试用由用户明确领取免费非消耗型 App 内购买后开始；永久解锁为另行进行的一次性非消耗型购买，无订阅或自动续费。

商品查询、领取试用、购买、恢复购买与授权验证通过 **Apple StoreKit / App Store** 处理。应用使用 Apple 验证的应用及购买交易信息，包括商品标识、原始购买时间和撤销状态，以判断试用期限和永久解锁资格。付款及 Apple 账户信息由 Apple 按其政策处理；应用不收集支付卡信息，也没有开发者购买验证服务器。

### 分析、控制与联系

本版本不集成广告、跟踪或分析 SDK，也不运行开发者数据收集或翻译服务器。此说明不排除 Apple 系统服务自身的数据处理。

你可以更改目标语言、停止翻译任务或切换回原文。停止任务或显示原文不会删除已有译文缓存；重新安装或恢复购买不会重置 Apple 交易记录中的试用起始时间。

隐私问题或本地数据删除协助，请通过 [MailTranslator 支持页面](https://github.com/AllenYGY/MailTranslator/issues)联系开发者。请不要在公开 issue 中提交邮件正文、购买凭证或其他私人信息。通过 GitHub 联系时，你主动提供的信息也由 GitHub 按其政策处理。

## English

This policy applies to the **Mac App Store edition** of MailTranslator. This edition uses only Apple Translation; this policy does not cover the multi-provider direct-distribution edition.

### Messages and Apple Translation

When you request translation, the extension processes message body text using the macOS Apple Translation framework and installed source- and target-language resources. Download both languages first in **System Settings > General > Language & Region > Translation Languages**.

This edition uses only Apple Translation. It does not connect to third-party translation provider endpoints, request model catalogs, or require or store API keys. It does not send message bodies to third-party LLM or Volcengine translation services or upload them to developer servers.

Apple Translation is a system service. Apple's framework documentation describes possible collection of API usage and performance metrics; this policy does not promise that Apple processes no system-service data. Apple controls data handling for language downloads, system diagnostics and other Apple services. See the [Apple Translation documentation](https://developer.apple.com/documentation/translation/translationsession) and [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### Local Configuration and Cache

The app and Mail extension share target-language settings locally through a dedicated **App Group**. Configuration is stored as JSON with restricted file permissions. This edition does not store third-party service endpoints, model catalogs or service keys.

Translations are cached locally inside the extension's sandbox for reuse. Cache filenames are hashes derived from a message identifier, translation engine and target language. Cache contents include translations, engine and target-language information. Hashed filenames do not mean the contents are encrypted. The cache currently has **no automatic expiry cleanup**.

The app does not upload configuration or translation caches to developer servers. System diagnostic logs may record operational status and errors.

### Free Trial and Purchases

The free 7-day trial begins when you explicitly claim a free non-consumable in-app purchase. Permanent unlock is a separate one-time non-consumable purchase, with no subscription or automatic renewal.

Product queries, trial claims, purchases, restoration and authorization checks use **Apple StoreKit / App Store**. The app uses Apple-verified app and purchase transaction information, including product identifiers, original purchase dates and revocation status, to determine trial and permanent-unlock eligibility. Apple handles payment and Apple Account information under its policies. The app does not collect payment-card information or use a developer-operated purchase-verification server.

### Analytics, Controls and Contact

This edition includes no advertising, tracking or analytics SDKs and operates no developer data-collection or translation server. This does not exclude data handling by Apple's own system services.

You can change the target language, stop translation or return to the original-only view. Stopping a task or displaying the original does not delete cached translations. Reinstalling or restoring purchases does not reset the trial's original claim date in Apple transaction records.

For privacy questions or help removing local data, contact the developer through [MailTranslator Support](https://github.com/AllenYGY/MailTranslator/issues). Do not post message content, purchase receipts or other private information in public issues. Information you choose to provide through GitHub is also handled by GitHub under its policies.

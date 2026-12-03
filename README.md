# GlassDNS

🌐 A DNS management app for iPhone and iPad with native Liquid Glass UI

<div align="center"><img alt="GlassDNS banner" src="img/banner.webp" width="280" height="608"></div>

| Category  | Stack               |
| --------- | ------------------- |
| Platform  | iPhone / iPad       |
| Framework | SwiftUI             |
| Language  | Swift 5             |
| Design    | Native Liquid Glass |

## Install

### App Store

[Download on the App Store](https://apps.apple.com/app/id6761304344)

### Requirements

- Xcode 26+
- iOS 26.4+
- Apple Developer account (for device deployment)

### Build from Source

```bash
git clone https://github.com/tlyboy/GlassDNS.git
cd GlassDNS
open GlassDNS.xcodeproj
```

Select your target device or simulator in Xcode, then press `Cmd + R` to build and run.

## Usage

### Supported Providers

- **Cloudflare** — API Token authentication
- **Alibaba Cloud DNS** — AccessKey ID + Secret authentication

### Getting Started

1. Launch the app and tap **Add Provider**, or tap **Try Example** to explore with sample data
2. Select your DNS provider (Cloudflare or Alibaba Cloud)
3. Enter your API credentials
4. The app verifies your credentials, then loads your domains

### DNS Record Management

- View all DNS records for any domain
- Filter records by type (A, AAAA, CNAME, MX, TXT, NS, SRV)
- Search records by name or content
- Add, edit, and delete DNS records, with validation next to each field
- Pull to refresh for latest data

### Features

- **Multi-provider** — Manage multiple DNS providers in one app
- **iPad** — Three-column layout with sidebar, records, and details side by side
- **Secure storage** — API keys stored in iOS Keychain, never leaves your device
- **Bilingual** — English and Chinese (Simplified), switchable in settings
- **Appearance** — Light, dark or follow the system, with native Liquid Glass and a blue accent
- **Accessibility** — Dynamic Type and VoiceOver support

### Screenshots

<p>
  <img src="img/screenshots/01_domains.webp" width="200" height="433" alt="Domain list in GlassDNS" />
  <img src="img/screenshots/02_records.webp" width="200" height="433" alt="DNS records for a domain" />
  <img src="img/screenshots/03_providers.webp" width="200" height="433" alt="DNS provider settings" />
  <img src="img/screenshots/04_edit.webp" width="200" height="433" alt="Form for editing a DNS record" />
  <img src="img/screenshots/05_security.webp" width="200" height="433" alt="GlassDNS security settings" />
</p>

## License

[MIT](https://opensource.org/licenses/MIT) © tlyboy

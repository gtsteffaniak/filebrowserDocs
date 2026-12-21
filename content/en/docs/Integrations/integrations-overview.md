---
title: "Integrations Overview"
description: "Enable media and office document features"
icon: "extension"
date: "2025-10-08T14:59:30Z"
lastmod: "2026-12-21T14:36:00Z"
---

Extend FileBrowser with powerful integrations for media and documents.

## Available Integrations

### Media Integration
FFmpeg-based media processing for video thumbnails and subtitle extraction.

- {{< doclink path="integrations/media/about/" text="About" />}} - Overview and features
- {{< doclink path="integrations/media/configuration/" text="Configuration" />}} - Setup and options

### Office Integration
OnlyOffice Document Server integration for document preview and editing.

{{% alert context="info" %}}
OnlyOffice and Collabora Online are both supported office integrations. Collabora Online is available in **v2.2.0+**.
{{% /alert %}}

- {{< doclink path="integrations/office/about/" text="About" />}} - Overview and features
- {{< doclink path="integrations/office/configuration/" text="Configuration" />}} - Setup and options
- {{< doclink path="user-guides/office-integration/office-integration/" text="Guides" />}} - How-to guides
- {{< doclink path="integrations/office/troubleshooting/" text="Troubleshooting" />}} - Common issues

## Quick Start

Both integrations can be configured via `config.yaml`:

```yaml
integrations:
  # Media integration (uses FFmpeg from PATH or configured path)
  media:
    ffmpegPath: "/usr/local/bin"  # Optional if FFmpeg is in PATH

  # Office integration (OnlyOffice)
  office:
    url: "http://onlyoffice:80"
    secret: "your-secret"
```

## Next Steps

- {{< doclink path="integrations/media/" text="Media integration setup" />}}
- {{< doclink path="integrations/office/" text="Office integration setup" />}}
- {{< doclink path="user-guides/office-integration/office-integration/" text="Office guides" />}}

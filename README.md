# IndiCaaS Chrome Extension (Co-Pilot)

## Overview

The Chrome Extension automates form filling on legacy government portals (STPI, EPFO, DGFT) that don't provide APIs.

## Features

- **URL Detection**: Automatically activates on whitelisted government portals
- **WebSocket Communication**: Real-time sync with Cloud API
- **DOM Injection**: Injects validated data into portal forms
- **ShadowDOM UI**: Non-intrusive sidebar interface
- **File Upload**: Handles bulk XML uploads to portals
- **Receipt Capture**: Automatically downloads acknowledgment receipts

## Tech Stack

- **Framework**: React, TypeScript, Vite
- **Manifest**: Version 3
- **Communication**: WebSocket (socket.io-client)
- **Build**: Vite with Chrome Extension plugin
- **Testing**: Jest, Mock DOM

## Target Portals (Phase 1)

- **STPI**: stpi.in (SOFTEX filing)
- **EPFO**: epfindia.gov.in (Future)
- **DGFT**: dgft.gov.in (Future)

## Status

🚧 **In Development** - Phase 1 (SOFTEX Wedge)

## Related Repositories

- [indicaas-core-api](https://github.com/IndiCaaS/indicaas-core-api) - WebSocket Server
- [indicaas-web-dashboard](https://github.com/IndiCaaS/indicaas-web-dashboard) - Companion Dashboard
- [indicaas-contracts](https://github.com/IndiCaaS/indicaas-contracts) - Shared Type Definitions

## License

Proprietary - © 2025 IndiCaaS

# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** Supabase PostgreSQL, managed with Drizzle ORM. All core features (authentication, dashboard, clients, tasks, etc.) work with Replit's built-in PostgreSQL. Supabase can be configured later for form submissions sync and workspace data backup.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
- **Form System:** Multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.

## Recent Changes

### Supabase File-Based Config Fallback (November 28, 2025)

**Issue Fixed:** "Erro ao salvar configuração" when trying to save Supabase credentials in `/configuracoes`

**Root Cause:** The Supabase configuration endpoints (`POST /api/config/supabase` and `GET /api/config/supabase/credentials`) were trying to read/write to the local PostgreSQL database via Drizzle, but the DATABASE_URL was invalid, causing all save attempts to fail.

**Solution Implemented:** Added file-based storage fallback to `server/routes/config.ts`:
1. **POST `/api/config/supabase`** - Now tries database first, falls back to saving to `data/supabase-config.json` if database unavailable
2. **GET `/api/config/supabase/credentials`** - Now tries database first, falls back to reading from file if database unavailable

**Files Modified:**
- `server/routes/config.ts` - Added imports from `supabaseFileConfig` and fallback logic for both GET and POST endpoints

**How to Configure Supabase Now:**
1. Log in to the application
2. Navigate to `/configuracoes`
3. Enter your Supabase credentials (URL and Anon Key)
4. Click "Salvar Configuração" - credentials will be saved to file storage
5. Restart the server to apply the new configuration

**Storage Priority:**
1. Database (if DATABASE_URL is valid)
2. File (`data/supabase-config.json`)
3. Environment variables (REACT_APP_SUPABASE_URL, REACT_APP_SUPABASE_ANON_KEY)

### GitHub Import Setup (November 28, 2025)
Successfully imported and configured the project from GitHub to Replit:

**Completed Setup Steps:**
1. ✅ Dependencies - Installed all npm packages (989 packages)
2. ✅ JWT_SECRET - Configured as environment variable for authentication
3. ✅ Vite Configuration - Already properly configured with `allowedHosts: ['all']` for Replit proxy
4. ✅ Workflow Setup - Configured "Start Application" workflow running on port 5000
5. ✅ Application Running - Server successfully serving on port 5000 with Vite dev server
6. ✅ Deployment Configuration - Configured for VM deployment with build and run commands

**Current Status:**
- Application is running successfully on port 5000 (frontend + backend integrated server)
- Default login credentials: admin@example.com (check server logs for password on first run)
- Background job queues initialized (emails, analytics, notifications, data-processing)
- Core features accessible but require database for full functionality
- Optional services (Supabase, Redis, WhatsApp, etc.) can be configured via `/configuracoes`

**Environment Configuration:**
- `JWT_SECRET` - JWT authentication secret (✅ configured)
- `SESSION_SECRET` - Session authentication (✅ auto-configured by Replit)
- `DATABASE_URL` - PostgreSQL database (⚠️ **REQUIRED** - see setup below)

**IMPORTANT: Database Setup Required**
The application is running but requires a PostgreSQL database for full functionality. To set up:

1. **Create PostgreSQL Database:**
   - Click on "Database" in the left sidebar of Replit
   - Click "Create Database" to provision a PostgreSQL instance
   - The `DATABASE_URL` will be automatically set as an environment variable

2. **Run Database Migrations:**
   - Once the database is created, run: `npm run db:push`
   - This will create all 60+ database tables required by the application
   - The application will automatically detect the database and initialize

**Next Steps for Full Functionality:**
1. ⚠️ **REQUIRED:** Create PostgreSQL database via Replit Database tool
2. ⚠️ **REQUIRED:** Run `npm run db:push` to create database tables
3. Configure optional integrations via the settings page at `/configuracoes`
4. Update default admin credentials for security
5. Set up custom Supabase instance for form submissions (optional)
6. Configure Redis for improved caching performance (optional)
7. Set up WhatsApp Business via Evolution API (optional)

### WhatsApp Integration & Lead Sync Fixes (November 28, 2025)

**Critical Bug Fixes:**
1. **Phone Normalization** - Fixed the frontend `normalizePhoneForDatabase` function to properly add the 9th digit for 12-digit Brazilian phone numbers (55+DDD+8 digits → 55+DDD+9+8 digits), matching the backend logic
2. **Conversation History** - Backend routes now honor the frontend's `limit` parameter instead of hardcoding 100 messages. Default increased to 200 messages for more complete history

**Form Submission Sync:**
- Successfully synced 17 form submissions from Supabase
- 11 approved leads (green "Aprovado formulário" label)
- 2 rejected leads (red "Reprovado formulário" label)
- 3-tier label matching: exact status match → partial form_status → fallback "not_sent"

**Key Files Modified:**
- `src/features/whatsapp-platform/WhatsAppPlatformPage.tsx` - Phone normalization logic
- `server/formularios/routes.ts` - Message limit parameter support
- `server/routes/formularios-complete.ts` - Message limit parameter support
- `src/features/whatsapp-platform/lib/evolutionApi.ts` - Default limit increased to 200

### QZ Tray Printer Integration (November 28, 2025)

Implemented complete 1-click thermal label printing via QZ Tray integration:

**New Features:**
1. **QZ Tray Integration** - Direct connection to local thermal printers (Zebra, Elgin, etc.)
2. **Automatic Printer Detection** - Discovers available printers via QZ Tray WebSocket
3. **Multi-Printer Support** - Save multiple printer configurations, set default printer
4. **ZPL/EPL/ESC-POS Support** - Generates native printer commands for thermal printers
5. **Label Field Configuration** - Configurable fields (description, barcode, price, reference, etc.)
6. **Label Size Presets** - 19 pre-configured label sizes from 25x10mm to 100x50mm
7. **Dynamic DPI Support** - Supports 152, 203, 300, and 600 DPI printers with accurate mm→dots conversion using formula: `dpi / 25.4`

**Technical Implementation:**
- Database table: `printer_configs` - Stores printer settings per tenant with multi-tenant isolation
- Backend API: `/api/printer-config` - Full CRUD operations for printer configurations
- Frontend hook: `usePrinter` - Manages QZ Tray connection state, printer discovery, and printing
- QZ Tray library loaded via CDN in index.html

**Key Files:**
- `shared/db-schema.ts` - Added `printerConfigs` table definition
- `server/routes/printerConfig.ts` - Backend API routes for printer CRUD
- `src/hooks/usePrinter.ts` - React hook for printer management
- `src/features/produto/types/printer.types.ts` - TypeScript type definitions
- `src/features/produto/components/Printer/PrinterConfig.tsx` - Printer configuration UI
- `src/features/produto/components/Printer/PrintLabelDialog.tsx` - Print dialog with QZ Tray

**How to Use (QZ Tray - Optional):**
1. Install QZ Tray on the local computer (https://qz.io/)
2. Navigate to Products > Printer Configuration
3. Click "Connect to QZ Tray" to detect available printers
4. Select a printer and configure label settings
5. Save the configuration (first saved becomes default)
6. In product list, click print icon to open print dialog
7. Click "Imprimir" to send label directly to thermal printer

### Universal Label Printing System (November 28, 2025)

Implemented a 100% browser-based universal label printing system that works WITHOUT any external software installation:

**Key Features:**
1. **Universal Browser Printing** - Works with any printer (thermal, inkjet, laser) via browser print dialog
2. **Server-Side Rendering** - PDFs generated with PDFKit + bwip-js for accurate barcode/QR code rendering
3. **No Software Required** - No QZ Tray, browser extensions, or desktop apps needed
4. **One-Click Printing** - PDF opens inline in new tab with automatic print dialog trigger

**Technical Implementation:**
- **Backend (PDFKit + bwip-js):**
  - `generateBarcodeBuffer()` - Server-side barcode generation (Code128, EAN-13, etc.)
  - `generateQRCodeBuffer()` - Server-side QR code generation
  - `/generate-pdf` route generates complete labels with text, images, barcodes, QR codes
  - Content-Disposition: inline for direct printing in browser
  
- **Frontend (ExportPanel.tsx):**
  - "Imprimir Etiqueta" button opens PDF in new window and triggers window.print()
  - "Baixar PDF" for download
  - "Gerar ZPL (Zebra)" for Zebra thermal printers (optional)
  - Displays recommended print settings (paper size, scale, margins, orientation)

**API Endpoints:**
- `POST /api/label-designer/generate-pdf` - Generate PDF with server-side barcode/QR rendering
- `POST /api/label-designer/generate-barcode` - Generate barcode PNG
- `POST /api/label-designer/generate-qrcode` - Generate QR code PNG
- `POST /api/label-designer/generate-barcode-base64` - Get barcode as base64
- `POST /api/label-designer/generate-qrcode-base64` - Get QR code as base64

**Key Files:**
- `server/routes/labelDesigner.ts` - Backend routes with bwip-js integration
- `src/components/label-designer/ExportPanel.tsx` - Print/export UI

**How to Use (Universal Printing):**
1. Navigate to Label Designer (`/label-designer`)
2. Design your label with text, images, barcodes, QR codes
3. Click "Imprimir Etiqueta" button
4. PDF opens in new tab with print dialog
5. Select your printer and configure settings
6. Print directly from browser - works with any printer!

**Recommended Print Settings:**
- Paper size: Same as label dimensions (e.g., 60mm x 40mm)
- Scale: 100%
- Margins: None
- Orientation: Match label orientation
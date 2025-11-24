# UP Vendas Clone - Replit Project

### Overview
This project is a comprehensive clone of UP Vendas, a fintech platform designed for direct sales management. Its core functionality revolves around automated payment splitting and multi-level commission distribution for resellers. The platform aims to provide a robust solution for businesses managing a sales force, offering features like financial management, branding customization, and order tracking. It supports a multi-tenant architecture with hierarchical levels for platform administration, company management, reseller operations, and end-customer interactions.

### User Preferences
I prefer clear and concise explanations. When making changes, please outline the proposed modifications and their impact before proceeding. I value iterative development and detailed explanations for complex features. Do not make changes to files related to `changelogs`, `update logs`, or `date-wise entries`.

### System Architecture
The system is built on a modern web stack:
- **Frontend**: React, TypeScript, and Vite. UI components are styled using `shadcn-ui` and Tailwind CSS. Data fetching is managed with React Query. The frontend runs on port 5000.
- **Backend**: Supabase, leveraging PostgreSQL for the database and Edge Functions for serverless logic.
- **Multi-tenancy**: Designed with four hierarchical levels: Platform (Admin Master), Company/Brand, Reseller/Consultant, and End Customer, enabling segregated data and customizable experiences.
- **UI/UX**: Features dynamic branding capabilities, allowing companies to customize `accent_color`, `color_palette`, and upload logos. Colors are automatically extracted from logos and applied via CSS variables. The platform also includes comprehensive admin and reseller dashboards with features like product management, sales tracking, and financial oversight.
- **Key Features**:
    - Automated multi-level commission calculation and distribution.
    - Dynamic commission tiers based on sales volume, configurable via an administrative interface.
    - Payment links for resellers.
    - Financial management and withdrawal processing.
    - Multi-tenant branding and customization, including automatic color extraction from company logos.
    - Order tracking and management with real-time stock updates.
    - Sales/POS system for resellers with various payment methods (PIX, Card, Cash).
    - Store builder interface for resellers to customize their product catalog via drag-and-drop.
    - Enhanced store page with product filters and category organization.

### External Dependencies
- **Supabase**: Used for the PostgreSQL database, authentication, and Edge Functions. Requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- **Stripe**: Integrated for payment processing and automated payment splitting. Requires `VITE_STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, and `STRIPE_WEBHOOK_SECRET`.
- **shadcn-ui**: A component library used in conjunction with Tailwind CSS for UI development.
- **React Query**: Utilized for data fetching, caching, and state management in the frontend.
- **Vite**: The build tool and development server for the React application.
- **npm/Bun**: Package managers for project dependencies.
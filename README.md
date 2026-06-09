# APEXToGo

APEXToGo is an Oracle APEX mobile sample application that models a food delivery experience. Users can onboard, sign in with a sample username-only login, browse restaurants and categories, add menu items to a cart, place an order, review current and past orders, manage account settings, and subscribe to push notifications.

The project is exported as an APEXlang/APEX source tree rather than as a single SQL file. The root `application.apx` file defines the application and references the pages, shared components, static assets, workspace components, and supporting object scripts in this repository.

## Tech Stack

- Oracle APEX `26.1.0` application source
- APEXlang metadata format `26.1.0+3102`
- Oracle Database tables, constraints, triggers, automation, and PL/SQL package logic
- Oracle APEX Universal Theme with a mobile-first top navigation layout
- APEX Collections for session-based shopping cart state
- APEX PWA features, including install prompts, shortcuts, screenshots, and push notification integration
- Custom JavaScript and CSS served from APEX application static files

## Functionality

- **Onboarding and sign in**: public welcome, discovery, get-started, and login pages. The custom `Username Only` authentication scheme accepts any username and no password, which keeps the sample easy to run.
- **Restaurant discovery**: the home page shows categories, promotional sections, delivery-free restaurants, favorites, popular restaurants, and offers. A global search dialog filters restaurants from the global page.
- **Restaurant and menu browsing**: restaurant detail pages show restaurant information and menu items. Item details open in a modal dialog where users can set quantity, utensils, and notes.
- **Cart and checkout**: the cart is stored in the APEX collection named `ITEMS`. Users can update quantities through AJAX, clear the cart, and check out into persisted order tables.
- **Orders**: users can view in-progress and past orders, drill into order details, and share order/application links with native share actions.
- **Account and settings**: account, manage-account, address, notifications, FAQ, and support pages are provided as mobile dialog flows.
- **PWA and mobile capabilities**: the app is installable, includes app icons/screenshots/shortcuts, supports push notification subscription management, uses Web Share actions, and includes a geolocation-backed address page.

## Data Model

The supporting object installer creates the following schema objects:

- `SAMPLE_RESTAURANT_CATEGORIES`
- `SAMPLE_RESTAURANT`
- `SAMPLE_RESTAURANT_ITEMS`
- `SAMPLE_RESTAURANT_ORDERS`
- `SAMPLE_RESTAURANT_ORDER_ITEMS`
- `SAMPLE_RESTAURANT_MANAGE_ORDERS` PL/SQL package
- Audit triggers for restaurant and restaurant item rows

The install data script seeds the sample catalog with:

- 10 restaurant categories
- 11 restaurants
- 24 menu items
- 5 sample orders
- 8 sample order line items

`SAMPLE_RESTAURANT_MANAGE_ORDERS` owns the cart and order flow. It can add, remove, and inspect cart items, clear the cart, calculate cart quantity, and create persisted orders from the session collection.

An APEX automation named `Session orders cleanup` runs daily at midnight and removes orders tied to APEX session ids.

## Project Structure

```text
.
|-- .apex/                         APEXlang metadata
|-- application.apx                Main application definition
|-- deployments/default.json       Deployment metadata, including app id 29220
|-- pages/                         Page definitions
|-- shared-components/             Lists, auth, theme, automations, static files
|-- supporting-objects/            Install/deinstall metadata and SQL scripts
|-- workspace-components/          Workspace app group and push credential metadata
|-- apex-to-go/                    Placeholder repository metadata and license
```

## Key Pages

| Page | Name | Purpose |
| ---: | --- | --- |
| 0 | Global Page | Global search region and shared UI behavior |
| 1-3 | Welcome, Discover, Get Started | Public onboarding flow |
| 4 | Home | Main restaurant discovery page |
| 5 | Restaurant | Restaurant profile and menu items |
| 6 | All Restaurants | Full restaurant listing |
| 7 | Item Details | Modal item editor for cart add/update/remove |
| 8 | Cart | Cart review, quantity updates, clear cart, checkout |
| 9 | Orders | In-progress and past order lists |
| 10 | Order Details | Order summary, item lines, totals, sharing |
| 11-14 | Manage Account, My Address, FAQ, Support | Account and help dialogs |
| 9999 | Sign In | Username-only sample login |
| 20000 | Account | Account/settings entry point |
| 20010 | Notifications | Push notification subscription settings |

## Supporting Objects

The supporting object installer runs these scripts in sequence:

1. `supporting-objects/install-scripts/install-restaurant-tables.sql`
2. `supporting-objects/install-scripts/install-manage-orders-package.sql`
3. `supporting-objects/install-scripts/install-data.sql`

The deinstall script drops the sample tables and `SAMPLE_RESTAURANT_MANAGE_ORDERS` package.

## Static Assets

The app includes application static files for:

- Restaurant, menu item, category, splash, order, icon, shortcut, and PWA screenshot imagery
- `shared-components/static-files/js/apextogo.js`
- `shared-components/static-files/css/apextogo.css`

The JavaScript registers APEX actions for opening the global search dialog and updating cart quantities through the `edit_cart` AJAX process. The CSS tunes the Universal Theme navigation, cart badge, full-screen inline dialogs, footer spacing, and view transitions.

## Import Notes

Import the project using your APEX/APEXlang source import workflow with `application.apx` as the application entry point. Include supporting objects during import so the sample tables, PL/SQL package, seed data, and cleanup automation are created.

The default deployment metadata references application id `29220`. Change `deployments/default.json` if your target environment requires a different application id.

Push notifications require valid PWA push notification credentials in the target APEX environment. The export includes workspace credential metadata for `App 9500 Push Notifications Credentials`, but the runtime credentials may need to be reconfigured after import.

## License

See `apex-to-go/LICENSE`.

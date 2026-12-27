# C4 Level 3 — Frontend Component Diagrams (PA5 Final)

**Project:** Chạm Tech — Single-Vendor Electronics E-Commerce Website  
**Team:** Group 03 (Lẩu Gà Lá É)  
**Course:** CS300 / CSC13002 — Introduction to Software Engineering (PA5-2026)  
**Architecture Model:** C4 Model, Level 3 (Component Diagram — `Frontend-SWE` Container)  
**Codebase Baseline:** `Backend-SWE` `main` (`c2473bc`), `Frontend-SWE` `main` (`85f9aae`), `AI-SWE` `main` (`703cb9f`)  
**Last Updated:** December 27, 2026  
**Performed by:** Nguyễn Công Kiên | **Reviewed by:** Phan Thị Thanh Huyền | **Edited by:** Nguyễn Công Kiên

---

These views expand the React/Vite frontend container. They cover selected areas: catalog and product details, email login and shipping addresses, and admin. Cart, checkout, payment return, orders, comparison, signup, password reset, Google sign-in and the other account pages are not shown.

## 1. Storefront catalog and product details

Performed by: Nguyễn Công Kiên | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Công Kiên

```mermaid
flowchart TB
    visitor(["Guest or Customer<br/>[Person]"])
    subgraph frontend["Frontend [Container: React SPA]"]
        app["App.jsx<br/>Public route table"]
        layout["CustomerLayout<br/>Storefront shell and route outlet"]
        header["Header<br/>Shared storefront navigation"]
        listing["ProductListingPage → CategoryPage<br/>Catalog filters, sort, and pagination<br/>(filterParams.js keeps filters in the URL)"]
        grid["CategoryProductGrid → ProductCard<br/>Reusable catalog cards"]
        detail["ProductPage → ProductDetailPage<br/>Product details for the route id"]
        hero["ProductHero<br/>Main product information"]
        specs["ProductSpecifications<br/>Technical specifications"]
        sections["Breadcrumb · ProductDescription · ShareProduct<br/>SimilarProducts"]
        reviews["ProductReviews<br/>Star/photo/comment filters, sort,<br/>ImageLightbox, AI review summary"]
        categoryHook["useCategoryProducts<br/>useCategory.js"]
        filterHooks["useCategories · useCatalogFilters<br/>Filter options"]
        detailHook["useProductDetail<br/>useProductDetail.js"]
        categoryApi["categoryApi.js<br/>Catalog requests and response mapping"]
        productsApi["api/products.js<br/>listProducts"]
        detailApi["productDetailApi.js<br/>Detail requests and view model mapping"]
        client["client.js<br/>Shared fetch transport"]

        app -->|Nests public routes under| layout
        layout -->|Renders| header
        layout -->|"/products"| listing
        layout -->|"/products/:id"| detail
        listing -->|Passes items| grid
        listing -->|Passes filter, sort, and page state| categoryHook
        listing -->|Reads filter options via| filterHooks
        detail -->|Renders| hero
        hero -->|Renders| specs
        detail -->|Renders| sections
        detail -->|Renders| reviews
        reviews -->|Loads filtered review pages via| detailApi
        detail -->|Passes route id| detailHook
        categoryHook -->|Loads results| categoryApi
        categoryApi -->|Calls| productsApi
        productsApi -->|Public GET| client
        filterHooks -->|Loads options from API| client
        detailHook -->|Loads detail and related data| detailApi
        detailApi -->|Public GET| client
    end
    backend["Backend API [Container]<br/>Serves category, product and review data"]
    ai["AI Service [Container]<br/>Cached review summary"]
    visitor -->|Opens storefront routes| app
    client -->|"HTTP/JSON catalog, filter and product requests"| backend
    reviews -->|"GET /api/v1/products/{id}/review-summary (VITE_AI_URL)"| ai
```

The listing and detail hooks manage loading and errors and retrieve data through the shared HTTP client. Catalog requests send pagination, price bounds, and supported price sorts. Filter options are loaded from the API, and the selected filters are written to the URL query so they survive a refresh. `ProductReviews` loads review pages with star, photo and comment filters and sort order, opens review photos in `ImageLightbox`, and requests the cached review summary directly from the AI Service.

## 2. Email login and shipping addresses

Performed by: Nguyễn Công Kiên | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Công Kiên

```mermaid
flowchart TB
    customer(["Customer<br/>[Person]"])
    subgraph frontend["Frontend [Container: React SPA]"]
        app["App.jsx<br/>Route table"]
        guest["AuthLayout · GuestRoute<br/>Guest-only route and shared shell"]
        protected["CustomerLayout<br/>ProtectedRoute · AccountLayout"]
        login["LoginPage → AuthScreen → AuthForm<br/>Renders the sign-in form"]
        address["AddressesPage → AddressBookScreen<br/>Displays and edits shipping addresses"]
        ui["Button · FormField<br/>Shared form controls"]
        authForm["useAuthForm<br/>Validates and submits login"]
        addresses["useAddresses<br/>TanStack Query reads and mutations"]
        auth["useAuth · AuthProvider<br/>Auth context and cached profile"]
        authApi["auth.js · profile.js<br/>Login and current profile requests"]
        addressApi["addresses.js<br/>Shipping address requests"]
        client["client.js<br/>Fetch, bearer auth, and session refresh"]
        tokens["tokenStore.js<br/>Access and refresh token storage"]

        app -->|Nests login route| guest
        app -->|Nests account route| protected
        guest -->|"/login"| login
        protected -->|"/profile/addresses"| address
        login -->|Renders| ui
        login -->|Submits via| authForm
        address -->|Loads and updates addresses via| addresses
        authForm -->|Calls login| auth
        guest -->|Checks session| auth
        protected -->|Checks session| auth
        addresses -->|Reads user and session| auth
        auth -->|Signs in and loads profile| authApi
        addresses -->|Lists, creates, updates, and deletes| addressApi
        authApi -->|Sends requests via| client
        addressApi -->|Sends requests via| client
        client -->|Reads and updates session tokens| tokens
    end
    backend["Backend API [Container]<br/>Handles sessions, profiles, and addresses"]
    customer -->|Signs in and manages addresses| app
    client -->|"HTTP/JSON /api/auth/* and /api/me/*"| backend
```

The auth provider manages sign-in and session state for the route guards. The shared client attaches the access token to protected requests and can refresh the session after a 401. The address hook uses TanStack Query to load the address book and refreshes it after changes.

## 3. Admin workspace

Performed by: Nguyễn Công Kiên | Reviewed by: Phan Thị Thanh Huyền | Edited by: Nguyễn Công Kiên

```mermaid
flowchart TB
    user(["Store administrator or developer<br/>[Person]"])
    subgraph frontend["Frontend [Container: React SPA]"]
        app["App.jsx<br/>Selects the admin target and lazy-loads it"]
        live["LiveAdminWorkspace<br/>features/admin/live"]
        workspace["AdminWorkspace<br/>Mock admin shell and nested routes"]
        boundary["AdminBoundary<br/>Unavailable screen"]
        products["ProductsScreen<br/>List, filters, and stock entry point"]
        editor["ProductEditor<br/>Create and edit product drafts"]
        ui["Button · Dialog · FormField<br/>Shared controls"]
        context["useAdmin<br/>adminContext.js"]
        provider["AdminProvider<br/>Seeded in-memory state"]
        model["catalogModel.js<br/>Catalog seed and validation"]

        app -->|"DEV and no VITE_API_URL"| workspace
        app -->|"Otherwise, VITE_API_URL set or VITE_ENABLE_MOCK=false"| live
        app -->|"Neither condition"| boundary
        workspace -->|Wraps routes with| provider
        workspace -->|"/admin/products"| products
        workspace -->|Routes new and edit pages| editor
        products -->|Renders| ui
        editor -->|Renders| ui
        products -->|Reads and changes catalog| context
        editor -->|Reads and saves drafts to catalog| context
        context -->|Consumes state from| provider
        editor -->|Validates products| model
        provider -->|Creates seed catalog| model
    end
    backend["Backend API [Container]<br/>Serves admin data"]
    user -->|"Opens /admin/*"| app
    live -.->|"Admin API requests"| backend
```

`App.jsx` picks the admin target in this order. In development without `VITE_API_URL`, it loads the mock workspace, which reads and edits a seeded catalog in browser memory through `AdminProvider` and validates changes with `catalogModel.js`. Otherwise, if `VITE_API_URL` is set or `VITE_ENABLE_MOCK` is `false`, it loads the live workspace. If neither applies, it renders `AdminBoundary`. The internal components of the live workspace are not yet shown.

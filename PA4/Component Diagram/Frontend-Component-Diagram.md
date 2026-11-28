# Chạm Tech — C4 Level 3 Frontend Component Diagrams
Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

These views expand the React/Vite frontend container. The catalog view reflects the search-and-browse branch. The account and admin views reflect the admin branch.

## 1. Storefront catalog and product details
Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

```mermaid
flowchart TB
    visitor(["Guest or Customer<br/>[Person]"])
    subgraph frontend["Frontend [Container: React SPA]"]
        app["App.jsx<br/>Public route table"]
        layout["CustomerLayout<br/>Storefront shell and route outlet"]
        header["Header<br/>Shared storefront navigation"]
        listing["ProductListingPage → CategoryPage<br/>Catalog filters, sort, and pagination"]
        grid["CategoryProductGrid → ProductCard<br/>Reusable catalog cards"]
        detail["ProductPage → ProductDetailPage<br/>Product details for the route id"]
        sections["ProductHero · ProductSpecifications<br/>ProductReviews"]
        categoryHook["useCategoryProducts<br/>useCategory.js"]
        detailHook["useProductDetail<br/>useProductDetail.js"]
        categoryApi["categoryApi.js<br/>Catalog requests and response mapping"]
        detailApi["productDetailApi.js<br/>Detail requests and view model mapping"]
        client["client.js<br/>Shared fetch transport"]

        app -->|Nests public routes under| layout
        layout -->|Renders| header
        layout -->|"/products"| listing
        layout -->|"/products/:id"| detail
        listing -->|Passes items| grid
        listing -->|Passes filter, sort, and page state| categoryHook
        detail -->|Passes product data| sections
        detail -->|Passes route id| detailHook
        categoryHook -->|Loads results| categoryApi
        detailHook -->|Loads detail and related data| detailApi
        categoryApi -->|Public GET| client
        detailApi -->|Public GET| client
    end
    backend["Backend API [Container]<br/>Serves product and review data"]
    visitor -->|Opens storefront routes| app
    client -->|"HTTP/JSON GET /api/products and product subroutes"| backend
```

The listing and detail hooks manage loading and errors and retrieve data through the shared HTTP client. Catalog requests send pagination, price bounds, and supported price sorts. Filter options use mock data, and product details can use fixtures when mock mode is enabled.

## 2. Email login and shipping addresses
Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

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

## 3. Admin product management preview
Performed by: Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Nguyễn Công Kiên

```mermaid
flowchart TB
    user(["Development preview user<br/>[Person]"])
    subgraph frontend["Frontend [Container: React SPA]"]
        app["App.jsx<br/>Admin route entry"]
        workspace["AdminWorkspace<br/>Admin shell and nested routes"]
        boundary["AdminBoundary<br/>Unavailable screen"]
        products["ProductsScreen<br/>List, filters, and stock entry point"]
        editor["ProductEditor<br/>Create and edit product drafts"]
        ui["Button · Dialog · FormField<br/>Shared controls"]
        context["useAdmin<br/>adminContext.js"]
        provider["AdminProvider<br/>Seeded in-memory state"]
        model["catalogModel.js<br/>Catalog seed and validation"]

        app -->|"/admin/* in development"| workspace
        app -->|"/admin/* outside development"| boundary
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
    user -->|Opens admin preview| app
```

The development preview reads and edits a seeded catalog in browser memory through `AdminProvider`. The editor validates changes with `catalogModel.js`. Outside development, the route renders `AdminBoundary`.

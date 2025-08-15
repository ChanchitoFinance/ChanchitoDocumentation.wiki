Copy the below code block and paste it in the [Swagger Editor](https://editor.swagger.io/) to see the Data Contract in a rich view.

```yaml
openapi: 3.0.3
info:
  title: Chanchito API
  version: "1.0.0"
  description: >
    Mobile-first personal finance MVP for quick expense logging and price tracking.
    Notes on numeric precision:
    - Monetary and quantity values are modeled as strings to avoid float drift.
    - Scales: quantity up to 3 decimals, money up to 4 decimals.

servers:
  - url: https://api.chanchito.example.com/v1

security:
  - BearerAuth: []

tags:
  - name: Auth
  - name: Users
  - name: Categories
  - name: Products
  - name: Product Prices
  - name: Expenses
  - name: Feedback

paths:

  /auth/register:
    post:
      tags: [Auth]
      summary: Register a new user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/RegisterRequest"
      responses:
        "201":
          description: Registered
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/AuthResponse"
        "409": { $ref: "#/components/responses/Conflict" }
        "422": { $ref: "#/components/responses/UnprocessableEntity" }

  /auth/login:
    post:
      tags: [Auth]
      summary: Login with email and password
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/LoginRequest"
      responses:
        "200":
          description: Authenticated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/AuthResponse"
        "401": { $ref: "#/components/responses/Unauthorized" }

  /me:
    get:
      tags: [Users]
      summary: Get current user profile
      responses:
        "200":
          description: Current user
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        "401": { $ref: "#/components/responses/Unauthorized" }

  /categories:
    get:
      tags: [Categories]
      summary: List categories (global or user-owned)
      parameters:
        - $ref: "#/components/parameters/OwnerType"
        - $ref: "#/components/parameters/OwnerId"
        - $ref: "#/components/parameters/Page"
        - $ref: "#/components/parameters/PageSize"
      responses:
        "200":
          description: Paged categories
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PagedCategory"
    post:
      tags: [Categories]
      summary: Create category
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateCategoryRequest"
      responses:
        "201":
          description: Created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Category"
        "409": { $ref: "#/components/responses/Conflict" }
        "422": { $ref: "#/components/responses/UnprocessableEntity" }

  /categories/{id}:
    get:
      tags: [Categories]
      summary: Get category by id
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "200":
          description: Category
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Category"
        "404": { $ref: "#/components/responses/NotFound" }
    patch:
      tags: [Categories]
      summary: Update category (partial)
      parameters:
        - $ref: "#/components/parameters/Id"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/UpdateCategoryRequest"
      responses:
        "200":
          description: Updated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Category"
        "404": { $ref: "#/components/responses/NotFound" }
    delete:
      tags: [Categories]
      summary: Delete category
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "204":
          description: Deleted
        "404": { $ref: "#/components/responses/NotFound" }

  /products:
    get:
      tags: [Products]
      summary: List products with filters
      parameters:
        - $ref: "#/components/parameters/OwnerType"
        - $ref: "#/components/parameters/OwnerId"
        - name: categoryId
          in: query
          schema: { type: string, format: uuid }
        - name: q
          in: query
          description: Case-insensitive name search
          schema: { type: string }
        - $ref: "#/components/parameters/Page"
        - $ref: "#/components/parameters/PageSize"
      responses:
        "200":
          description: Paged products
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PagedProduct"
    post:
      tags: [Products]
      summary: Create product
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateProductRequest"
      responses:
        "201":
          description: Created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Product"
        "409": { $ref: "#/components/responses/Conflict" }
        "422": { $ref: "#/components/responses/UnprocessableEntity" }

  /products/{id}:
    get:
      tags: [Products]
      summary: Get product
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "200":
          description: Product
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Product"
        "404": { $ref: "#/components/responses/NotFound" }
    patch:
      tags: [Products]
      summary: Update product
      parameters:
        - $ref: "#/components/parameters/Id"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/UpdateProductRequest"
      responses:
        "200":
          description: Updated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Product"
        "404": { $ref: "#/components/responses/NotFound" }
    delete:
      tags: [Products]
      summary: Delete product
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "204":
          description: Deleted
        "404": { $ref: "#/components/responses/NotFound" }

  /product-prices:
    get:
      tags: [Product Prices]
      summary: List product prices
      parameters:
        - name: productId
          in: query
          required: true
          schema: { type: string, format: uuid }
        - name: activeOnly
          in: query
          schema: { type: boolean, default: true }
        - name: location
          in: query
          schema: { type: string }
        - name: source
          in: query
          schema: { type: string }
        - $ref: "#/components/parameters/Page"
        - $ref: "#/components/parameters/PageSize"
      responses:
        "200":
          description: Paged product prices
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PagedProductPrice"
    post:
      tags: [Product Prices]
      summary: Create product price entry
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateProductPriceRequest"
      responses:
        "201":
          description: Created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductPrice"
        "422": { $ref: "#/components/responses/UnprocessableEntity" }

  /product-prices/{id}:
    get:
      tags: [Product Prices]
      summary: Get product price
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "200":
          description: Product price
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductPrice"
        "404": { $ref: "#/components/responses/NotFound" }
    patch:
      tags: [Product Prices]
      summary: Update product price (e.g., activate/deactivate or correct fields)
      parameters:
        - $ref: "#/components/parameters/Id"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/UpdateProductPriceRequest"
      responses:
        "200":
          description: Updated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductPrice"
        "404": { $ref: "#/components/responses/NotFound" }

  /expenses:
    get:
      tags: [Expenses]
      summary: List expenses with filters
      parameters:
        - name: dateFrom
          in: query
          description: Inclusive ISO date or date-time
          schema: { type: string, format: date-time }
        - name: dateTo
          in: query
          description: Inclusive ISO date or date-time
          schema: { type: string, format: date-time }
        - name: categoryId
          in: query
          schema: { type: string, format: uuid }
        - name: productId
          in: query
          schema: { type: string, format: uuid }
        - name: currency
          in: query
          schema: { $ref: "#/components/schemas/CurrencyCode" }
        - $ref: "#/components/parameters/Page"
        - $ref: "#/components/parameters/PageSize"
      responses:
        "200":
          description: Paged expenses
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PagedExpense"
    post:
      tags: [Expenses]
      summary: Create expense with line items
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateExpenseRequest"
      responses:
        "201":
          description: Created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Expense"
        "422": { $ref: "#/components/responses/UnprocessableEntity" }

  /expenses/{id}:
    get:
      tags: [Expenses]
      summary: Get expense by id
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "200":
          description: Expense
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Expense"
        "404": { $ref: "#/components/responses/NotFound" }
    delete:
      tags: [Expenses]
      summary: Delete expense
      parameters:
        - $ref: "#/components/parameters/Id"
      responses:
        "204":
          description: Deleted
        "404": { $ref: "#/components/responses/NotFound" }

  /feedback:
    post:
      tags: [Feedback]
      summary: Submit feedback
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateFeedbackRequest"
      responses:
        "201":
          description: Created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Feedback"

components:

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    Id:
      name: id
      in: path
      required: true
      schema: { type: string, format: uuid }
    Page:
      name: page
      in: query
      schema: { type: integer, minimum: 1, default: 1 }
    PageSize:
      name: pageSize
      in: query
      schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
    OwnerType:
      name: ownerType
      in: query
      description: system (global) or user
      schema:
        type: string
        enum: [system, user]
    OwnerId:
      name: ownerId
      in: query
      description: Required when ownerType=user (UUID of owner user)
      schema:
        type: string
        format: uuid

  responses:
    Unauthorized:
      description: Unauthorized
      content:
        application/json: { schema: { $ref: "#/components/schemas/Error" } }
    NotFound:
      description: Not found
      content:
        application/json: { schema: { $ref: "#/components/schemas/Error" } }
    Conflict:
      description: Conflict
      content:
        application/json: { schema: { $ref: "#/components/schemas/Error" } }
    UnprocessableEntity:
      description: Validation error
      content:
        application/json: { schema: { $ref: "#/components/schemas/ValidationError" } }

  schemas:

    # --- Common types ---
    CurrencyCode:
      type: string
      description: ISO 4217 currency code (e.g., USD, BOB, EUR)
      minLength: 3
      maxLength: 3
      example: BOB

    Money4:
      type: string
      description: Decimal string with up to 4 fractional digits (e.g., 123.4567)
      pattern: "^-?\\d{1,13}(\\.\\d{1,4})?$"
      example: "19.9900"

    Quantity3:
      type: string
      description: Decimal string with up to 3 fractional digits
      pattern: "^-?\\d{1,13}(\\.\\d{1,3})?$"
      example: "1.250"

    PagedMeta:
      type: object
      properties:
        page: { type: integer, minimum: 1 }
        pageSize: { type: integer, minimum: 1 }
        totalItems: { type: integer, minimum: 0 }
        totalPages: { type: integer, minimum: 0 }
      required: [page, pageSize, totalItems, totalPages]

    Error:
      type: object
      properties:
        code: { type: string }
        message: { type: string }
      required: [code, message]

    ValidationError:
      allOf:
        - $ref: "#/components/schemas/Error"
        - type: object
          properties:
            errors:
              type: array
              items:
                type: object
                properties:
                  field: { type: string }
                  message: { type: string }

    # --- Auth & User ---
    RegisterRequest:
      type: object
      properties:
        fullName: { type: string }
        email:
          type: string
          format: email
        password: { type: string, format: password, minLength: 8 }
      required: [fullName, email, password]

    LoginRequest:
      type: object
      properties:
        email: { type: string, format: email }
        password: { type: string, format: password }
      required: [email, password]

    AuthResponse:
      type: object
      properties:
        token: { type: string, description: "JWT" }
        user:
          $ref: "#/components/schemas/User"
      required: [token, user]

    User:
      type: object
      properties:
        id: { type: string, format: uuid }
        fullName: { type: string }
        email: { type: string, format: email }
        createdAt: { type: string, format: date-time }
      required: [id, fullName, email, createdAt]

    # --- Categories ---
    Category:
      type: object
      properties:
        id: { type: string, format: uuid }
        name: { type: string }
        parentId:
          type: string
          format: uuid
          nullable: true
          description: When present, this is a subcategory
        ownerType:
          type: string
          enum: [system, user]
        ownerId:
          type: string
          format: uuid
          nullable: true
          description: Required when ownerType=user
        createdAt: { type: string, format: date-time }
      required: [id, name, ownerType, createdAt]

    CreateCategoryRequest:
      type: object
      properties:
        name: { type: string }
        parentId: { type: string, format: uuid, nullable: true }
        ownerType: { type: string, enum: [system, user], default: user }
        ownerId: { type: string, format: uuid, nullable: true }
      required: [name, ownerType]

    UpdateCategoryRequest:
      type: object
      properties:
        name: { type: string }
        parentId: { type: string, format: uuid, nullable: true }

    PagedCategory:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/Category" }
        meta: { $ref: "#/components/schemas/PagedMeta" }
      required: [data, meta]

    # --- Products ---
    Product:
      type: object
      properties:
        id: { type: string, format: uuid }
        name: { type: string }
        categoryId: { type: string, format: uuid }
        ownerType: { type: string, enum: [system, user] }
        ownerId: { type: string, format: uuid, nullable: true }
        unit:
          type: string
          description: Human-readable unit (e.g., "kg", "unit", "L")
        notes:
          type: string
          nullable: true
        createdAt: { type: string, format: date-time }
      required: [id, name, categoryId, ownerType, createdAt]

    CreateProductRequest:
      type: object
      properties:
        name: { type: string }
        categoryId: { type: string, format: uuid }
        ownerType: { type: string, enum: [system, user], default: user }
        ownerId: { type: string, format: uuid, nullable: true }
        unit: { type: string }
        notes: { type: string, nullable: true }
      required: [name, categoryId, ownerType, unit]

    UpdateProductRequest:
      type: object
      properties:
        name: { type: string }
        categoryId: { type: string, format: uuid }
        unit: { type: string }
        notes: { type: string, nullable: true }

    PagedProduct:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/Product" }
        meta: { $ref: "#/components/schemas/PagedMeta" }
      required: [data, meta]

    # --- Product Prices ---
    ProductPrice:
      type: object
      properties:
        id: { type: string, format: uuid }
        productId: { type: string, format: uuid }
        price: { $ref: "#/components/schemas/Money4" }
        currency: { $ref: "#/components/schemas/CurrencyCode" }
        location:
          type: string
          description: Free-text or standardized place name
        source:
          type: string
          description: Store/site/source name
        collectedAt: { type: string, format: date-time }
        isActive: { type: boolean, default: true }
        createdAt: { type: string, format: date-time }
      required:
        - id
        - productId
        - price
        - currency
        - collectedAt
        - isActive
        - createdAt

    CreateProductPriceRequest:
      type: object
      properties:
        productId: { type: string, format: uuid }
        price: { $ref: "#/components/schemas/Money4" }
        currency: { $ref: "#/components/schemas/CurrencyCode" }
        location: { type: string }
        source: { type: string }
        collectedAt: { type: string, format: date-time }
        isActive: { type: boolean, default: true }
      required: [productId, price, currency, collectedAt]

    UpdateProductPriceRequest:
      type: object
      properties:
        price: { $ref: "#/components/schemas/Money4" }
        currency: { $ref: "#/components/schemas/CurrencyCode" }
        location: { type: string }
        source: { type: string }
        collectedAt: { type: string, format: date-time }
        isActive: { type: boolean }

    PagedProductPrice:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/ProductPrice" }
        meta: { $ref: "#/components/schemas/PagedMeta" }
      required: [data, meta]

    # --- Expenses (aggregate with items) ---
    Expense:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId: { type: string, format: uuid }
        transactionDate: { type: string, format: date-time }
        currency: { $ref: "#/components/schemas/CurrencyCode" }
        notes: { type: string, nullable: true }
        items:
          type: array
          items: { $ref: "#/components/schemas/ExpenseItem" }
        total:
          $ref: "#/components/schemas/Money4"
        createdAt: { type: string, format: date-time }
      required: [id, userId, transactionDate, currency, items, total, createdAt]

    ExpenseItem:
      type: object
      properties:
        productId: { type: string, format: uuid }
        quantity: { $ref: "#/components/schemas/Quantity3" }
        unitPrice: { $ref: "#/components/schemas/Money4" }
        total: { $ref: "#/components/schemas/Money4" }
        notes: { type: string, nullable: true }
      required: [productId, quantity, unitPrice, total]

    CreateExpenseRequest:
      type: object
      properties:
        transactionDate: { type: string, format: date-time }
        currency: { $ref: "#/components/schemas/CurrencyCode" }
        notes: { type: string, nullable: true }
        items:
          type: array
          minItems: 1
          items:
            type: object
            properties:
              productId: { type: string, format: uuid }
              quantity: { $ref: "#/components/schemas/Quantity3" }
              unitPrice: { $ref: "#/components/schemas/Money4" }
              total: { $ref: "#/components/schemas/Money4" }
              notes: { type: string, nullable: true }
            required: [productId, quantity, unitPrice, total]
      required: [transactionDate, currency, items]

    PagedExpense:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/Expense" }
        meta: { $ref: "#/components/schemas/PagedMeta" }
      required: [data, meta]

    # --- Feedback ---
    Feedback:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId:
          type: string
          format: uuid
          nullable: true
        email:
          type: string
          format: email
          nullable: true
        message: { type: string }
        createdAt: { type: string, format: date-time }
      required: [id, message, createdAt]

    CreateFeedbackRequest:
      type: object
      properties:
        message: { type: string }
        email:
          type: string
          format: email
          nullable: true
      required: [message]
```
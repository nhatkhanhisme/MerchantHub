### 2. `docs/05-api/swagger-openapi-specs.md`

# OpenAPI & Swagger Configuration

MerchantHub utilizes `springdoc-openapi` to generate standard OpenAPI 3.0 specifications and interactive API documentation.

## 1. Documentation Endpoints
* **Swagger UI:** `http://localhost:8080/swagger-ui.html`
* **OpenAPI Specification JSON:** `http://localhost:8080/v3/api-docs`

---

## 2. API Groups Configuration

To maintain clean separation between domain consumers, APIs are partitioned using `GroupedOpenApi` beans:

1. **Storefront API (`/api/v1/public/**`):** Public endpoints consumed by storefront visitors and chat widgets.
2. **Workspace Management API (`/api/v1/workspaces/**`):** Protected endpoints consumed by Workspace Owners, Admins, and Staff.
3. **Platform Admin API (`/api/v1/platform-admin/**`):** Internal platform governance endpoints for Super Admins.

---

## 3. Global Security Scheme

Authentication is configured globally for JWT Bearer authentication:

```java
@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        final String securitySchemeName = "BearerAuth";
        return new OpenAPI()
            .info(new Info()
                .title("MerchantHub API")
                .version("v1.0")
                .description("Modular Monolith Multi-Tenant E-commerce & Engagement API"))
            .addSecurityItem(new SecurityRequirement().addList(securitySchemeName))
            .components(new Components()
                .addSecuritySchemes(securitySchemeName,
                    new SecurityScheme()
                        .name(securitySchemeName)
                        .type(SecuritySchemeType.HTTP)
                        .scheme("bearer")
                        .bearerFormat("JWT")));
    }
}

4. Observability & Headers Exposure

The OpenAPI spec documents the standard distributed tracing headers propagated across all requests:

    traceparent: W3C Trace Context Header (e.g., 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01)

    X-Trace-Id: Exposed response header containing the 32-hex character trace identifier.


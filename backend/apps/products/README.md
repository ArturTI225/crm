# Products App

Product catalog, pricing, and stock management for the CRM.

## Architecture
- Views only orchestrate requests and responses.
- Business logic lives in `services.py`.
- Serializers are explicit (no magic fields).
- Use DRF ViewSets and permissions for write operations.

## Layout
- `admin.py`: admin configuration.
- `apps.py`: app config.
- `models.py`: product-related models.
- `serializers.py`: request and response serializers.
- `services.py`: business logic and workflows.
- `views.py`: API endpoints.
- `urls.py`: routes for the app.
- `tests/`: app tests.

## Status
Skeleton only; no business logic implemented yet.

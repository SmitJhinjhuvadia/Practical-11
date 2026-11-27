DN-11 - SMART CAMPUS SERVICE PORTAL (FEATURE EXTENSION)
=====================================================

Technology:
- ASP.NET Core Web API (.NET 8)
- HTML, CSS and JavaScript
- Swagger / OpenAPI

FEATURES
--------
1. Student service request submission.
2. Service categories: IT Support, Maintenance, Library, Hostel, Transport and Other.
3. Priority selection: Low, Medium and High.
4. Request tracking with status: Submitted, In Progress, Resolved and Rejected.
5. Search and filter by text, status and category.
6. Dashboard counts for total, submitted, in-progress and resolved requests.
7. Staff demo controls to update status, priority and admin remarks.
8. Delete a service request.
9. Responsive dashboard and campus announcements.
10. Swagger API documentation.

HOW TO RUN IN VISUAL STUDIO 2022
-------------------------------
1. Extract DN-11.zip.
2. Open DN-11.sln in Visual Studio 2022.
3. Allow NuGet restore to complete.
4. Set DN-11 as the startup project.
5. Press F5 or Ctrl+F5.
6. The portal opens at http://localhost:5081.
7. Swagger is available at http://localhost:5081/swagger.

API ENDPOINTS
-------------
GET     /api/health
GET     /api/dashboard
GET     /api/requests
GET     /api/requests/{id}
POST    /api/requests
PUT     /api/requests/{id}
DELETE  /api/requests/{id}

SAMPLE DATA
-----------
Brij Sheth - IT Support - In Progress
Dhyey Joshi - Maintenance - Submitted
Jenil Delvadiya - Library - Resolved

IMPORTANT
---------
This practical uses in-memory storage for simplicity. Data is reset when the
application is restarted. The staff update area is a demonstration feature;
authentication and role-based access control are not implemented.

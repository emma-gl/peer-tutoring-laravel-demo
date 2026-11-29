1. The business purpose the application supports is to provide a platform where students can submit requests for peer tutoring, which tracks requests so that both students and tutors can see the tutoring requests.

2. One route is `POST /requests`, which runs when a user fills out the tutoring request form and clicks 'Request session'. The form in `create.blade.php` sends its submitted fields to it.

3. `TutoringRequestController` is involved in the request-creation workflow, where the `store()` method validates the submitted info then creates the tutoring request and chooses which response the user receives.

4. `TutoringRequest` represents an individual tutoring request and all its properties (course, reason for help, selected topics, preferred date and time, and review status)

5. One view is the `resources/views/requests/create.blade.php` which is the request form view. The user sees fields for course, reason, topics, preferred date, and preferred time then fills out these fields and can submit the tutoring request.

6. 
   - Route: The form sends `POST /requests`, which is mapped in `routes/web.php` to TutoringRequestController.
   - Controller: `store()` validates the input. Invalid data stays with the form and produces validation messages.
   - Model/database: `TutoringRequest::create()` uses Eloquent to insert a row in the SQLite `tutoring_requests` table then  Laravel converts the topics array to JSON.
   - View: The controller redirects to `/requests/{id}` and Laravel loads the matching `TutoringRequest` through route model binding, and `TutoringRequestController::show()` passes it to `resources/views/requests/show.blade.php`. Blade renders the confirmation and request details for the user.

7. Compared to our FoodReviewApp project, Laravel's MVC is a lot more explicit/separated where as our project just uses the existing PHP application architecture with pages and actions (database writes, different views, etc.) connected rather than the defined rouates and views like in Laravel. One benefit Laravel provides is that it definitely makes this division clearer like how it gives one route a single controller action and provides built-in validation, Eloquent database access, route model binding, then Blade rendering. I figure one reason we are not required to convert the course project now because the Lab 7 application is the project work we've been already learning and maintaining and using Laravel would require re-doing the whole app's backend.

## Part 3

1. ![Peer Tutoring Hub running in the browser in Codespaces](images/part3.png)

2. 
- Route: [`app/routes/web.php`](/workspaces/peer-tutoring-laravel-demo/app/routes/web.php) defines the application's URL patterns and maps them to controller methods
- Controller: [`app/app/Http/Controllers/TutoringRequestController.php`](/workspaces/peer-tutoring-laravel-demo/app/app/Http/Controllers/TutoringRequestController.php) coordinates workflows. The `store()` method validates form input, creates a tutoring request, and redirects to the details page.
-*Model: [`app/app/Models/TutoringRequest.php`](/workspaces/peer-tutoring-laravel-demo/app/app/Models/TutoringRequest.php) represents a tutoring request and connects its business fields to the database through Eloquent.
- View: [`app/resources/views/requests/index.blade.php`](/workspaces/peer-tutoring-laravel-demo/app/resources/views/requests/index.blade.php) is a Blade view that displays saved tutoring requests, their status, course, date, time, and topics.

3. Laravel made MVC as a whole way easier to understand by giving each part of the workflow an obvious place and clear naming conventions like how the routes show which URL starts an action, controllers coordinate validation and redirects, models handle database-focused data behavior, and Blade views control what the user sees. What was very confusing to me though was the concept of model binding and Eloquent casts.

Welcome to the IT ELECTIVE - WEB DEVELOPMENT LARAVEL SAMPLE APP wiki!

[Read ](https://github.com/ninalamo/php/blob/main/sample-app/README.md) this to get started!

Below is a detailed guide that starts after your initial Docker-based Laravel setup is complete. This tutorial will walk you through adding the Ticket module—including new controllers, models, migrations, routes, and Blade view files—using Docker for all commands. Links to additional reading on Laravel, Eloquent ORM, Docker, and MVC design patterns are provided along the way.

> **Assumption:**  
> You already have a working Laravel application running inside your Docker container (with your README and environment set up). All commands here are executed inside the container (using `docker exec -it laravel_app php artisan ...`).

---

## Step 1: Create the Ticket Model with Migration

Run the following command from your project directory (inside Docker):

```bash
docker exec -it laravel_app php artisan make:model Ticket -m
```

- **What It Does:**  
  - This generates the `Ticket` model at `app/Models/Ticket.php`.
  - It also creates a new migration file (in `database/migrations/`) for the `tickets` table.

**Further Reading:**  
- [[Laravel Eloquent ORM Documentation](https://laravel.com/docs/10.x/eloquent)](https://laravel.com/docs/10.x/eloquent)

---

## Step 2: Define the Tickets Table Schema

Open the generated migration file (it will have a timestamp in its filename, e.g., `2025_05_11_123456_create_tickets_table.php`). Replace or update the `up()` method as shown below:

```php
public function up()
{
    Schema::create('tickets', function (Blueprint $table) {
        $table->id();
        $table->string('title');
        $table->text('description');
        // Enum columns for severity and status.
        $table->enum('severity', ['Low', 'Medium', 'High', 'Critical'])->default('Low');
        $table->enum('status', ['Open', 'In Progress', 'Resolved', 'Closed'])->default('Open');
        // Attributes for linking to users/departments.
        $table->unsignedBigInteger('created_by');
        $table->unsignedBigInteger('assigned_to')->nullable();
        $table->unsignedBigInteger('department_id')->nullable();
        $table->text('remarks')->nullable();
        $table->timestamps();
    });
}
```

Then run the migration using:

```bash
docker exec -it laravel_app php artisan migrate
```

- **Why:**  
  Running migrations inside Docker ensures the PHP environment (with the MySQL PDO driver installed) is used. This creates the `tickets` table in your MySQL database.

**Further Reading:**  
- [[Laravel Migrations Documentation](https://laravel.com/docs/10.x/migrations)](https://laravel.com/docs/10.x/migrations)

---

## Step 3: Update the Ticket Model for Mass Assignment

Edit the model file at `app/Models/Ticket.php` so that attributes (including `title`) are mass assignable. Update the `$fillable` property as follows:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Ticket extends Model
{
    protected $fillable = [
        'title',       // Now explicitly mass assignable
        'description',
        'severity',
        'status',
        'created_by',
        'assigned_to',
        'department_id',
        'remarks'
    ];
}
```

- **Why:**  
  This makes it safe to create or update tickets via mass assignment (e.g., using `Ticket::create([...])`).

---

## Step 4: Create the TicketController

Generate a resource controller for the Ticket module with the following command:

```bash
docker exec -it laravel_app php artisan make:controller TicketController --resource
```

Then open the file at `app/Http/Controllers/TicketController.php` and implement the CRUD logic. For example:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Ticket;
use Illuminate\Http\Request;

class TicketController extends Controller
{
    // Display a list of tickets.
    public function index()
    {
        $tickets = Ticket::all();
        return view('tickets.index', compact('tickets'));
    }

    // Show the form for creating a new ticket.
    public function create()
    {
        return view('tickets.create');
    }

    // Store a new ticket in the database.
    public function store(Request $request)
    {
        $validated = $request->validate([
            'title'         => 'required|max:255',
            'description'   => 'required',
            'severity'      => 'required|in:Low,Medium,High,Critical',
            'status'        => 'required|in:Open,In Progress,Resolved,Closed',
            'created_by'    => 'required|integer',
            'assigned_to'   => 'nullable|integer',
            'department_id' => 'nullable|integer',
            'remarks'       => 'nullable|string',
        ]);

        Ticket::create($validated);  // Mass assignment is safe now.
        return redirect()->route('tickets.index')->with('success', 'Ticket created successfully!');
    }

    // Display a single ticket.
    public function show(Ticket $ticket)
    {
        return view('tickets.show', compact('ticket'));
    }

    // Show the form for editing a ticket.
    public function edit(Ticket $ticket)
    {
        return view('tickets.edit', compact('ticket'));
    }

    // Update the specified ticket.
    public function update(Request $request, Ticket $ticket)
    {
        $validated = $request->validate([
            'title'         => 'required|max:255',
            'description'   => 'required',
            'severity'      => 'required|in:Low,Medium,High,Critical',
            'status'        => 'required|in:Open,In Progress,Resolved,Closed',
            'created_by'    => 'required|integer',
            'assigned_to'   => 'nullable|integer',
            'department_id' => 'nullable|integer',
            'remarks'       => 'nullable|string',
        ]);

        $ticket->update($validated);
        return redirect()->route('tickets.index')->with('success', 'Ticket updated successfully!');
    }

    // Delete a ticket.
    public function destroy(Ticket $ticket)
    {
        $ticket->delete();
        return redirect()->route('tickets.index')->with('success', 'Ticket deleted successfully!');
    }
}
```

- **Why:**  
  The resource controller maps the standard RESTful endpoints to specific methods (index, create, store, etc.). In a full teaching module, you can discuss how business rules (like role-based restrictions) can later be enforced with Laravel policies or middleware.

**Further Reading:**  
- [[Laravel Resource Controllers](https://laravel.com/docs/10.x/controllers#resource-controllers)](https://laravel.com/docs/10.x/controllers#resource-controllers)

---

## Step 5: Define the Ticket Routes

Open `routes/web.php` and register the resourceful routes for your Ticket module:

```php
use App\Http\Controllers\TicketController;

Route::resource('tickets', TicketController::class);
```

- **Why:**  
  This single line creates standard routes for listing, creating, viewing, editing, updating, and deleting tickets.

**Further Reading:**  
- [[Laravel Routing Documentation](https://laravel.com/docs/10.x/routing)](https://laravel.com/docs/10.x/routing)

---

## Step 6: Create Blade Views and a Layout

### a. Create a Layout File

Since our controllers and views use a common layout (`layouts.app`), create this file at:
  
`resources/views/layouts/app.blade.php`

Example content:

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>@yield('title', 'Ticket Management')</title>
    <style>
        /* Basic styling for our layout */
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 800px; margin: 0 auto; }
        header, footer { padding: 1rem; background: #f5f5f5; text-align: center; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        table, th, td { border: 1px solid #ddd; }
        th, td { padding: 10px; text-align: left; }
        a { color: blue; text-decoration: none; }
    </style>
</head>
<body>
    <header>
        <h1>Ticket Management System</h1>
    </header>
    <div class="container">
        @yield('content')
    </div>
    <footer>
        &copy; {{ date('Y') }} Ticket Management
    </footer>
</body>
</html>
```

- **Why:**  
  A common layout ensures a consistent look and feel across all pages. The `@yield('content')` placeholder will be populated by our individual views.

### b. Create the Tickets Index View

Create `resources/views/tickets/index.blade.php`:

```blade
@extends('layouts.app')

@section('content')
    <h2>Ticket List</h2>

    @if(session('success'))
        <div style="color: green;">{{ session('success') }}</div>
    @endif

    <a href="{{ route('tickets.create') }}">Create New Ticket</a>

    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Title</th>
                <th>Severity</th>
                <th>Status</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            @foreach($tickets as $ticket)
                <tr>
                    <td>{{ $ticket->id }}</td>
                    <td>{{ $ticket->title }}</td>
                    <td>{{ $ticket->severity }}</td>
                    <td>{{ $ticket->status }}</td>
                    <td>
                        <a href="{{ route('tickets.show', $ticket) }}">View</a>
                        <a href="{{ route('tickets.edit', $ticket) }}">Edit</a>
                        <form action="{{ route('tickets.destroy', $ticket) }}" method="POST" style="display:inline;">
                            @csrf
                            @method('DELETE')
                            <button type="submit" onclick="return confirm('Delete ticket?');">Delete</button>
                        </form>
                    </td>
                </tr>
            @endforeach
        </tbody>
    </table>
@endsection
```

### c. Create the Create Ticket View

Create `resources/views/tickets/create.blade.php`:

```blade
@extends('layouts.app')

@section('content')
    <h2>Create New Ticket</h2>

    @if ($errors->any())
        <div style="color: red;">
            <ul>
                @foreach ($errors->all() as $error)
                    <li>{{ $error }}</li>
                @endforeach
            </ul>
        </div>
    @endif

    <form action="{{ route('tickets.store') }}" method="POST">
        @csrf
        <div>
            <label>Title:</label>
            <input type="text" name="title" value="{{ old('title') }}" required>
        </div>
        <div>
            <label>Description:</label>
            <textarea name="description" required>{{ old('description') }}</textarea>
        </div>
        <div>
            <label>Severity:</label>
            <select name="severity" required>
                <option value="Low">Low</option>
                <option value="Medium">Medium</option>
                <option value="High">High</option>
                <option value="Critical">Critical</option>
            </select>
        </div>
        <div>
            <label>Status:</label>
            <select name="status" required>
                <option value="Open">Open</option>
                <option value="In Progress">In Progress</option>
                <option value="Resolved">Resolved</option>
                <option value="Closed">Closed</option>
            </select>
        </div>
        <div>
            <label>Created By (User ID):</label>
            <input type="number" name="created_by" required>
        </div>
        <div>
            <label>Assigned To (User ID):</label>
            <input type="number" name="assigned_to">
        </div>
        <div>
            <label>Department ID:</label>
            <input type="number" name="department_id">
        </div>
        <div>
            <label>Remarks:</label>
            <textarea name="remarks">{{ old('remarks') }}</textarea>
        </div>
        <button type="submit">Create Ticket</button>
    </form>
@endsection
```

- **Why:**  
  These views provide a basic user interface for interacting with the Ticket module. The index view lists available tickets, and the create view allows users to add new tickets.  
  Blade templates facilitate a simple yet powerful templating system where you can extend layouts, include components, and display dynamic data.

**Further Reading:**  
- [[Blade Templates Documentation](https://laravel.com/docs/10.x/blade)](https://laravel.com/docs/10.x/blade)

---

## Step 7: Testing the Ticket Module

To test everything:

1. **Verify Migrations:**  
   Ensure the latest migrations have been applied using:

   ```bash
   docker exec -it laravel_app php artisan migrate
   ```

2. **Run the Application:**  
   In your browser, navigate to:
   
   ```
   http://localhost:8000/tickets
   ```
   
   You should see the Ticket List page. Use the links to create, view, edit, and delete tickets.

3. **Remember:**  
   Always run Artisan commands inside your Docker container to ensure you’re using the right PHP environment:

   ```bash
   docker exec -it laravel_app php artisan config:clear
   ```

---

## Additional Resources for Further Reading

- **Laravel Official Documentation:**  
  [https://laravel.com/docs/10.x](https://laravel.com/docs/10.x)
  
- **Eloquent ORM:**  
  [https://laravel.com/docs/10.x/eloquent](https://laravel.com/docs/10.x/eloquent)
  
- **Laravel Resource Controllers:**  
  [https://laravel.com/docs/10.x/controllers#resource-controllers](https://laravel.com/docs/10.x/controllers#resource-controllers)
  
- **Blade Templating:**  
  [https://laravel.com/docs/10.x/blade](https://laravel.com/docs/10.x/blade)
  
- **Docker and Docker Compose:**  
  [[Docker Get Started](https://docs.docker.com/get-started/)](https://docs.docker.com/get-started/)  
  [[Docker Compose Overview](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)
  
- **MVC Design Pattern:**  
  [[MVC Overview on Tutorialspoint](https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm)](https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm)

---

## Recap

- **Model and Migration:**  
  We created a Ticket model and defined its database schema via a Laravel migration.
  
- **Controller:**  
  A resource controller (`TicketController`) was implemented to handle all CRUD operations.
  
- **Routes and Blade Views:**  
  Resource routes and Blade views (with a shared layout) were set up to provide a simple web interface.
  
- **Docker Usage:**  
  All commands are executed inside the Docker container (via `docker exec -it laravel_app`) ensuring a consistent environment with the required PHP extensions.

This comprehensive guide should help your students understand how to extend a Laravel application using MVC concepts, resource controllers, and Docker—all while reinforcing best practices and providing useful external resources.

Happy teaching and coding!

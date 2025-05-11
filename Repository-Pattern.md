### **Wiki Guide: Implementing a Configurable Repository Pattern in Laravel**

#### **Introduction**
The **Repository Pattern** is a design principle that separates business logic from data access, making an application more **flexible, maintainable, and testable**. Instead of calling database queries directly inside the controller, we introduce a repository layer to **abstract data operations**.

#### **Key Benefits:**
- **Decouples the database logic** from the controller, allowing **multiple implementations** that work interchangeably.
- **Makes it easy to change the data source** (switch between databases, APIs, or caching systems).
- **Improves testability**—you can test the business logic independently of the database.
- **Follows the SOLID principles**, especially **dependency inversion** (controllers depend on an interface, not a specific database implementation).

This guide demonstrates how to implement a configurable repository system in Laravel, using **an environment variable (`.env`)** to switch between:
1. **DatabaseTicketRepository** (stores tickets in MySQL)
2. **InMemoryTicketRepository** (stores tickets in an array)

---

## **Step 1: Add Repository Configuration to `.env`**
Modify your `.env` file to allow repository switching:

```dotenv
TICKET_REPOSITORY=database
```

### **Available options:**
- `database` → Uses **DatabaseTicketRepository** (persists in MySQL).
- `memory` → Uses **InMemoryTicketRepository** (stores tickets in an array).

Changing this value allows dynamic repository swapping without modifying code.

---

## **Step 2: Create the Ticket Repository Interface**
We define an **interface** that enforces the required methods for managing tickets.

Create:  
`app/Repositories/ITicketRepository.php`

```php
<?php

namespace App\Repositories;

use App\Models\Ticket;

interface ITicketRepository
{
    public function getAll(): array;
    public function getById(int $id): ?Ticket;
    public function create(array $data): Ticket;
    public function update(int $id, array $data): bool;
    public function delete(int $id): bool;
}
```

### **Explanation**
- This **interface** defines required methods (`getAll`, `getById`, `create`, `update`, `delete`).
- The **controller interacts with this interface**, ensuring **dependency injection** and testability.

---

## **Step 3: Implement Database Ticket Repository**
Create a repository that **persists tickets in MySQL** using Eloquent.

Create:  
`app/Repositories/DatabaseTicketRepository.php`

```php
<?php

namespace App\Repositories;

use App\Models\Ticket;

class DatabaseTicketRepository implements ITicketRepository
{
    public function getAll(): array
    {
        return Ticket::all()->toArray();
    }

    public function getById(int $id): ?Ticket
    {
        return Ticket::find($id);
    }

    public function create(array $data): Ticket
    {
        return Ticket::create($data);
    }

    public function update(int $id, array $data): bool
    {
        $ticket = Ticket::find($id);
        return $ticket ? $ticket->update($data) : false;
    }

    public function delete(int $id): bool
    {
        $ticket = Ticket::find($id);
        return $ticket ? $ticket->delete() : false;
    }
}
```

### **Explanation**
- Implements `ITicketRepository`.
- Uses Laravel’s **Eloquent ORM** to **interact with MySQL**.

---

## **Step 4: Implement In-Memory Ticket Repository**
This alternative repository **stores tickets in an array** instead of a database.

Create:  
`app/Repositories/InMemoryTicketRepository.php`

```php
<?php

namespace App\Repositories;

use App\Models\Ticket;

class InMemoryTicketRepository implements ITicketRepository
{
    private array $tickets = [];
    private int $nextId = 1;

    public function getAll(): array
    {
        return $this->tickets;
    }

    public function getById(int $id): ?Ticket
    {
        return $this->tickets[$id] ?? null;
    }

    public function create(array $data): Ticket
    {
        $data['id'] = $this->nextId++;
        $ticket = new Ticket($data);
        $this->tickets[$data['id']] = $ticket;
        return $ticket;
    }

    public function update(int $id, array $data): bool
    {
        if (!isset($this->tickets[$id])) {
            return false;
        }
        $this->tickets[$id]->fill($data);
        return true;
    }

    public function delete(int $id): bool
    {
        if (!isset($this->tickets[$id])) {
            return false;
        }
        unset($this->tickets[$id]);
        return true;
    }
}
```

### **Explanation**
- Implements `ITicketRepository` but **stores tickets in an array**.
- Useful for **unit tests, caching, or environments without a database**.

---

## **Step 5: Dynamically Bind Repository in Laravel**
Modify `AppServiceProvider.php` to **bind the correct repository based on `.env`**.

Edit:  
`app/Providers/AppServiceProvider.php`

```php
use Illuminate\Support\ServiceProvider;
use App\Repositories\ITicketRepository;
use App\Repositories\DatabaseTicketRepository;
use App\Repositories\InMemoryTicketRepository;

class AppServiceProvider extends ServiceProvider
{
    public function register()
    {
        // Read repository choice from environment
        $repository = env('TICKET_REPOSITORY', 'database');

        // Bind the selected implementation
        if ($repository === 'memory') {
            $this->app->bind(ITicketRepository::class, InMemoryTicketRepository::class);
        } else {
            $this->app->bind(ITicketRepository::class, DatabaseTicketRepository::class);
        }
    }
}
```

### **Explanation**
- Laravel dynamically selects the repository **based on `.env`**, making the system **adaptable without modifying code**.

---

## **Step 6: Modify Ticket Controller to Use Repository**
Update `TicketController.php` to depend on the **interface (`ITicketRepository`)**.

Edit:  
`app/Http/Controllers/TicketController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Repositories\ITicketRepository;
use Illuminate\Http\Request;

class TicketController extends Controller
{
    private ITicketRepository $ticketRepository;

    public function __construct(ITicketRepository $ticketRepository)
    {
        $this->ticketRepository = $ticketRepository;
    }

    public function index()
    {
        $tickets = $this->ticketRepository->getAll();
        return view('tickets.index', compact('tickets'));
    }

    public function create()
    {
        return view('tickets.create');
    }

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

        $this->ticketRepository->create($validated);
        return redirect()->route('tickets.index')->with('success', 'Ticket created successfully!');
    }
}
```

### **Explanation**
- **Depends on `ITicketRepository`**, making the system **flexible and scalable**.
- Swaps **data sources without modifying the controller**.

---

## **Step 7: Testing**
1. **Verify `.env` setting:**
   ```dotenv
   TICKET_REPOSITORY=memory
   ```
2. **Clear config cache to apply changes:**
   ```bash
   docker exec -it laravel_app php artisan config:clear
   ```
3. **Restart containers:**
   ```bash
   docker-compose down && docker-compose up -d --build
   ```
4. **Visit the application:**
   ```
   http://localhost:8000/tickets
   ```

✅ **If `TICKET_REPOSITORY=memory` → Tickets stored in an array**  
✅ **If `TICKET_REPOSITORY=database` → Tickets persist in MySQL**

---

### **Further Reading**
- [[Repository Pattern in Laravel](https://laravel-news.com/repositories-in-laravel)](https://laravel-news.com/repositories-in-laravel)
- [[SOLID Principles](https://dev.to/nathanfayomi/solid-principles-in-laravel-1e43)](https://dev.to/nathanfayomi/solid-principles-in-laravel-1e43)
- [[Laravel Service Container](https://laravel.com/docs/10.x/container)](https://laravel.com/docs/10.x/container)

---

### **Diagram**
``` mermaid
graph TD;
    
    subgraph Laravel [MVC And Service Container]
        A[".env Configuration (TICKET_REPOSITORY=database/memory)"]
        B["AppServiceProvider (Dynamic Repository Binding)"]
        D["Controller (TicketController)"]
        E["Model (Ticket)"]
        F["View (Blade Templates)"]
    end

    subgraph Repositories
        C1["ITicketRepository (Interface)"]
        C2["DatabaseTicketRepository (MySQL)"]
        C3["InMemoryTicketRepository (Array/List)"]
    end

    A -->|Determines Repository Type| B
    B -->|Binds Repository| C1
    C1 -->|Implemented by| C2
    C1 -->|Implemented by| C3

    D -->|Uses Repository Interface| C1
    D -->|Passes Data| F
    C2 -->|Persists in Database| E
    C3 -->|Stores in Array| E
    D -->|Fetches Data from Model| E

```
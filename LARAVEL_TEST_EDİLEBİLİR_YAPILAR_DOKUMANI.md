# Laravel 12 - Kapsamlı Test Edilebilir Yapılar Dokümantasyonu

> Bu doküman Laravel 12 dokümantasyonunun tamamının analiz edilmesiyle oluşturulmuştur.
> Tüm test edilebilir yapılar, test yaklaşımları ve assertions detaylı şekilde listelenmiştir.

## İçindekiler

1. [Test Temelleri](#test-temelleri)
2. [HTTP Testing](#http-testing)
3. [Console Testing](#console-testing)
4. [Database Testing](#database-testing)
5. [Mocking](#mocking)
6. [Eloquent ORM Testing](#eloquent-orm-testing)
7. [Eloquent Relationships Testing](#eloquent-relationships-testing)
8. [Eloquent Factories](#eloquent-factories)
9. [Routing & Middleware Testing](#routing-middleware-testing)
10. [Validation Testing](#validation-testing)
11. [Authentication & Authorization Testing](#authentication-authorization-testing)
12. [Events & Listeners Testing](#events-listeners-testing)
13. [Queue & Jobs Testing](#queue-jobs-testing)
14. [Mail & Notifications Testing](#mail-notifications-testing)
15. [Cache & Storage Testing](#cache-storage-testing)
16. [Helpers & Collections Testing](#helpers-collections-testing)

---

## 1. Test Temelleri

### Test Sınıfları ve Metodları

**Test Edilebilir Yapılar:**
- `TestCase` - Base test class
- `PHPUnit\Framework\TestCase` - PHPUnit base
- `Tests\TestCase` - Laravel application test case

**Test Traits:**
```php
use RefreshDatabase;        // Migrate database before each test
use DatabaseMigrations;     // Run migrations
use DatabaseTransactions;   // Wrap tests in transactions
use WithFaker;             // Faker instance access
use WithoutMiddleware;     // Disable middleware
use WithoutEvents;         // Disable events
use WithoutNotifications;  // Disable notifications
```

**Test Setup & Teardown:**
```php
protected function setUp(): void
protected function tearDown(): void
protected function setUpTraits(): void
```

### Assertions (Genel)

**Temel Assertions:**
```php
$this->assertTrue($condition)
$this->assertFalse($condition)
$this->assertEquals($expected, $actual)
$this->assertSame($expected, $actual)
$this->assertNull($value)
$this->assertNotNull($value)
$this->assertEmpty($value)
$this->assertCount($expectedCount, $haystack)
$this->assertContains($needle, $haystack)
$this->assertInstanceOf($expected, $actual)
```

**Exception Assertions:**
```php
$this->expectException(\Exception::class)
$this->expectExceptionMessage('Error message')
$this->expectExceptionCode(404)
```

---

## 2. HTTP Testing

### Test Edilebilir HTTP Yapıları

**HTTP Request Methods:**
```php
$this->get($uri, $headers = [])
$this->post($uri, $data = [], $headers = [])
$this->put($uri, $data = [], $headers = [])
$this->patch($uri, $data = [], $headers = [])
$this->delete($uri, $data = [], $headers = [])
$this->options($uri, $data = [], $headers = [])
```

**JSON Request Methods:**
```php
$this->getJson($uri, $headers = [])
$this->postJson($uri, $data = [], $headers = [])
$this->putJson($uri, $data = [], $headers = [])
$this->patchJson($uri, $data = [], $headers = [])
$this->deleteJson($uri, $data = [], $headers = [])
```

**Response Assertions:**
```php
// Status Assertions
$response->assertStatus($status)
$response->assertSuccessful()      // 200-299
$response->assertOk()               // 200
$response->assertCreated()          // 201
$response->assertAccepted()         // 202
$response->assertNoContent()        // 204
$response->assertNotFound()         // 404
$response->assertForbidden()        // 403
$response->assertUnauthorized()     // 401
$response->assertUnprocessable()    // 422
$response->assertServerError()      // 500-599

// Redirect Assertions
$response->assertRedirect($uri = null)
$response->assertRedirectToRoute($name, $parameters = [])
$response->assertRedirectToSignedRoute($name = null)

// Header Assertions
$response->assertHeader($headerName, $value = null)
$response->assertHeaderMissing($headerName)

// Cookie Assertions
$response->assertCookie($cookieName, $value = null)
$response->assertCookieExpired($cookieName)
$response->assertCookieNotExpired($cookieName)
$response->assertCookieMissing($cookieName)
$response->assertPlainCookie($cookieName, $value = null)
$response->assertEncryptedCookie($cookieName, $value = null)

// Content Assertions
$response->assertSee($value, $escape = true)
$response->assertSeeInOrder(array $values, $escape = true)
$response->assertSeeText($value, $escape = true)
$response->assertSeeTextInOrder(array $values, $escape = true)
$response->assertDontSee($value, $escape = true)
$response->assertDontSeeText($value, $escape = true)

// JSON Assertions
$response->assertJson(array $data, $strict = false)
$response->assertJsonCount($count, $key = null)
$response->assertJsonFragment(array $data)
$response->assertJsonMissing(array $data)
$response->assertJsonMissingExact(array $data)
$response->assertJsonPath($path, $expectedValue)
$response->assertJsonMissingPath($path)
$response->assertExactJson(array $data)
$response->assertJsonStructure(array $structure)
$response->assertJsonValidationErrors($keys, $responseKey = 'errors')
$response->assertJsonMissingValidationErrors($keys = null)

// View Assertions
$response->assertViewIs($name)
$response->assertViewHas($key, $value = null)
$response->assertViewHasAll(array $data)
$response->assertViewMissing($key)

// Download Assertions
$response->assertDownload($filename = null)
$response->assertStreamedContent($value)

// Session Assertions
$response->assertSessionHas($key, $value = null)
$response->assertSessionHasInput($key, $value = null)
$response->assertSessionHasAll(array $data)
$response->assertSessionHasErrors($keys = [], $format = null, $errorBag = 'default')
$response->assertSessionHasErrorsIn($errorBag, $keys = [], $format = null)
$response->assertSessionHasNoErrors()
$response->assertSessionDoesntHaveErrors($keys = [], $errorBag = 'default')
$response->assertSessionMissing($key)
```

**Authentication Assertions:**
```php
$this->assertAuthenticated($guard = null)
$this->assertGuest($guard = null)
$this->assertAuthenticatedAs($user, $guard = null)
$this->assertCredentials(array $credentials, $guard = null)
$this->assertInvalidCredentials(array $credentials, $guard = null)
```

**Test Helpers:**
```php
$this->actingAs($user, $guard = null)
$this->be($user, $guard = null)
$this->withSession(array $data)
$this->withoutSession()
$this->withHeaders(array $headers)
$this->withServerVariables(array $server)
$this->withCookie($name, $value)
$this->withCookies(array $cookies)
$this->withoutMiddleware($middleware = null)
$this->withMiddleware($middleware = null)
$this->followingRedirects()
$this->from($url)
$this->withoutExceptionHandling()
$this->withExceptionHandling()
```

**File Upload Testing:**
```php
use Illuminate\Http\UploadedFile;

$file = UploadedFile::fake()->image('photo.jpg')
$file = UploadedFile::fake()->image('photo.jpg', $width, $height)
$file = UploadedFile::fake()->create('document.pdf', $sizeInKilobytes)
$file = UploadedFile::fake()->create('document.pdf', $sizeInKilobytes, 'application/pdf')

$response = $this->post('/upload', [
    'attachment' => $file,
]);
```

---

## 3. Console Testing

### Artisan Command Testing

**Test Edilebilir Yapılar:**
```php
// Command Execution
$this->artisan('command:name', ['argument' => 'value', '--option' => 'value'])
Artisan::call('command:name', ['argument' => 'value'])
Artisan::queue('command:name', ['argument' => 'value'])

// Exit Code Assertions
$this->artisan('command:name')->assertExitCode(0)
$this->artisan('command:name')->assertSuccessful()
$this->artisan('command:name')->assertFailed()

// Output Assertions
$this->artisan('command:name')->assertOk()
$this->artisan('command:name')->expectsOutput('Expected output')
$this->artisan('command:name')->doesntExpectOutput('Unexpected output')
$this->artisan('command:name')->expectsOutputToContain('partial output')

// Question/Choice Assertions
$this->artisan('command:name')
    ->expectsQuestion('What is your name?', 'Taylor')
    ->expectsQuestion('Which language?', 'PHP')
    ->assertExitCode(0);

$this->artisan('command:name')
    ->expectsChoice('What is your role?', 'Developer', ['Designer', 'Developer'])
    ->assertExitCode(0);

// Confirmation
$this->artisan('command:name')
    ->expectsConfirmation('Do you wish to continue?', 'yes')
    ->assertExitCode(0);

// Table Assertions
$this->artisan('command:name')
    ->expectsTable(['Name', 'Email'], [
        ['Taylor', 'taylor@example.com'],
        ['Abigail', 'abigail@example.com'],
    ]);
```

**Command Class Testing:**
```php
// Signature Testing
protected $signature = 'email:send {user} {--queue}';

// Handle Method Testing
public function handle(DripEmailer $drip): int

// Argument/Option Access
$this->argument('user')
$this->option('queue')
$this->arguments()
$this->options()

// Output Methods
$this->info($string)
$this->error($string)
$this->line($string)
$this->newLine($count = 1)
$this->comment($string)
$this->question($string)
$this->warn($string)
$this->alert($string)

// Input Methods
$this->ask($question, $default = null)
$this->secret($question, $fallback = true)
$this->confirm($question, $default = false)
$this->anticipate($question, $choices, $default = null)
$this->choice($question, array $choices, $default = null, $attempts = null, $multiple = false)
```

---

## 4. Database Testing

### Database Assertions

**Test Edilebilir Yapılar:**
```php
// Record Existence
$this->assertDatabaseHas('users', ['email' => 'sally@example.com'])
$this->assertDatabaseMissing('users', ['email' => 'sally@example.com'])

// Record Count
$this->assertDatabaseCount('users', 5)
$this->assertDatabaseEmpty('users')

// Soft Deletes
$this->assertSoftDeleted($model)
$this->assertSoftDeleted('users', ['id' => 1])
$this->assertNotSoftDeleted($model)

// Model State
$this->assertModelExists($model)
$this->assertModelMissing($model)
```

**Migration Testing:**
```php
use Illuminate\Support\Facades\Schema;

// Schema Testing
Schema::hasTable('users')
Schema::hasColumn('users', 'email')
Schema::hasColumns('users', ['id', 'email', 'created_at'])
Schema::hasIndex('users', 'email_unique')

// Migration Methods
public function up(): void
public function down(): void
```

**Seeder Testing:**
```php
// Seeder Execution
$this->seed()
$this->seed(UserSeeder::class)
$this->seed([UserSeeder::class, PostSeeder::class])

// Seeder Class
public function run(): void
{
    User::factory()->count(10)->create();
}
```

**Query Builder Testing:**
```php
// Query Methods
DB::table('users')->where('votes', '>', 100)->get()
DB::table('users')->insert(['email' => 'john@example.com'])
DB::table('users')->update(['votes' => 1])
DB::table('users')->delete()
DB::table('users')->count()
DB::table('users')->max('votes')
DB::table('users')->min('votes')
DB::table('users')->avg('votes')
DB::table('users')->sum('votes')

// Transaction Testing
DB::transaction(function () {
    DB::table('users')->update(['votes' => 1]);
    DB::table('posts')->delete();
})
```

---

## 5. Mocking

### Facade Mocking

**Test Edilebilir Yapılar:**
```php
// Event Mocking
Event::fake()
Event::fake([OrderShipped::class])
Event::assertDispatched(OrderShipped::class)
Event::assertDispatched(OrderShipped::class, function ($event) use ($order) {
    return $event->order->id === $order->id;
})
Event::assertDispatchedTimes(OrderShipped::class, 3)
Event::assertNotDispatched(OrderCancelled::class)
Event::assertNothingDispatched()
Event::assertListening(OrderShipped::class, SendShipmentNotification::class)

// Queue Mocking
Queue::fake()
Queue::assertPushed(ProcessPodcast::class)
Queue::assertPushed(ProcessPodcast::class, function ($job) use ($podcast) {
    return $job->podcast->id === $podcast->id;
})
Queue::assertPushedTimes(ProcessPodcast::class, 3)
Queue::assertPushedOn('queue-name', ProcessPodcast::class)
Queue::assertPushedWithChain(ProcessPodcast::class, [OptimizePodcast::class])
Queue::assertNotPushed(AnotherJob::class)
Queue::assertNothingPushed()
Queue::assertPushedWithoutChain(ProcessPodcast::class)

// Mail Mocking
Mail::fake()
Mail::assertSent(OrderShipped::class)
Mail::assertSent(OrderShipped::class, function ($mail) use ($order) {
    return $mail->order->id === $order->id;
})
Mail::assertSentTimes(OrderShipped::class, 3)
Mail::assertNotSent(AnotherMailable::class)
Mail::assertNothingSent()
Mail::assertQueued(OrderShipped::class)
Mail::assertNotQueued(OrderShipped::class)
Mail::assertNothingQueued()

// Notification Mocking
Notification::fake()
Notification::assertSentTo($user, InvoicePaid::class)
Notification::assertSentTo($user, InvoicePaid::class, function ($notification) use ($invoice) {
    return $notification->invoice->id === $invoice->id;
})
Notification::assertSentTimes($user, InvoicePaid::class, 3)
Notification::assertNotSentTo($user, AnotherNotification::class)
Notification::assertNothingSent()
Notification::assertSentOnDemand(InvoicePaid::class)
Notification::assertSentOnDemandTimes(InvoicePaid::class, 3)
Notification::assertNothingSentTo($user)
Notification::assertTimesSent(2, InvoicePaid::class)

// Bus Mocking
Bus::fake()
Bus::assertDispatched(ProcessPodcast::class)
Bus::assertDispatched(ProcessPodcast::class, function ($job) use ($podcast) {
    return $job->podcast->id === $podcast->id;
})
Bus::assertDispatchedTimes(ProcessPodcast::class, 3)
Bus::assertNotDispatched(AnotherJob::class)
Bus::assertNothingDispatched()
Bus::assertDispatched(ProcessPodcast::class, function ($job) {
    return $job->connection === 'redis';
})
Bus::assertChained([ProcessPodcast::class, OptimizePodcast::class])
Bus::assertDispatchedWithoutChain(ProcessPodcast::class)
Bus::assertBatched(function ($batch) {
    return $batch->jobs->count() === 3;
})
Bus::assertDispatchedSync(ProcessPodcast::class)
Bus::assertDispatchedAfterResponse(ProcessPodcast::class)

// Storage Mocking
Storage::fake('local')
Storage::fake('s3')
Storage::assertExists('file.txt')
Storage::assertMissing('file.txt')
Storage::assertDirectoryEmpty('path')
Storage::disk('local')->assertExists('file.txt')
Storage::disk('s3')->assertMissing('file.txt')

// Cache Mocking
Cache::shouldReceive('get')
    ->once()
    ->with('key')
    ->andReturn('value')
Cache::shouldReceive('put')
    ->once()
    ->with('key', 'value', 60)
```

### Partial Mocking

```php
// Partial Mock
$mock = $this->partialMock(Service::class, function ($mock) {
    $mock->shouldReceive('process')->once()->andReturn(true);
});

// Spy
$spy = $this->spy(Service::class);
$spy->shouldHaveReceived('process')->once();
```

---

## 6. Eloquent ORM Testing

### Model Testing

**Test Edilebilir Yapılar:**
```php
// CRUD Operations
$user = User::create(['name' => 'John', 'email' => 'john@example.com'])
$user = User::find(1)
$user = User::findOrFail(1)
$user = User::firstOrFail()
$user = User::first()
$users = User::all()
$users = User::where('active', 1)->get()
$user->update(['name' => 'Jane'])
$user->delete()
User::destroy(1)
User::destroy([1, 2, 3])

// Upsert Operations
$user = User::firstOrCreate(['email' => 'john@example.com'], ['name' => 'John'])
$user = User::firstOrNew(['email' => 'john@example.com'], ['name' => 'John'])
User::updateOrCreate(['email' => 'john@example.com'], ['name' => 'John'])
User::upsert([...], ['email'], ['name'])

// Refresh & Reload
$user->fresh()
$user->refresh()
$user->replicate()

// Scopes
User::withoutGlobalScope(ActiveScope::class)->get()
User::withoutGlobalScopes()->get()
User::active()->get()  // Local scope

// Soft Deletes
$user->forceDelete()
$user->restore()
$user->trashed()
User::withTrashed()->get()
User::onlyTrashed()->get()

// Model Events Testing
User::creating(function ($user) {...})
User::created(function ($user) {...})
User::updating(function ($user) {...})
User::updated(function ($user) {...})
User::saving(function ($user) {...})
User::saved(function ($user) {...})
User::deleting(function ($user) {...})
User::deleted(function ($user) {...})
User::restoring(function ($user) {...})
User::restored(function ($user) {...})
$user->saveQuietly()  // Without events
```

**Model Attributes Testing:**
```php
// Accessors & Mutators
$user->full_name  // Accessor
$user->password = 'secret'  // Mutator

// Casting
protected $casts = [
    'is_admin' => 'boolean',
    'settings' => 'array',
    'birthday' => 'date',
    'created_at' => 'datetime:Y-m-d H:i:s',
];

// Hidden & Visible
$user->makeVisible(['password'])
$user->makeHidden(['email'])
$user->setVisible(['id', 'name'])
$user->setHidden(['password'])

// Appends
$user->append(['full_name'])
$user->setAppends(['full_name'])
```

**Model Serialization Testing:**
```php
$user->toArray()
$user->toJson()
$user->attributesToArray()
```

---

## 7. Eloquent Relationships Testing

### Relationship Types

**One-to-One (hasOne/belongsTo):**
```php
// Definition
public function phone(): HasOne
{
    return $this->hasOne(Phone::class);
}

public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

// Testing
$phone = $user->phone;
$user = $phone->user;
$user->phone()->create(['number' => '123-456']);
$phone->user()->associate($user);
$phone->user()->dissociate();
```

**One-to-Many (hasMany):**
```php
// Definition
public function posts(): HasMany
{
    return $this->hasMany(Post::class);
}

// Testing
$posts = $user->posts;
$post = $user->posts()->where('active', 1)->first();
$user->posts()->create(['title' => 'New Post']);
$user->posts()->save($post);
$user->posts()->saveMany([$post1, $post2]);

// Chaperone (prevent N+1)
$users = User::with([
    'posts' => fn($query) => $query->chaperone()
])->get();
```

**Has One of Many:**
```php
// Definition
public function latestPost(): HasOne
{
    return $this->hasOne(Post::class)->latestOfMany();
}

public function oldestPost(): HasOne
{
    return $this->hasOne(Post::class)->oldestOfMany();
}

public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'max');
}

// Testing
$latestPost = $user->latestPost;
```

**Has One/Many Through:**
```php
// Definition
public function deployments(): HasManyThrough
{
    return $this->hasManyThrough(Deployment::class, Environment::class);
}

// Fluent Syntax
return $this->through('environments')->has('deployments');
return $this->throughEnvironments()->hasDeployments();

// Testing
$deployments = $application->deployments;
```

**Many-to-Many (belongsToMany):**
```php
// Definition
public function roles(): BelongsToMany
{
    return $this->belongsToMany(Role::class);
}

// Testing
$roles = $user->roles;
$user->roles()->attach($roleId);
$user->roles()->attach($roleId, ['expires' => now()->addYear()]);
$user->roles()->detach($roleId);
$user->roles()->detach(); // Detach all
$user->roles()->sync([1, 2, 3]);
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);
$user->roles()->syncWithoutDetaching([1, 2, 3]);
$user->roles()->toggle([1, 2, 3]);
$user->roles()->updateExistingPivot($roleId, ['active' => false]);

// Pivot Access
foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}

// Pivot Methods
$this->belongsToMany(Role::class)->withPivot('active', 'created_by');
$this->belongsToMany(Role::class)->withTimestamps();
$this->belongsToMany(Role::class)->as('subscription');
$this->belongsToMany(Role::class)->wherePivot('approved', 1);
$this->belongsToMany(Role::class)->wherePivotIn('priority', [1, 2]);
$this->belongsToMany(Role::class)->wherePivotNull('expired_at');
$this->belongsToMany(Role::class)->orderByPivot('created_at', 'desc');
$this->belongsToMany(Role::class)->using(RoleUser::class);
```

**Polymorphic Relationships:**
```php
// One-to-One Polymorphic
public function imageable(): MorphTo
{
    return $this->morphTo();
}

public function image(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable');
}

// One-to-Many Polymorphic
public function commentable(): MorphTo
{
    return $this->morphTo();
}

public function comments(): MorphMany
{
    return $this->morphMany(Comment::class, 'commentable');
}

// Many-to-Many Polymorphic
public function tags(): MorphToMany
{
    return $this->morphToMany(Tag::class, 'taggable');
}

public function posts(): MorphToMany
{
    return $this->morphedByMany(Post::class, 'taggable');
}

// Testing
$image = $post->image;
$imageable = $image->imageable; // Post or User
$comments = $post->comments;
$tags = $post->tags;

// Custom Morph Types
Relation::enforceMorphMap([
    'post' => 'App\\Models\\Post',
    'video' => 'App\\Models\\Video',
]);
```

### Relationship Querying

```php
// Querying Relationships
$user->posts()->where('active', 1)->get();
$user->posts()->orderBy('created_at', 'desc')->get();

// Relationship Existence
Post::has('comments')->get();
Post::has('comments', '>=', 3)->get();
Post::has('comments.images')->get();
Post::whereHas('comments', function ($query) {
    $query->where('content', 'like', 'code%');
})->get();

// Relationship Absence
Post::doesntHave('comments')->get();
Post::whereDoesntHave('comments', function ($query) {
    $query->where('content', 'like', 'code%');
})->get();

// Many-to-Many Existence
$users = User::whereAttachedTo($role)->get();

// Inline Relationship Queries
$posts = Post::whereRelation('comments', 'is_approved', false)->get();
$posts = Post::whereRelation('comments', 'created_at', '>=', now()->subHour())->get();

// Morph To Queries
$comments = Comment::whereHasMorph('commentable', [Post::class, Video::class], function ($query) {
    $query->where('title', 'like', 'code%');
})->get();

$comments = Comment::whereMorphedTo('commentable', $post)->get();
```

### Eager Loading

```php
// Basic Eager Loading
$books = Book::with('author')->get();
$books = Book::with(['author', 'publisher'])->get();

// Nested Eager Loading
$books = Book::with('author.contacts')->get();
$books = Book::with([
    'author' => [
        'contacts',
        'publisher',
    ],
])->get();

// Constraining Eager Loads
$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%code%');
}])->get();

// Lazy Eager Loading
$books = Book::all();
$books->load('author', 'publisher');
$books->loadMissing('author');

// Relationship Counting
$posts = Post::withCount('comments')->get();
$posts = Post::withCount([
    'comments',
    'comments as pending_comments_count' => function ($query) {
        $query->where('approved', false);
    },
])->get();

// Other Aggregates
$posts = Post::withSum('comments', 'votes')->get();
$posts = Post::withMax('comments', 'votes')->get();
$posts = Post::withMin('comments', 'votes')->get();
$posts = Post::withAvg('comments', 'votes')->get();
$posts = Post::withExists('comments')->get();

// Preventing Lazy Loading
Model::preventLazyLoading(! app()->isProduction());

// Automatic Eager Loading
Model::automaticallyEagerLoadRelationships();
```

---

## 8. Eloquent Factories

### Factory Definition

**Test Edilebilir Yapılar:**
```php
// Factory Creation
User::factory()->create()
User::factory()->make()
User::factory()->count(3)->create()

// Factory States
User::factory()->active()->create()
User::factory()->suspended()->create()
User::factory()->state(['is_admin' => true])->create()

// Factory Sequences
User::factory()->count(3)->sequence(
    ['is_admin' => true],
    ['is_admin' => false],
)->create()

User::factory()->count(3)->state(new Sequence(
    fn ($sequence) => ['role' => $sequence->index % 2 === 0 ? 'admin' : 'user'],
))->create()

// Factory Callbacks
User::factory()
    ->afterMaking(function ($user) {
        // ...
    })
    ->afterCreating(function ($user) {
        // ...
    })
    ->create()

// Factory Relationships
User::factory()
    ->has(Post::factory()->count(3))
    ->create()

User::factory()
    ->for(Company::factory())
    ->create()

User::factory()
    ->hasAttached(Role::factory()->count(3))
    ->create()

// Magic Relationship Methods
User::factory()->hasPosts(3)->create()
User::factory()->forCompany()->create()

// Factory Recycling
$users = User::factory()->count(3)->recycle()->create();
```

**Factory Class Testing:**
```php
public function definition(): array
{
    return [
        'name' => fake()->name(),
        'email' => fake()->unique()->safeEmail(),
    ];
}

public function admin(): static
{
    return $this->state(fn (array $attributes) => [
        'is_admin' => true,
    ]);
}

public function configure(): static
{
    return $this->afterMaking(function (User $user) {
        //
    })->afterCreating(function (User $user) {
        //
    });
}
```

---

## 9. Routing & Middleware Testing

### Routing

**Test Edilebilir Yapılar:**
```php
// Route Definition
Route::get('/users', [UserController::class, 'index']);
Route::post('/users', [UserController::class, 'store']);
Route::put('/users/{user}', [UserController::class, 'update']);
Route::patch('/users/{user}', [UserController::class, 'update']);
Route::delete('/users/{user}', [UserController::class, 'destroy']);
Route::match(['get', 'post'], '/', function () {...});
Route::any('/', function () {...});

// Route Parameters
Route::get('/users/{id}', function ($id) {...});
Route::get('/posts/{post}/comments/{comment}', function ($post, $comment) {...});
Route::get('/users/{name?}', function ($name = 'Guest') {...});
Route::get('/user/{id}', function ($id) {...})->where('id', '[0-9]+');
Route::get('/user/{name}', function ($name) {...})->whereAlpha('name');
Route::get('/user/{name}', function ($name) {...})->whereAlphaNumeric('name');
Route::get('/user/{id}/{name}', function ($id, $name) {...})
    ->whereNumber('id')->whereAlpha('name');

// Named Routes
Route::get('/user/profile', function () {...})->name('profile');
$url = route('profile');
$url = route('profile', ['id' => 1]);
return redirect()->route('profile');

// Route Groups
Route::prefix('admin')->group(function () {...});
Route::middleware(['auth', 'verified'])->group(function () {...});
Route::name('admin.')->group(function () {...});
Route::domain('{account}.example.com')->group(function () {...});

// Route Model Binding
Route::get('/users/{user}', function (User $user) {...});
Route::get('/users/{user:slug}', function (User $user) {...});
Route::scopeBindings()->group(function () {...});
Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {...})
    ->scopeBindings();

// Fallback Routes
Route::fallback(function () {...});

// Rate Limiting
Route::middleware('throttle:60,1')->group(function () {...});
Route::middleware('throttle:uploads')->group(function () {...});
```

### Middleware

**Test Edilebilir Yapılar:**
```php
// Middleware Definition
public function handle(Request $request, Closure $next): Response
{
    if ($request->input('token') !== 'my-secret-token') {
        return redirect('home');
    }
    return $next($request);
}

// Terminable Middleware
public function terminate(Request $request, Response $response): void
{
    // Perform action after response
}

// Middleware Registration
->withMiddleware(function (Middleware $middleware) {
    $middleware->append(EnsureTokenIsValid::class);
    $middleware->prepend(EnsureTokenIsValid::class);
    $middleware->group('web', [EnsureTokenIsValid::class]);
    $middleware->alias(['token' => EnsureTokenIsValid::class]);
})

// Middleware Groups
Route::middleware(['web'])->group(function () {...});
Route::middleware(['auth', 'verified'])->group(function () {...});

// Testing Middleware
$this->withoutMiddleware()
$this->withoutMiddleware(VerifyCsrfToken::class)
$this->withMiddleware(EnsureTokenIsValid::class)
```

---

## 10. Validation Testing

### Validation Rules

**Test Edilebilir Yapılar:**
```php
// Request Validation
$validated = $request->validate([
    'title' => 'required|unique:posts|max:255',
    'body' => 'required',
    'publish_at' => 'nullable|date',
]);

$request->validateWithBag('post', [
    'title' => 'required|max:255',
]);

// Array Rule Syntax
$validated = $request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);

// Nested Attributes
$request->validate([
    'title' => 'required|unique:posts|max:255',
    'author.name' => 'required',
    'author.description' => 'required',
]);

// Form Request
class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return Gate::allows('create', Post::class);
    }

    public function rules(): array
    {
        return [
            'title' => 'required|unique:posts|max:255',
            'body' => 'required',
        ];
    }

    public function messages(): array
    {
        return [
            'title.required' => 'A title is required',
        ];
    }

    public function attributes(): array
    {
        return [
            'email' => 'email address',
        ];
    }

    public function after(): array
    {
        return [
            function (Validator $validator) {
                if ($this->somethingElseIsInvalid()) {
                    $validator->errors()->add('field', 'Something is wrong!');
                }
            }
        ];
    }
}

// Manual Validation
$validator = Validator::make($request->all(), [
    'title' => 'required|unique:posts|max:255',
    'body' => 'required',
]);

if ($validator->fails()) {
    return redirect('post/create')
        ->withErrors($validator)
        ->withInput();
}

// Custom Rules
use Illuminate\Contracts\Validation\Rule;

class Uppercase implements Rule
{
    public function passes($attribute, $value): bool
    {
        return strtoupper($value) === $value;
    }

    public function message(): string
    {
        return 'The :attribute must be uppercase.';
    }
}

// Closure Rules
$request->validate([
    'title' => [
        'required',
        'max:255',
        function ($attribute, $value, $fail) {
            if ($value === 'foo') {
                $fail('The '.$attribute.' is invalid.');
            }
        },
    ],
]);
```

**Validation Assertions (HTTP Tests):**
```php
$response->assertValid($keys = null)
$response->assertInvalid($keys = null, $errorBag = 'default')
$response->assertJsonValidationErrors($keys, $responseKey = 'errors')
$response->assertJsonMissingValidationErrors($keys = null)
$response->assertSessionHasErrors($keys = [], $format = null, $errorBag = 'default')
$response->assertSessionHasNoErrors()
```

---

## 11. Authentication & Authorization Testing

### Authentication

**Test Edilebilir Yapılar:**
```php
// Authentication Attempts
Auth::attempt(['email' => $email, 'password' => $password])
Auth::attempt(['email' => $email, 'password' => $password], $remember)

// Manual Login
Auth::login($user)
Auth::login($user, $remember = true)
Auth::loginUsingId($id, $remember = true)
Auth::once($credentials)

// Logout
Auth::logout()

// Authentication Check
Auth::check()
Auth::guest()
Auth::id()
Auth::user()

// Guards
Auth::guard('api')->attempt($credentials)
Auth::guard('web')->user()

// Password Confirmation
$request->validate(['password' => 'current_password'])

// Email Verification
$user->hasVerifiedEmail()
$user->markEmailAsVerified()
event(new Verified($user))
```

**Authentication Testing Helpers:**
```php
// Acting as User
$this->actingAs($user)
$this->actingAs($user, 'api')
$this->be($user)

// Sanctum Testing
Sanctum::actingAs($user, ['*'])
Sanctum::actingAs($user, ['view-flights'])

// Authentication Assertions
$this->assertAuthenticated()
$this->assertGuest()
$this->assertAuthenticatedAs($user)
$this->assertAuthenticatedAs($user, 'api')
$this->assertCredentials(['email' => 'test@example.com', 'password' => 'secret'])
$this->assertInvalidCredentials(['email' => 'wrong@example.com'])
```

### Authorization

**Test Edilebilir Yapılar:**
```php
// Gates
Gate::define('update-post', fn($user, $post) => $user->id === $post->user_id)
Gate::allows('update-post', $post)
Gate::denies('update-post', $post)
Gate::authorize('update-post', $post)
Gate::any(['update-post', 'delete-post'], $post)
Gate::none(['update-post', 'delete-post'], $post)
Gate::check('update-post', $post)
Gate::forUser($user)->allows('update-post', $post)
Gate::before(function ($user, $ability) {...})
Gate::after(function ($user, $ability, $result, $arguments) {...})

// Policies
$user->can('update', $post)
$user->cannot('update', $post)
$user->canAny(['update', 'delete'], $post)
Gate::allows('update', $post)
Gate::denies('update', $post)

// Policy Methods
public function view(User $user, Post $post): bool
public function viewAny(User $user): bool
public function create(User $user): bool
public function update(User $user, Post $post): bool
public function delete(User $user, Post $post): bool
public function restore(User $user, Post $post): bool
public function forceDelete(User $user, Post $post): bool

// Middleware
Route::middleware('can:update,post')->group(function () {...})
Route::get('/post/{post}', function (Post $post) {...})->can('update', 'post')

// Blade Directives
@can('update', $post)
@endcan
@cannot('update', $post)
@endcannot
@canany(['update', 'delete'], $post)
@endcanany
```

**Authorization Testing:**
```php
$this->assertTrue(Gate::allows('update-post', $post))
$this->assertFalse(Gate::denies('update-post', $post))
$this->assertTrue($user->can('update', $post))
$this->assertFalse($user->cannot('update', $post))

$response = $this->actingAs($user)->get('/post/'.$post->id.'/edit');
$response->assertForbidden();  // If unauthorized
$response->assertOk();         // If authorized
```

---

## 12. Events & Listeners Testing

### Events

**Test Edilebilir Yapıları:**
```php
// Event Dispatching
event(new OrderShipped($order))
Event::dispatch(new OrderShipped($order))
OrderShipped::dispatch($order)

// Event Discovery
class EventServiceProvider extends ServiceProvider
{
    protected $listen = [
        OrderShipped::class => [
            SendShipmentNotification::class,
        ],
    ];
}

// Event Subscribers
protected $subscribe = [
    UserEventSubscriber::class,
];

class UserEventSubscriber
{
    public function handleUserLogin($event) {}
    public function handleUserLogout($event) {}

    public function subscribe($events)
    {
        $events->listen(
            'Illuminate\Auth\Events\Login',
            [UserEventSubscriber::class, 'handleUserLogin']
        );
    }
}

// Queued Listeners
class SendShipmentNotification implements ShouldQueue
{
    use Queueable;
}
```

**Event Testing:**
```php
Event::fake()
Event::fake([OrderShipped::class])
Event::fakeFor(function () {
    event(new OrderShipped($order));
})

// Assertions
Event::assertDispatched(OrderShipped::class)
Event::assertDispatched(OrderShipped::class, function ($event) use ($order) {
    return $event->order->id === $order->id;
})
Event::assertDispatchedTimes(OrderShipped::class, 3)
Event::assertNotDispatched(OrderCancelled::class)
Event::assertNothingDispatched()
Event::assertListening(OrderShipped::class, SendShipmentNotification::class)
```

---

## 13. Queue & Jobs Testing

### Jobs

**Test Edilebilir Yapılar:**
```php
// Job Dispatching
ProcessPodcast::dispatch($podcast)
ProcessPodcast::dispatchIf($condition, $podcast)
ProcessPodcast::dispatchUnless($condition, $podcast)
ProcessPodcast::dispatchSync($podcast)
ProcessPodcast::dispatchAfterResponse($podcast)
dispatch(new ProcessPodcast($podcast))

// Job Chains
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->dispatch()

Bus::chain([...])
    ->onConnection('redis')
    ->onQueue('podcasts')
    ->dispatch()

// Job Batches
Bus::batch([
    new ProcessPodcast($podcast1),
    new ProcessPodcast($podcast2),
    new ProcessPodcast($podcast3),
])->dispatch()

Bus::batch([...])
    ->then(function (Batch $batch) {...})
    ->catch(function (Batch $batch, Throwable $e) {...})
    ->finally(function (Batch $batch) {...})
    ->dispatch()

// Job Middleware
public function middleware(): array
{
    return [
        new RateLimited('backups'),
        new WithoutOverlapping($this->user->id),
        new ThrottlesExceptions(10, 5 * 60),
        Skip::when($condition),
    ];
}

// Job Properties
public int $tries = 5;
public int $maxExceptions = 3;
public int $timeout = 120;
public bool $failOnTimeout = true;

public function retryUntil(): DateTime
{
    return now()->addMinutes(30);
}

// Unique Jobs
class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    public $uniqueFor = 3600;

    public function uniqueId(): string
    {
        return $this->product->id;
    }
}

// Encrypted Jobs
class UpdateSearchIndex implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

**Queue Testing:**
```php
Queue::fake()
Queue::fake([ProcessPodcast::class])

// Assertions
Queue::assertPushed(ProcessPodcast::class)
Queue::assertPushed(ProcessPodcast::class, function ($job) use ($podcast) {
    return $job->podcast->id === $podcast->id;
})
Queue::assertPushedTimes(ProcessPodcast::class, 3)
Queue::assertPushedOn('queue-name', ProcessPodcast::class)
Queue::assertPushedWithChain(ProcessPodcast::class, [
    OptimizePodcast::class,
    ReleasePodcast::class,
])
Queue::assertPushedWithoutChain(ProcessPodcast::class)
Queue::assertNotPushed(AnotherJob::class)
Queue::assertNothingPushed()
Queue::assertCount(3)

// Bus Testing
Bus::fake()
Bus::fake([ProcessPodcast::class])

// Assertions
Bus::assertDispatched(ProcessPodcast::class)
Bus::assertDispatched(ProcessPodcast::class, function ($job) use ($podcast) {
    return $job->podcast->id === $podcast->id;
})
Bus::assertDispatchedTimes(ProcessPodcast::class, 3)
Bus::assertNotDispatched(AnotherJob::class)
Bus::assertNothingDispatched()
Bus::assertDispatched(ProcessPodcast::class, function ($job) {
    return $job->connection === 'redis';
})
Bus::assertChained([
    ProcessPodcast::class,
    OptimizePodcast::class,
    ReleasePodcast::class,
])
Bus::assertDispatchedWithoutChain(ProcessPodcast::class)
Bus::assertBatched(function ($batch) {
    return $batch->jobs->count() === 3;
})
Bus::assertDispatchedSync(ProcessPodcast::class)
Bus::assertDispatchedAfterResponse(ProcessPodcast::class)
```

---

## 14. Mail & Notifications Testing

### Mail

**Test Edilebilir Yapılar:**
```php
// Sending Mail
Mail::to($user)->send(new OrderShipped($order))
Mail::to($user)->queue(new OrderShipped($order))
Mail::to($user)->later(now()->addMinutes(10), new OrderShipped($order))

// Mailable Class
class OrderShipped extends Mailable
{
    public function envelope(): Envelope
    {
        return new Envelope(
            subject: 'Order Shipped',
        );
    }

    public function content(): Content
    {
        return new Content(
            view: 'emails.orders.shipped',
        );
    }

    public function attachments(): array
    {
        return [
            Attachment::fromPath('/path/to/file'),
        ];
    }
}

// Markdown Mailables
return new Content(
    markdown: 'emails.orders.shipped',
);
```

**Mail Testing:**
```php
Mail::fake()
Mail::fake([OrderShipped::class])

// Assertions
Mail::assertSent(OrderShipped::class)
Mail::assertSent(OrderShipped::class, function ($mail) use ($user) {
    return $mail->hasTo($user->email) &&
           $mail->order->id === $this->order->id;
})
Mail::assertSent(OrderShipped::class, 3)
Mail::assertNotSent(AnotherMailable::class)
Mail::assertNothingSent()
Mail::assertQueued(OrderShipped::class)
Mail::assertQueued(OrderShipped::class, function ($mail) use ($user) {
    return $mail->hasTo($user->email);
})
Mail::assertNotQueued(OrderShipped::class)
Mail::assertNothingQueued()
Mail::assertNothingOutgoing()
```

### Notifications

**Test Edilebilir Yapılar:**
```php
// Sending Notifications
$user->notify(new InvoicePaid($invoice))
Notification::send($users, new InvoicePaid($invoice))

// Notification Channels
public function via($notifiable): array
{
    return ['mail', 'database', 'broadcast', 'vonage', 'slack'];
}

// Mail Notifications
public function toMail($notifiable): MailMessage
{
    return (new MailMessage)
        ->subject('Invoice Paid')
        ->line('Your invoice has been paid!')
        ->action('View Invoice', url('/invoices/'.$this->invoice->id))
        ->line('Thank you for using our application!');
}

// Database Notifications
$user->notifications
$user->unreadNotifications
$user->notifications()->where('type', InvoicePaid::class)->get()
$notification->markAsRead()
$user->unreadNotifications->markAsRead()

// Broadcast Notifications
public function toBroadcast($notifiable): BroadcastMessage
{
    return new BroadcastMessage([
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ]);
}
```

**Notification Testing:**
```php
Notification::fake()
Notification::fake([InvoicePaid::class])

// Assertions
Notification::assertSentTo($user, InvoicePaid::class)
Notification::assertSentTo($user, InvoicePaid::class, function ($notification) use ($invoice) {
    return $notification->invoice->id === $invoice->id;
})
Notification::assertSentTo([$user], InvoicePaid::class)
Notification::assertSentTimes(InvoicePaid::class, 3)
Notification::assertNotSentTo($user, AnotherNotification::class)
Notification::assertNothingSent()
Notification::assertNothingSentTo($user)
Notification::assertSentOnDemand(InvoicePaid::class)
Notification::assertSentOnDemandTimes(InvoicePaid::class, 3)
Notification::assertTimesSent(2, InvoicePaid::class)
Notification::assertCount(3)
```

---

## 15. Cache & Storage Testing

### Cache

**Test Edilebilir Yapılar:**
```php
// Cache Operations
Cache::get('key')
Cache::get('key', 'default')
Cache::put('key', 'value', $seconds)
Cache::put('key', 'value', now()->addMinutes(10))
Cache::forever('key', 'value')
Cache::remember('key', $seconds, function () {
    return DB::table('users')->get();
})
Cache::rememberForever('key', function () {
    return DB::table('users')->get();
})
Cache::forget('key')
Cache::flush()
Cache::increment('key')
Cache::decrement('key')
Cache::pull('key')
Cache::add('key', 'value', $seconds)  // Only if doesn't exist
Cache::has('key')
Cache::missing('key')

// Atomic Locks
$lock = Cache::lock('foo', 10)
$lock->get(function () {
    // Lock acquired...
})
$lock->block(5, function () {
    // Wait up to 5 seconds...
})
$lock->release()

// Tags
Cache::tags(['people', 'artists'])->put('John', $john, $seconds)
Cache::tags(['people', 'artists'])->get('John')
Cache::tags('people')->flush()
```

**Cache Testing:**
```php
Cache::shouldReceive('get')
    ->once()
    ->with('key')
    ->andReturn('value')

Cache::shouldReceive('put')
    ->once()
    ->with('key', 'value', 60)

Cache::shouldReceive('remember')
    ->once()
    ->andReturn('cached-value')
```

### Storage

**Test Edilebilir Yapılar:**
```php
// File Operations
Storage::disk('local')->put('file.txt', 'Contents')
Storage::disk('s3')->get('file.txt')
Storage::disk('local')->exists('file.txt')
Storage::disk('local')->missing('file.txt')
Storage::disk('local')->size('file.txt')
Storage::disk('local')->lastModified('file.txt')
Storage::disk('local')->delete('file.txt')
Storage::disk('local')->delete(['file1.txt', 'file2.txt'])
Storage::disk('local')->copy('old.txt', 'new.txt')
Storage::disk('local')->move('old.txt', 'new.txt')

// File Uploads
$path = $request->file('avatar')->store('avatars')
$path = $request->file('avatar')->storeAs('avatars', $filename)
$path = $request->file('avatar')->storePublicly('avatars', 's3')

// URLs
Storage::url('file.txt')
Storage::temporaryUrl('file.txt', now()->addMinutes(5))
Storage::download('file.txt')
Storage::download('file.txt', $name, $headers)

// Directories
Storage::files($directory)
Storage::allFiles($directory)
Storage::directories($directory)
Storage::allDirectories($directory)
Storage::makeDirectory($directory)
Storage::deleteDirectory($directory)

// Visibility
Storage::setVisibility('file.txt', 'public')
Storage::getVisibility('file.txt')
```

**Storage Testing:**
```php
Storage::fake('local')
Storage::fake('s3')
Storage::fake() // Fake default disk

// Assertions
Storage::assertExists('file.txt')
Storage::assertMissing('file.txt')
Storage::assertDirectoryEmpty('path')
Storage::disk('local')->assertExists('avatars/avatar.jpg')
Storage::disk('s3')->assertMissing('old-file.jpg')

// File Upload Testing
$file = UploadedFile::fake()->image('photo.jpg')
$file = UploadedFile::fake()->image('photo.jpg', $width, $height)
$file = UploadedFile::fake()->create('document.pdf', $sizeInKilobytes)

$response = $this->post('/upload', [
    'attachment' => $file,
]);

Storage::disk('s3')->assertExists($file->hashName());
```

---

## 16. Helpers & Collections Testing

### Array & String Helpers

**Test Edilebilir Yapılar:**
```php
// Array Helpers
Arr::accessible($value)
Arr::add($array, $key, $value)
Arr::collapse($array)
Arr::crossJoin(...$arrays)
Arr::divide($array)
Arr::dot($array)
Arr::except($array, $keys)
Arr::exists($array, $key)
Arr::first($array, callable $callback = null, $default = null)
Arr::flatten($array)
Arr::forget(&$array, $keys)
Arr::get($array, $key, $default = null)
Arr::has($array, $keys)
Arr::hasAny($array, $keys)
Arr::isAssoc(array $array)
Arr::isList(array $array)
Arr::last($array, callable $callback = null, $default = null)
Arr::only($array, $keys)
Arr::pluck($array, $value, $key = null)
Arr::prepend($array, $value, $key = null)
Arr::pull(&$array, $key, $default = null)
Arr::query($array)
Arr::random($array, $number = null)
Arr::set(&$array, $key, $value)
Arr::shuffle($array)
Arr::sort($array, $callback = null)
Arr::where($array, callable $callback)
Arr::wrap($value)

// String Helpers
Str::after($subject, $search)
Str::afterLast($subject, $search)
Str::before($subject, $search)
Str::beforeLast($subject, $search)
Str::camel($value)
Str::contains($haystack, $needles)
Str::containsAll($haystack, array $needles)
Str::endsWith($haystack, $needles)
Str::finish($value, $cap)
Str::is($pattern, $value)
Str::isUuid($value)
Str::kebab($value)
Str::limit($value, $limit = 100, $end = '...')
Str::lower($value)
Str::upper($value)
Str::title($value)
Str::plural($value, $count = 2)
Str::singular($value)
Str::random($length = 16)
Str::replace($search, $replace, $subject)
Str::slug($title, $separator = '-')
Str::snake($value, $delimiter = '_')
Str::startsWith($haystack, $needles)
Str::studly($value)
Str::substr($string, $start, $length = null)
Str::ucfirst($string)
Str::uuid()
Str::orderedUuid()
Str::words($value, $words = 100, $end = '...')

// Stringable (Fluent)
str('hello world')->upper()->limit(5)
str('hello')->append(' world')
str('   hello  ')->trim()->ucfirst()
```

### Collections

**Test Edilebilir Yapılar:**
```php
// Collection Creation
collect([1, 2, 3])
Collection::make([1, 2, 3])

// Transformation Methods
$collection->map(function ($item) {...})
$collection->filter(function ($item) {...})
$collection->reduce(function ($carry, $item) {...}, $initial)
$collection->transform(function ($item) {...})
$collection->pluck('email')
$collection->keys()
$collection->values()
$collection->groupBy('type')
$collection->keyBy('id')
$collection->sortBy('price')
$collection->sortByDesc('price')
$collection->unique('id')
$collection->duplicates('email')

// Aggregation
$collection->sum()
$collection->sum('price')
$collection->avg('price')
$collection->median('price')
$collection->mode('price')
$collection->min('price')
$collection->max('price')
$collection->count()

// Conditional Methods
$collection->when($condition, function ($collection) {...})
$collection->unless($condition, function ($collection) {...})
$collection->whereIn('price', [100, 200])
$collection->whereNotIn('price', [100, 200])
$collection->whereBetween('price', [100, 200])
$collection->whereNotBetween('price', [100, 200])
$collection->whereNull('deleted_at')
$collection->whereNotNull('deleted_at')

// Higher Order Messages
$collection->each->markAsRead()
$collection->filter->isActive()
$collection->map->toArray()

// Testing Collections
$this->assertCount(3, $collection)
$this->assertTrue($collection->contains('foo'))
$this->assertEquals([1, 2, 3], $collection->toArray())
```

---

## Test Özeti ve En İyi Pratikler

### Test Organizasyonu

```php
tests/
├── Feature/           // Integration tests
│   ├── Http/
│   ├── Auth/
│   └── Console/
├── Unit/              // Unit tests
│   ├── Models/
│   ├── Services/
│   └── Helpers/
└── TestCase.php       // Base test class
```

### Test İsimlendirme Konvansiyonları

```php
// Feature Tests
test_user_can_create_a_post()
test_admin_can_delete_any_post()
test_guest_cannot_access_dashboard()

// Unit Tests
test_it_validates_email()
test_it_throws_exception_for_invalid_data()
test_it_returns_correct_total()
```

### Yaygın Test Senaryoları

**CRUD Testing:**
```php
public function test_user_can_view_posts()
public function test_user_can_create_post()
public function test_user_can_update_their_post()
public function test_user_can_delete_their_post()
public function test_user_cannot_delete_others_post()
```

**API Testing:**
```php
public function test_api_returns_posts_list()
public function test_api_creates_post_with_valid_data()
public function test_api_returns_422_for_invalid_data()
public function test_api_requires_authentication()
public function test_api_rate_limiting_works()
```

**Integration Testing:**
```php
public function test_checkout_process_works_end_to_end()
public function test_order_creation_sends_notification()
public function test_payment_failure_rolls_back_order()
```

---

## Performans ve Optimizasyon

### Test Hızlandırma

```php
// In-memory SQLite kullanımı
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>

// Parallel Test Execution
php artisan test --parallel

// Test Filtreleme
php artisan test --filter=UserTest
php artisan test --testsuite=Feature
```

### Test Coverage

```php
php artisan test --coverage
php artisan test --coverage --min=80
```

---

## Sonuç

Bu doküman Laravel 12'nin tüm test edilebilir yapılarını kapsamlı şekilde listelemektedir. Her özellik için:

1. **Test edilebilir yapılar** tanımlanmıştır
2. **Test yaklaşımları** gösterilmiştir
3. **Assertions** listelenmiştir
4. **En iyi pratikler** örneklendirilmiştir

Laravel'in güçlü test altyapısı sayesinde, uygulamanızın her bir parçası için güvenilir testler yazabilirsiniz.

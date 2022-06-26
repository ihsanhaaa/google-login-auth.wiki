use App\Http\Controllers\UserController;

    Route::get('/login', [UserController::class, 'login'])->name('login');

    Route::get('login/admin', [AuthenticatedSessionController::class, 'create'])
                ->name('login.admin');
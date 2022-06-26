use Illuminate\Database\Eloquent\SoftDeletes;

use HasApiTokens, HasFactory, Notifiable, SoftDeletes;

protected $fillable = [
        'name',
        'email',
        'password',
        'avatar',
        'phone',
        'is_admin',
        'email_verified_at',
    ];
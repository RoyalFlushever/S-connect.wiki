### Step one - 
`php artisan make:seed MemberInvitationSeeder`
### Step two - In DatabaseSeeder.php add line to run method:
`$this->call(MemberInvitationSeeder::class);`
### Step three - 
`composer dump-autoload`
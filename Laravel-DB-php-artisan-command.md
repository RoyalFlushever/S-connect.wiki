<h2>Generating Migrations</h2>
To create a migration, use the make:migration Artisan command:

`php artisan make:migration create_users_table`

The --table and --create options may also be used to indicate the name of the table and whether the migration will be creating a new table. These options pre-fill the generated migration stub file with the specified table:

`php artisan make:migration create_users_table --create=users`

`php artisan make:migration add_votes_to_users_table --table=users`

<h2>Forcing Migrations To Run In Production</h2>
`php artisan migrate --force`

<h2>Rolling Back Migrations</h2>
`php artisan migrate:rollback`

<h2>Refresh the database and run all database seeds...</h2>
`php artisan migrate:refresh --seed`
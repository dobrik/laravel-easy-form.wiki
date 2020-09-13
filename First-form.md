### Preparation steps

**To create a CRUD operations you only need to**:

1. Prepare your controller actions (see below).
2. Write array of configuration for your form.
3. Write validation [FormRequest]
4. Prepare your Eloquent model fillable fields.
5. Prepare routes.

### Controller actions

Your create action might look like this:
```php
    public function create()
    {
        $form = \EasyForm::create('page')->setAction(route('page.store'));
        return view('form.template')->with(['form' => $form]);
    }
```

Your store action might look like this:
```php
    public function store(StorePageRequest $request)
    {
        Page::create($request->validated());

        $request->session()->flash('status', 'Page was created successful!');
        return redirect('page.list');
    }
```
Your store and update action method might use DataMapper if you need to handle data before save data in eloquent model.

Your edit action might look like this:
```php
    public function edit(Page $page)
    {
        $form = \EasyForm::create('page', new EloquentDataMapper($page))
                    ->setAction(route('page.update', ['page' => $page]))
                    ->setMethod('PUT');
        return view('form.template')->with(['form' => $form]);
    }
```

Your update action might look like this:
```php
    public function update(StorePageRequest $request, Page $page)
    {
        $page->update($request->validated());

        $request->session()->flash('status', 'Page was updated successful!');
        return redirect('page.list');
    }
```

As you can see different between create and edit actions in using data mapper and data source, it's need for filling your form with data of existing eloquent model. And form action method.

### Form configuration

As example your page form configuration can looks like:
```php
    'page' => [
        'child' => [
            [
                'type' => 'Input:text',
                'title' => 'Title',
                'name' => 'title',
            ],
            [
                'type' => 'Input:text',
                'title' => 'Slug',
                'name' => 'slug',
            ],
            [
                'type' => 'Input:checkbox',
                'name' => 'published',
                'title' => 'Published',
            ],
            [
                'name' => 'description',
                'title' => 'Description',
                'type' => 'Textarea',
            ],
            [
                'title' => 'Save',
                'type' => 'Button',
                'class' => 'btn btn-success'
            ]
        ]
    ]
```

As you can see, `page` form configuration contains only `child` key, this key handled by `\Dobrik\LaravelEasyForm\Handlers\ChildHandler`.
Each array of `child` array is form element, each of them contains `Title` label which be displayed under input, `name` which be placed to input `name` attribute. Type is a key of `aliases.php` `html` key. Additionally type be exploded by `:` and part after be placed as `type`.

You can use bootstrap or some bootstrap admin panels and your form should looks like:
![First form](https://raw.githubusercontent.com/dobrik/laravel-easy-form/master/docs/content/images/first_form.jpg)

### Validation

You can create the Form validation object using Laravel documentation (https://laravel.com/docs/7.x/validation#form-request-validation) or other validation. When validation fails and returns user back to your form with old input values, they will be placed into each input automatically by `\Dobrik\LaravelEasyForm\Handlers\OldValueHandler`.


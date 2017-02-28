# Basic Concepts

![Admin-panel](http://markpurser.co.uk/laravel-crudkit-docs/laravel-crudkit-admin-panel.png)

*laravel-crudkit* is a frontend to your SQL database. In a similar vein to most CRUD tools, the user can view, create, update and delete database records. It is designed for editing the data without the need for administration of the underlying database.
- Great presentation using the AdminLTE template.
- Configurable so the end user sees what you want them to see.
- Fully customizable summary view of each table.
- The handling of many-to-many relationships means that users do not have to edit any link tables.

The frontend is defined by using a simple PHP fluent interface. The interface contains two primary classes: table descriptors and page descriptors. Table descriptors let you define the data contents of each of your tables.

```php
$authorTable = (new TableDescriptor('author', 'Author'))
    ->addColumn('firstname', 'First Name', 'string', ['required' => true, 'max' => 255])
    ->addColumn('lastname', 'Last Name', 'string', ['required' => true, 'max' => 255])
    ->addColumn('active', 'Active', 'boolean')
    ->addTimestamps()
    ->addSoftDelete();
```

Page descriptors let you define what the user sees in the summary view along with any custom callbacks

```php
(new PageDescriptor('Author'))
    ->addTable($authorTable)
    ->setSummaryColumns(['lastname', 'firstname', 'active'])

    ->setInitialValuesCallback(function ($columns) {
        $columns['active']->data = 1;
        return $columns;
    }),
```

As you've probably realised, customisation is a primary design focus of *laravel-crudkit*.


# Relationships

## Many-to-many

![Many-to-many](http://markpurser.co.uk/laravel-crudkit-docs/laravel-crudkit-manytomany.png)

Many-to-many relationships are defined in an intuitive way and are easy to set up; many-to-one's are very similar. Firstly you need a link table. As usual it contains two foreign keys; the first one constrained to the primary key of the master table and the second to the primary key of the relation table. You don't need to define the link table using a table descriptor but it does need to be present in the database.

Suppose you wanted to set up a many-to-many between the Author table and a new Title table. Firstly define the Title table:

```php
$titleTable = (new TableDescriptor('title', 'Title'))
    ->addColumn('title', 'Title', 'string', ['required' => true, 'max' => 255])
    ->addColumn('description', 'Description', 'textarea', ['max' => 65535])
    ->addColumn('price', 'Price', 'price', ['required' => true])
    ->addColumn('genre', 'Genre', 'enum', ['required' => true, 'enum' => ['Travel', 'Crime', 'Romance', 'Computing', 'Horror']])
    ->addColumn('tag', 'Tag', 'editabledropdown')
    ->addColumn('rating', 'Rating', 'percentage')
    ->addColumn('pub_date', 'Publish Date', 'datetime', ['required' => true]);
```

Now define the relationship to the Author table:

```php
$authorTable
    ->addManyToMany($titleTable, "title", "author_title", "author_id", "title_id");
```

Easy. Of course, you can also define the relationship in the opposite direcion, or both at the same time. For more details, see the many-to-many section.

## One-to-many

*laravel-crudkit* has an experimental feature. You can add multiple tables to a page and create a database View that links them together.

```php
$productTable = (new TableDescriptor('product', 'Product'))
    ->addColumn('name', 'Name', 'string')
    ->addColumn('description', 'Description', 'string');

$priceTable = (new TableDescriptor('price', 'Price'))
    ->addColumn('price', 'Price', 'price');

(new PageDescriptor('Products'))
    ->setViewTableName('my_product_view')
	->addTable($productTable)
	->addTable($priceTable)

    ->setSummaryColumns(['name', 'price'])
	),
```

The View can be put together by whatever SQL you like including joins. The user is still able to create, view and update as though it is one table. This is thanks to MySQL ability to update views across multiple underlying tables, subject to some constraints (see http://dev.mysql.com/doc/refman/5.7/en/view-updatability.html). 

Note that it has only been tested on MySQL and the delete function may not work.


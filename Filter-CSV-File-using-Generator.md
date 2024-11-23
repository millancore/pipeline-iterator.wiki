

Generator to read Lines
```php
function readLines() : Generator
{
    $file = fopen(__DIR__.'/data.csv', 'r');
    while (($data = fgetcsv($file)) !== false) {
            yield Record::fromArray($data);
    }
    fclose($file);
}
```

Age Filter

```php
class AgeFilter extends FilterIterator {

    public function __construct(
        Iterator $iterator,
        private readonly int $age
    ) {
        parent::__construct($iterator);
    }

    public function accept(): bool
    {
        return $this->current()->age == $this->age;
    }
}
```

Gender Filter

```php
class GenderFilter extends FilterIterator {

    public function __construct(
        Iterator $iterator,
        private readonly string $gender
    ) {
        parent::__construct($iterator);
    }

    public function accept(): bool
    {
        return $this->current()->gender == $this->gender;
    }
}
```

Using Pipeline Filter Iterator

```php
$iterator = PipelineFilterIterator::create(readLines())
    ->filter(GenderFilter::class, 'F')
    ->filter(AgeFilter::class, 18);

foreach ($iterator as $record) {
    echo $record->name.PHP_EOL;
}
```







# Router

Router is a part of Hope\Http Library

# Configuration
```php
$router = new \Hope\Http\Router();

// Use setConfig method
$router->setConfig([
    'mode' => \Hope\Http\Router::STRICT
]);
// or use setters
$router->setMode(\Hope\Http\Router::STRICT);
```

# Simple usage (inline)
```php
// Handle any HTTP method
$router->any('/', function($request, $reply) {
    ...
});
// Other HTTP methods
$router->get('/', function ($request, $reply) { ... });
$router->post('/', function ($request, $reply) { ... });
$router->head('/', function ($request, $reply) { ... });
$router->patch('/', function ($request, $reply) { ... });
$router->options('/', function ($request, $reply) { ... });
$router->delete('/', function ($request, $reply) { ... });
```

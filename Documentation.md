**Register extension**

Use the inject class in the presenter or use GravatarTrait.
```
extensions:
	- Drago\User\DI\GravatarExtension(80, 'mm', 'g')
```

More about Gravatar [https://cs.gravatar.com/site/implement/images/php/](https://cs.gravatar.com/site/implement/images/php/)

**Use**
```php
$gravatar = $this->gravatar;
$gravatar->setEmail('someone@somewhere.com');

// Resize the avatar.
// $gravatar->setSize(99);

$this->template->gravatar = $gravatar->getGravatar();
```

**Template**
```html
<img src="{$gravatar}" alt="">
```

**Register extension**

Use the inject class in the Presenter or use GravatarTrait.
```
extensions:
	- Drago\User\DI\GravatarExtension(80, 'mm', 'g')
```

More about Gravatar [https://cs.gravatar.com/site/implement/images/php/](https://cs.gravatar.com/site/implement/images/php/)

**Use**
```php
$gravatar = $this->gravatar;
$gravatar->setEmail('someone@somewhere.com');
$this->template->gravatar = $gravatar->getGravatar();
```

**Template**
```html
<img src="{$gravatar}" alt="">
```

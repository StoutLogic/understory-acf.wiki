## Examples

### Field Group
Simply create a class with a `configure` function that accepts a [FieldsBuilder](https://github.com/StoutLogic/acf-builder) and configure the fields and return the builder. 
```php
namespace MyProject\Fields;

class Banner extends Understory\Acf\FieldGroup
{
    private $title;
    private $backgroundImage;

    public function configure(StoutLogic\AcfBuilder\FieldsBuilder $builder)
    {
        $builder
            ->addText('title')
            ->addWysiwyg('content')
            ->addImage('background_image');
        
        return $builder;
    }

    public function getBackgroundImage()
    {
        // Cache TimberImage object
        return $this->backgroundImage ?: $this->backgroundImage = new TimberImage($this->getMetaValue('background_image'));
    }

    // Perform all style attribute logic in the class
    public function getBackgroundStyle()
    {
        $css = [];
        $css['min-height'] = $this->getBackgroundImage().height();
        $css['background-image'] = "url({$this->getBackgroundImage().src())})";

        $style = "";
        foreach ($css as $key => $value) {
            $style .= $key.':'.$value.';';
        }
        return $style;
    }

    public function getTitle()
    {
        return $this->title ?: $this->title = $this->getMetaValue('title');
    }

    public function setTitle($title)
    {
        $this->title = $title;
    }

    public function getContent()
    {
        // Apply the content filter to our wysiwyg content field
        return apply_filters('the_content', $this->getMetaValue('content');
    }
}
```

Then you can associate it with a post type, view, etc.
```php
namespace MyProject\PostTypes;

use MyProject\Fields;

class NewsItem extends Understory\PostType
{
    private $banner;

    private function configure(\Understory\CustomPostType $customPostType)
    {
        $customPostType->setConfig([
            'supports' => 'title, thumbnail, content, excerpt',
        ]);

        // Register post type with the banner custom field group
        $this->setBanner(new Fields\Banner);

        return $customPostType;
    }
}
```

In the `Views\single-news-item.php` view, you can have the logic to display the banner's title if one exists, otherwise default to the News post type's title.

```php
namespace MyProject\Views;

class SingleNewsItem extends \Understory\View
{
    private $banner;

   /**
    * Use the banner associated with the News Item, customize to use the News Item title
    * if the title field of the banner was left blank
    */
   public function getBanner()
   {
        if(!$this->banner) {
            $this->banner = $this->getPost()->getBanner();

            // Use News Item title if a custom banner title wasn't entered
            if (!$this->banner->getTitle()) {
                $$this->banner->setTitle($this->getPost()->getTitle());
            }
        }

       return $this->banner;
   }
}
```

Then in your twig template `single-news-item.twig` simply embed the banner template and pass in the banner
```twig
{# single-news-item.twig #}

{% extends "base.twig" %}

{% block content %}
    {% embed 'section/banner.twig' with { banner: page.banner } %}
    {% endembed %}
    
    {# ... Rest of template ... #}
{% endblock %}
```

Then in the banner twig template `section/banner.twig` write once, use everywhere
```twig
{# section/banner.twig #}

<section class="section__banner" style="{{ banner.backgroundStyle }}">
  <div class="banner__container">
    <h1 class="banner__title">{{ banner.title }}</h1>
    <div class="banner__content">{{ banner.content }}</div>
  </div>
</section>
```

### Reuse

We can then reuse this banner field and twig template (along with any CSS or javascript written for it) anywhere else, like a View.

```php
/**
 * Template Name: Home
 */
namespace MyProject\Views;

class HomeTemplate extends \Understory\View
{
    private $banner;

    public function configure()
    {
       $this->setBanner(new Fields\Banner);
    }

   /**
    * Use the banner associated with the page, customize to use the page title
    * if the title field of the banner was left blank
    */
    public function getBanner()
    {
        // Use Page title if a custom banner title wasn't entered
        if (!$this->banner->getTitle()) {
            $$this->banner->setTitle($this->getPost()->getTitle());
        }

       return $this->banner;
    }
}
```
Then just like the single-news-item template,  simply embed the banner template and pass in the banner
```twig
{# HomeTemplate.twig #}

{% extends "base.twig" %}

{% block content %}
    {% embed 'section/banner.twig' with { banner: page.banner } %}
    {% endembed %}
    
    {# ... Rest of template ... #}
{% endblock %}
```
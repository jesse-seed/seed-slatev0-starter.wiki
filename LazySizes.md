#Lazy Sizes
This theme comes pre-installed with lazysize.js and lazysizes snippets are available for usage in theme builds.
These snippets are **lazy-image.liquid** and **lazy-background-image.liquid**

## lazy-image.liquid
This file accepts liquid variables and they are the following:
* image - A liquid image object -  Returns a svg placeholder if nothing is passed
* is_file - Determines if image if a file_img_url type - **Optional**
* img_id - Adds an id attribute to the image tag - **Optional**
* img_classes - Adds a class attribute to the image tag - **Optional**
* attr - Additional HTML attributes (e.g - data-attributes) - **Optional**

```liquid
<!-- exmpale usage -->
<ul>
  {% for image in product.images %}
    {% capture id %}Image-{{ image.id }}{% endcapture %}
    {% capture data %}data-index="{{ forloop.index0 }}"{% endcapture %}
    <li>
      {%- include 'lazy-image', image: image, img_id: id, img_classes, 'my-class', attr: data  -%}
    </li>
  {% endfor %}
</ul>
```

## lazy-background-image.liquid
This snippet is meant to be used as HTML attributes. It accepts the following liquid variables

* image - Background image object - Returns a svg if nothing is passed
* is_file - Determines if image if a file_img_url type - **Optional**
* img_classes - Additional CSS classes for image - **Optional**

```liquid
<!-- exmpale usage -->
{%- assign image = section.settings.iimage -%}
{% capture hero_classes %}hero hero--background{% endcapture %}

<div{%- include 'lazy-background-image', image: image, img_classes: hero_classes -%}{% endif %}>
</div>

```
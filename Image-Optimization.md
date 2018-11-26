# lazysizes
The starter theme comes with lazysizes.js pre-installed and lazysizes templating snippets are available for usage.
These snippets are **lazy-image.liquid** and **lazy-background-image.liquid**. You can find more information about lazysizes.js [here](https://github.com/aFarkas/lazysizes).

### lazy-image.liquid
This snippet accepts liquid variables as parameters:
* image - A liquid image object - **Required**
* is_file - Determines if image is a file_img_url type - **Optional**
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

### lazy-background-image.liquid
This snippet is meant to be used as HTML attributes. It accepts the following liquid variables:
* image - Background image object - **Required**
* is_file - Determines if image is a file_img_url type - **Optional**
* img_classes - Additional CSS classes for image - **Optional**

```liquid
<!-- exmpale usage -->
{%- assign image = section.settings.image -%}
{% capture hero_classes %}hero hero--background{% endcapture %}

<div {%- include 'lazy-background-image', image: image, img_classes: hero_classes -%}{% endif %}>
</div>

```
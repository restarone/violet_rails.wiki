Since Violet Rails uses ComfortableMexicanSofa as a CMS, This guide is based on: https://github.com/comfy/comfortable-mexican-sofa/

## CSS and styling
Bootstrap 4 and jQuery are included out of the box. To override Bootstrap styles, use the default layout. To write custom CSS you can use <style> tags on pages where you need custom styling. So for example, you can set a custom CSS class like this below: 
``` html
<style>
.bg-img{
	  background: url('{{ cms:file_link 30 }}');
	  background-repeat: no-repeat;
  	  background-position: center;
	  background-size: cover;
        }
</style>
```
This will set the background to a file that is in the CMS (notice the single quotes wrapping the snippet `{{ cms:file_link 30 }}`

## linking assets
To safely link assets, without redactor -- well, redacting your code. Follow this pattern in your HTML: 
``` html
<div class="container">
  {{ cms:file_link 5, as: image, class:"img-fluid img1" }}
</div>
```
This will generate the following HTML:
``` html
<div class="container">
  <img src="https://dynamically-generated-url-here.com" class="img-fluid img1" alt="filename.file-extension"  />
</div>
```
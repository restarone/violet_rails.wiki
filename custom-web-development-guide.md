# Custom Web Development Guide
Since Violet Rails uses ComfortableMexicanSofa as a CMS, This guide is based on: https://github.com/comfy/comfortable-mexican-sofa/wiki 

## CSS and styling
Bootstrap 4 and jQuery is included out of the box. To override Bootstrap styles, use the default layout. To write custom CSS you can use <style> tags on pages where you need custom styling. So for example, you can set a custom CSS class like this below: 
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
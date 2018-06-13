* scrptz_get_template_part($slug, $name = '') - Checks in several locations for template files:
  * yourtheme/slug-name.php, yourtheme/scriptz-tdl/slug-name.php
  * taxonomy-listing/templates/{$slug}-{$name}.php
  * yourtheme/slug.php, yourtheme/scriptz-tdl/slug.php
  * from the filter scrptz_get_template_part
* scrptz_tdl_get_excerpt_by_id($post_id) - Get the excerpt for a specified post.

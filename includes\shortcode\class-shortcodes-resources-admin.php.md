* Sets $prefix equal to scrptz_tdl_
* Sets $exclude_taxonomy to be an array containing nav_menu, link_category, post_format
* js_button_data() - Creates the button for modal.
* fields($fields, $button_data) - Adds fields to the modal using CMB2. These fields are:
  * Taxonomy
  * Term Description
  * Extra Post Data
  * Post Meta Fields
* get_taxonomies() - Gets a list of taxonomies
* meta_addtnl_type_text_number($field, $escaped_value, $object_id, $object_type, $field_type_object)
* cmb2_render_select_multiple_field_type($field, $escaped_value, $object_id, $object_type, $field_type_object) - Creates select dropdown.
* cmb2_sanitize_select_multiple_callback($override_value, $value) - Sanitizes values returned by select dropdown.
* generate_all_meta_keys()
* get_all_meta_keys()

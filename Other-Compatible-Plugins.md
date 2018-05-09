## Compatible Plugins

The plugins listed below are designed to add additional taxonomies, post metadata, or other features that are directly related to UCF degrees:

### [UCF Colleges Tax Plugin](https://github.com/UCF/UCF-Colleges-Tax-Plugin)
Provides a custom taxonomy for describing [UCF's 13 colleges](https://www.ucf.edu/#colleges-section).  The custom "colleges" taxonomy is registered to the degree post type when this plugin is active.

### [UCF Departments Tax Plugin](https://github.com/UCF/UCF-Departments-Tax-Plugin)
Provides a custom taxonomy for describing a degree's department(s).  The custom "departments" taxonomy is registered to the degree post type when this plugin is active.

### [UCF Degree Search Plugin](https://github.com/UCF/UCF-Degree-Search-Plugin)
Provides a typeahead and Angular search interface for UCF degrees, which can be added to posts/pages via shortcodes.

The Degree Search Plugin utilizes the REST API route overrides added by the Degree CPT Plugin (make sure to [enable the "Use Rest API" setting](Setup-and-Configuration#use-rest-api) in plugin options when using these plugins together!)

### [UCF Tuition and Fees Plugin](https://github.com/UCF/UCF-Tuition-Fees-Plugin)
Provides a separate importer that assigns tuition-related data to degrees.  Also provides a shortcode for displaying a degree's tuition data.

## Other Recommended Plugins

If you'd like to make degree metadata visible from the WordPress admin, we recommend using a plugin such as [Advanced Custom Fields](https://www.advancedcustomfields.com/) to add a custom metabox and set of meta fields for your site.  Because degree metadata will be overridden whenever a degree import is run, we recommend making these meta fields [read-only](https://github.com/quantity-digital/acf-read-only).
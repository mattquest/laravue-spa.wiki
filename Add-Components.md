#### All Vue components should be:
* added as single [file components](https://vuejs.org/v2/guide/single-file-components.html).
* placed in the `/resources/js/components` directory or any subdirectory thereof.
* named (name property set in export default)

#### Extending core components (Login, Home, etc):

You should not edit any core components in the `/resources/js/laravue/coreComponents` directly.  Components in the `/resources/js/components` directory will overwrite core component files of the same `name`.

#### Routing:

`Vue-Router` is used to handle routing, to add a component to the router, add the route info directly to your component as follows:




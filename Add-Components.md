#### All Vue components should be:
* added as single [file components](https://vuejs.org/v2/guide/single-file-components.html).
* placed in the `/resources/js/components` directory or any subdirectory thereof.
* named (name property set in export default)

#### Extending core components (Login, Home, etc):

You should not edit any core components in the `/resources/js/laravue/coreComponents` directly.  Components in the `/resources/js/components` directory will overwrite core component files of the same `name`.

#### Routing:

To indicate that your component should be a main "route", define route data in the component as follows:

    export default {
      ...
      guest: true,  // route & component should be available to unauthorized visitors
      route: {
        name: "routeName"
        path: "routePath"
      }
      ...
    }
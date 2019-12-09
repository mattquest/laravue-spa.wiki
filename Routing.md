#### Routing:

To indicate that your component should be a "route", define route data in the component as follows:

    export default {
      ...
      route: {
        name: "routeName"
        path: "routePath"
      }
      ...
    }

#### The routeTo mixin:
The `routeTo('name')` method is available to all of your components and can be called as follows:

* from a component:

    <v-btn @click="routeTo('nameOfRoute')"> Click Here </v-btn>

* from a method: 

    export default {
      ...
      methods: {
        goToRoute(name) {
          this.routeTo(name)
        }
      }
      ...
      }
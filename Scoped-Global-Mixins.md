Scoped global mixins are global to your project but don't affect any components imported from external libraries!  Read more about Vue.js mixins [here](https://vuejs.org/v2/guide/mixins.html)

To add a "scoped global" mixin, simply add it in your `/resources/js/mixins.js` file:

    const mixins = []

    // define your mixin 
    const myMixin = {
      created: function () {
        this.hello()
      },
      methods: {
        hello: function () {
          console.log('hello from mixin!')
        }
      }
    }
    // add your mixin to mixins array
    mixins.push(myMixin)

    export default mixins
## Passing Parameters to routes
### functional Component
`function ProfileScene({route,navigation}){`

`const {param} = route.params;`

`return();`

}`

This way you can access the parametes passed from the previous page navigation method.



### Class Component
`class ProfileScene extends Component {`

   `render(){                                   `

    `const param =this.props.route.params.param;`

   `return();}                                  `


## React-Navigation
React drawer and stack are the methods used here in this project. And they have separate repositories for this task. In that case you need to install those packages separately.

`function ProfileScene() {`

  `const Drawer = createDrawerNavigator();`

  `return (`

    `<NavigationContainer independent={true}>`

      `<Drawer.Navigator drawerStyle={style.drawer} backBehavior='history' drawerType='front' minSwipeDistance={70}>`

        `<Drawer.Screen name="landingTab" component={LandingTab}  options={{ title:'Profile Details' }} />`

        `<Drawer.Screen name="profileTab" component={ProfileTab}  options={{ title:  'My Profile'}} />`

        `<Drawer.Screen name="messagesTab" component={MessagesTab} options={{ title: 'Messages' }} />`

        `<Drawer.Screen name="paymentsTab" component={PaymentTab}  options={{ title: 'Payments' }} />`

      `</Drawer.Navigator>`

    `</NavigationContainer>`
  `);}`


## Logout navigation from nested navigator to root navigator
   Doesn't wanna use navigation.navigate since it is stacking up the route navigator with new 'auth' scene

   `navigation.reset({ index: 0, routes: [{ name: 'auth' }] });`
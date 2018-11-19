When `createStore` or `createSitkaMeta` is called on a Sitka instance, the instance itself is automatically added to the
Redux store under the key `__sitka__` so it can be conveniently accessed. Redux connected components can access the instance
via that key, and invoke any of the methods available to the modules. As before, this will automatically dispatch that action.

In the entry point of your React app (usually `index.tsx` or `index.jsx`), create the Sitka-connected store, and pass it to
the rest of your app using `react-Redux` connect:
```tsx
const store: Store = createCoreAppStore()

ReactDOM.render(
    <Provider store={store}>
        <App />
    </Provider>,
    document.getElementById("root") as HTMLElement,
)
```

Inside of a connected Component, pull the Sitka instance out of the store, and expose it to click handlers: 
```tsx
interface ComponentProps {
    readonly color: ColorState
    readonly handleColor: (color: string) => void
}
class App extends React.Component<ComponentProps> {
    constructor(props: ComponentProps) {
        super(props)
    }

    public render(): JSX.Element {
        return (
            <div>
                <span>Color {this.props.color}</span>
                <button id="increment" onClick={() => this.props.handleColor("red")}>
                    Update color
                </button>
            </div>
        )
    }
}

export default connect(
    (state: AppState): ReduxState => ({
        color: state.color,
        handleColor: state.__sitka__.getModules().color.handleColor,
    })
    null,
)(App)

```

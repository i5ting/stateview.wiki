Welcome to the stateview wiki!

- https://dmitripavlutin.com/react-context-and-usecontext/
- https://reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html


```

 childNumber++
        // const childType = { ...child.type }
        // debug(child)
        // console.log(child.name)
        // debug(child.props.state)
        states.push(child.props.state)

        let component = child.props.component

        let vComponent: any = null
        if (props.default) {
            if (props.default == child.props.state) {
                vComponent = component
            }
        } else {
            // if stateview.default is undefined
            // use first child render default
            if (childNumber === 1) {
                vComponent = component
            }
        }
```
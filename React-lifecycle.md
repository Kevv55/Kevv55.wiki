## useEffect() and useState()
![image](https://github.com/Kevv55/Kevv55/assets/100497778/71ac4296-5484-4937-a707-d9dce6c15b11)
The following triggers an infinite loop, as whenever we update a state the whole component gets re-rendered, which then triggers the useEffect(), which then changes the state, and the change of state causes the whole component to the re-render which triggers useEffect() again. And this process goes on infinitely. 

So for this we add an array of dependencies. The empty array means there are no dependencies which causes the useEffect() to only run once when the component is initialized. 
```
useEffect(() => {
// your code
}, [])
```

Now if we want the useEffect() to be triggered whenever a state change, we need to add that state to the list of dependencies and react will track the changes to that state.
```
const [count, setCount] = useState(0);

useEffect(() => {
// your code
}, [count])
```

From the snipped above, what happens is the useEffect() is used whenever something causes the count state to change.

## useContext()
Is a mechanism that allows to share data without passing props

## useRef()
Refs let a component hold some information that isn’t used for rendering like a DOM node or a timeout ID. Unlike with state, updating a ref does not re-render your component. Refs are an “escape hatch” from the React paradigm. They are useful when you need to work with non-React systems, such as the built-in browser APIs.

#Important concepts
The Document Object Model (DOM) is the data representation of the objects that comprise the structure and content of a document on the web.
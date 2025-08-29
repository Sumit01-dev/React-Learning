import { useState } from 'react'
import reactLogo from './assets/react.svg'
import viteLogo from '/vite.svg'
import './App.css'

function App() {
  let [counter, setCounter]= useState(15)
  //let counter = 15;

  const addValue = () => {
    console.log("Clicked", counter);
    counter = counter+1;
    setCounter(counter)
  }

  const removeValue = () => {
    console.log("clicked", counter);
    if(counter > 0){
    setCounter(counter - 1)
    }else{
      alert("value cannot be negative")
      setCounter(0);
    }
  }
  return (
    <>
    <h1>Basic React</h1>
    <h2>Counter Value : {counter}</h2>
    <button 
    onClick = {addValue}
    >Add Value</button>
    <br/>
    <button onClick = {removeValue}>Remove Value : {counter}</button>

    </>
  )
}

export default App

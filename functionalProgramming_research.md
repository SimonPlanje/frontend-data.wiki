## Funfunfunctions Map & Filter

```js

const animals = [
    {name: 'Floppy', species: 'rabbit'},
    {name: 'Caro', species: 'dog'},
    {name: 'Hamilton', species: 'dog'},
    {name: 'Harold', species: 'fish'},
    {name: 'Ursula', species: 'cat'},
    {name: 'Jimmy', species: 'fish'},

]


//How a normal forloop would look like to filter
let dogs = []
for (var i = 0; i < animals.length; i++){
    if(animals[i].species === 'dog')
    dogs.push(animals[i])
}

//How to rewrite this forloop with a filter function
let dogs = animals.filter(function(animal){
    return.species === 'dog'
})

```

## Async Await

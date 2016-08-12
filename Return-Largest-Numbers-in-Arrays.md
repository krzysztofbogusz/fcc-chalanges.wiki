Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

Remember, you can iterate through an array with a simple for loop, and access each member with array syntax arr[i].

Remember to use Read-Search-Ask if you get stuck. Write your own code.

`



function largestOfFour(arr) {
 var largest = [];
 //pierwszy loop po elementach arr
  for(i = 0; i<arr.length;i++){
    //tworzę var do testowania kolejnych elementów listy
     var largestNumber = 0;
    //drugi loop po elemntach elementów
    for(j=0;j<arr[i].length; j++){
      
     //testuje czy elementy elementów są wieksze niż 0 a puźniej niż ich poprzednicy
      if(arr[i][j]>largestNumber){
       //zapisuję najwyższe możliwe numery
       largestNumber = arr[i][j];
        
      }
      
      
    }
    //wpychyam najwyższe numery z każdej listy do arr largest
    largest.push(largestNumber);
  }
  
  
  
  return largest;
}

largestOfFour([[4, 9, 1, 3], [13, 35, 18, 26], [32, 35, 97, 39], [1000000, 1001, 857, 1]]);



`
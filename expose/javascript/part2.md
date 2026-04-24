1. Line 12 will print 3 because by the time the for loop ends, i = 3, and we can access i outside of the for loop since we defined it with var.
2. Line 13 will print 150 since that was the last value assigned to discountedPrice (i = 2, prices[2] = 300, 300 * 0.5 = 150) and we can access discountedPrice outside of the for loop block since we defined it with var.
3. Line 14 wil print 150 since that was the last value assigned to finalPrice is 150 (the code in line 8 just rounds discountedPrice) and we can access finalPrice outside of the for loop block since we defined it with var.  
4. This function will return [50, 100, 150] since we return the discounted array. The for loop populates the discounted array with the final, rounded prices after the discount is applied to each price in the prices array. 
5. Line 12 will throw an error since we use let to define i and it is defined and only accessible in the scope of the for loop. 
6. Line 13 will throw an error since we use let to define discountedPrice and it is defined and only accessible in the scope of the for loop. 
7. Line 14 will print 150 since we initialized finalPrice with let outside of the block (allowing us to access it in line 14) and the last value assigned to finalPrice was 150.
8. This function will return [50, 100, 150] since we return the discounted array (defined with let in the function scope). The for loop populates the discounted array with the final, rounded prices after the discount is applied to each price in the prices array. 
9. An error will be thrown since we use let to define i and it is defined and only accessible in the scope of the for loop.
10. Line 12 will print 3 since that is the length of the prices array in the function call in line 17.
11. This function will return [50, 100, 150] since we return the discounted array. The for loop populates the discounted array with the final, rounded prices after the discount is applied to each price in the prices array. Even if discounted is a const variable, we are able to mutate the array and add elements to discounted. 
12a. student.name
12b. student['Grad Year']
12c. student.greeting()
12d. student['Favorite Teacher'].name
12e. student.courseLoad[0]
13a. 32
13b. 1
13c. 3
13d. 3null
13e. 4
13f. 0
13g. 3undefined
13h. NaN
14a. true
14b. false
14c. true
14d. false
14e. false
14f. true
15.  == performs type coercion (converting operands into a common typ before comparing) while === strictly checks for both matching types and matching values.
17. The result of the function call is [2, 4, 6] because doSomething() (which multiplies a given number by 2) is passed as the callback function to modifyArray. This function is then called to each element in the array and added to newArr, the returned value. 
18. 1 4 3 2
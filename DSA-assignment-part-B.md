The following contain code from PART B of assignment 1 of my Data Structure and Algorithms Course

1. Print "Hello, World!" to the console. 
Code 

         #include <stdio.h>
         int main() {
         printf("Hello, World!\n");
         return 0;
         }
output


![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/ed9e1118-75e8-4867-a53f-a55eea3464b9)

2. Calculate the factorial of a given number
   Code

           #include <stdio.h>
           unsigned long long factorial(int n) {
           if (n == 0 || n == 1)
           return 1;
           else
           return n * factorial(n - 1);
           }
           int main() {
           int num;
           printf("Enter a non-negative integer: ");
           scanf("%d", &num);
           if (num < 0) {
           printf("Factorial is not defined for negative numbers.\n");
           } else {
           unsigned long long fact = factorial(num);
           printf("Factorial of %d = %llu\n", num, fact);
           }

             return 0;
           }

output


![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/cedb34a1-f4db-4506-814a-2b4de4ad5cef)
3. Determine whether a given number is prime.
Code

          #include <stdio.h>
          #include <stdbool.h>

          // Function to check if a number is prime
          int isPrime(int num) {
                    if (num <= 1)  // 1 and numbers less than 1 are not prime
                              return 0;
                    for (int i = 2; i * i <= num; ++i) {
                              if (num % i == 0)  // If the number is divisible by any other number, it's not prime
                                        return 0;
                    }
                    return 1;  // If none of the conditions met, the number is prime
          }

          int main() {
                    int num;
                    printf("Enter a positive integer: ");
                    scanf("%d", &num);

                    // Checking if the entered number is prime using the isPrime function
                    if (isPrime(num))
                              printf("%d is a prime number.\n", num);
                    else
                              printf("%d is not a prime number.\n", num);

                    return 0;
          }
Output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/5ac6b612-4fbb-4b32-95e2-ebc19a6af7b5)
4.Generate the Fibonacci series up to a certain limit. 
CODE


          #include <stdio.h>
          void fibonacciSeries(int limit) {
                    int first = 0, second = 1, next;

                    printf("Fibonacci series up to %d: %d, %d", limit, first, second);

                    next = first + second;
                    while (next <= limit) {
                              printf(", %d", next);
                              first = second;
                              second = next;
                              next = first + second;
                    }
                    printf("\n");
          }
          int main() {
                    int limit;
                    printf("Enter the limit for Fibonacci series: ");
                    scanf("%d", &limit);

                    fibonacciSeries(limit);

                    return 0;
          }

OUTPUT

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/fea9ace4-cc3f-4c4b-934d-1e5b3725c58b)


5.Calculate the sum of digits of a given number. 
CODE

          #include <stdio.h>
          int sumOfDigits(int num) {
                    int sum = 0;
                    while (num != 0) {
                              sum += num % 10;
                              num /= 10;
                    }
                    return sum;
          }
          int main() {
                    int num;
                    printf("Enter a number: ");
                    scanf("%d", &num);

                    int sum = sumOfDigits(num);
                    printf("Sum of digits of %d = %d\n", num, sum);

                    return 0;
          }

OUTPUT

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/e41e64df-00f4-4a84-97bc-44cf5f64823a)

6.Reverse the digits of a given number. 
CODE

          #include <stdio.h>
          int reverseDigits(int num) {
                    int reversedNum = 0;
                    while (num != 0) {
                              int digit = num % 10; // Extract the last digit
                              reversedNum = reversedNum * 10 + digit; 
                              num /= 10; 
                    }
                    return reversedNum;
          }

          int main() {
                    int num;
                    printf("Enter a number: ");
                    scanf("%d", &num);

                    int reversedNum = reverseDigits(num);
                    printf("Reverse of %d = %d\n", num, reversedNum);

                    return 0;
          }
OUTPUT

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/4bfccb03-ffc6-4e5f-add6-f71c7d7e21dc)


7.Check if a given number or string is a palindrome. 
code

          #include <stdio.h>
          #include <stdbool.h>
          #include <string.h>
          #include <ctype.h>

          int isNumberPalindrome(int num) {
                    int reversedNum = 0, originalNum = num;
                    while (num != 0) {
                              int digit = num % 10;
                              reversedNum = reversedNum * 10 + digit;
                              num /= 10;
                    }
                    return originalNum == reversedNum;
          }

          int isStringPalindrome(const char *str) {
                    int left = 0, right = strlen(str) - 1;
                    while (left < right) {
                              if (tolower(str[left]) != tolower(str[right]))
                                        return false;
                              left++;
                              right--;
                    }
                    return true;
          }

          int main() {
                    int choice;
                    printf("Enter '1' to check if a number is palindrome or '2' to check if a string is palindrome: ");
                    scanf("%d", &choice);
                    getchar();
                    if (choice == 1) {
                              int num;
                              printf("Enter a number: ");
                              scanf("%d", &num);
                              if (isNumberPalindrome(num))
                                        printf("%d is a palindrome.\n", num);
                              else
                                        printf("%d is not a palindrome.\n", num);
                    } else if (choice == 2) {
                              char str[100];
                              printf("Enter a string: ");
                              fgets(str, sizeof(str), stdin);
                              str[strcspn(str, "\n")] = '\0';
                              if (isStringPalindrome(str))
                                        printf("%s is a palindrome.\n", str);
                              else
                                        printf("%s is not a palindrome.\n", str);
                    } else {
                              printf("Invalid choice.\n");
                    }
                    return 0;
          }

OUTput

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/89e9f78f-fc99-462f-a9a7-93672cf45ad3)

8.Calculate the area of shapes like rectangle, triangle, and circle.
code
          
          #include <stdio.h>
          #include <math.h>

          double rectangleArea(double length, double width) {
                    return length * width;
          }

          double triangleArea(double base, double height) {
                    return 0.5 * base * height;
          }

          double circleArea(double radius) {
                    return M_PI * radius * radius;
          }

          int main() {
                    double length, width, base, height, radius;
                    printf("Enter the length of the rectangle: ");
                    scanf("%lf", &length);
                    printf("Enter the width of the rectangle: ");
                    scanf("%lf", &width);
                    printf("Enter the base length of the triangle: ");
                    scanf("%lf", &base);
                    printf("Enter the height of the triangle: ");
                    scanf("%lf", &height);
                    printf("Enter the radius of the circle: ");
                    scanf("%lf", &radius);
                    printf("Area of rectangle: %.2f\n", rectangleArea(length, width));
                    printf("Area of triangle: %.2f\n", triangleArea(base, height));
                    printf("Area of circle: %.2f\n", circleArea(radius));
                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/a1f51eea-9143-4976-a151-5df63f4b9f7a)


9.Implement a basic calculator with arithmetic operations. 
code

          #include <stdio.h>

          double add(double num1, double num2) {
                    return num1 + num2;
          }

          double subtract(double num1, double num2) {
                    return num1 - num2;
          }

          double multiply(double num1, double num2) {
                    return num1 * num2;
          }

          double divide(double num1, double num2) {
                    if (num2 != 0)
                              return num1 / num2;
                    else {
                              printf("Error: Division by zero!\n");
                              return 0.0;
                    }
          }

          int main() {
                    char operation;
                    double num1, num2, result;
                    printf("Enter an arithmetic operation (+, -, *, /): ");
                    scanf(" %c", &operation);
                    printf("Enter two numbers: ");
                    scanf("%lf %lf", &num1, &num2);
                    switch (operation) {
                              case '+':
                                        result = add(num1, num2);
                                        printf("Result: %.2f\n", result);
                                        break;
                              case '-':
                                        result = subtract(num1, num2);
                                        printf("Result: %.2f\n", result);
                                        break;
                              case '*':
                                        result = multiply(num1, num2);
                                        printf("Result: %.2f\n", result);
                                        break;
                              case '/':
                                        result = divide(num1, num2);
                                        printf("Result: %.2f\n", result);
                                        break;
                              default:
                                        printf("Error: Invalid operation!\n");
                    }

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/e2571fab-8cc7-4a65-8452-cd729e71b116)


10.Perform operations like finding the largest/smallest element, sum, and average of an array. 
code

          #include <stdio.h>

          // Function to find the largest element in an array
          int findLargest(int arr[], int size) {
                    int largest = arr[0];
                    for (int i = 1; i < size; ++i) {
                              if (arr[i] > largest) {
                                        largest = arr[i];
                              }
                    }
                    return largest;
          }

          // Function to find the smallest element in an array
          int findSmallest(int arr[], int size) {
                    int smallest = arr[0];
                    for (int i = 1; i < size; ++i) {
                              if (arr[i] < smallest) {
                                        smallest = arr[i];
                              }
                    }
                    return smallest;
          }

          // Function to calculate the sum of elements in an array
          int calculateSum(int arr[], int size) {
                    int sum = 0;
                    for (int i = 0; i < size; ++i) {
                              sum += arr[i];
                    }
                    return sum;
          }

          // Function to calculate the average of elements in an array
          double calculateAverage(int arr[], int size) {
                    return (double)calculateSum(arr, size) / size;
          }

          int main() {
                    int size;
                    printf("Enter the size of the array: ");
                    scanf("%d", &size);

                    int arr[size];
                    printf("Enter %d elements:\n", size);
                    for (int i = 0; i < size; ++i) {
                              scanf("%d", &arr[i]);
                    }

                    // Find the largest element
                    printf("Largest element: %d\n", findLargest(arr, size));

                    // Find the smallest element
                    printf("Smallest element: %d\n", findSmallest(arr, size));

                    // Calculate the sum of elements
                    printf("Sum of elements: %d\n", calculateSum(arr, size));

                    // Calculate the average of elements
                    printf("Average of elements: %.2f\n", calculateAverage(arr, size));

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/f64f8742-1a5f-4cb3-8183-c8858723c33f)


11.Manipulate strings such as concatenation, copying, and comparison
code

          #include <stdio.h>
          #include <string.h>

          int main() {
                    char str1[100], str2[100], concatenatedStr[200], copiedStr[100];
                    printf("Enter the first string: ");
                    fgets(str1, sizeof(str1), stdin);
                    str1[strcspn(str1, "\n")] = '\0';
                    printf("Enter the second string: ");
                    fgets(str2, sizeof(str2), stdin);
                    str2[strcspn(str2, "\n")] = '\0'; 
                    strcpy(concatenatedStr, str1); 
                    strcat(concatenatedStr, str2); 
                    printf("Concatenated string: %s\n", concatenatedStr);
                    strcpy(copiedStr, str1);
                    printf("Copied string: %s\n", copiedStr);
                    int cmpResult = strcmp(str1, str2);
                    if (cmpResult == 0) {
                              printf("The strings are equal.\n");
                    } else if (cmpResult < 0) {
                              printf("The first string is  smaller than the second string.\n");
                    } else {
                              printf("The first string is greater than the second string.\n");
                    }

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/7d3d9e5e-6cf8-4b38-9322-678d94332390)


12.Search for an element in an array using linear search. 
code

          #include <stdio.h>

          int linearSearch(int arr[], int size, int key) {
                    for (int i = 0; i < size; ++i) {
                              if (arr[i] == key) {
                                        return i; 
                              }
                    }
                    return -1; 
          }

          int main() {
                    int size, key;
                    printf("Enter the size of the array: ");
                    scanf("%d", &size);

                    int arr[size];
                    printf("Enter %d elements:\n", size);
                    for (int i = 0; i < size; ++i) {
                              scanf("%d", &arr[i]);
                    }

                    printf("Enter the element to search for: ");
                    scanf("%d", &key);

                    int index = linearSearch(arr, size, key);
                    if (index != -1) {
                              printf("Element %d found at index %d.\n", key, index);
                    } else {
                              printf("Element %d not found in the array.\n", key);
                    }
                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/fc485071-ccae-4beb-ba0c-5a0f2d89c10c)


13.Search for an element in a sorted array using binary search. 
code

          #include <stdio.h>

          int binarySearch(int arr[], int size, int key) {
                    int left = 0, right = size - 1;
                    while (left <= right) {
                              int mid = left + (right - left) / 2;
                              if (arr[mid] == key) {
                                        return mid; 
                              } else if (arr[mid] < key) {
                                        left = mid + 1; 
                              } else {
                                        right = mid - 1; 
                              }
                    }
                    return -1;
          }

          int main() {
                    int size, key;
                    printf("Enter the size of the array: ");
                    scanf("%d", &size);

                    int arr[size];
                    printf("Enter %d elements in sorted order:\n", size);
                    for (int i = 0; i < size; ++i) {
                              scanf("%d", &arr[i]);
                    }

                    printf("Enter the element to search for: ");
                    scanf("%d", &key);

                    int index = binarySearch(arr, size, key);
                    if (index != -1) {
                              printf("Element %d found at index %d.\n", key, index);
                    } else {
                              printf("Element %d not found in the array.\n", key);
                    }

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/7b05201b-7c5d-41e6-91af-80d39c3ee66c)


14.Sort an array using the selection sort algorithm.
code

          #include <stdio.h>

          void selectionSort(int arr[], int size) {
                    for (int i = 0; i < size - 1; ++i) {
                              int minIndex = i;
                              for (int j = i + 1; j < size; ++j) {
                                        if (arr[j] < arr[minIndex]) {
                                                  minIndex = j;
                                        }
                              }
                              int temp = arr[i];
                              arr[i] = arr[minIndex];
                              arr[minIndex] = temp;
                    }
          }

          int main() {
                    int size;
                    printf("Enter the size of the array: ");
                    scanf("%d", &size);

                    int arr[size];
                    printf("Enter %d elements:\n", size);
                    for (int i = 0; i < size; ++i) {
                              scanf("%d", &arr[i]);
                    }
                    selectionSort(arr, size);

                    printf("Sorted array in ascending order:\n");
                    for (int i = 0; i < size; ++i) {
                              printf("%d ", arr[i]);
                    }
                    printf("\n");

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/8262df45-bd7c-4ec9-8cf8-7bf736404cf7)


15.Sort an array using the bubble sort algorithm. 
code

          #include <stdio.h>

          void bubbleSort(int arr[], int size) {
                    for (int i = 0; i < size - 1; ++i) {
                              for (int j = 0; j < size - i - 1; ++j) {
                                        if (arr[j] > arr[j + 1]) {
                                                  int temp = arr[j];
                                                  arr[j] = arr[j + 1];
                                                  arr[j + 1] = temp;
                                        }
                              }
                    }
          }

          int main() {
                    int size;
                    printf("Enter the size of the array: ");
                    scanf("%d", &size);

                    int arr[size];
                    printf("Enter %d elements:\n", size);
                    for (int i = 0; i < size; ++i) {
                              scanf("%d", &arr[i]);
                    }
                    bubbleSort(arr, size);

                    printf("Sorted array in ascending order:\n");
                    for (int i = 0; i < size; ++i) {
                              printf("%d ", arr[i]);
                    }
                    printf("\n");

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/7a71a4e0-432e-4454-a792-e86165da9edc)


16.Perform matrix addition, subtraction, multiplication, and transpose
code

          #include <stdio.h>
          #define MAX_SIZE 10

          void addMatrix(int A[][MAX_SIZE], int B[][MAX_SIZE], int result[][MAX_SIZE], int rows, int cols) {
                    for (int i = 0; i < rows; ++i) {
                              for (int j = 0; j < cols; ++j) {
                                        result[i][j] = A[i][j] + B[i][j];
                              }
                    }
          }

          void subtractMatrix(int A[][MAX_SIZE], int B[][MAX_SIZE], int result[][MAX_SIZE], int rows, int cols) {
                    for (int i = 0; i < rows; ++i) {
                              for (int j = 0; j < cols; ++j) {
                                        result[i][j] = A[i][j] - B[i][j];
                              }
                    }
          }

          void multiplyMatrix(int A[][MAX_SIZE], int B[][MAX_SIZE], int result[][MAX_SIZE], int rowsA, int colsA, int colsB) {
                    for (int i = 0; i < rowsA; ++i) {
                              for (int j = 0; j < colsB; ++j) {
                                        result[i][j] = 0;
                                        for (int k = 0; k < colsA; ++k) {
                                                  result[i][j] += A[i][k] * B[k][j];
                                        }
                              }
                    }
          }

          void transposeMatrix(int A[][MAX_SIZE], int result[][MAX_SIZE], int rows, int cols) {
                    for (int i = 0; i < rows; ++i) {
                              for (int j = 0; j < cols; ++j) {
                                        result[j][i] = A[i][j];
                              }
                    }
          }

          void displayMatrix(int matrix[][MAX_SIZE], int rows, int cols) {
                    for (int i = 0; i < rows; ++i) {
                              for (int j = 0; j < cols; ++j) {
                                        printf("%d\t", matrix[i][j]);
                              }
                              printf("\n");
                    }
          }

          int main() {
                    int rowsA, colsA, rowsB, colsB;

                    printf("Enter the number of rows and columns of matrix A: ");
                    scanf("%d %d", &rowsA, &colsA);

                    printf("Enter the number of rows and columns of matrix B: ");
                    scanf("%d %d", &rowsB, &colsB);

                    if (rowsA != rowsB || colsA != colsB) {
                              printf("Matrix addition, subtraction, and multiplication are not possible.\n");
                              return 1;
                    }

                    int A[MAX_SIZE][MAX_SIZE], B[MAX_SIZE][MAX_SIZE], result[MAX_SIZE][MAX_SIZE];

                    printf("Enter the elements of matrix A:\n");
                    for (int i = 0; i < rowsA; ++i) {
                              for (int j = 0; j < colsA; ++j) {
                                        scanf("%d", &A[i][j]);
                              }
                    }

                    printf("Enter the elements of matrix B:\n");
                    for (int i = 0; i < rowsB; ++i) {
                              for (int j = 0; j < colsB; ++j) {
                                        scanf("%d", &B[i][j]);
                              }
                    }

                    printf("Matrix A + Matrix B:\n");
                    addMatrix(A, B, result, rowsA, colsA);
                    displayMatrix(result, rowsA, colsA);

                    printf("Matrix A - Matrix B:\n");
                    subtractMatrix(A, B, result, rowsA, colsA);
                    displayMatrix(result, rowsA, colsA);

                    if (colsA == rowsB) {
                              printf("Matrix A * Matrix B:\n");
                              multiplyMatrix(A, B, result, rowsA, colsA, colsB);
                              displayMatrix(result, rowsA, colsB);
                    } else {
                              printf("Matrix multiplication is not possible.\n");
                    }

                    printf("Transpose of Matrix A:\n");
                    transposeMatrix(A, result, rowsA, colsA);
                    displayMatrix(result, colsA, rowsA);

                    printf("Transpose of Matrix B:\n");
                    transposeMatrix(B, result, rowsB, colsB);
                    displayMatrix(result, colsB, rowsB);

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/bb28d4ad-5de5-4267-b924-b520a7761523)


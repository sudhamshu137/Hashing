Matrix-Based Hashing Algorithm 🔒
A hashing algorithm that uses matrix multiplication to convert a readable string into a non-readable, irreversible hash.
This algorithm is mainly for educational purposes or simple password hashing and demonstrates how matrix operations can scramble data securely.
What is This?
Storing sensitive data, like passwords, in the cloud requires secure ways to prevent unauthorized access.
This project implements a custom hashing function that:
Converts a string into a numeric vector
Uses a non-invertible matrix to scramble the values
Produces a hash of a specified length (l)
Ensures the process is irreversible, so the original string cannot be recovered
How It Works
Convert the string to numbers
Each character in the input string is converted to its ASCII value.
Generate the key matrix
A matrix of numbers of size l × n is created, where:
n = length of the input string
l = desired length of the hashed string
Multiply string vector by the matrix
Matrix multiplication scrambles the ASCII values across multiple rows
Map numbers to characters
Each number in the resulting matrix is converted to a printable ASCII character
This gives the final hashed string
Example:
Input string: "abc"
Desired hash length: 5
Output hash: "%J!A&"
Why It Is Useful
Security: Original string cannot be recovered → safer password storage.
Customizable: Hash length can be adjusted to reduce collisions.
Educational: Demonstrates how matrix multiplication can be used for data scrambling.
Cloud Storage: Useful for securely storing sensitive data in databases.
Usage
Compile the C++ code:
g++ hashingmatrix.cpp -o hashingmatrix
Run the program:
./hashingmatrix
Enter the string and desired hash length when prompted:
Enter the string: hello
Enter the length of the hashed string: 8
Output:
Hashed string: %R!A$Qk@

In mathematics, a “base” or a “radix” is the number of different digits or combination of digits and letters that a system of counting uses to represent numbers.

For example:
Base 10 (Decimal) -  represent any number using 10 digits (0-9)
Base 2 (rBinary) - represent any number using 2 digits (0-1)
Base 8 (Octal) - represent any number using 8 digits (0-7)
Base 16 (Hexadecimal) - represent any number using 10 digits and 6 (0-9, A, B, C, D, E, F)

How do we build a number system:

Add another digit to the left and make the right digit 0
Go up until you finish up all your symbols on the right side and when you hit the last symbol increase the digit on the left by 1
When all the symbols are used up on both sides, then make both of them 0 and add another 1 to the left and it goes on like that

On a decimal system:

Write numbers 0-9
Once you've reached 9, make the rightmost digit 0 and add 1 to the left which means 10.
On the right digit, we go up until 9 and when we reach 19 we use 0 on the right digit and add 1 to the left, so we get 20
When we reach 99, we use 0s in both of these digits places and add 1 to the left which gives us 100


Java and C use 0x and 0X to represent hexadecimal numbers. Characters in a hexadecimal number can be written either in uppercase or lowercase. 

If we were to convert a binary number to hexadecimal, we would want to first split the binary numbers into 4 bit groups and then if the number of bits is not a multiple of 4, pad the left most group with 0.


Computer word is a unit of data with a defined bit length that a CPU can process at one go.

The right most bit is called least significant bit and the left most bit is the most significant bit. 

Computer programs use both the negative and positive numbers, so we need a way to differentiate negatives from positives. 

If we assume we have 32 bits, then with unsigned encoding every number between 0 and 2^32 -1 has a unique encoding. 

To represent negative values, most computers use two’s complement encoding. WIth this encoding, the most significant bit has a negative weight, so all negative numbers will have 1 in the most significant bit which is also known as the sign bit. Therefore, when the sign bit is 1 the value is negative and when it’s 0 the value is positive. 

To convert an unsigned number with w-bits to a number with more than w bits, we simply add 0s to the left. If we had a 16-bit unsigned number and we wanted to convert it to a 32-bit number, we fill the leading 16 bits with 0s. This is called zero extension. 

To convert a two’s complement number with w bits to a word which has more than w bits, we can use sign extension. For example, we have the number -4 in a 16 bit word and we wanted to convert this into a 32 bit word.

Shortcut to negate a two’s complement number is to invert every 0 to 1 and every 1 to 0, and then add one to the result.

And to convert this 16-bit version of -4 to a 32-bit version, we copy the sign bit 16 times on to the left.




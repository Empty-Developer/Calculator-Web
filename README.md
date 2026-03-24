# 🔢 Simple JS Calculator

A lightweight and functional calculator built using HTML, CSS, and vanilla JavaScript. It performs basic arithmetic operations in real time.

## 📁 Project overview

* **Functional:**
     * **Arithmetic operations:** Addition, subtraction, multiplication and division.
     * **Working with decimal fractions:** Support for the decimal point.
     * **Error handling:** If an invalid expression is entered (for example, two operators in a row), the calculator will display the message "Error" instead of crashing the script.
     * **Clear Screen:** Quickly clear the input field with the "C" key.
* **Technical features:**
    * **```eval()``` logic:** The built-in JavaScript ```eval()``` function is used to evaluate expressions, allowing complex strings to be treated as mathematical operations.
    * **Try-Catch Block:** The computation logic is wrapped in a ```try...catch``` block, which ensures the stability of the application in the event of input *errors*.
    * **Read-only Display:** The input is set to ```read-only```, so that input is performed exclusively through the button interface.
### 🛠 How it works

1. ```appendToDisplay(input)```: When you press any number or operator, the character is added to the end of the string in the ```input``` field.
2. ```calculate()```: When you press *```=```*, the function takes the accumulated string and calculates the result.
3. ```clearDisplay()```: Clears the display ```value```.


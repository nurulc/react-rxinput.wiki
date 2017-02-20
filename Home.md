# Masked Input

Input Validation as you type, using only regular expression to perform the validation. To support this capability I had to implement a new kind of regular expression matcher. JavaScript has really good regular expression matching capability, but it as one serious limitation, you need the entire string.

    var rx = /Red|Blue/;
    rx.test('Blu');  // returns a false 

on the other hand

    rx.test('Blue'); // returns a true

So you cannot use a regular expression to check for a partial match. So suppose we want to validate a US phone number:

    var rx = /[0-9]{3}-[0-9]{3}-[0-9]{4}/; // note [0-9] could be replaces '\d', but it is less clear
    rx.test('917-'); 

// note [0-9] could be replaces '\d', but it is less clear





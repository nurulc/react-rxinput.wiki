# Masked Input

Input Validation as you type, using only regular expression to perform the validation. To support this capability I had to implement a new kind of regular expression matcher. JavaScript has really good regular expression matching capability, but it as one serious limitation, you need the entire string.

    var rx = /Red|Blue/;
    'Blu'.match(rx)  // return s a false 






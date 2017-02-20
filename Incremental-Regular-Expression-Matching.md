### How to use the API 
_Incremental Regular expression matching_

### Code Example

    import {incrRegEx, DONE, MAYBE, MORE} from 'incr-regex-package';
    
    // example match a US phone number
    var rx = incrRegEx( /\\d{3}-\\d{3}-\\d{4}/ );

we are trying to match '**_212-409-5123_**'

    rx.match('2'); // => true,  matched "2..."

Now type an invalid character '2-', the '-' character is not allowed here

    rx.match('-'); // => false , i.e. it did not accept the character
 
add some more valid characters and an invalid one
   
    rx.match('1'); // => true ,  matched '21...'
    rx.match('2'); // =>  true   matched '212..'
    rx.match('4'); // =>  false , expected '-'
    
    rx.match('-'); // => true , matched '212-...'

_and so on ...._ Until we get to the end
 
    rx.match('3'); // => true,  matched '212-409-5123'
    
    rx.state() === DONE; // true

### State of the match

The match can be in one of 3 states:

    rx.state()

1. DONE _The match is complete, no more characters will be accepted_
1. MORE _The matcher need more input before we have a success match_
1. MAYBE _The matching is successful, but it will allow more characters to be entered_


### Extension to support input Mask


### Auto complete (partial)


### Input suggestion


Welcome to the cf2018demo wiki!

Random Notes:

FYI, default function arguments will not work in JavaScript on IE11.

code like this:
this.getOrderTotal = function(currency='dollar') {}

Crashes.

the fix:
function(currency) {
if (currency === undefined) {
currency = 'dollar';
}

}
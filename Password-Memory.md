## If you use the `remember` option slider to keep Tusk open

Your master password exists in two places.

1. Briefly while you type your password in and unlock your database, it exists in the HTML document of the browser pop-up.  
2. For a specified period of time, your password is transmitted via [Message Passing](https://developer.chrome.com/apps/messaging) to the Tusk [Background page](https://developer.chrome.com/extensions/background_pages), where it lives encrypted in-memory.  

In-memory encryption safeguards against a casual scan of memory.  The encryption key is stored within the same background memory.  Background memory is lost when the browser exits or when your computer is powered off.  In many cases, it can persist through a "sleep" or screen lock.

## If you don't use the `remember` option

Your password only touches the Popup's HTML document.  As soon as the popup closes, your master credentials are lost.
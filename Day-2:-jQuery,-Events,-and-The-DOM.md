JQuery: "Write less, do more."
- Offers a simple way to perform common JavaScript tasks such as selecting elements, perform tasks, and handle events.
- You can find elements using CSS-style selectors `$('li.hot')`
- JQuery is preferred over JavaScript as its much faster at selecting elements, can be more accurate about which elements to select, usually requires less code, and is used by most front end developers.
- You can use .notation to use more than one method on the same selection of elements also known as chaining. `$('li[id!="one"]').hide().delay(500).fadeIn(1400);`
- You can retrieve the html or text content of an element by using the dot notation `.html()` & `.text()`
- `.each()` allows you to perform one or more statements on each of the items in the selection of elements that is returned by a selector.
- `this` or `$(this)` accesses the current element when the `.each()` method goes through each element.
- The `.on()` method is used to handle all events. `.on(events[, selector][, data], function(e));
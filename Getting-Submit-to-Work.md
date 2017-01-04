This part is pretty easy, but you need to integrate it with the Hints functionality.

- Lets add the submit button behavior.  The first part of the process will be to catch the button event and fill in the City textarea.  First, set up a click callback function.  We want to prevent the default behavior of reloading the page on submit.
```
$("#weatherButton").click(function(e){
  var value = $("#cityfield").val();
  console.log(value);
  e.preventDefault();
});
```
- Now fill in the City textarea with the city you got from the form.
```
  $("#displayCity").text(value);
```
- That is all there is to it.  Now you should have a hint system that allows you to pick a city and fill in the City textarea.  In the next step we will call the weatherunderground REST service.


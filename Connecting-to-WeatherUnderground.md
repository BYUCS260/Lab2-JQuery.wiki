You may want to get the <a href="http://chrome.google.com/webstore/detail/rest-console/cokgbflfommojglbmbpenpphppikmonn?hl=en">REST Console</a> for chrome to look at the REST responses from the REST service.

I have found that the easiest API to use is the <a href="https://openweathermap.org/api">Open Weather</a> implementation.  You should read the <a href="https://openweathermap.org/current">documentation</a> to familiarize yourself with the details.  You will find sample code and a detailed description of the call format.  

The following steps will help you to be successful in this lab.

- You will need to apply for an API key that will be placed into the URL to query the weather. Apply for an API Key by creating an account at <a href="https://openweathermap.org/appid">https://openweathermap.org/appid</a>
- Use this URL key to experiment with queries in the URL field of your browser.  You should be able to enter something like

```
https://api.openweathermap.org/data/2.5/weather?units=imperial&appid=APIKEY&q=Provo
```

to see what will be returned in the JSON object.  
- Use the ID tag on the <a href="http://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model">DOM</a> entry for the weather div to fill in the weather.  In our example, the id is weather.

```
<p>Current Weather</p>
<div id="weather">No weather</div>
```

- In this example, we will be using the jquery ajax method to retrieve the content.  Inside of the callback for the submit button, you can add something like this to test the ajax call.

```
  var myurl= "https://api.openweathermap.org/data/2.5/weather?units=imperial&appid=APIKEY&q=";
  myurl += value;
  console.log(myurl);
  $.ajax({
    url : myurl,
    dataType : "json",
    success : function(data) {
        console.log(data);
    }
  });
```

You should be able to examine the json object to determine which fields are interesting to you. 
- You can display any of them that you find important.  For this example, we will look at the the city, current temperature, and current weather.  Then we will update the weather id div with html we generate from this data.

```
  var myurl= "https://api.openweathermap.org/data/2.5/weather?units=imperial&appid=APIKEY&q=";
  myurl += value;
  console.log(myurl);
  $.ajax({
    url : myurl,
    dataType : "json",
        success : function(parsed_json) {
            var location = parsed_json['name'];
            var weather = parsed_json['weather'][0]['main'];
            var temp = parsed_json['main']['temp'];
            var weather_icon = parsed_json['weather'][0]['icon'];
            var humidity = parsed_json['main']['humidity'];
            var temp_min = parsed_json['main']['temp_min'];
            var temp_max = parsed_json['main']['temp_max'];
            var wind_speed = parsed_json['wind']['speed'];
            everything = "<img src=\"http://openweathermap.org/img/w/" + weather_icon + ".png\"/>"
            everything += "<ul>";
            everything += "<li>Location: " + location;
            everything += "<li>Weather: " + weather + " (" + temp + "&#8457;)";
            everything += "<li>Low: " + temp_min + "&#8457; | High: " + temp_max + "&#8457;";
            everything += "<li>Humidity: " + humidity + "%";
            everything += "<li>Wind: " + wind_speed + " mph";
            everything += "</ul>";
            $("#weather").html(everything);
        }
  });
```






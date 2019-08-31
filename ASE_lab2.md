The main page is about HTML/CSS and JavaScript.
1.      JavaScript is used to call the API and reactions.
 ![](https://github.com/JiaqingLyu/CS5551/blob/master/screenshot/2-1.png)	

2.	The Wunderground API is no more available, so my assignment cannot use it, although my code has that part, there is no response from the API server.
  ![](https://github.com/JiaqingLyu/CS5551/blob/master/screenshot/2-2.png)	

(It throws an error.)
3.	Using API from openweather 
  ![](https://github.com/JiaqingLyu/CS5551/blob/master/screenshot/2-3.png)	

Weather in KC
 
  ![](https://github.com/JiaqingLyu/CS5551/blob/master/screenshot/2-4.png)	
 ![](https://github.com/JiaqingLyu/CS5551/blob/master/screenshot/2-5.png)	


4.	Here are the APIs we have used: 
http://api.openweathermap.org/data/2.5/weather?appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial&lat=

http://api.openweathermap.org/data/2.5/forecast?lat="+lat+"&lon="+long+"&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial

http://api.openweathermap.org/data/2.5/forecast/daily?lat="+lat+"&lon="+long+"&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial



5.	Source code:
6.	OCTYPE html>
<html lang="en">



<head>
    <meta http-equiv="viewport" content="width=device-width, initial-scale=1" charset="UTF-8">
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js"></script>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.4/angular.min.js"
            type="application/javascript"></script>

    <link rel="stylesheet" type="text/css" href="style.css">
    <title>Title</title>
</head>



<body class="bodybox">
<H2 style="text-align: center; color: whitesmoke">Weather</H2>
<hr>

<div class="weatherbox" ng-app="weather" ng-controller="weatherctrl">
    <div class="container">
        <div class="row">
            <div class="col-4">
                <div class="form-group  " style="width: 200px; ">
                    <label for="statename">State Name:</label>
                    <input type="text" class="form-control" style="width: 90%" id="statename" placeholder="MO">
                </div>
                <div class="form-group" style="width: 200px;">
                    <label for="cityname">City Name:</label>
                    <input type="text" class="form-control" style="width: 90%" id="cityname" placeholder="Kansas City" >
                </div>
                <button type="submit" class="btn btn-default" id="btn" ng-click="getWeather()">Show Weather</button>
            </div>



            <div class="col-8">
                <div class="weatherModuler">
                    <p class="carpenter" ng-bind-html="cweather" ng-style="{float:'left'}"></p>
                    <div class="currentIcon" ng-bind-html="currentIcon" ng-style="{float:'left',width:'200px'}"></div>
                </div>
            </div>
        </div>

    </div>




    <!--<div class="container">-->
    <div ng-repeat="x in weatherHours" class="weatherModule">
        {{x.currentWeather}}<br/>
        {{x.currentD}}<br/>
        {{x.currentforecast}}<br/>
        <img src={{x.currentIcon}}>
    </div>
</div>

<script>
    angular.module('weather', [])
        .controller('weatherctrl', function($scope, $http,$sce,$window) {
            //var url1='http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/q/'+$scope.statename+'/'+cn+'.json'
            $scope.getWeather = function () {
                var sn = angular.element(document.getElementById('statename')).val(); //add 'angular.element' in angularjs for getting element value
                var cns = angular.element(document.getElementById('cityname')).val();
                console.log(cns);
                console.log(sn);
                //api.openweathermap.org/data/2.5/weather?q={city name}
                //http://api.openweathermap.org/data/2.5/weather?id=524901&APPID={611f55ede9e91de33e860e7ef237a0ba}
                $http.get('http://api.wunderground.com/api/611f55ede9e91de33e860e7ef237a0ba/conditions/q/' + sn + '/' + cns + '.json').then(function onSuccess(response) {
                    // console.log('http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/q/'+sn+'/'+cns+'.json');
                    console.log(response);
                    var temp = response.data.current_observation.temp_f;
                    var icon = response.data.current_observation.icon_url;
                    var weather = response.data.current_observation.weather;
                    var wind = response.data.current_observation.wind_mph;
                    var humidity = response.data.current_observation.relative_humidity;
                    var visibility = response.data.current_observation.visibility_km
                    console.log(temp);
                    $scope.cweather = $sce.trustAsHtml(
                        "<b>Current temperature:</b>" + temp + " &deg; F <br><b>weather:</b> " + weather + "  <br><b>wind:</b> " + wind + " mph<br><b>humidity:</b> " + humidity + "<br><b>visibility:</b> " + visibility + " km");
                    $scope.currentIcon = $sce.trustAsHtml("<img src='" + icon + "'/>");
                }).catch(function onError() {
                    $window.alert("No cities match your search query! Please check your input!(include whitespace if needed!)");
                })

                $http.get('http://api.wunderground.com/api/611f55ede9e91de33e860e7ef237a0ba/forecast/q/'+sn+'/'+cns+'.json').then(function (response1) {
                    console.log(response1);
                    hours = response1.data.forecast.txt_forecast.forecastday;
                    var myArray = [];
                    for (var i = 1; i < hours.length && i < 6; i++) {
                        var period = hours[i].period;
                        var icon = hours[i].icon_url;
                        var fcttext_metric = hours[i].fcttext_metric;
                        var title = hours[i].title;
                        var fcttext = hours[i].fcttext;
                        myArray.push({
                            currentWeather: "Forecast period: " + period  + " title: " + title ,
                            currentD: "Description: " + fcttext,
                            currentforecast: " Forecast_metric:" + fcttext_metric,
                            currentIcon: icon
                        })
                        $scope.weatherHours = myArray;
                    }


                })

            }
        })
</script>
</body>
</html>

hr {
    margin-top: 0px;
    margin-bottom: 20px;
    border: 0;
    border-top: 5px dotted #BCBBBB;
}
.weatherModule {
    display: inline-block;
    background: #f2f2f2;
    height: auto;
    width: auto;
    border: 1px dashed #ccc;
    padding: 1em;
    opacity:0.50;
}

.weatherModuler {
    background: #f2f2f2;
    height: 190px;
    width: 350px;
    border: 1px dashed #ccc;
    padding: 1em;
    opacity:0.50;
}

.weatherbox {
    margin: 0 auto;
    border: #0f0f0f 5px;
    height:1300px ;
    width: 800px;
}
.bodybox{
    background-image: url("https://github.com/scvnq/demo1/blob/master/lab2/lab2/imgdir/Screen%20Shot%202019-02-02%20at%2012.46.47%20PM.png?raw=true") ;

}
.weatherM
{opacity:0.50;
}





// getting location
window.onload = function() {
    if (navigator.geolocation) {
        var startPos;
        var lat;
        var long;
        var geoSuccess = function(position) {
            startPos = position;
            lat = startPos.coords.latitude;
            long = startPos.coords.longitude;
            
            var url1 = "http://api.openweathermap.org/data/2.5/weather?appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial&lat="+lat+"&lon="+long;
            $.getJSON( url1, function( data1 ) {
                var city_name = data1.name;
                var icon = "http://openweathermap.org/img/w/"+data1.weather[0].icon+".png";
                var temp = data1.main.temp;
                document.getElementById('jumbo-content').innerHTML = 'Weather in the city of '+city_name+'<br><img src="'+icon+'"/>&nbsp;&nbsp;'+temp+' &deg;F';
                
                document.getElementById('panel-head').innerHTML = 'Details for '+city_name;
                
                var pres = data1.main.pressure;
                var hum = data1.main.humidity;
                var min_temp = data1.main.temp_min;
                var max_temp = data1.main.temp_max;
                document.getElementById('pressure').innerHTML = pres+' atm';
                document.getElementById('humidity').innerHTML = hum+' %';
                document.getElementById('min-temp').innerHTML = min_temp+' &deg;F';
                document.getElementById('max-temp').innerHTML = max_temp+' &deg;F';
            });
            
            var url2 = "http://api.openweathermap.org/data/2.5/forecast?lat="+lat+"&lon="+long+"&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial";
            $.getJSON( url2, function( data2 ) {
                var city = data2.city.name;
                document.getElementById('panel-hourly-head').innerHTML = 'Hourly Details for '+city;
                document.getElementById('panel-daily-head').innerHTML = 'Daily Details for '+city;
                
                var listArray = data2.list;
                
                // hourly details
                var hourly_table = document.getElementById('hourly-table');
                for (var i=0; i<listArray.length; i++) {
                    if (i % 3 == 0) {
                        var row = hourly_table.insertRow(-1);
                    }
                    var cell1 = row.insertCell(-1);
                    cell1.innerHTML = listArray[i].dt_txt;
                    var cell2 = row.insertCell(-1);
                    var icon_hourly = "http://openweathermap.org/img/w/"+listArray[i].weather[0].icon+".png";
                    cell2.innerHTML = '<img src="'+icon_hourly+'"/>&nbsp;&nbsp;'+listArray[i].main.temp+' &deg;F';
                }
            });
            
            var url3 = "http://api.openweathermap.org/data/2.5/forecast/daily?lat="+lat+"&lon="+long+"&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial";
            $.getJSON( url3, function( data3 ) {
                
                var listArray_daily = data3.list;
                
                //daily details
                var daily_table = document.getElementById('daily-table');
                for (var j=0; j<listArray_daily.length; j++) {
                    if (j % 3 == 0) {
                        var row_daily = daily_table.insertRow(-1);
                    }
                    var cell1_daily = row_daily.insertCell(-1);
                    var d = new Date(listArray_daily[j].dt);
                    cell1_daily.innerHTML = d;
                    var cell2_daily = row_daily.insertCell(-1);
                    var icon_daily = "http://openweathermap.org/img/w/"+listArray_daily[j].weather[0].icon+".png";
                    cell2_daily.innerHTML = '<img src="'+icon_daily+'"/>&nbsp;&nbsp;'+listArray_daily[j].temp.day+' &deg;F';
                }
            });
                      
        };
        navigator.geolocation.getCurrentPosition(geoSuccess); 
    } else {
        document.getElementById('jumbo-content').innerHTML = "Geolocation is not supported by this browser.";
    }
    
}

var saved_search = "";
saved_search = '<div class="panel panel-primary">';
saved_search += '<div class="panel-heading" id="panel-ss-head">Recent Searches</div>';
saved_search += '<div class="panel-body" id="panel-ss-content">';
saved_search += '</div></div>';


$("#search-form").submit(function searchFunction(e) {
    e.preventDefault();
    var term = document.getElementById('search-term').value;

    var url1 = "http://api.openweathermap.org/data/2.5/weather?appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial&q="+term+",us";
    $.getJSON( url1, function( data1 ) {
        var city_name = data1.name;
        var icon = "http://openweathermap.org/img/w/"+data1.weather[0].icon+".png";
        var temp = data1.main.temp;
        document.getElementById('jumbo-content').innerHTML = 'Weather in the city of '+city_name+'<br><img src="'+icon+'"/>&nbsp;&nbsp;'+temp+' &deg;F';

        document.getElementById('panel-head').innerHTML = 'Details for '+city_name;

        var pres = data1.main.pressure;
        var hum = data1.main.humidity;
        var min_temp = data1.main.temp_min;
        var max_temp = data1.main.temp_max;
        document.getElementById('pressure').innerHTML = pres+' atm';
        document.getElementById('humidity').innerHTML = hum+' %';
        document.getElementById('min-temp').innerHTML = min_temp+' &deg;F';
        document.getElementById('max-temp').innerHTML = max_temp+' &deg;F';
    });

    var url2 = "http://api.openweathermap.org/data/2.5/forecast?q="+term+",us&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial";
    $.getJSON( url2, function( data2 ) {
        var city = data2.city.name;
        document.getElementById('panel-hourly-head').innerHTML = 'Hourly Details for '+city;
        document.getElementById('panel-daily-head').innerHTML = 'Daily Details for '+city;

        var listArray = data2.list;

        // hourly details
        document.getElementById('hourly-table').innerHTML="";
        var hourly_table = document.getElementById('hourly-table');
        for (var i=0; i<listArray.length; i++) {
            if (i % 3 == 0) {
                var row = hourly_table.insertRow(-1);
            }
            var cell1 = row.insertCell(-1);
            cell1.innerHTML = listArray[i].dt_txt;
            var cell2 = row.insertCell(-1);
            var icon_hourly = "http://openweathermap.org/img/w/"+listArray[i].weather[0].icon+".png";
            cell2.innerHTML = '<img src="'+icon_hourly+'"/>&nbsp;&nbsp;'+listArray[i].main.temp+' &deg;F';
        }
    });

    var url3 = "http://api.openweathermap.org/data/2.5/forecast/daily?q="+term+",us&appid=1b83a17d019aea7811a9f93bf08d5c3a&mode=JSON&units=imperial";
    $.getJSON( url3, function( data3 ) {

        var listArray_daily = data3.list;

        //daily details
        document.getElementById('daily-table').innerHTML="";
        var daily_table = document.getElementById('daily-table');
        for (var j=0; j<listArray_daily.length; j++) {
            if (j % 3 == 0) {
                var row_daily = daily_table.insertRow(-1);
            }
            var cell1_daily = row_daily.insertCell(-1);
            var d = new Date(listArray_daily[j].dt);
            cell1_daily.innerHTML = d.toDateString();
            var cell2_daily = row_daily.insertCell(-1);
            var icon_daily = "http://openweathermap.org/img/w/"+listArray_daily[j].weather[0].icon+".png";
            cell2_daily.innerHTML = '<img src="'+icon_daily+'"/>&nbsp;&nbsp;'+listArray_daily[j].temp.day+' &deg;F';
        }
    });
    
    
    // saving searches
    var save_search_button = "";
    if(typeof(Storage) !== "undefined") {

      localStorage.setItem("searchTerm",term);
        save_search_button = '<button class="btn btn-primary" id="search" onclick="searchFunction()">'+localStorage.getItem("searchTerm")+'</button>';
    }
        document.getElementById("saved-search").innerHTML = saved_search;
        document.getElementById("panel-ss-content").innerHTML += save_search_button;
 
});


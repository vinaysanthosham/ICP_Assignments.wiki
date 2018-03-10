Welcome to ASE ICP Assignment 8 WIKI Page!!!

Name: Vinay Santhosham

Class Id: 32

LabId: 7-2

Mail-id: vsvzw@mail.umkc.edu

Professor: Yug Yung Lee

Task for this assignment is to build a node.js application with numbers api and api which is used in project.

## Application-1

-> The following screenshot displays the application overview.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/numbersappoverview.JPG)

-> The following screenshots display the validations for the text fields.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/numbersapivalid.JPG)

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/numbersvalid2.JPG)

-> The following screenshot displays the output of number api application

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/numbersoutput.JPG)


## Application-2

Open the command prompt and give the following command to run the application

--> node server.js

-> The following screenshot displays commands in command prompt

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/commandprompt.JPG)

-> Following is the code snippet for API implementation.

`.controller('View1Ctrl', function ($scope, $http) {
        $scope.venueList ;
        $scope.mostRecentReview;
        $scope.getVenues = function () {
           // var placeEntered = document.getElementById("txt_placeName").value;
            var searchQuery = document.getElementById("txt_searchFilter").value;
            if ( searchQuery != "") {
                document.getElementById('div_ReviewList').style.display = 'none';
                //This is the API that gives the list of venues based on the place and search query.
                var handler = $http.get("https://sandbox-healthservice.priaid.ch/issues/"+ searchQuery +"/info?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6Inllc3RoZXJlaXNtYWlsQGdtYWlsLmNvbSIsInJvbGUiOiJVc2VyIiwiaHR0cDovL3NjaGVtYXMueG1sc29hcC5vcmcvd3MvMjAwNS8wNS9pZGVudGl0eS9jbGFpbXMvc2lkIjoiMjk1OSIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvdmVyc2lvbiI6IjIwMCIsImh0dHA6Ly9leGFtcGxlLm9yZy9jbGFpbXMvbGltaXQiOiI5OTk5OTk5OTkiLCJodHRwOi8vZXhhbXBsZS5vcmcvY2xhaW1zL21lbWJlcnNoaXAiOiJQcmVtaXVtIiwiaHR0cDovL2V4YW1wbGUub3JnL2NsYWltcy9sYW5ndWFnZSI6ImVuLWdiIiwiaHR0cDovL3NjaGVtYXMubWljcm9zb2Z0LmNvbS93cy8yMDA4LzA2L2lkZW50aXR5L2NsYWltcy9leHBpcmF0aW9uIjoiMjA5OS0xMi0zMSIsImh0dHA6Ly9leGFtcGxlLm9yZy9jbGFpbXMvbWVtYmVyc2hpcHN0YXJ0IjoiMjAxOC0wMy0xMCIsImlzcyI6Imh0dHBzOi8vc2FuZGJveC1hdXRoc2VydmljZS5wcmlhaWQuY2giLCJhdWQiOiJodHRwczovL2hlYWx0aHNlcnZpY2UucHJpYWlkLmNoIiwiZXhwIjoxNTIwNjYwMjA2LCJuYmYiOjE1MjA2NTMwMDZ9.Gyvf8mm_NFQK0zYnqRsdFy3CdDAaNzMDqdMUhRqKhE4&language=en-gb&format=json");
                handler.success(function (data) {
                            $scope.venueList =
                                 data.Description;
                })
                handler.error(function (data) {
                    alert("There was some error processing your request. Please try after some time.");
                });
            }
        }`

-> The following screenshot displays application over view.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/app%20overview.JPG)


-> The following screenshot displays output when ID is entered.

## Output-1

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/issue%20104.JPG)

## Output-2

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/issue107.JPG)

-> The following screenshot displays the ID that are available.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP%208/Documentation/IDS.JPG)


Source Code Link:
https://github.com/vinaysanthosham/ICP_Assignments/tree/master/ICP%208/Source
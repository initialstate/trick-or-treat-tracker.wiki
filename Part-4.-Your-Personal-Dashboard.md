<img width="100%" alt="screen shot 2017-10-23 at 11 36 00 am" src="https://user-images.githubusercontent.com/10930201/31903934-5e33b780-b7ef-11e7-8c01-e221a7e4a696.png">

Head on over to [Initial State](https://www.initialstate.com/) and check out your dashboard! You should see a bucket called "🎃 Trick or Treat Tracker". Wave your hand near the motion sensor and watch it update!

My dashboard consists of 2 [Summary Tiles](http://support.initialstate.com/knowledgebase/articles/1085029-tiles-data-view-type-summary-statistics) displaying the Last value and a [Histogram](http://support.initialstate.com/knowledgebase/articles/1087315-tiles-data-view-type-histogram) of event count so I can see what times the sensor was triggered.

Two things to consider:
1. You probably want to divide the count of "Hungry Humans" by 2 to account for the fact that the same person will pass in front of the motion sensor on twice - on their way to your door and on their way back. You can do this with [Real-Time Expressions](http://support.initialstate.com/knowledgebase/articles/1093237-real-time-expressions-introduction) using the equation **=math.round(([:candy: Hungry Humans? :candy:]/2),0)**
2. 
Now just imagine being able to see a dozen different motion sensor readings from a dozen different devices on the same dashboard. You can also [setup text alerts](http://support.initialstate.com/knowledgebase/articles/1137235-triggers-introduction) for when motion is detected from a specific sensor. 

[<< Part 3: The Code](Part-3.-The-Code)
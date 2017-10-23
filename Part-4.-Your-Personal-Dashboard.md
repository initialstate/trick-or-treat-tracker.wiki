<img width="100%" alt="screen shot 2017-10-23 at 11 36 00 am" src="https://user-images.githubusercontent.com/10930201/31903934-5e33b780-b7ef-11e7-8c01-e221a7e4a696.png">

Head on over to [Initial State](https://www.initialstate.com/) and check out your dashboard! You should see a bucket called "🎃 Trick or Treat Tracker". Wave your hand near the motion sensor and watch it update!

My dashboard consists of 2 [Summary Tiles](http://support.initialstate.com/knowledgebase/articles/1085029-tiles-data-view-type-summary-statistics) displaying the Last value and a [Histogram](http://support.initialstate.com/knowledgebase/articles/1087315-tiles-data-view-type-histogram) of event count so I can see what times the sensor was triggered.

Three things to consider:
1. You probably want to divide the count of "Hungry Humans" by 2 to account for the fact that the same person will pass in front of the motion sensor on twice - on their way to your door and on their way back. You can do this with [Real-Time Expressions](http://support.initialstate.com/knowledgebase/articles/1093237-real-time-expressions-introduction) using the equation **=math.round(([:candy: Hungry Humans? :candy:]/2),0)**
2. You can test how sensitive your motion sensor seems to be and place it on your sidewalk accordingly. I suggest keeping it far enough from the door that it doesn't trigger when someone's standing at the door.
3. You can also [setup text alerts](http://support.initialstate.com/knowledgebase/articles/1137235-triggers-introduction) to tell you someone is approaching! 

[<< Part 4: The Code](Part-4.-The-Code) - [Part 5: Putting it all Together >>](Part-5.-Putting-it-all-Together)
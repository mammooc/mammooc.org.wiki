Current Standard:
https://github.com/openHPI/mooc-standards/blob/master/sampleCourse.xml

### Suggestions for MOOC Standard Improvement
* Subtitles + Subtitle Languages
* open_for_registration (true/false)
* course information language (e.g. course lang. is spanish, but information on the course is provided in english) 

1.April (but no jokes)
* add doubly linked list (uuid previous iteration, uuid following iteration), to track other iterations of courses
* start_date and end_date was declared as not Null in our database, we remove that, because several mooc Providers (e.g. coursera, edX), do not provide these data in all cases (or never)
* instructors - changing from array of String to String since we get only one String, even if there are multiple instructors, having an array make things more complicated for us
* workload - previously we had minimum_weekly_workload and maximum_weekly_workload (as floats), but unfortunately nearly nobody gives us these values, and if we get some data about the workload, it is in most cases just a simple String (e.g. edX) That is why we reintroduce workload as String
* maybe add connections between topic-related/required knowledge courses (thinking of course tracks)

7.April (but no jokes)
* introducing has_paid_version and has_free_version as Booleans, one of them has to be true (Depending on the provider, courses are either free, paid or free&paid available. We want to cover all these possibilities. There was also the idea, to cover this within one integer variable, that expresses this possibilities, but multiple Booleans lead to a better understanding.)


### openHPI API improvement requests
* Abstract (Die Zusammenfassung des Kurses im oberen Teil)
* Description als HTML (ist derzeit Raw-Text, damit geht auch die Formatierung verloren, mittels HTML könnten Formatierungen mit übertragen werden)
* Type of Achievement (wird derzeit nicht herausgegeben)
* Categories (Kategorien, in die der Kurs eingeteilt werden kann, z.B. ["Computer Science","C++", "Computer Graphics", "Software Visualization"])
* Requirements (Wissens-Voraussetzungen für den Kurs, als Text, z.B. "Deep knowledge of underlying concepts of object oriented Programming.")
* Costs (sofern vorhanden) + Price_Currency
* Workload (Aufwand, sofern vorhanden)
* Tracks (?)
** with certifictae and costs information
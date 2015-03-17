# General
* Use soft-tabs with a two space indent.
* Keep lines fewer than 80 characters.
* Never leave trailing whitespace.
* End each file with a blank newline.
* Use spaces around operators, after commas, colons and semicolons, around { and before } (except Hashes).
    ```Ruby
    sum = 1 + 2
    a, b = 1, 2
    1 > 2 ? true : false; puts "Hi"
    [1, 2, 3].each { |e| puts e }
    hash = {one: 1, two: 2}
    ```

* No spaces after (, [ or before ], ).
    ```Ruby
    some(arg).other
    [1, 2, 3].length
    ```

* No spaces after !.
    ```Ruby
    !array.include?(element)
    ```

* Indent `when` as deep as `case`.
    ```Ruby
    case
    when song.name == "Misty"
      puts "Not again!"
    when song.duration > 120
      puts "Too long!"
    when Time.now.hour > 21
      puts "It's too late"
    else
      song.play
    end

    kind = case year
           when 1850..1889 then "Blues"
           when 1890..1909 then "Ragtime"
           when 1910..1929 then "New Orleans Jazz"
           when 1930..1939 then "Swing"
           when 1940..1950 then "Bebop"
           else "Jazz"
           end
    ```

* Use empty lines between defs and to break up a method into logical paragraphs.
    ```Ruby
    def some_method
      data = initialize(options)

      data.manipulate!

      data.result
    end

    def some_method
      result
    end
    ```
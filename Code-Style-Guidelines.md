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

# Syntax
* Use def with parentheses when there are arguments. Omit the parentheses when the method doesn't accept any arguments.
    ```Ruby
    def some_method
      # body omitted
    end

    def some_method_with_arguments(arg1, arg2)
      # body omitted
    end
    ```

* Don't use brackets when calling methods. Except of nested Arguments.
    ```Ruby
    # bad
    m1(m2(arg))
    m1 m2 arg  # where belongs the arg?

   # good
   method arg1, arg2
   m1 m2(arg)
   ```

* The `and` and `or` keywords are banned. It's just not worth it. Always use `&&` and `||` instead.
* Never use `unless` with `else`.
* Don't use parentheses around the condition of an `if/unless/while`.
* Prefer `{...}` over `do...end` for single-line blocks. Avoid using `{...}` for multi-line blocks (multiline chaining is always ugly). Always use `do...end` for "control flow" and "method definitions" (e.g. in Rakefiles and certain DSLs). Avoid `do...end` when chaining.
    ```Ruby
    names = ["Bozhidar", "Steve", "Sarah"]

    # good
    names.each { |name| puts name }

    # bad
    names.each do |name|
      puts name
    end

    # good
    names.select { |name| name.start_with?("S") }.map { |name| name.upcase }
  
    # bad
    names.select do |name|
      name.start_with?("S")
    end.map { |name| name.upcase }
    ```

* Avoid return where not required.
    ```Ruby
    # bad
    def some_method(some_arr)
      return some_arr.size
    end

   # good
   def some_method(some_arr)
     some_arr.size
   end
    ```
* Use spaces around the `=` operator when assigning default values to method parameters.
* Using the return value of = (an assignment) is ok.
    ```Ruby
    # bad
    if (v = array.grep(/foo/)) ...

    # good
    if v = array.grep(/foo/) ...

    # also good - has correct precedence.
    if (v = next_value) == "hello" ...
    ```

* Use ||= freely to initialize variables.
    ```Ruby
    # set name to Bozhidar, only if it's nil or false
    name ||= "Bozhidar"
    ```

* Don't use ||= to initialize boolean variables. (Consider what would happen if the current value happened to be false.)
    ```Ruby
    # bad - would set enabled to true even if it was false
    enabled ||= true

    # good
    enabled = true if enabled.nil?
    ```

* Use _ for unused block parameters.
    ```Ruby
    # bad
    result = hash.map { |k, v| v + 1 }

    # good
    result = hash.map { |_, v| v + 1 }
    ```

# Naming

* Use `snake_case` for methods and variables.
* Use `CamelCase` for classes and modules. (Keep acronyms like HTTP, RFC, XML uppercase.)
* Use `SCREAMING_SNAKE_CASE` for other constants.
* The names of predicate methods (methods that return a boolean value) should end in a question mark. (i.e. `Array#empty?`).
* The names of potentially "dangerous" methods (i.e. methods that modify `self` or the arguments, `exit!`, etc.) should end with an exclamation mark. Bang methods should only exist if a non-bang method exists.

# Classes

* Indent the public, protected, and private methods as much the method definitions they apply to. Leave one blank line above them.
    ```Ruby
    class SomeClass
      def public_method
        # ...
      end
  
      private
      def private_method
        # ...
      end
    end
    ```

# Exceptions

* Don't use exceptions for flow of control.
    ```Ruby
    # bad
    begin
      n / d
    rescue ZeroDivisionError
      puts "Cannot divide by 0!"
    end

    # good
   if d.zero?
     puts "Cannot divide by 0!"
   else
     n / d
   end
   ```

# Collections

* Prefer %w to the literal array syntax when you need an array of strings.
    ```Ruby
    # bad
    STATES = ["draft", "open", "closed"]
    
    # good
    STATES = %w(draft open closed)
    ```

* Use `Set` instead of `Array` when dealing with unique elements. Set implements a collection of unordered values with no duplicates. This is a hybrid of `Array`'s intuitive inter-operation facilities and Hash's fast lookup.
* Use symbols instead of strings as hash keys.
    ```Ruby
    # bad
    hash = { "one" => 1, "two" => 2, "three" => 3 }
    
    # good
    hash = { :one => 1, :two => 2, :three => 3 }
    ```

# Strings

* Prefer string interpolation instead of string concatenation:
    ```Ruby
    # bad
    email_with_name = user.name + " <" + user.email + ">"
    
    # good
    email_with_name = "#{user.name} <#{user.email}>"
    ```

* Use double-quoted strings. Interpolation and escaped characters will always work without a delimiter change, and ' is a lot more common than " in string literals.
    ```Ruby
    # bad
    name = 'Bozhidar'
  
    # good
    name = "Bozhidar"
    ```

* Avoid using `+` when you need to construct large Strings or Arrays. Instead, use `<<`. Concatenation mutates the string instance in-place and is always faster than `+`, which creates a bunch of new string objects.
    ```Ruby
    # good and also fast
    html = ""
    html << "<h1>Page title</h1>"

    paragraphs.each do |paragraph|
      html << "<p>#{paragraph}</p>"
    end
    ```

# Regular Expressions

* Avoid using $1-9 as it can be hard to track what they contain. Named groups can be used instead.
    ```Ruby
    # bad
    /(regexp)/ =~ string
    ...
    process $1

    # good
    /(?<meaningful_var>regexp)/ =~ string
    ...
    process meaningful_var
    ```

* Use `x` modifier for complex regexps. This makes them more readable and you can add some useful comments. Just be careful as spaces are ignored.
    ```Ruby
    regexp = %r{
      start         # some text
      \s            # white space char
      (group)       # first group
      (?:alt1|alt2) # some alternation
      end
    }x
    ```

# Percent Literals

* Use `%w` freely.
    ```Ruby
    STATES = %w(draft open closed)
    ```

* Use `%()` for single-line strings which require both interpolation and embedded double-quotes. For multi-line strings, prefer heredocs.
    ```Ruby
    # bad (no interpolation needed)
    %(<div class="text">Some text</div>)
    # should be "<div class=\"text\">Some text</div>"

    # bad (no double-quotes)
    %(This is #{quality} style)
    # should be "This is #{quality} style"

    # bad (multiple lines)
    %(<div>\n<span class="big">#{exclamation}</span>\n</div>)
    # should be a heredoc.

    # good (requires interpolation, has quotes, single line)
    %(<tr><td class="name">#{name}</td>)
    ```

* Use %r only for regular expressions matching more than one '/' character.
   ```Ruby
    # bad
    %r(\s+)

    # still bad
    %r(^/(.*)$)
    # should be /^\/(.*)$/

    # good
    %r(^/blog/2011/(.*)$)
    ```

# Hashes

* Use the newer JSON syntax instead of the old rocket syntax.
    ```ruby
    # good
    user = {
      login: "defunkt",
      name: "Chris Wanstrath",
      "followers-count": 245678
    }

    # bad
    user = {
      :login => "defunkt",
      :name => "Chris Wanstrath",
      "followers-count" => 52390235
    }
    ```

# Keyword Arguments

* Keyword arguments are recommended but not required when a method's arguments may otherwise be opaque or non-obvious when called. Additionally, prefer them over the old "Hash as pseudo-named args" style from pre-2.0 ruby.
So instead of this:

    ```Ruby
    def remove_member(user, skip_membership_check=false)
      # ...
    end
    
    # Elsewhere: what does true mean here?
    remove_member(user, true)
    ```

    Do this, which is much clearer.
    
    ```Ruby
    def remove_member(user, skip_membership_check: false)
      # ...
    end
    
    # Elsewhere, now with more clarity:
    remove_member user, skip_membership_check: true
    ```

# Tests

* Use `expect` syntax instead of `should` syntax

* For RSpec usage see here: [RSpec Expectations](http://www.rubydoc.info/gems/rspec-expectations/frames)

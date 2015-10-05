# Objectives of the Lab:
1.	Build a CLI app
2.	Understanding HTML document structure by using CSS Selectors
3.	Reinforce data structures and how to navigate through them
4.	Use Nokogiri

### Separation of Concerns:
(CLI and the actual Scraper to be in different files.)
-	scraper file (scraper.rb)
------- This is where the actual scraping should take place
-	student CLI file (student_cli.rb)
------- Actual CLI interface


(scraper.rb)
``` ruby
require 'nokogiri'
require 'open-uri'
require 'pry-bye-bug'

def students
  url = "https://learn-co-students.github.io/deploy-on-day-1-web-0915/"
  raw_data = open(url).read
  doc = Nokogiri::HTML(raw_data)
end
```

(student_cli.rb)
``` ruby
def run(students)
  puts "Welcome to the Student CLI page!"
  help
  command = gets.chomp
  while command.downcase != "exit"
    case command.downcase
    when 'help'
      help
    when 'list'
      list(students)
    when 'student'
      puts "Who would you like to see?"
      name = gets.chomp
      student_info = show(students, name)
    end
puts "Enter another command:"
    command = gets.chomp
  end
  
end

def help
  puts "Type 'list' to see a list of students, 'student' to see info about a particular student, 'exit' to quit, or 'help' to see this helpful message. "
end
```
###	CSS Selectors. 
-	View the actual page on the browser so students can determine what information they want to scrape.
-	Inspect elements and get students to narrow down exactly what CSS selectors get the desired information.

## How To Contribute
We are happy about everyone who contributes to mammooc!
Here is a little guide to simplify contributing for you: 

1. Fork the Repository 
2. Implement a new feature or fix a bug (have a look at our [Issues](https://github.com/mammooc/mammooc.org/issues))
3. Add tests for your code
 - we use rspec for model and controller tests
 - for our feature tests we use capybara (with selenium)
 - You can find all tests in the spec directory
 - To run all tests: ```rspec```
4. Create Pull request
 - if your request get two times a +1, we will merge your request 

If you want to do a perfect job:
- have a look at our [Code Style Guideline](Code Style Guidelines)
- we use rubocop to automatically correct the code: ```rake rubocop:run``` 

How you run the application on localhost:

1. please have a look at our environment variables
 - some of them are marked as necessary, these have to be set for running the application
2. we use passenger
 - to start the application: ```passenger start --ssl --ssl-certificate ./ssl/mammooc.pem -ssl-certificate-key ./ssl/mammooc.key```
 - the application is available: ```localhost:3000``` 

For manual test in a deployed version:
- Our dev-branch is deployed under: https://mammooc-dev.herokuapp.com/
- Username: Max Mustermann oder Maxi Musterfra
- Passwort: 12345678

For any questions:

1. open a new issue
2. add the label 'question'
3. Write down your question
4. we will answer as soon as possible :)

## How to report a bug
1. open a new issue
2. add label 'bug'
3. describe the problem in a way that we can reconstruct what you have done
4. add information about the browser you are using
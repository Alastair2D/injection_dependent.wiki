## Setup package.json
Under scripts, add "test":"jest".
At the top level, add the jest config instructions.
{  
  "name":"projectname",  
  "jest":{  
    "preset": "react-native",  
    "testEnvironment": "jsdom",  
    "setupFiles": [  
      "./\_\_test\_\_/setupTests.js"  
    ],  
    "verbose": true  
  },
..}
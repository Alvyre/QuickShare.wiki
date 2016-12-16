Prerequisites
-------------
The controller requires the validator library.
It is included by default in the project (in the *package.json* file).
Otherwise you can install it with this command:

	npm i --save validator

More information [here](https://www.npmjs.com/package/validator).

Methods
-------

The controller offers some methods:

	isUsernameValid: function(username)

This method takes a ***string*** in parameter and return a ***boolean***.
The username is valid if its length is between 3 and 20 characters.

	isObjectIDValid: function(id)

This method takes a ***string*** in parameter and return a ***boolean***.
The model of the ID is the mongoDB one. (24 chars, only alphanumeric chars / uppercase accepted)).
*regexp :  ' /^[0-9a-fA-F]{24}$/ '*

	isUserMailValid: function(mail)

This method takes a ***string*** in parameter and return a ***boolean***.
We use the library *'validator'* to check the e-mail. You can find more information [here](https://www.npmjs.com/package/validator).

	isUserPasswordValid: function(password)

This method takes a ***string*** in parameter and return a ***boolean***.
The password is valid if its length is superior or equal to 6 characters.

	checkBoolean: function(stringBool)

This method takes a ***string*** in parameter and return a ***boolean***.
*'true'* will return **true** state.
anything else will return **false** state.

	isVoteTypeValid: function(votetype)

This method take a ***string*** in parameter and return a ***boolean***.
*'upvote'* or *'downvote'* will return **true** state.
Anything else will return **false** state.

	sanitizeString: function(string)

This method takes a ***string*** in parameter and return a ***string***
We escape the string and normalize the string if it's an e-mail.
We use the library *'validator'* to do it. You can find more information [here](https://www.npmjs.com/package/validator).
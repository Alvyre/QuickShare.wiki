Prerequisites
-------------
The controller requires the validator library.<br/>
It is included by default in the project (in the *package.json* file).<br/>
Otherwise you can install it with this command:

	npm i --save validator

More information [here](https://www.npmjs.com/package/validator).

Methods
-------

The controller offers some methods:

	isUsernameValid: function(username)

This method takes a ***string*** in parameter and return a ***boolean***.<br/>
The username is valid if its length is between 3 and 20 characters.

	isObjectIDValid: function(id)

This method takes a ***string*** in parameter and return a ***boolean***.<br/>
The model of the ID is the mongoDB one. (24 chars, only alphanumeric chars / uppercase accepted)).<br/>
*regexp :  ' /^[0-9a-fA-F]{24}$/ '*

	isUserMailValid: function(mail)

This method takes a ***string*** in parameter and return a ***boolean***.<br/>
We use the library *'validator'* to check the e-mail. You can find more information [here](https://www.npmjs.com/package/validator).

	isUserPasswordValid: function(password)

This method takes a ***string*** in parameter and return a ***boolean***.<br/>
The password is valid if its length is superior or equal to 6 characters.

	checkBoolean: function(stringBool)

This method takes a ***string*** in parameter and return a ***boolean***.<br/>
*'true'* will return **true** state.<br/>
anything else will return **false** state.

	isVoteTypeValid: function(votetype)

This method take a ***string*** in parameter and return a ***boolean***.<br/>
*'upvote'* or *'downvote'* will return **true** state.<br/>
Anything else will return **false** state.

	sanitizeString: function(string)

This method takes a ***string*** in parameter and return a ***string***.<br/>
We escape the string and normalize the string if it's an e-mail.<br/>
We use the library *'validator'* to do it. You can find more information [here](https://www.npmjs.com/package/validator).

HTTP or HTTPS ?
---------------

The API can serve both HTTP and HTTPS. it's very simple! You just have to choose one of these commands:

    npm run HTTP
    npm run HTTPS
   


----------

Features & Technologies
-------

**Server components**

 - Node.js, Express.js
 - Cookieparser middleware
 - COORS
 - CRON
 - JWT
 - Socket.io
 - Mangoose (MangoDB)

We will describe all the features below. We will also provide an example of ***config.js*** file for each case to help you to build the project.


----------


**Node & Express**

This is a basic configuration of Node & Express, using both http and http (2 different files) to serve the API.
the default ports are 80 (http) and 443 (https).
Note that to use properly https server you will need to provide certificats to identify your website.
You can find an example of loading just below:

   ***config/config.js:***

    'use strict';
    
    module.exports = {
            ca: 'PATH/example_com.ca-bundle',
            key: 'PATH/example_com.key',
            cert: 'PATH/example_com.crt'
	};


----------


**Cookieparser**

Cookieparser in the last versions of Express is not provided by default, so you have to import it. Fortunately you should be able to use it directly by installing all the needed packages of the API node application.
Some options are available and are present in the config.js file. here is an example of what it looks like:


----------


***config/config.js:***

    'use strict';
    
    module.exports = {
            cookieSecret: <your_cookieParser_secretKey>,
            domain: <your_domain_for_setCookie>,
    };

**COORS**

This API handles COORS requests and preflight requests. You can define some options and a whitelist in the config file. Here is an example of the needed code for coors requests:


----------


   ***config/config.js:***

    'use strict';
    
    module.exports = {
            domain: <your_domain_for_setCookie>,
            whitelist: [<Array of authorized domains]
	};


----------

**CRON**

CRON tasks are used to clean the system of expired information. The default task look after the expiry date and is called every 30 minutes. You can easily change the schedule time by modifying the ***server*** file.
For more information, please take a look to the [node package page](https://www.npmjs.com/package/node-cron).

**JWT (Json Web Token)**

The JWT is used to authenticate the user for each request (except for register, login, and get all infos). When you log successfully, the API will generate a token with basic information (username, ID, mail, isEmailVisible) and an encrypted signature. Then, the token is sent back with the response to your navigator and stored as a secured cookie (httpOnly , secure). For each request, the cookie will be sent to the API which check the signature of the token and your identity.
The secret phrase for the signature is defined in the ***config.js*** file just like as below:

***config/config.js***

    'use strict';
    
    module.exports = {
            secret: <your_JWT_secretKey>
	};


----------

**Socket.io**

Socket.io provides a web sockets service. With it we can notice in real time the user for a change, like a new infos, an edited info, deletion, or a vote update.
The simple idea is to emit an event when you see a change. More on the [Sockets section](#)

**Mangoose (MangoDB)**

The API uses Mangoose (MongoDB) to save all the information system and user datas.
the path of the database is defined the ***config.js*** file like below:

  ***config/config.js:***

    'use strict';
    
    module.exports = {
            database : <your_database_url>
	};

To see the structure of the database click here: [MongoDB models](#)

**In short**

At the end you should have a ***config.js*** file like below:

***config/config.js***

    'use strict';
    
    module.exports = {
            database : <your_database_url>,
            secret: <your_JWT_secretKey>,
            googleSecret: <your_G-recaptcha_secretKey>,
            cookieSecret: <your_cookieParser_secretKey>,
            domain: <your_domain_for_setCookie>,
            whitelist: [<Array of authorized domains],
            infoTTL: <value>,
            //Only for HTTPS server
            ca: 'PATH/example_com.ca-bundle',
            key: 'PATH/example_com.key',
            cert: 'PATH/example_com.crt'
	};

In this final file you will find lines we don't talk about, most of them are secret phrases for applications like google reCAPTCHA or infoTTL which is the maximum date expiry date after the beginning date (in days).
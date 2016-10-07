
#### 1. Open [http://litava.eu/powerline-mobile](http://litava.eu/powerline-mobile/#/login) in any browser

#### 2. Login to powerline via login&password (do not use facebook login) as user who has is allowed to create leader content

#### 3. Reload the webpage (press F5)

#### 4. Open web development JS console. In chrome you should see this when the console is open:

<img width="800" alt="screen shot 2016-09-09 at 18 37 12" src="https://cloud.githubusercontent.com/assets/225506/18394913/7931509e-76bc-11e6-8fc6-f5b2ed63f147.png">

#### 5. paste this command into JS console and press enter:

```
var h = angular.element(document.body).injector().get('leaderContentHelper')
```

and then:

### To create (leader) petition, paste this command into JS console and press enter:

```
h.createAndPublishPollPetition('petition title', 'petition body', 'answer 1', 'answer 2', groupID)
```

example:
```
h.createAndPublishPollPetition('petition by Peter10', 'bodytext', 'a1', 'a2', 285)
```

when successful, you should see following response in JS console:

```
poll:petition published, ID: 217
```

refresh the activity newsfeed to see the new petition.

hint: to determine ID of the group you want to post into, visit group detail page and check the ID in URL, example:
```
http://litava.eu/powerline-mobile/#/group/310
```

### To create poll:event

use this JS console command:

```
h.createAndPublishPollEvent(desc, title, option1, option2, started_at, finish_at, groupID)
```

example:

```
h.createAndPublishPollEvent('description -- when do we meet?', 'title -- when do we meet?', 'today', 'tomorrow', '2016-09-07 09:52:33', '2016-09-16 09:52:33', 285)
```

if successful, you will see in JS console following output:

```
poll:event published, ID: 220
```

refresh activity newsfeed to see your event

### To create poll:group (question)

```
h.createAndPublishPollPoll('subject', 'answer1', 'answer2', groupID)
```

example:

```
h.createAndPublishPollPoll('ahoj svet', 'odpoved1', 'odpoved2', 285)
```

on success you will see:

```
poll:poll published, ID: 233
```

### To create poll:news

```
h.createAndPublishPollNews('some news from us', 'answer1', 'answer2', 285)

```

on success you will see:

```
poll:news published, ID: 234
```

### To create poll:payment

```
h.createAndPublishPollPayment(title, description, amount1, amount1description, amount2, amount2description, groupID)
```

example:
```
h.createAndPublishPollPayment('gimme money 8', 'hi there', 10, 'thank you', 20, 'thank you more', 285)
```

Please note that it will also automatically create third option with flag isUserAmount.

### To create crowdfunding poll:payment

```
h.createAndPublishPollCrowfudingPayment(title, subject, amount1, amount1desc, amount2, amount2desc, crowdfunding_goal_amount, crowdfunding_deadline, groupID)
```

```
h.createAndPublishPollCrowfudingPayment('crowdfund 5', 'i need money', 10, 'thank you', 50, 'thank you more', 5000, "2016-09-30 09:52:33", 285)
```

Please note that it will also automatically create third option with flag isUserAmount.



### Invite user to a group

```
h.inviteUserToGroup(userLogin, groupID)
```

example
```
h.inviteUserToGroup('Peter12', 311)
```

### Change group permissions

```
h.setGroupPermissions([permissions], groupID)
```

example

```
h.setGroupPermissions(['permissions_city', 'permissions_email'], 309)
```

list of available permissions:
```
permissions_name
permissions_contacts
permissions_address
permissions_city
permissions_state	
permissions_country
permissions_zip_code		
permissions_email	
permissions_phone		
permissions_responses
```

### Create Announcement

```
h.createAndPublishAnnouncement('text', groupID)
```

### More info

See this [code](https://github.com/PowerlineApp/powerline-mobile/blob/develop/www/js/services/leader-content-helpers.js)
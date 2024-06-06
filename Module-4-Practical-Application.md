## Role-Playing and Practical Application

### Example 1 

A student asks why returned data from the catch block appears in the .then block in JS promise. How do you approach this?

```javascript
function thisFunctionErrors() {
	return new Promise((resolve, reject) => reject('Hello Catch Block!'))
	.catch((err) => {
		return err;
})
}

function usesTheError() {
	return thisFunctionErrors()
	.then((resp) => {
		// Why does resp contain the error and not the catch block?
		return resp;
}, (err) => {
	// Why is the error not here?
	return err;
})
}
```

* A. Give a small lecture on how promises work. Explain that returning from a catch block fulfills the promise moving the data to the next .then statement in the promise chain.
* B. Ask “What happens when you return from inside of a catch block?”
* C. Ask “How do you not know this already?”
* D. Tell them not to worry about it, pull down the code and finish their work for them

**Correct Answer: B**

Ask what happens when you return from the catch block, and what happens to the promise chain. This requires them to think critically, and build the skill of figuring these problems out for themselves. Software dev is a job for learners, the best mentors will teach you how to learn. Not just what a line of code does.
But let’s be honest, you’ll probably have a little bit of answer A in there as well. The most important thing is to lead with questions to encourage that critical thinking

### Example 2

A student is tasked with writing a function to concatenate two strings. They are stuck because they see their expected output logging to the console, but when they use the function it returns undefined. They don’t understand why it won’t work, and reach out to you over Slack to help them. From the options below, which is the best answer?

```javascript
function concatString(str1, str2) {
	console.log(str1 + str2)
}

// Why is this false?
concatString('Hello, ', 'World!') === 'Hello, World!' // false
```

* A. “Right now, it looks like your function is not returning anything. Do you know what the output of a function without a return statement is?”
* B. “You aren’t returning anything from your function. So you’re getting undefined”
* C. “Looks like you need to go back and relearn how functions work”
* D. “I see how this can be confusing! Do you know how to get a value out of a function?”

**Correct Answer: A or D**

When students are first learning how to write functions, there is frequently confusion about the difference between logging a value and returning one. They see their expected output in the console, and expect it to also return that value.

**Often, the best answers for students are not the easiest for mentors.** It’s easier and less time-consuming to just give the answer. But by following up on the student’s questions with a question of your own, you are opening the student up to a deep learning experience. This takes time, more time than taking the easy way out, but the difference between an okay mentor and a great mentor is helping students understand why an answer is correct. 
that the best answers to students are not the easiest for mentors- it's easier and less time consuming to just give the answer.

Using A or D, you can help them solve their problem by asking them to reiterate their learnings on how functions work. This also sets you up for an opportunity to explain the difference between console.log and return. 

Option B tells them why their solution isn’t working, but doesn’t give them any path to the solution. They already know they are getting undefined, and may be confused about how returning in a function works.

Option C may communicate indifference to a student who already knows they are struggling with the concept.

### Example 3

A student sends you this snippet of code, and says “I don’t know why this won’t work. I added a name to the myDog object but it says it’s not defined”. 

How do you respond?

```javascript
const myDog = {
	name: 'fido',
	age: 2,
	favoriteTreat: 'dog biscuits'
}

const introduceMyDog = `${myDog[name]}'s favorite treats are ${myDog['favoriteTreat']}.`
introduceMyDog; // ReferenceError: name is not defined
```

* A. “It looks like you’re trying to access a variable value for name instead of the property itself. Here try this: Just above where you’ve defined your myDog object write: const name = ‘favoriteTreats’ and see what happens.”
* B. “You’re trying to access a variable as a property name rather than passing the property name. So, instead of passing the ‘name’ property, it’s looking for a variable called name”
* C. Just use dot notation, it’s much more simple.
* D. You’re missing the quotes around ‘name’ when trying to access the name property on myDog 🙂

**Correct answer: A or B**

The first choice encourages experimentation, and puts the student in the driver’s seat to get hands-on experience on how things work. B explains why it’s happening.

C avoids the problem altogether by giving them a separate solution, while not taking advantage of the learning opportunity. It may even create further confusion if a student is new to objects and doesn’t know exactly what dot notation is.

D tells the student exactly what is happening, but doesn’t help them deepen their understanding on how objects work.

### Example 4

A student submits a pull request for their second assignment in the class. When you go to review the assignment, you see that it’s the same pull request from the previous assignment on the same branch, and the week before's work was never merged. How do you respond?

* A. Don’t say anything. They’re probably just wanting to merge both assignments at once.
* B. Make a comment on their PR and mention that you noticed this is the same PR as last week with new commits, and ask if they’re having trouble with git.
* C. Send them a Slack message asking why they are submitting the same PR as last week
* D. Both B and C

**Correct Answer: D**

Git is one of the more difficult concepts for students to grasp in the beginning. Often students will forget to pull their repositories down after merges, forget to change branches when making changes, and a whole slew of other mistakes. Rather than just letting it slide, it’s good practice to reach out and see if they would like any additional support in getting a good git flow down.

### Example 5

A student submits a draft-PR, and in an area where they are having trouble they leave a comment that looks like this:

```javascript
function getData(email) {
	return fetch('https://api.[some-url.com/user-stuff/data?email=${email](http://some-url.com/data?email=$%7Bemail)}')
		.then((resp) => {
			console.log(resp)
})
}

// I'm having trouble understanding how fetch works
// I am doing the .then thing, and then it says it's successful but
// then I dont see any of the data i'm expecting
// the status says 200 but resp.body doesn't have any data in it
// it just say ReadableStream and I don't know what's happening
// I'm sorry just having a hard time with this and would really
// appreciate your feedback here. I've been spending hours just
// trying to figure out what the heck is going on
// thanks!!!!
```

How do you respond? (multi-response)

* A. Drop a link to a “how fetch works” blog post, and say “Check this out. It should help.”
* B. Answering the question with a simple explanation and links to resources
* C. Introduce them to the /* multi-line comment!!! */
* D. Encourage them to ask questions like this as a PR comment instead of committing questions like this to their source code.

**Correct Answers: B, C and D!**

There are a lot of simple learning opportunities here! By giving them the answer along with resources, you help them solve the problem quickly while also giving them examples. They learn about multi-line comments so they don’t have to write out comments the way they did here, and they learn a better workflow for asking questions on code they’re having trouble with.

### Example 6

A developer on your team is working in a legacy codebase they’ve never worked in before. In this make believe set of services, the code needs to be changed in 2 repos. They DM you on Slack and ask, “Hey! I’m adding new claims to administrator accounts in the user-service. Is there anywhere besides this repo that needs to reflect this change?”

What is the most appropriate response?

* A. “Do you think there is anywhere else you should make code changes?”
* B. “Are there any other services that process user claims?”
* C. “Yes, you also need to make sure to update the claims list in the authenticator service”

**Correct Answer: C**

Depending on different circumstances, maybe C isn’t always the most appropriate answer. But here, I think is a decent example when it’s best to just tell someone something instead of trying to use it as some kind of learning opportunity. This direct communication helps them learn how the code bases are integrated.

### Example 7

A student reaches out to you, and says they're having trouble with their Ruby on Rails assignment. You’ve helped this student in previous classes focused on Javascript, but don’t know anything about Ruby. What do you do?

* A. Make time to meet with them, and hope you can figure it out on the fly.
* B. Tell them you don’t have much experience with Rails, but you’re willing to take a look.
* C. Tell them you’d love to help, but you don’t have any experience with Rails. So, you don’t want to waste their time.
* D. Reach out to a Cohort Instructional Lead and let them know the student reached out, but that you’d rather direct them to someone with more experience with the issue they’re having.

**Correct Answer: Up to you!**

It depends on what you’re comfortable with, your relationship with the student and how much time you have to spend. The only thing I will say is that A seems like the only “wrong” answer, but only because it would be best to preface that you don’t really know much about the subject but you’d be open to looking at it. This way they aren’t banking on you solving their problem if you’re not able to.

### Example 8

You meet with a student about an issue they’re having with their final project. They just can’t seem to figure out why something won’t work. When you get on the call, you ask them what the problem is, and they spend 5 minutes explaining it to you. Once they finish their explanation, they say, “Oh! I am so sorry. I figured out what it was! Just explaining it out loud to you made me realize what I was doing wrong!”

What do you say?

* A. Well, thanks for wasting my time. I like to help people with REAL problems!
* B. Wow, that was a dumb problem. I’m glad you figured that out on your own or I would have really worried about you.
* C. Tell them there is no need to apologize, and that sometimes all we need is just to explain it to someone else to figure it out ourselves. Then you can share the [Rubber Ducking](https://medium.com/@katiebrouwers/why-rubber-ducking-is-one-of-your-greatest-resources-as-a-developer-99ac0ee5b70a) principle of debugging code!
* D. Tell them you’ve accepted their apology, but actually hold a grudge that you take to your grave.

**Correct answer: C**

I really hope you got that one right! Otherwise… I really would have been worried about you! I think we should be happy when a student solves the problem without our intervention. One of our biggest jobs is just to LISTEN!

### Example 8

A student books a 1:1 mentor session with you, but doesn’t show up on time. The minutes tick by and you realize they probably aren’t coming. When you Slack message them, they apologize and tell you they got busy and forgot about the session. They’ll be on time next week. They book another session, but this time Slack you just minutes before canceling the session. 

What should you do next? 

* A. Say nothing. At least they communicated with me this time. 
* B. Ask to have this student transferred to someone else. They clearly have no respect for you and shouldn’t be on your schedule. 
* C. DM your cohort leader and ask them to post a general reminder to students to attend mentor sessions they have scheduled. 
* D. Set a clear, friendly boundary with the student by reminding them that missed sessions or cancellations are hard on you and limit your time with other students. 

**Correct answer: D**

It’s a good idea to set clear, respectful expectations with students. Here’s a template for a Slack message you could send in response to this situation: 

> _“Hi [Name],_
> _I hope you’re doing well. I noticed you’ve booked and then canceled a couple of our sessions lately. I understand things come up sometimes that get in the way of appointments. However, when you book time with me, I block off that time specifically for you. Last minute cancellations make it difficult for me to plan my day effectively._
> _Going forward, I ask that if you book a session with me, please only do so if you’re certain you can make it. If something comes up and you do need to cancel, please try to let me know at least 24 hours in advance when possible. That way I can open up the time slot for another student._
> 
> _I want to be as available as possible to help you succeed. Working together on keeping our appointments will make that easier. Let me know if you have any questions!”_

Note that setting proper boundaries is important in a number of situations. If a student books a last-minute session and you have no time to prepare, it’s okay to decline that session. Calendly lets you set a minimum notice for new meetings - use that feature to avoid this situation!

### Final Task: Shadow an Experienced Mentor

Shadowing a mentor is an opportunity to see the core competencies of mentoring take shape. This is your first chance to get hands-on experience with students at Code the Dream. The goal for shadowers is to be in the background, take notes, listen and provide support to the mentor being shadowed.

While we have already laid out for you the basics of what makes a great mentor, you’ll find every mentor has their own style. Mentoring is a skill, and it can be honed and crafted. Through shadowing sessions, take notes on things that you like about a mentors approach, and about things that maybe you would do differently.

It is important to remember that unless previously discussed with the mentor you’re shadowing, this is not your session to lead. However, this doesn’t mean you can’t participate in the session as well! Here’s a few best practices for shadowing mentors.

#### Expectations 

For your final task, you will complete three hours (or three mentor sessions) of shadowing. We’ll also ask that you complete a short reflection on what you learned while shadowing. 

### Shadowing Procedure

#### Identify mentors to shadow 

Use this [list of experienced mentors](https://airtable.com/appoSRJMlXH9KvE6w/shrRLe57Y76al5o2F) to determine which mentors you are able to shadow. You should select three different mentors to get a full range of mentor styles. 

#### Introduce yourself beforehand

Reach out to the mentor you're shadowing before the session starts to introduce yourself, and ask if there is any way you can help during the session. Some mentors may be open to you chiming in whenever you want, and some may not. That just depends on their plan for the session!

#### Rely on the lead mentor

At their best, a shadower can improve the quality of a session, and create a great experience for everyone involved. At their worst, a shadower can be a distraction, and make it awkward.

I’ve had shadowers save me from embarrassment while live coding by helping me quickly solve a bug that I couldn’t figure out… more than once! I love having other mentors shadow my sessions, and the students love it too. It’s like when you crack open an egg and there’s two yolks. 2 for the price of 1! I’d say that’s a recipe for a great mentor session.

I’ve also had shadowers question the skill of a student in front of everyone, and try to redirect my session plan on a whim. That wasn’t fun for me or anyone involved. If you’re shadowing a mentor and don’t agree with their approach or are concerned about a student, it’s best to wait until after the session to discuss that with the mentor, or if you’re uncomfortable with that, reach out to someone on the CTD staff.

Of course, if you recognize any inappropriate behavior then please report it immediately to CTD staff.

#### Reflect on the mentor session

Here’s a short set of reflection questions that will help you determine your mentor philosophy. You don’t need to send your answers anywhere; keep them for yourself as you plan future mentor sessions. 

1. How did this session make me feel emotionally? Did it feel warm and inviting, or cold and stilted? Why did it feel that way? 
2. If I were a student, would I come back to this mentor in the future? Why or why not?
3. How did the mentor balance their own subject matter expertise with the need for students to be curious and take on leadership for themselves? 
4. What kinds of questions did the mentor ask? 
5. Did students seem comfortable to experiment and make mistakes? How did the mentor respond when a student made a mistake? 
6. What is one practice or tool I could use from this mentor session in one of my sessions?

## Wrap-Up

Congratulations, you’ve completed the mentoring mentors course! We hope that you feel more confident and prepared for taking on leadership in our classes. Let us know what you think about this material by [completing this survey](https://airtable.com/appoSRJMlXH9KvE6w/pagYfdi8wr3CVbxit/form). 

Additionally, we’d love to endorse your newfound mentoring skills on LinkedIn. Upon completing the survey, several CTD staff will reach out to confirm that this is ok with you. 

### Next Steps 
* We’d love for you to host a group mentor session in a coming CTD class. Your teaching and mentoring skills will be extremely useful for students in these larger sessions. Contact Reid to talk about which class you’d like to be involved in. 
* Please feel free to hang around in the #ctd-mentoring-mentors Slack channel and participate in conversations with future mentors. Your experience will be invaluable to them!
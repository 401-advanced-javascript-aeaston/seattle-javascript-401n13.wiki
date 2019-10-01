Redux is a predictable state container for JavaScript apps.

It helps you write applications that behave consistently…

Redux takes away some of the hassles faced with state management in large applications. It provides you with a great developer experience, and makes sure that the testability of your app isn’t sacrificed for any of those.

As you develop React applications, you may find that keeping all your state in a top-level component is no longer sufficient for you.

You may also have a lot of data changing in your application over time.

Redux helps solve these kinds of problems. Mind you, it isn’t the only solution out there.

In larger apps with a lot of moving pieces, state management becomes a huge concern. Redux ticks that off quite well without performance concerns or trading off testability.

One other reason a lot of developers love Redux is the developer experience that comes with it. A lot of other tools have begun to do similar things, but big credits to Redux.

Some of the nice things you get with using Redux include logging, hot reloading, time travel, universal apps, record and replay — all without doing so much on your end as the developer. These things will likely sound fancy until you use them and see for yourself.

"These were the points I loved about Jest:

I wanted some framework which could be easily setup and start testing. i.e spend minimum time to setup the framework for my project.

Ability to run tests in parallel. This is where Mocha loses the battle for me. Well for this example running the tests in parallel is trivial. But for a huge app with lot of tests, it will be quick if the tests could run in parallel.

Snapshot testing. This is a really cool feature I like. This helps me in reducing the number of tests I have to write as I just create a snapshot and if anything changes in my component, I will get an error when the snapshot is generated the next time.

Jest uses Jasmine for assertion and since I have used Jasmine earlier, it was easy to write tests for me.
Code coverage is available right out of the box.

In-built Manual mocking (Haven’t tried yet)"

* jest — Unit Testing framework for ReactJs developed by Facebook. Read about it here.
* babel-jest — To support ES6 and ES7 for our tests.
* enzyme — JS testing utility developed by Airbnb to make it easier to assert React Components.
I would highly recommend you to use enzyme rather than testing directly using React TestUtils.
* react-addons-test-utils — Provides the React TestUtils which we won’t use directly but it is required as a dependency to enzyme.
* react-test-renderer — Used to grab snapshot of DOM tree rendered by React DOM/ React Native components
* redux-mock-store — Used to mock our Redux store.
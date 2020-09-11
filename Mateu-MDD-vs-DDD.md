Here I will try to compare Domain Driven Development (aka DDD) to Mateu MDD development pattern.

It's not about Mateu MDD as an application framework but about intrinsec Mateu MDD development approach.

## About DDD

Domain Driven Development (aka DDD) basically tells you how to develop your project in order to make it easily migrable to a microservices architecture, thinking your app will need to be highly scalable.

DDD defines decoupled bounded contexts (somehow like modules) and says you must communicate between them by using events, so it is later easily deployed to a microservices architecture. The definition of an ubiquitous language (both understood by business people and developers) is also encouraged.

At its tactical side DDD is also about aggregates, entities and value objects.

DDD components decoupling (even at infrastructure level) is also embraced supposing you are working in a big company where each bounded context is handled by its own team, so you would like them to be as independent as possible.

DDD is programming language agnostic. Each bounded context can be independently implemented in a java, php, scala or whatever language.

## About Mateu MDD

On the other hand Mateu MDD basis are:

- your customer has a business problem and asks you for a solution
- you model your customer's business case by using java classes
- you make your model persistent because you want it to survive restarts
- your expose your model by a backoffice (here the magic of MDD helps) and publish endpoints to feed websites or whatever

If your customer grows, you just need to deploy your app as many times as needed (l2 cache coordination is just a configuration issue, no code needs to be touched). If your customer is huge enough, you can always split your project accordingly.

The main goal of Mateu MDD is to let you write your app by using the less amount of code.

Also, Mateu MDD is providing you a best of breed set of libraries in order to solve you common development needs.


## Arguments

So, I understand the main difference is that Mateu MDD development pattern does not presuppose you are going to finish deploying to a microservices architecture, but it takes a more KISS (Keep It Simple, Stupid) approach.

In my opinion DDD is imposing some constraints which I would not think about when my customer first comes to me with his requirements and I start thinking about how to solve the problem, so I understand your possible deployment is actually directing your development, and I do not think it is a good thing. 

Also decoupling does not come for free. You have to do extra work in order to develop perfectly decoupled modeules / contexts.

In my experience Mateu MDD approach works and makes your app easily scalable.

## Conclusion

I do not think DDD would be my first approach for facing an IT project.

## Disclaimer

I must say I do not like patterns directing my development, so when I think about a pattern like DDD I am usually quite sceptical.

What usually happens to me is that, after facing a problem, my solution matches whatever pattern.

Also I think (or it is my experience) that problems use to be too much complex to be solved by applying just one pattern.

So I use to run away from patterns, and I just try to apply common sense everywhere.







Taylor is going to grad school in September of 2016. Before then, this repository should contain a "minimum viable product" of yescrypt implementations. The current, tentative, roadmap is as follows.


## March

- Improve yescrypt implementer's guide. I need to do this because, even after writing all of this code, I still don't understand yescrypt very well. I can't fit all of it in my head at once. I think I might rewrite the current one, taking a different approach: describe the algorithm mathematically (so that the developer can get and understanding of it in their head) and then provide implementation "tips" wherever it's not completely obvious how to do something efficiently.

- Get the current tests running using Vagrant. Testing is important for ensuring correctness (and catching potential errors in Solar's implementation), and the current Travis-CI setup is not doing what we want. It's worth the upfront investment to have good testing.

## April

- Incorporate the new version of yescrypt that Solar Designer emailed me, with the flags and all of that.

## May

- Put out a call to find the next person to work on this code. Taylor won't have any time to do active development when he's in grad school; he can only fix bugs and security issues. To continue moving this repository forward we need to transfer ownership to another person before September.

- Improve the performance of the implementations. They should all be within an order of magnitude of each other, i.e. the PHP one shouldn't be three orders of magnitude slower.

## June

- Incorporate the final version of yescrypt (which Solar Designer will email me).

## July

- Improve tests.

- Improve performance.

## August

- Hand-off to the next maintainer, or, if we can't find someone interested in working on this code, put it in "maintenance mode."
# The Bond Interrogator
## A SAFE-stack tutorial
This tutorial is both a record for myself and, maybe, a helpful step-by-step guide to developing a website with the SAFE-Stack. I'm familiar with - and a great fan of - F# but, despite a few decades as a developer, I've unintentionally managed to avoid much in the way of web-development, so for me this is going to be a foray into that arena too.

The finished website will be a Bond film catalogue along with rating/reviews and will exercise all the components of the SAFE-Stack. This first blog section deals with setting up the environment and getting to work on the basic page: a title page with drop-down film selector.

### Setting up the environment
Not much point in my duplicating the SAFE-Stack pages so visit the [SAFE-Stack quickstart page](https://safe-stack.github.io/docs/quickstart/), if you haven't already. Whilst you're there I highly recommended reading through the site.

The next thing to do is install the SAFE-Stack template and create a skeleton app. From an administrator command prompt execute the following command:

```bash
dotnet new -i SAFE.Template
```
This adds a `dotnet` SAFE template to the available dotnet templates collection.

The next step is to create a new SAFE app. There are a number of options for this; the basic option that accepts all the defaults is to run 
```
dotnet new SAFE
```
This will create a new SAFE templated application in the current folder. At the time of writing the defaults use the **Saturn** server and **fulma-basic** layout with no deployment configuration. For this tutorial project I decided to use the following:

`--layout fulma-hero` as this provides some nice formatting and component examples; although, for this first step I clear out most of the sample components.

'--deploy azure' - I'm going to us Azure deployment later so I've included it at this point; you don't need to, it won't affect the main thrust of this tutorial and I'll talk about adding separately when I get to it.

The list of template options can be found [here](https://safe-stack.github.io/docs/template-overview/). To setup as I have you can clone my initial repository 
```
git clone --single-branch --branch Scene1 https://github.com/Kev1nR/Bond-Interrogator-Azure.git
```
this will fetch the completed site as of *Scene1*; alternatively, create new from the SAFE template as follows:
```
dotnet new SAFE --layout fulma-hero --deploy azure -o Bond-Interrogator-Azure
```

If you created new from the SAFE template you will see the "Hero" version of the Counter app. If you cloned the *Bond-Interrogator-Azure* you will see the following:

![Bond Interrogator - Scene 1](https://github.com/Kev1nR/Bond-Interrogator-Wiki/blob/master/bi.png)
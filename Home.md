Welcome to the Xamarin Community Toolkit wiki!

## FAQ

### What will happen to the Xamarin.CommunityToolkit after .NET MAUI is released?

The short answer is: we don't know. We will have to see if it makes sense by the time .NET MAUI comes.

The longer answer is: The purpose of the Xamarin Community Toolkit (XCT) at this time is quite clear. Provide helpers, behaviors, effects and even controls that a lot of users are repeatedly writing themselves, but are not in Xamarin.Forms for whatever reason.

In addition, with Forms 5 being the last major version and not seeing any significant new features from that point on until .NET MAUI, the XCT is a perfect place where features can live for a while. Everything that was experimental in Forms when Forms 5 was released will also transition to the XCT so people can still use these great components. This way, we have a community-driven addition to Forms that complements it and extends it for a very long time.

When .NET MAUI lands, we should reevaluate. As we see it right now, the XCT will forever live as a separate thing. When .NET MAUI comes, we will see what parts of the Toolkit might have matured enough to become part of .NET MAUI and with whatever is there we can decide if it makes sense to make a separate Toolkit for .NET MAUI. This also depends on how .NET MAUI will shape up. Another route that we are examining is collaborate with the [Windows Community Toolkit](https://github.com/windows-toolkit/WindowsCommunityToolkit), as .NET MAUI and UWP grow closer together, that might be a great option to deduplicate our efforts.

We think there will always be room for a community backed toolkit for several reasons. The most important ones being: a smaller project where (new-ish) contributors can learn and grow and there will always be concepts that cannot go into .NET (MAUI) but will still come in very handy for users.

### Should I consider to move my library code into the Xamarin.CommunityToolkit?
First off; that is entirely up to you. If you have a great feature that will benefit Xamarin.Forms users, we would love to take it in. There are several reasons for you to want that: 

* **Share the development load;** since we are with a core team (and hopefully a big community of contributors!) we can share the load to develop and maintain your code and you don't have to do it all by yourself. Of course, you can still be involved, in fact; we would love that!

* **Exposure;** the Toolkit will probably get a lot of attention and so will your code shining as part of that.

* **Get involved!** you will be involved in a great and lively community and get to work with us on your ideas and code. Of course, this is also true when you don't bring over your library :)

The thing you might ask yourself is: if Xamarin.Forms is going in maintenance mode, why should I invest time in porting my code to this Toolkit? Which is an excellent question.

Also see the answer to [this question](#what-will-happen-to-the-xamarincommunitytoolkit-after-net-maui-is-released) for that. Forms is evolving, not going away. So for years to come, people will find this library and use it. And by the time .NET MAUI comes along, my plan is to have features in here that are _so good_ that the .NET MAUI team will be jealous of them and want to have them in their codebase.

In other words, this project is a great place experiment with concepts, let them develop and mature, stabilize and whenever they are good enough, they can move up to be a first-class citizen in .NET MAUI. And even if that doesn't happen, we think there will be enough room for a .NET MAUI Toolkit by that time and that will be just as awesome.

We hope this takes away your doubts, if not, please feel free to reach out!
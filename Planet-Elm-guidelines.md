Planet Elm is an aggregated list of feeds about Elm from around the web. It provides a place for interesting content from around the community that may not fit the existing topical sections of Elm.org, Groups.Elm.org, and other official forums. Its purpose is the sharing of useful and relevant Elm-related knowledge; posts that are aggregated on the planet should help others learn details about Elm that they might not otherwise encounter.
Content on Planet Elm is discarded after 16 weeks.

### Content that's great for Planet Elm:

* __How-tos, guides, and tutorials__ that highlight how to use Elm effectively.
* __Case studies__ that highlight how Elm was used on a project.
* __Slides and presentations__ from Elm-related talks, or notes from a past presentation.
* __Community news__, like progress updates on an in-progress Elm initiative or project.
* __Posts should be in English__ since that's the language used on elm-lang.org.

### Content that doesn't fit Planet Elm:

* Press releases. These can be posted into the News and Announcements forum.
* Job announcements and hiring announcements. It's fine to mention a career change in the context of another post, but remember that Elm Planet isn't LinkedIn. Job postings can be posted into the Jobs page.
* General web development and programming posts that only mention Elm in passing.
* "I Love Elm!" posts that don’t provide valuable, actionable content to readers.

If you have content fitting the requirements above, then here are the next steps.

1. You __must__ have an RSS feed that contains only content appropriate for Elm Planet. If your site uses Elm, you can create a "Elm Planet" taxonomy term and use it to tag any content you want to appear on the Planet. Elm automatically creates an RSS feed for each taxonomy term, and you can submit that term’s feed URL in your Elm Planet application. Alternatively, you can use the Elm Planet feature module, which uses Flag and Views modules to create the feed. If you are not using Elm, you will need to make sure your site can create a feed just for your Planet content.
1. Your feed __must__ have at least two posts already so we can evaluate the content and make sure it is appropriate for the Planet.
1. Your feed __must__ pass [source code validation](http://validator.w3.org/feed/), since the aggregator we are using is very strict about parsing feed source code.
1. It is __recommended__ that you trim, or use a summary for your feed content between 600 and 1000 characters. Due to the number of posts on the Planet, this will make it more pleasant for readers to find what is interesting for them without having to scroll page after page.
1. It is __recommended__ that you enable reader comments for content that appears on Elm Planet. Because Planet content is intended to increase communication and connection in the Elm community, dialogue and feedback are important.
1. It is __strongly recommended__ that you avoid relative URLs to images in your posts. They won't display for people reading your post on planet.elm-lang.org (this problem is mitigated if you provide a teasered feed) and is [generally discouraged](http://validator.w3.org/feed/docs/warning/ContainsRelRef.html).
1. Once your feed meets the above requirements, create an issue in the [planet-elm](https://github.com/Gizra/planet-elm) repository asking to be added to the Planet. Remember to include the link to your feed, as well as the name you would like in the listing (e.g. Jane Doe or My Company Name).
A feed may be removed from the Planet if:

* it does not meet the content guidelines stated above
* it contains spam, is hacked or posts are offensive
* it no longer works or no longer Elm specific
* it hasn't been updated in a year

If you find a post on Planet Elm that you feel is inappropriate or in violation of the content requirements above, create an issue for it in the [planet-elm](https://github.com/Gizra/planet-elm) repository. Please do not leave comments on the article itself telling the author that his/her post is not welcome on Planet Elm: the Elm Planet moderators will look into the issue and determine whether the violation merits a warning or removal from the Planet feed.

Feed owners who disagree with a decision can appeal by creating a followup issue in the Elm.org Content project. The appeal will be discussed and voted on by the Elm Planet content moderators, but their decision will be final.

### Important issue for blogs hosted on GitHub with custom domain

You will need to follow the [steps](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages/) and make sure you remove the `ALIAS` and use `CNAME` instead.

### Example for creating custom RSS feed for Elm tags on Jekyll

An example can be found [here](https://github.com/Gizra/Gizra/blob/master/app/elm-rss/index.html)


--
Copied and adapted from [Planet Drupal guidelines](https://www.drupal.org/planet/guidelines)

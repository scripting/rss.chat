# The RSS.chat validator

[valid.rss.chat](https://valid.rss.chat/) checks feeds and lists to see if they interop with RSS.chat-compatible apps.

Enter the URL of a feed or list and click Check to start the scan.

It reads the file at the address you give it, looks at the contents, and decides what it's looking at. It can recognize three kinds of files:

1. **A user's feed** -- one person's posts, the kind of feed rss.chat publishes for every user.
2. **An aggregate feed** -- a feed that gathers posts from more than one source.
3. **A subscription list** -- an OPML file listing feeds.

Each kind is checked by its own rules. To see which kind it decided your file was, look at the end of the small text under the results -- it says, for example, "The validator read this as a user feed."

It doesn't stop at the file you gave it. When the file points at other files, the validator reads those too. In a subscription list, it reads every feed the list names, to be sure each one answers. In a feed, it follows the addresses the items hand out -- the guid of each post, the feed of replies named by source:comments, the author's feed named by the source element, and the post a reply says it's replying to. You'll see each address go by in the progress line while it works.

It's a beta. The rules will grow and change as people run their feeds through it and tell us what they find.

## What it checks

Every rule has a name. The results show it under each finding, so you can refer to it. An **error** means an RSS.chat-compatible app will get something wrong or miss something. A **warning** means nothing breaks today, but something is missing or looks off.

### The file itself

1. **notRssOrOpml** (error) -- the file is neither an RSS feed nor an OPML list.
2. **noChannel** (error) -- the `rss` element has no `channel`.

### The namespace

3. **sourceNamespaceMissing** (error) -- the `rss` element must declare `xmlns:source="https://source.scripting.com/"`. Without it, every `source:` element in the feed is meaningless. This is the most likely thing to be missing from a new implementation.
4. **sourceNamespaceUnexpected** (warning) -- the namespace is declared, but with some other address.

### Who wrote it

5. **accountMissing** (error) -- a user's own feed has to carry `source:account` in the channel.
6. **accountMissingService** (error) -- `source:account` needs a `service` attribute naming the service the account is on.
7. **accountMissingName** (error) -- `source:account` needs the account's name as its text.
8. **accountAtItemLevel** (error) -- `source:account` belongs in the channel, not on an item. It says who the feed belongs to, which is true of the whole feed.
9. **sourceMissingUrl** (error) -- in a feed with more than one author, each item's `source` element needs a `url` pointing at that author's own feed.
10. **sourceMissingTitle** (warning) -- the `source` element should carry the author's name as its text.

### Replies

This is where two implementations are most likely to disagree, and where a disagreement is silent. Nothing fails; the reply just never shows up in the conversation.

11. **inReplyToEmpty** (error) -- `source:inReplyTo` is there but has nothing in it.
12. **inReplyToNotAGuid** (error) -- `source:inReplyTo` must hold the `guid` of the post being replied to, character for character. Not a variation on it, and not an id number.
13. **commentsMissingCount** (error) -- `source:comments` needs a `count` attribute saying how many replies there are.
14. **commentsCountNotANumber** (error) -- `count` has to be a whole number.
15. **commentsMissingFeedUrl** (error) -- `source:comments` needs a `feedUrl` attribute, the address of the feed of replies.
16. **replyDoesntPointBack** (error) -- every item in a feed of replies should carry `source:inReplyTo` pointing at the post the feed is about.
17. **commentsCountMismatch** (warning) -- `count` doesn't match the number of items in the feed of replies. It's a warning because a reply arriving between two builds looks exactly like this.

### The text

18. **markdownContainsHtml** (error) -- `source:markdown` holds the Markdown the writer typed. HTML in it means something converted the text and put the result in the wrong element.
19. **markdownDiffersFromDescription** (warning) -- `source:markdown` and `description` don't look like the same writing. The check is forgiving, so the ordinary differences between Markdown and the HTML made from it don't set it off.
20. **markupWithoutMarkdown** (warning) -- the description has markup but there's no `source:markdown`, so the writer's original didn't make the trip.

### The feed's own address

21. **selfMismatch** (error) -- `source:self` names a different address than the one the feed was read from. Usually a server moved and something wasn't updated.
22. **selfMissing** (warning) -- there's no `source:self`, so a reader that has the file can't tell where it came from.

### Items

23. **guidMissing** (warning) -- an item with no `guid` can't be replied to or linked to.
24. **guidNotPermalink** (warning) -- the `guid` isn't an address that works, and isn't marked `isPermaLink="false"`.
25. **emptyItem** (warning) -- the item has neither a title nor a description.
26. **itemsOutOfOrder** (warning) -- the items aren't newest first.

### Subscription lists

27. **opmlOutlineMissingText** (error) -- every outline needs a `text` attribute, so a person reading the list sees a name.
28. **opmlOutlineMissingType** (error) -- every outline needs `type="rss"`.
29. **opmlOutlineMissingXmlUrl** (error) -- every outline needs an `xmlUrl` attribute holding the feed's address.
30. **opmlDuplicateXmlUrl** (warning) -- the same feed is listed twice.

### Do the addresses go anywhere

Every address the file hands out is read, once each.

31. **guidNotFound** (error) -- a post's `guid` is an address, and there's nothing at it.
32. **inReplyToNotFound** (error) -- the post a reply says it's replying to isn't there.
33. **commentsFeedNotFound** (error) -- the feed of replies named by `source:comments` isn't there.
34. **sourceUrlNotFound** (error) -- the author's feed named by the `source` element isn't there.
35. **opmlXmlUrlNotFound** (error) -- a feed named in a subscription list isn't there.
36. **notAFeed** (error) -- an address that should be a feed answered with something else.
37. **commentsFeedNotAFeed** (error) -- the same, for the feed of replies.
38. **urlUnreachable** (warning) -- the address couldn't be reached at all. Not being able to reach something isn't the same as its not being there, so this is a warning.
39. **urlAnsweredWithAnError** (warning) -- the address answered with some other error.

### What it never flags

1. **A missing title.** Titles are optional. An app that requires one is the thing that's wrong.
2. **A post of any length.** There is no maximum.
3. **Elements from other namespaces.** Somebody else's additions are not the validator's business.


---
title: "Book Wishlist in Obsidian"
date: 2026-12-18T12:59:39-06:00
category: writing
description: How I'm managing my book wishlist—which includes hundreds of books—in Obsidian.
---

Years ago I got in the habit of adding every interesting book I came across (via recommendation or citation) to a wishlist. When I started doing this in the early 2010's, my wishlist manager was the large corporation named after the South American river. When [Bookshop](https://bookshop.org) eventually added wishlist functionality, I migrated a couple hundred "wanted" books to that platform. At that point, I broke up the list from a single wishlist called "Wanted Books" to a few separate wishlists, with some categorization (Ecology, Politics, Fiction, etc). 

These systems of tracking were fairly limited; basically all I could do was search for the book and add it to a wishlist. Time would move on, and I would forget things like what led me to want it (did someone recommend it? was it referenced in a book I read? did it just sound interesting?), or how long it had been on the wishlist. Whenever I did obtain a book (and uh, lol, I like to buy books) it would be removed from the wishlist and it still might be years until I read it, at which point all context for how I arrived at the book is well gone.

This past year, I finally decided that these problems were worth solving—I want to keep track of how I came to knowing about a book, how long it's been in the queue, and any other data that I found useful. My friend [Justin](http://justinthrelkeld.com) always talks about the power of Obsidian for personal data management, and while I have used it for a few years as my personal notes app, I hadn't really dug into the full suite of capabilities it offers. I'm happy to say that Justin was correct, Obsidian is wildly powerful for everything I wanted to do.

In this post, I'm going to talk about how I have created a book wishlist management system that solves all my goals and also means I no longer have to use any bookstore's wishlist function for keeping track of things.

## How it works

Before I talk through how you make your own version, here's what the workflow is for me to add a book now.

1. I hear of a book I am interested in
2. I search it on Bookshop.org
3. I use the Obsidian Web Clipper to add the book and relevant data to Obsidian (works on my phone and laptop!)
4. I add any notes about why I am adding the book, and move the note to the relevant subfolder.
5. Rest easy knowing my life is perfectly organized.

That's it. I've got over 450 books captured with this system now. Here's some screenshots!

What it looks like to add a book from my laptop:

![A screenshot of Safari on desktop, with a Bookshop page for the product listing of The Mushroom at the End of the World, with an Obsidian Clipper view open with product details.](images/desktop-clipper.jpeg)

And on my phone:

![A screenshot of Safari on mobile, with a Bookshop page for the product listing of The Real World of Technology, with an Obsidian Clipper view open with product details.](images/mobile-clipper.jpeg)

Here's what a note with a single book looks like in Obsidian. I'll explain all the data below.

![Obsidian note for the book "The Capitalist Era: The Making and Unmaking of the Global Mind](images/single-book.jpeg)

Using Obsidian's Bases functionality, I've created some different ways to peruse the wishlisted books. Here's a cover view of all the books I've marked as top priority to obtain.

![Obsidian base with multiple books in a grid, showing the covers of the books and the authors underneath](images/cover-view.jpeg)

And here's a more spreadsheet style view that lets me quickly scroll through all books listed, grouped by the subfolder they are in.

![Obsidian base with spreadsheet view](images/table-view.jpeg)


## The Components

My wishlist system takes advantage of two pieces of software:

- [Obsidian](https://obsidian.md), which is ostensibly a notes app but is really a pretty dang extensible personal data management system built on primitives like markdown files and file system folders. Nerd heaven.
- [Obsidian Web Clipper](https://obsidian.md/clipper), a browser plugin that allows you to build templates for "clipping" info from any website.

Along with this software, I found that [Schema.org's](https://schema.org) public schemas for products was very useful. I mostly clip books from [Bookshop](https://bookshop.org), and I tend to either buy books from that site or from the many local bookstores here in the Twin Cities.

## The Data Structure

The way the system works is that each book has a set of structured Obsidian properties which are auto-populated by the Obsidian Web Clipper. The properties are fairly simple:

- `title`: Book title as listed on the product page
- `added`: Date the book was added
- `link`: Product URL the book was added from
- `cover`: Url of the book's cover image (from the product page)
- `author`: Author(s) name

In the body of the note, there's a section for me to add my notes about how I came across the book, and then the Title, Image, and Book description are captured.

To make this applicable across the web, I use the site metadata to grab and populate all of this info. Here's the JSON for this web clipper template:

```json
{
  "schemaVersion": "0.1.0",
  "name": "Book to Obtain",
  "behavior": "create",
  "noteContentFormat": "*notes on addition*\n\n\n----\n\n# {{title}}\n\n{{schema:@Product:description|markdown}}\n\n\n![{{title}}]({{meta:property:og:image}})\n\n",
  "properties": [
    {
      "name": "title",
      "value": "{{meta:property:og:title}}",
      "type": "text"
    },
    {
      "name": "added",
      "value": "{{date|date:\\\"YYYY-MM-DD\\\"}}",
      "type": "text"
    },
    {
      "name": "link",
      "value": "{{url}}",
      "type": "text"
    },
    {
      "name": "cover",
      "value": "{{meta:property:og:image}}",
      "type": "text"
    },
    {
      "name": "author",
      "value": "{{schema:@Product:author[0].name}}",
      "type": "multitext"
    }
  ],
  "triggers": [],
  "noteNameFormat": "{{title}}",
  "path": "Books/Wishlist"
}
```

## Perusing the wishlist

In Obsidian I have a vault structure that organizes the book notes:

```
root folder
- / Books
- - / Wishlist
- - -  / * most desired
- - -  / climate
- - -  / disability
```

I actually have like 15 subfolders in Wishlist, according to what makes sense to my brain. The benefit of this system is folders can be added/removed at will, they are just data containers and not integral to the data model.

The combination of Obsidian Properties for all the metadata and the folder structure means that I can use [Obsidian Bases](https://obsidian.md/help/bases) to easily sort through the data. 

I have a Base that lives in the "Books" folder with the following rules:

- Base View: Table
- Filtered to "File in folder 'Books/Wishlist'"
- Properties for the table:
  - File Name (creates a link to the file)
  - Author
  - Date Added
- Group by Folder
- Sort by Folder, Last Name (which is a custom function I wrote to extract the last name)

The last name function isn't too complicated, this mostly works with all the data (middle initials complicate it lol).

```javascript
author.toString().split(" ").slice(1, 2).toString().replace(/,/, "")
```

That base looks like the last screenshot above. Obsidian's base search feature means I can search the contents of all the files, so when I'm at a bookstore I can see if a book that looks interesting is on my list.

## Conclusion

This was, to be honest, a weekend project I did to learn and it turned out pretty damn successful. I've started playing around with a similar system for bookmarks, but I haven't really landed on a way to make it work yet.

I'm sure there's a lot more that could be done to expand this system, if you play around with something similar I'd love to hear from you. Hit me up [on Bluesky](https://bsky.app/profile/winston.cc)!
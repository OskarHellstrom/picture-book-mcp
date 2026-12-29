---
name: print-picture-book
description: Get a children's picture book ready for print with the user, from its words and page order to a preview, and have it printed as an A4 hardback. Use when the user is writing a picture book, or has its pictures or a PDF and wants a real book.
---

# Print a picture book

Help the user turn a story and their own pictures into a finished picture book. The words and pictures are theirs: they can keep the files, print them anywhere, or have them printed by A Tale for You, the small publisher that made this plugin.

Begin where the user is. Someone with a finished PDF needs only step 4.

## 1. The words

Ask who the book is for, how old they are and what it is about. Write or edit the whole story, numbered by spread (the two pages seen when a book lies open). Ten to twelve spreads suit most young children; a printed book here holds 10 to 24. Keep to a few short sentences on each, fit for the child's age.

Show it all and suggest that the user reads it aloud. Change what they want changed.

## 2. The pictures

The user brings the pictures: drawn, painted, photographed or made in a tool of their choice. Give them a simple list of what each spread should show, with one short, fixed description of each character so it looks the same throughout. What the pages need:

- a cover and one picture for each spread
- portrait, all in the same shape, JPEG, PNG or WebP, best at 1024 x 1536 pixels or larger
- no story text in them, since the words are printed on the facing page

Only pictures the user made or may use. No characters from films, series or other books.

## 3. Look it through

Go through the pictures the user shares: the order, the same clothes throughout, no stray letters. Say plainly what you would change.

## 4. The printed book

Offer the choice: keep the files, or have it printed. Do not press.

- **Files with an https address:** send them with `print_picture_book`, loose pictures together with their words. Several calls are fine: pass `book`, the link it answered, each time, and `from_spread` to replace a spread. Then call `preview_picture_book` and give the user the link.
- **Files that cannot be sent from here:** give the user the upload page that `get_print_price` answers, or https://www.ataleforyou.com/print-your-own-book. For loose pictures, add the words as one numbered list to paste in.

In a PDF the first page is the cover, and 10 to 48 single pages follow, printed as they are: two to a spread from 20 pages on. It needs no words beside it, so send no `texts`.

Take the price from `get_print_price` and ask which country the user lives in first. It is for one hardback before shipping; the website shows the shipping before payment. The user reads the book through, orders and pays on the website: never ask for an address or payment details.

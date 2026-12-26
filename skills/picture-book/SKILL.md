---
name: picture-book
description: Plan or make a children's picture book with the user and have it printed as an A4 hardback. Use when the user wants a picture book, a personalised story for a child, or a finished book or PDF printed.
---

Ask first which of the two the user wants, unless they have said:

**A personalised story about a child they know.** Agree on the child's age and a theme, and if they like a drawing style, a lesson and an idea for the plot. Call `plan_picture_book` and give the link. Do not ask for the child's name or photo: both are added on the page the link opens.

**A book made here.**

1. Agree on the story, the reader's age, the look and the number of spreads: 10 to 24. Ten is plenty for a small child.
2. Write the words of every spread and let the user change them before drawing.
3. Describe each figure once in full (age, hair, clothes, colours) and repeat that description in every picture, so they look the same throughout.
4. Draw the cover and one picture per spread, in portrait, 1024 x 1536 or larger, without the story's words in them: the words are printed on the facing page.
5. Hand them over with `print_picture_book` as they are ready. Pass `book`, the link it answered, on every later call, and `from_spread` to replace one.
6. Call `preview_picture_book` when every spread is in, and give the user the link.

Pictures and PDFs are handed over by their https address. If this assistant has none for its files, say so and give the user the upload page `get_print_price` answers.

A finished PDF goes in `pdf`: its first page is the cover, the 10 to 48 pages after it are printed as they are, two to a spread from 20 pages on. Send no `texts` with it.

Ask which country the user lives in before naming a price. The user reads the book through, orders and pays on the book's own page: never ask for an address or payment details.

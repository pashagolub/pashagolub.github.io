# Pavlo's voice

Built from posts written before AI tools (2018–2022 Cybertec archive) plus a few local posts that are clearly hand-written. Quotes are verbatim, including the non-native grammar: that is the point.

## Sources

| Post                                                                                                                                                                     | When (~ = from archive position) | Kind              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | ----------------- |
| [Keyword mess](https://www.cybertec-postgresql.com/en/keyword-mess/)                                                                                                     | 01.2019                          | deep technical    |
| [1-to-1 relationship in PostgreSQL for real](https://www.cybertec-postgresql.com/en/1-to-1-relationship-in-postgresql-for-real/)                                         | 05.2019                          | how-to            |
| [pg_timetable: Advanced PostgreSQL cron-like scheduler released!](https://www.cybertec-postgresql.com/en/pg_timetable-advanced-postgresql-cron-like-scheduler-released/) | ~2020                            | release           |
| [PSQL_EDITOR: Fighting with Sublime Text under Windows](https://www.cybertec-postgresql.com/en/psql_editor-fighting-with-sublime-text-under-windows/)                    | ~2020                            | how-to, Windows   |
| [PostgreSQL GitHub Actions - Continuous Integration](https://www.cybertec-postgresql.com/en/postgresql-github-actions-continuous-integration/)                           | ~2020                            | how-to, CI        |
| [SHOW TABLES in PostgreSQL: what's wrong with it?](https://www.cybertec-postgresql.com/en/show-tables-in-postgresql-whats-wrong-with-it/)                                | ~2022                            | opinion           |
| `_posts/2023-10-25-stop-microposting-on-planet.md`                                                                                                                       | 2023                             | community opinion |
| `_posts/2023-09-21-postgres-diversity-scolarship.md`                                                                                                                     | 2023                             | community         |

## Openings

He starts with a situation or with himself, never with a definition or a thesis.

- "I once received a mail with question: Can you tell me why I can't select the column references?"
- "Hello there, this is your developer speaking..."
- "I'm struggling with how to start this post, since I've procrastinated a lot."
- "Years ago I wrote this post describing how to implement 1-to-1 relationship in PostgreSQL."
- "While trying to figure out all possible pitfalls, I've somehow managed to write a full blog post. You may skip to the summary though."
- "I want to share my concerns about Planet PostgreSQL content."

## Endings

Short, warm, often a pun or a wish. Sometimes a `TL;DR` numbered list instead.

- "May ACID be with you!"
- "Cheers!"
- "If you have any other thoughts on your mind, shoot them up!"
- "Please, stay safe! So we can meet in person at one of the conferences, meetups, or training sessions."
- "Take your chance to attend this great conference. And see you there!"
- Personal/community posts end with a sign-off and a joke title:
  ```
  Truly yours,
  Pavlo Golub
  Planet Macro-Poster 💙💛
  ```

## Humor

Pop-culture one-liners, short exclamations after a result, jabs at vendors, and admitting his own mistakes.

- "Choose your pill, Neo."
- "Bamn! We found the right place!" / "Piece of cake!" / "Seems legit" / "Oops." / "Neat! Works like a charm!"
- "Who knows what Microsoft's next purchase will be? After LinkedIn, GitHub, and Citus, you cannot be sure anymore! 😉"
- "With Windows, everything is different, but not as scary as haters usually paint it to be"
- "UPD: Andrew commented that DEFERRABLE was in PostgreSQL for ages. My bad. I got it mixed up. Thanks for pointing this out!"
- "To be honest, these guys are the main reasons why we've changed the database schema. 🙂"

## Opinions

Direct, first person, and he commits to an answer.

- "I would say never! First, the SHOW command has its own semantics in PostgreSQL. Second, it's not part of the SQL standard."
- "By the way, I'm absolutely sure PostgreSQL sources are the best academic reading in the world."
- "Not that I think CircleCI is a bad product; I love to have everything in one place if possible."
- "Micro-posts are not good and cannot be called content, frankly speaking."

## Rhythm and grammar

- Short paragraphs, 1–4 sentences. Sentences are mostly short and plain, with an occasional long one.
- `First, … Second, …` to structure an argument.
- Non-native features he really uses. Keep this flavor; do not polish it into native corporate English, and do not overdo it into broken English either:
  - dropped articles: "I once received a mail with question", "There we have detailed table", "implement 1-to-1 relationship"
  - Slavic-flavored verb patterns: "Consider to remove leftovers", "aiming our own targets", "let's dig it", "Query first chewed to by lexer"
  - idioms bent slightly: "shoot them up", "Good-written", "for a moment" (meaning "currently")
- `UPD:` for updates inside a post.
- Em-dashes are his: "First, I see it as an entry into the world of PostgreSQL — the area where one follows the heartbeat of the community." Use them freely; a spaced hyphen (" - ") works the same way: "Planet PostgreSQL is not a place for gateway pages - also known as doorway pages."

## Code and explanation

- Invites the reader before code: "Let's check:", "Let's try!", "Let's try to set the environment variable then."
- After code, one or two sentences on what matters: "Things are obvious. We create two tables and reference each other…", "Nothing unusual here for Ubuntu users."
- Reads PostgreSQL sources and quotes the manual in block quotes.
- Small `?`-style tips inline ("To remember psql commands, try to decode them. For example, dt - describe tables").
- Headings are often questions: "Major release? But why version 2?", "What about now?", "When will SHOW TABLES be available in PostgreSQL?"

## Emojis

Few and at the end of a joke: 🙂 😉 ♥️, and 💙💛 in sign-offs. Zero to three per post.

## Credits people

Names colleagues and community members and thanks them: Hans-Jürgen Schönig, Ants Aasma (quoted at length), Pavel Stehule, Markus Winand, "Andrew commented…".

## Not his voice

These appear under his name but were written by marketing editors or AI tools. Never imitate them.

- "We are thrilled to announce that the FINAL version of pgwatch2 v1.9 is now ready for your production environment! … Upgrade, or install pgwatch today to see how fantastic it really is." (editor intro)
- "In this article, I will answer the questions: why isn't there a SHOW TABLES command…" (SEO intro)
- "This release represents a significant leap forward…", "elevate your database mocking experience to new heights" (`2023-09-20-announcing-pgxmock-v3.md`)
- "It was an incredible opportunity to share my insights and experiences… in this rapidly evolving field" (`2023-02-15-go-postgresql-fosdem-talk.md`)

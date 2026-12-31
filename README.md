# Turning a freelance brief into a working prototype with AI

I'm a backend developer from Ukraine. When a freelance client asks for proof that I can build something, a general portfolio doesn't always help. Recently, several clients on AiCodeJobs wanted examples of specific work: a web scraper, an app using the OpenAI API, or a TypeScript integration with an external API. So I started using an AI assistant to turn each brief into a small, working prototype.

The process below produced public code I could show a client. It hasn't produced paid work yet, so this article is about *how* I build and verify the prototypes — not how many projects I won.

## 1. Find the capability the client wants to see

I give the assistant the job description and ask it to identify the payment, the required stack, and any example the client specifically requested. Then we compare that with what's already on my GitHub. If an existing repository already demonstrates the capability, there's no reason to build another one.

For example, one client wanted a TypeScript project that integrates with an external API. My public portfolio was mostly Python, so the missing piece was clear before any code was written.

> Read this job description and compare it with my portfolio. Which project already shows the capability this client needs? If none does, propose the smallest prototype that demonstrates it. Don't build anything until you explain how we'll verify that it works.

## 2. Define how the result will fail

I ask for a small prototype with tests and a README, and I ask the assistant to report what it actually ran. One rule matters most: **don't hide errors.** If the program can't do something, it should say so.

> Build a minimal prototype. Don't hide errors with empty catch blocks, skipped tests, or fake data. Run the code and show the command and its real output. List everything you couldn't verify. Ask before publishing or sending anything.

My scraper shows this approach. It collects books from the public practice site books.toscrape.com, follows pagination, and saves CSV and JSON. It retries failed requests up to three times and stops with an error if the page markup is unexpected. A full run covered 50 pages and saved 1,000 books with 1,000 unique URLs, and the output files are included in the repository.

Code: https://github.com/theblaze156/web-scraper-to-csv

## 3. Limit what a model is allowed to change

For a cartoon script generator, I used the same idea inside the application itself. The FastAPI app calls the OpenAI API with a strict JSON schema to generate between two and six scenes. When the user wants to change one scene, the app sends the full script as read-only context and asks the model to return only that scene. The rest of the script stays unchanged.

The interface also has an offline demo mode, so someone can try it without an API key. The demo returns template text and marks the response as a demo, which keeps it separate from live generation. The live OpenAI API hasn't been tested yet because I didn't have a key for it.

Code: https://github.com/theblaze156/openai-cartoon-script-tool

## 4. Keep a clear line between simulated and real tests

The calendar sync prototype, built in TypeScript, moves events between a local JSON file and an external calendar service. If both sides changed the same event differently, it stops and reports a conflict instead of overwriting either version. Its 11 tests pass against a simulated calendar API. The README states that it hasn't been tested against a real calendar and doesn't support recurring events.

I use this distinction when describing any prototype. A passing simulated test is useful evidence, but it only covers the behavior that was simulated.

## 5. Separate research from decisions

I split the broader freelance process between several assistant roles: one searches for jobs, one questions whether a job is worth taking, one prepares the proposal, and one builds prototypes. The assistant can repeat the search on a schedule, several times every weekday, so I don't have to check every site myself.

Automation also created problems. Some messages sent to people on Telegram failed because Telegram restricted my account's ability to start conversations with people who hadn't added my number. That taught me to keep human approval for publishing repositories and for any platform or action outside the limits I'd set. More automated messages don't help if the platform blocks them or the recipients don't respond.

## How to try this yourself

1. Choose one real brief and write down the single capability you need to demonstrate.
2. Ask an AI coding assistant for the smallest project that demonstrates it, plus tests and run instructions.
3. Run the project on data you can inspect, and ask for the exact output.
4. Put every limitation in the README before showing the project to anyone else.
5. Decide separately whether to publish the project or send it to a client.

Tools I use for this: Grok Bot for research and building, Cursor for cloud coding tasks, GitHub for publishing code, Python with FastAPI and pytest, and Node.js for TypeScript. My public projects are at https://github.com/theblaze156.

Thanks to [@SuperteamUkraine](https://x.com/SuperteamUKR) for the prompt to write this up.

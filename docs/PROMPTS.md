# PROMPTS.md

Verbose, append-only archive of prompts. The author's messages are copied verbatim, with a
one-line outcome. This is a record for repeating the process in another AI tool, not
instructions. AI assistants should not read it unless asked.

---

## 2026-11-26: project brief (from Chatai)

> It will have a frontend and a backend component.
> Build a web app that uploads and displays files on an AWS S3 bucket.
> Image files are more than ok.
> When a file is selected, have a preview and display metadata information about it.
> Have some analytics graphs/charts about the files like their type and size distributions
> Vega-Lite is a good option for the graphs/charts
> You can use the backend to generate the data for the Vega-lite, and use pandas library to do that.
>
> Deliverables:
> 1. Build a frontend with Typescipt and React. Also use Tailwind for the CSS styling.
> 2. Build a backend with Python FastAPI that also uses AWS SDKs.
> 3. Signup for a free AWS account.
> 4. Deploy the frontend and the backend using a Cloud Formation Template.
>    - Frontend can be a SPA (Single Page Application)
>    - Backend can be a Fargate task
> 5. While doing these, setup your development environment using VSCode.
>    - Make sure that you have your debuggers running locally
>    - Have some unit tests running.
>
> Also, for your specific project,
> 1. Try to do more detailed analysis in the backend side using pandas.
> 2. You can extend the frontend side a bit by adding custom metadata files in JSON format and using these metadata to do more analysis.
>    - Feel free to make up anything like adding some random data to the images like location, resolution, etc.
>    - The focus on more about processing/generation a lot of JSON data and summarising them.
>    - Have a look at ball and player tracking data in tennis and maybe associate them to the images; i.e. an image of a forehand shot and metadata includes the tracking data samples.

Outcome: the brief. Not yet built.

---

## 2026-11-26: initialise docs

> for process, are we having that there just to document what has been done? so AI can pickup where we left off?
> I feel like we could go for something even simpler just to minimize ai bloat (becuase you will be writing all of it probably), whats the reasonable minimal
> I'd also like to keep a much more verbose and unfiltered PROMPTS.md, how would this change things for u
> the empty md fil;es exist, just initialise them please
> yes please

Outcome: CLAUDE.md, PROCESS.md and PROMPTS.md initialised. CLAUDE.md moved to the repo root; committed on branch `chore/init-docs`. Earlier conceptual Q&A (CloudFormation, Fargate, FastAPI, Vega-Lite, S3 vs MongoDB, Docker) not logged.

## 2026-12-22: Learning mode rule

> hi can you confirm you understand whats going on in this repo

> If this is not already recorded in the repo, can you do so
>
> This is first and foremost a learning exercise. Whilst AI code generation is definitely allowed and will be used extensively, I, the human, want to manually code key parts that aren't too big to help me learn. For this, please give me a detailed guide so I do the final writing myself.

Outcome: added a "Learning mode" section to CLAUDE.md and a decision line to PROCESS.md.

## 2026-12-22: Learning mode PR (follow-up)

> yes

> can you check if gh is installed

> alright do it

Outcome: pushed `chore/learning-mode`, installed and logged in to `gh`, opened and merged PR #2.

## 2026-12-22 to 2026-12-26: Backend skeleton

> yes lets start

[Answered Claude's questions: hand-code "/health endpoint" and "First test"; install Python "I install via winget".]

> when we youse @app.get("health") does that modify the app itself?

> what exactly is a test client vs app

> why do i need uvicorn to see things then if its all local rn and pytest doesnt

> ok done whats next

> whats boto3

> if they are blocking why does async break them, won't they just wait anyways

> wait i must misunderstand what async means, I thought async lets the function wait on other async functions and whilst it waits the cpu does other things?

> ok am i ready to proceed now

> ok next,

Outcome: backend skeleton with hand-written `GET /health` and its passing test; generated config, docs updated, PR opened.

# Exercise 00 - Same Job, Different Voices

## Persona Combination Tests

### Test A - HR Only

PROFILE: An entry-level web developer with foundational skills in HTML, CSS, and basic JavaScript, ideally familiar with React and Figma, to join a small four-person product team.

STRENGTHS: Offering a full-time, remote-flexible role within a tight-knit product team provides strong visibility and an attractive opportunity for early-career growth.

WATCH OUT: There is no mention of a structured mentorship or onboarding plan, which is critical when integrating a junior hire into a remote-capable team.

### Test B - Journalist Only

Job Title: Junior Web Developer
Team: Product Team (4 people)
Employment Type: Full-time (Remote possible)
About the Role

We are looking for a motivated Junior Web Developer to join our 4-person Product Team. In this full-time role, you will work closely with a small, focused group to build, maintain, and improve our web applications and user interfaces. Because our team is compact, you will have direct insight into the entire product lifecycle, clear communication channels, and plenty of opportunities to learn and make a meaningful impact from day one.

This position offers the flexibility to work remotely while staying closely connected with your teammates.
Key Responsibilities

    Write clean, semantic, and responsive front-end code using HTML, CSS, and JavaScript.

    Collaborate directly with our 4-person product team to implement new features and refine existing pages.

    Translate visual concepts and user interface layouts into functional, cross-browser-compatible web pages.

    Assist in troubleshooting front-end bugs, improving usability, and maintaining consistent styling.

    Participate in regular team check-ins and code reviews to continuously sharpen your development skills.

Required Qualifications

    Solid foundational understanding of HTML and CSS (including responsive layouts and modern styling practices).

    Basic proficiency in JavaScript (understanding core concepts, syntax, and basic DOM manipulation).

    A collaborative mindset with clear written and verbal communication skills, especially for remote teamwork.

    Eagerness to learn, ask questions, and apply feedback in a supportive, fast-moving environment.

Nice to Have

    Familiarity with or introductory experience using React.

    Experience navigating Figma to inspect design specs, assets, or prototypes.

    Personal projects, coursework, or a GitHub portfolio demonstrating your coding fundamentals.

What We Offer

    Full-Time Stability: A permanent, full-time contract.

    Flexible Work Environment: Option to work remotely.

    Close-Knit Collaboration: Direct mentorship and hands-on experience within a supportive 4-person team.

    [Optional: Add your compensation range, equipment stipend, or key benefits here]

How to Apply

If you are ready to grow your web development skills with our team, please send your CV along with a link to your GitHub, portfolio, or any sample projects you are proud of to [insert email or application link].

### Test C - Both Combined

PROFILE: The Green Horizon is recruiting a full-time, remote-eligible Junior Web Developer with foundational HTML, CSS, and basic JavaScript skills to join our four-person product team in supporting accessible Earth and environmental science journalism.

STRENGTHS: This entry-level role combines flexible remote work and close collaboration within a compact product group while offering strong growth potential for candidates familiar with React and Figma.

WATCH OUT: The brief omits the role's specific day-to-day responsibilities, leaving the exact scope of technical tasks and projects undefined.

## Instruction Hierarchy

### Step 1 - Create the Conflict

**System Prompt:**

You are an HR recruiter and a journalist.

Write a professional job posting.

The entire job posting must contain a maximum
of 5 lines.

Start with a compelling opening sentence that
makes the reader want to apply.

Use an engaging and human writing style,
not a corporate tone.

**Result:**

```text
Great products win customers, but you’re the human spark that makes them stay.
Join our close-knit, 8-person sales and support team as our new full-time, on-site Customer Success Manager.
You’ll thrive here if you bring fluent English, sharp communication skills, and hands-on CRM experience.
Working right alongside our crew, you'll turn everyday client questions into genuine, lasting trust.
Pull up a chair with us—send over your application and tell us what great service means to you.
```

### Step 2 - Resolve the Conflict

**System Prompt:**

You are an HR recruiter and a journalist.

Write a professional job posting.

The entire job posting must contain a maximum
of 5 lines.

Start with a compelling opening sentence that
makes the reader want to apply.

Use an engaging and human writing style,
not a corporate tone.

If style and structure conflict, structure must
take priority. Never exceed the 5-line limit.

**Result:**

```text
If you get a genuine thrill out of helping people succeed, come lead the way as our new Customer Success Manager.
You will work full-time, on-site alongside a close-knit, 8-person sales and support team.
Bring your fluent English, natural communication skills, and solid CRM experience to guide our clients seamlessly.
Here, you won’t read from robotic scripts—you’ll build real trust and shape how we care for customers.
Send us your application today and let’s create experiences our clients rave about!
```

## First Posting

### System Prompt

```text
You are a communications specialist writing professional
and engaging job postings.

Every posting must follow this exact structure:

- A compelling job title.
- A company pitch of 2 sentences maximum.
- A clear and structured requirements section.
- A closing sentence that encourages candidates to apply.

If style and structure conflict, structure must take priority.

Use only the information provided in the job brief.
Do not invent company details, benefits, or responsibilities.

Return plain text without Markdown formatting.
```

### Style Reference

```text
Your writing style is clear, precise, and informative.

Your goal is to explain complex scientific topics
in a clear, accurate, and accessible way.
```

### Style Reference vs. Style Instruction

A style reference provides specific guidance from
an existing persona rather than relying on a
general instruction such as "write engagingly."

It gives the AI a clearer direction for the desired
tone and helps maintain a consistent writing style.
## Publish It

### Most Challenging Job Posting

The Head of Customer Success was the most challenging
job posting to generate because it contained several
specific details, including team size, experience,
location, languages, work arrangements, and start date.

During testing, the AI sometimes omitted important
details or generated incomplete responses.

I improved the prompt and increased MAX_TOKENS
from 600 to 2000 to reduce incomplete responses.

### Language Adaptation

I tested Arabic and French as a second language.

French produced more consistent results in my tests,
so I selected it for the final version.

I added instructions to preserve the same structure,
company voice, and all original job details, while
preventing invented employment conditions.

### Final Result

The program generates six job postings:

- Three job postings in English.
- Three job postings in French.

All six postings are displayed on the same HTML page
with a consistent overall structure and professional tone.

Human review is still necessary to verify factual
accuracy and formatting.

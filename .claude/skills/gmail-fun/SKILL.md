---
name: gmail-fun
description: Turn a recruiter's job description into a resume tailored to the role, a reply email with the recruiter's intake form filled in, and a Word (.docx) version of the resume. Use when the user pastes or forwards a recruiter email or job description and wants a targeted resume and a response.
model: claude-haiku-5-5
effort: medium
---

# Gmail Fun: recruiter response and targeted resume

Input: a recruiter email or job description (pasted text, or a Gmail thread the user names),
plus the user's base resume (usually a PDF upload). If either is missing, ask once for it.

## Steps

1. **Read the base resume in full.** Read every page of the PDF. Keep a list of the skills,
   tools, and employers it actually states.
2. **Read the job description.** Pull out the required skills, preferred skills, rate type
   (W2/C2C/1099), location, and the recruiter's intake questions.
3. **Map the gaps honestly.** Compare the two lists. Only use skills the base resume states,
   or that the user confirms in this conversation. Never add a technology, employer, date,
   or metric the user has not claimed. List the gaps for the user in your final message.
4. **Tailor the resume.** Keep the base resume's section order, headings, and bullet style.
   Adjust the headline and summary to the role, reorder Core Skills so the matching rows come
   first, and reword or reorder existing bullets so the matching work leads. Do not drop
   employers or dates.
5. **Write the reply email.** Keep it short and plain, in the user's voice. Fill in the
   recruiter's intake fields from the resume and the user's profile. Use bracketed
   placeholders `[like this]` for anything you do not know: availability, call times,
   reason for the job, and the rate if the user has not given one.
6. **Produce the files.** Write the resume as Markdown, then convert it to a Word document:
   `pandoc resume.md -o resume.docx`. Write the reply as plain text. Save both in the
   session's scratchpad directory (or the working directory if the user asks for a repo
   location), and give the full absolute paths.
7. **Report.** In the final message, give the reply text, the file paths, the list of
   skill gaps, and every placeholder the user still has to fill in.

## Rules

- **Never put a phone number on the resume or in the reply.** If the recruiter's form asks
  for one, write "Available by request" and offer to share it on a call.
- Contact details come from the base resume and the user's own profile. Do not write
  personal details (phone, birthdate, SSN, address beyond what the user approves) into any
  file committed to the repository.
- Do not invent rates, availability, or dates. Use placeholders.
- Do not add a model name, tool name, or AI attribution to the resume or the reply.
- Do not commit or push unless the user asks.

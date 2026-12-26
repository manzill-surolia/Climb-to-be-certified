# Climb to be certified

The homepage: free study guides and practice exams, one site per exam. Served at
[manzill-surolia.github.io/Climb-to-be-certified](https://manzill-surolia.github.io/Climb-to-be-certified/).

- **Institute:** AI Manzill [AI Education Institute]
- **Address:** 20, Navdurga Colony, Malviya Nagar, Jaipur, Rajasthan, India
- **Phone:** 0141 6655323

## The exam sites

Each exam has its own repo, and GitHub Pages serves it at `/<repo name>/` on the same host.

| Exam | Site | Repo |
| --- | --- | --- |
| Claude Certified Architect: Foundations | [/CCAF/](https://manzill-surolia.github.io/CCAF/) | [CCAF](https://github.com/manzill-surolia/CCAF) |
| Designing Microsoft Azure Infrastructure Solutions | [/AZ-305/](https://manzill-surolia.github.io/AZ-305/) | [AZ-305](https://github.com/manzill-surolia/AZ-305) |
| Designing and Implementing Microsoft Azure Networking Solutions | [/AZ-700/](https://manzill-surolia.github.io/AZ-700/) | [AZ-700](https://github.com/manzill-surolia/AZ-700) |

Coming next. Each opens its Microsoft Learn page until its repo exists; the repo must be named with the exam code:

| Exam | Code | Certification |
| --- | --- | --- |
| GitHub Advanced Security | GH-500 | [GitHub Advanced Security](https://learn.microsoft.com/en-us/credentials/certifications/github-advanced-security/) |
| Developing in Agentic AI Systems | GH-600 | [GitHub Certified: Agentic AI Developer](https://learn.microsoft.com/en-us/credentials/certifications/agentic-ai-developer) |
| Developing AI Cloud Solutions on Azure | AI-200 | [Azure AI Cloud Developer Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate) |

To add an exam, follow "Adding a new exam" in
[URLS.md](https://github.com/manzill-surolia/CCAF/blob/main/URLS.md) in the CCAF repo.

## The page

`index.html` is the whole site, with no build step. Three panes, no header bar: left empty, the middle the six exams as
a rising staircase (two flights of three on a narrower window, a stack on a phone), the right empty; no animation.

## Publishing

- `.github/workflows/pages.yml` deploys `index.html` on every push to `main`.
- In this repository: **Settings → Pages → Build and deployment → Source = GitHub Actions**, no custom domain.
- The exam sites link back to `/Climb-to-be-certified/`, so the repo must keep its name.

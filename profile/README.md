# GLOSSA

A collaborative research platform for the Bible and two thousand years of its commentary.
It holds 21 translations in 10 languages and 44 public-domain commentary sources, from the
Church Fathers to Matthew Henry: 619,393 verses in all, read side by side, searchable across
languages, and edited in the open.

- **[glossa.uk](https://glossa.uk)**: every book, chapter and verse with its translations and
  commentary.
- **[app.glossa.uk](https://app.glossa.uk)**: read, review and discuss, transcribe scanned
  commentaries, keep private notes and research, and ask a research assistant whose answers
  cite the texts.

## Repositories

| Repository | What it is |
|---|---|
| [www-glossa-uk](https://github.com/glossa-uk/www-glossa-uk) | The static site (Astro + Tailwind), built for search engines and AI answer engines |
| [web-glossa-uk](https://github.com/glossa-uk/web-glossa-uk) | The web app (Vue 3 + Tailwind) |
| [app-glossa-uk](https://github.com/glossa-uk/app-glossa-uk) | The mobile app (Flutter), with offline reading and search |
| [api-glossa-uk](https://github.com/glossa-uk/api-glossa-uk) | The backend (Rust): API, registry pipeline, OCR transcription, AI |
| [models-glossa-uk](https://github.com/glossa-uk/models-glossa-uk) | Training and evaluation of the embedders behind search |

The corpus is open data:
[glossa-uk/glossa-registry](https://huggingface.co/datasets/glossa-uk/glossa-registry) on Hugging Face.

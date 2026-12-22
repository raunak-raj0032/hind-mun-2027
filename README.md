# HIND MUN 2027

Static website for Humanity Meets Diplomacy, a student-led Model United Nations conference in Bhiwandi on 7–8 August 2027.

## Preview locally

Run this from the project directory and open http://localhost:8000/.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

To preview the GitHub Pages project path, run the same command from the parent directory and open http://localhost:8000/hind-mun-2027/.

## Update conference information

Edit `index.html` for the two-day agenda, eligibility, team and contact information. Keep the schedule time labels and their machine-readable dates in sync. The current venue, committee and registration notice is in the Contact section. When the organiser supplies a registration URL, add a clearly labelled registration link there and in the hero. Add the canonical Instagram URL after confirming it with HIND.

## Publish from your personal GitHub

Create a repository named `hind-mun-2027` under your personal account. A public repository supports GitHub Pages on GitHub Free. Set the Git author for this repository to your personal identity, then commit the site and push it to your personal GitHub repository.

```sh
git config --local user.name "Your Name"
git config --local user.email "YOUR-GITHUB-COMMIT-EMAIL"
git add .
git commit -m "Build HIND MUN 2027 site"
git remote add origin https://github.com/YOUR-USERNAME/hind-mun-2027.git
git push -u origin main
```

In the GitHub repository, select **Settings → Pages → Deploy from a branch → main / (root)**. GitHub shows the project URL once the deployment finishes. All site assets are relative to that URL.

See [GitHub’s branch publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Asset credits

- Conference information and HIND crest supplied in the HIND brochure.
- Delegate desk illustration generated with OpenAI ImageGen. The prompt is recorded below.
- [Cormorant Garamond](https://github.com/google/fonts/tree/main/ofl/cormorantgaramond) and [DM Sans](https://github.com/google/fonts/tree/main/ofl/dmsans) are distributed under the SIL Open Font License. Their licenses are in `assets/fonts/`.

<details>
<summary>Hero artwork prompt</summary>

Use case: photorealistic-natural. Asset type: portrait hero image for the HIND Model United Nations conference website. Create a 4:5 portrait editorial photograph of a delegate’s place at a Model UN conference table at the moment before debate. A slender black gooseneck conference microphone angles through the upper half, a blank folded ivory name placard sits in the foreground, and briefing papers with no legible writing rest on a deep navy tablecloth beside a brass pen. Oblique desk-level view with breathing room around the subjects, warm sunlight from the side, ink-blue shadows, quietly formal, realistic and tactile. Emphasize navy, warm ivory, and a restrained touch of brass. No people, text, logos, flags, or watermarks. Keep the microphone, placard and papers within the central 75 percent for adaptable crops.

</details>

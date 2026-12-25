# Oussama Bekkali — Profile Setup

This is a customized terminal-style profile for [@oussamaBekkali](https://github.com/oussamaBekkali). The info card values are maintained in `scripts/make_info_card.py`; the portrait uses `source-photo.jpg`. LinkedIn: [Oussama Bekkali](https://www.linkedin.com/in/oussama-bekkali-427254416).

## Publish the profile

Create a **public** GitHub repository named exactly `oussamaBekkali`, then copy the contents of this directory into its root, including the hidden `.github` directory. GitHub will display the root `README.md` on the profile. Do not copy a nested `.git` directory or a local `.venv`.

## Regenerate the profile artwork

Use Python 3.10 or newer. From the repository root:

```bash
python -m pip install -r scripts/requirements-portrait-basic.txt
python scripts/prep_photo.py source-photo.jpg --no-rembg
python scripts/make_ascii_svg.py
python scripts/make_info_card.py
python scripts/compose_whoami.py
```

To refresh the contribution heatmap and its data:

```bash
python -m pip install -r scripts/requirements.txt
python scripts/fetch_contributions.py oussamaBekkali
python scripts/render_heatmap_svg.py
```

The GitHub Action in `.github/workflows/update-profile-art.yml` refreshes contribution data daily after this profile repository is published. It does not need a personal access token.

## Personalize further

- Update the project and tool details in `README.md` and the `ROWS` values in `scripts/make_info_card.py` together.
- Change the account name and bio in GitHub profile settings when the intro changes.
- Replace `source-photo.jpg` with another portrait if preferred, then regenerate the portrait artwork.
- Update the contact links in `README.md` if you want to use different profiles.

Preview `README.md` locally, then check the rendered profile on GitHub after publishing.

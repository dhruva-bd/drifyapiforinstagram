# Drify Instagram Media API (Vercel)

Supports publicly accessible Instagram media that Instagram makes available to the extractor.

## Supported URLs
- Reels: `/reel/<shortcode>/` or `/reels/<shortcode>/`
- Posts and carousel posts: `/p/<shortcode>/`
- IGTV videos: `/tv/<shortcode>/`

Stories and Highlights are not included. Profile lookup and profile-information endpoints have been removed.

## Deploy
1. Upload the contents of this folder to a GitHub repository.
2. Import the repository into Vercel and deploy.
3. Keep `requirements.txt`, `pyproject.toml`, and `vercel.json` at the repository root.

## Extract
`GET /api/extract?url=https://www.instagram.com/reel/SHORTCODE/`

The JSON response includes `media_type`, `caption`, `hashtags`, `items`, and `count`. Each item includes a direct media URL and a thumbnail URL when Instagram exposes one.

## Direct download
`GET /api/extract?url=INSTAGRAM_URL&download=1`

For carousel item 2: `GET /api/extract?url=INSTAGRAM_URL&download=1&item=2`

The endpoint redirects to Instagram's temporary media URL. These URLs may expire, so run a fresh extraction if needed.

## Limitations
- Publicly accessible content only; no private-account bypass.
- Stories and Highlights are not supported.
- Instagram may rate-limit cloud/serverless requests or change its page/API behavior.
- Use only media you own or have permission to download, and respect creator rights and Instagram's terms.

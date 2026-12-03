# Examples Placeholder Guide

The JSON files in this folder use placeholder tokens instead of real user data.

## Common Tokens

- `SAMPLE_API_KEY`: API key value
- `SAMPLE_USER_NAME`: Profile display name
- `SAMPLE_MEDIA_ID`: Media identifier

Numeric API identifiers use non-production example integers so their JSON types
match the OpenAPI contract. The uploaded-media identifier remains a string
because that is the value accepted by post creation.

## Usage

Post list fixtures include effective channel summaries. The automation creation
fixture includes the `loadOldPosts` input. The automation list fixture exposes
the saved draft behavior (`addPostsAsDraft`) and feed refresh interval
(`refreshRate`); `loadOldPosts` is not returned in list responses.

[The poll draft example](posts/poll.request.json) includes the required question,
2 to 4 options, and supported period. A non-null poll cannot omit its options;
`comment` and `platforms` may be null.
The [post creation example](posts/create.request.json) also shows Google
Business Profile `type`, `event`, and `offer` fields directly under
`platforms.googlemybusiness`. `EVENT` and `OFFER` require the event title,
dates, and times; offers may include a coupon code, redemption URL, and terms.
Include a non-null `type` whenever `event` or `offer` is supplied; otherwise the API
accepts but does not persist those settings.

- Replace tokens before running API calls in your environment.
- Keep the response structure accurate and only swap placeholder values.
- `BRAND_LOCAL_FUTURE_YYYY-MM-DD_HH:mm:ss` is a placeholder, not a sendable timestamp. Resolve and confirm a brand-local time at least 10 minutes ahead before using it.

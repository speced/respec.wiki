# `github`

**Type:** `string | GithubOptions`
**Default:** `undefined`

Associates the specification with a GitHub repository. Adds a "Feedback:" section to the document header with links to file issues, view open issues, and see pull requests. Also auto-sets [`edDraftURI`](edDraftURI) and [`issueBase`](issueBase).

## Basic usage

```js "example": "Set GitHub repository (shortest form)"
var respecConfig = {
  github: "w3c/payment-request",
};
```

```js "example": "Set GitHub repository as full URL"
var respecConfig = {
  github: "https://github.com/w3c/payment-request",
};
```

## With options

```js "example": "Non-default branch"
var respecConfig = {
  github: {
    repoURL: "https://github.com/w3c/payment-request",
    branch: "main",
  },
};
```

```js "example": "Monorepo — filtered PRs and commit history"
var respecConfig = {
  github: {
    repoURL: "https://github.com/w3c/aria",
    pullsURL: "https://github.com/w3c/aria/pulls?q=is%3Apr+is%3Aopen+label%3Acore-aam",
    commitHistoryURL: "https://github.com/w3c/aria/commits/main/core-aam/",
  },
};
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `repoURL` | `string` | — | Full URL to the GitHub repository |
| `branch` | `string` | `"gh-pages"` | Branch used for GitHub Pages |
| `pullsURL` | `string` | auto | Filtered pull requests URL (useful for monorepos) |
| `commitHistoryURL` | `string` | auto | Filtered commits URL (useful for monorepos) |
| `newIssuesURL` | `string` | auto | URL for the "new issue" link in the header (lets you skip the template chooser) |

## Notes

- Setting `github` auto-populates [`edDraftURI`](edDraftURI) — no need to set it separately
- For monorepos where multiple specs share one repository, use `pullsURL` and `commitHistoryURL` to filter to your spec's files
- `pullsURL` must use `https://github.com` and include `/pulls` in its path
- `commitHistoryURL` must use `https://github.com` and include `/commits` in its path

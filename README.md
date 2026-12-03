# DocsTemplate
Template for making docs with recommended deployment settings.

To verify a deployed site with Google Search Console, add a repository Actions
variable named `google_index` containing the verification token from Google.
The Pages build adds it to the root page as a `google-site-verification` meta
tag. If the variable is unset, no verification tag is emitted.

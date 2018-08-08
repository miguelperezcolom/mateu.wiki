Mateu MDD is i18n friendly.

This means that every label which appears in the UI is translated, and dates and amounts are locale formatted.

The key for translation lookup is the label text.

If we want to use translation ids instead of full texts, you just have to use the `id` attribute of the  `@Caption` annotation.

Mateu MDD uses the browser language as the target language.

Not only texts are translated, but also locales are respected.

This means that amounts and dates will respect the browser settings.

## Pendiente

explicar como gestionar el multiidioma y como mantener las traducciones
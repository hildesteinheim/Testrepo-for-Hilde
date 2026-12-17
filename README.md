# Testrepo-for-Hilde
Til kurs
Dette er min første endring i et repo
Nå prøver jeg for andre gang
Alt under her er installert av commando fra installasjo av nav-pilot:

## Installer nav-pilot med OpenCode

1. Installer OpenCode med Homebrew:

   ```sh
   brew install anomalyco/tap/opencode-v2
   ```

2. Installer `nav-pilot` og `cplt`:

   ```sh
   brew install navikt/tap/nav-pilot navikt/tap/cplt
   ```

3. Hvis du har brukt `nav-pilot` før, beholdes klienten du allerede bruker. Hvis du vil bytte til OpenCode, kjør dette først:

   ```sh
   nav-pilot config set client opencode
   ```

4. Kjør oppsettet fra prosjektmappen og start `nav-pilot`:

   ```sh
   nav-pilot install nav-pilot --repo
   nav-pilot
   ```

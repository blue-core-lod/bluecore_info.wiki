## Bring up the Blue Core Stack with Docker
To develop using the Blue Core stack, make sure you have Docker available and then follow these steps:
1. Clone the Blue Core [Bluecore Stack](https://github.com/blue-core-lod/bluecore-stack) repository.
2. Run `./scripts/dev/update-stack --install` to install any missing repositories and .env files.
3. Run `./scripts/dev/update-stack --check` to ensure all repositories are up-to-date (Run `./scripts/dev/update-stack` if behind).
4. Run `./scripts/dev/run` to build all repo images and deploy
5. Go to `localhost` to see running stack
6. Run `./scripts/dev/down` to bring the stack down.
7. Follow the [README](https://github.com/blue-core-lod/bluecore-stack/blob/main/README.md) for detailed developer information.

## Loading data into the Bluecore Stack
1. Run `./scripts/dev/load-data` to load default development `Works` and `Instances` into the database.
2. You can load LC data directly using `./scripts/dev/load-data <LC_RECORD_URI>.jsonld` (Example; `./scripts/dev/load-data https://id.loc.gov/resources/works/19656614.jsonld`)

## Loading Sinopia Profiles (Templates)
1. Run `./scripts/dev/load-profiles` to load Templates for Sinopia use.

## Screenshots
<img width="1119" height="846" alt="image" src="https://github.com/user-attachments/assets/39cc61a4-3d21-4492-83a0-aa14d37794b3" />

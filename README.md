# Ask the Axis

Ask the Axis is a single-tenant app built on the
[Sunrise](https://github.com/human-centric-engineering/sunrise) starter
template, cloned from Sunrise **v0.24.0**. Later Sunrise releases come in
through the `upstream` remote. Extend the platform through its seams
(`lib/app/*`, `components/app/*`, `prisma/schema/app.prisma`) where you can, and
record every edit to a Sunrise-owned file in
[`.context/app/platform-divergences.md`](./.context/app/platform-divergences.md).

## Getting started

You need Node.js 24+ (see `.nvmrc`) and PostgreSQL 15+ with pgvector.

```bash
git clone https://github.com/human-centric-engineering/asktheaxis.git
cd asktheaxis
git remote add upstream https://github.com/human-centric-engineering/sunrise.git

# Create your environment file, then set DATABASE_URL, BETTER_AUTH_SECRET,
# BETTER_AUTH_URL and NEXT_PUBLIC_APP_URL in it
cp .env.example .env.local
openssl rand -base64 32   # a value for BETTER_AUTH_SECRET

npm install
npm run db:migrate:deploy
npm run db:seed
npm run dev
```

The app runs on port 3019, set in the committed `.env.development`. Use
`http://localhost:3019` for both URLs, or `https://asktheaxis.test` if you run
the HCE dev proxy.

On a fresh database, the first account you create at `/signup` becomes the
admin. There are no default login credentials.

## Tenancy

The app runs single-tenant, which is Sunrise's default: leave `TENANCY_MODE`
unset. See
[`.context/architecture/multi-tenancy.md`](./.context/architecture/multi-tenancy.md).

## Documentation

- [`.context/app/`](./.context/app/): this app's own docs
- [`CUSTOMIZATION.md`](./CUSTOMIZATION.md): building on Sunrise, and taking a release
- [`.context/substrate.md`](./.context/substrate.md): Sunrise's platform docs
- [`.context/commands.md`](./.context/commands.md): full command reference

## License

MIT. See [`LICENSE`](./LICENSE).

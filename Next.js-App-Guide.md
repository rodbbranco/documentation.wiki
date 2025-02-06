Next.js docs: https://nextjs.org/docs

# Next.js project Setup

Follow [automatic installation](https://nextjs.org/docs/app/getting-started/installation#automatic-installation).

These are the settings I usually go for:

```
Would you like to use TypeScript? Yes
Would you like to use ESLint?  Yes
Would you like to use Tailwind CSS? Yes
Would you like your code inside a `src/` directory? No
Would you like to use App Router? (recommended) Yes
Would you like to use Turbopack for `next dev`? Yes
Would you like to customize the import alias (`@/*` by default)? No
```

# Auth Form UI

[Example](https://github.com/rodbbranco/documentation/tree/main/next-js/examples/auth/auth-form-ui) of an auth form built in Next.js 15, using shadcn.

**Requirements:**

* Install shadcn: https://ui.shadcn.com/docs/installation/next
* Run `npx shadcn@latest add form`. Source: https://ui.shadcn.com/docs/components/form

# Setup Neon and Drizzle

**For Database:** [Neon](https://neon.tech/home) is a cloud-native Postgres solution designed for modern applications. It offers a serverless, fully managed, and scalable Postgres database.   

**For ORM:** [Drizzle](https://orm.drizzle.team/) is a TypeScript ORM (Object-Relational Mapping) library designed for working with SQL databases.

# Auth.js

Follow [Installation](https://authjs.dev/getting-started/installation?framework=)  steps. Then, we can choose a provider.

### Credentials Provider

`Auth.ts` file example:

```
export const { handlers, signIn, signOut, auth } = NextAuth({
  session: {
    strategy: "jwt",
  },
  providers: [
    CredentialsProvider({
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) {
          return null;
        }

        const user = await db
          .select()
          .from(users)
          .where(eq(users.email, credentials.email.toString()))
          .limit(1);

        if (user.length === 0) return null;

        const isPasswordValid = await compare(
          credentials.password.toString(),
          user[0].password,
        );

        if (!isPasswordValid) return null;

        return {
          id: user[0].id.toString(),
          email: user[0].email.toString(),
          name: user[0].fullName,
        } as User;
      },
    }),
  ],
  pages: {
    signIn: "/sign-in",
  },
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id;
        token.name = user.name;
      }
      return token;
    },
    async session({ session, token }) {
      if (session.user) {
        session.user.id = token.id as string;
        session.user.name = token.name as string;
      }
      return session;
    },
  },
});
```

* Setup `lib/actions/auth.ts`
* Conditional render page redirects based on session: `app/(root)/layout.tsx` and `app/(auth)/layout.tsx`

# Rate-Limiting with Upstash Redis
Docs: https://upstash.com/docs/redis/sdks/ratelimit-ts/gettingstarted

Example to set up rate limiting for API routes:
https://github.com/upstash/ratelimit-js/tree/main/examples/nextjs-middleware

# Messaging and Scheduling to users
[QStash](https://upstash.com/docs/qstash/overall/getstarted)

# Automate user workflows
[Upstash Workflows](https://upstash.com/docs/workflow/getstarted)

# Email delivery
[Resend](https://resend.com/)
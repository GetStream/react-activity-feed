> **Feeds v2 has been superseded by Feeds v3.** `react-activity-feed` is the Feeds v2 React component library.
> It is no longer maintained. New projects should start on Feeds v3 with
> [`@stream-io/feeds-react-sdk`](https://www.npmjs.com/package/@stream-io/feeds-react-sdk) ([React docs](https://getstream.io/activity-feeds/docs/react/)).
>
> **Moving a v2 app to v3:** you start the migration from the Stream Dashboard, and it keeps your
> v2 and v3 data in sync while you switch your code over. Step by step:
> [Feeds v2 to v3 migration guide](https://getstream.io/activity-feeds/docs/node/v2-to-v3-migration/).
> If you use an AI coding agent, [Stream's Agent Skills](https://getstream.io/agent-skills/docs/) can help:
> [`/stream-feeds-migration`](https://getstream.io/agent-skills/docs/skills/stream-feeds-migration/)
> builds the migration mapping from your own v2 data, and `/stream-docs` answers Feeds v3
> questions while you port your code.

# React components for [Stream Feeds](https://getstream.io/activity-feeds/) v2 (legacy)

> Legacy React components for Stream Feeds v2. For Feeds v3, use `@stream-io/feeds-react-sdk`.

[![NPM](https://img.shields.io/npm/v/react-activity-feed.svg)](https://www.npmjs.com/package/react-activity-feed)
[![CI](https://github.com/GetStream/react-activity-feed/workflows/Test/badge.svg)](https://github.com/GetStream/react-activity-feed/actions)
[![Component Reference](https://img.shields.io/badge/docs-component%20reference-blue.svg)](https://getstream.github.io/react-activity-feed/)

You can sign up for a Stream account at [Get Started](https://getstream.io/get_started/).

Note: The user interface for the activity feed can vary widely across different apps. Most of our activity feed customers integrate with Stream via their backend and build their own UI. This takes advantage of Stream’s scalability while keeping full control over the UI. This library is only updated and improved sporadically.

---

## Install

```bash
# with npm
npm install --save react-activity-feed
# with yarn
yarn add react-activity-feed
```

## Usage

To find out how to use this library please look at:

1. [The example project](https://github.com/GetStream/react-activity-feed/tree/main/example)
2. The [component reference docs](https://getstream.github.io/react-activity-feed/)
3. This basic example if you just want to see some code:

```jsx
import { StreamApp, StatusUpdateForm, FlatFeed } from 'react-activity-feed';
import 'react-activity-feed/dist/index.css';

// How to create user tokens: https://getstream.io/activity-feeds/docs/node/auth_and_permissions/?language=javascript#user-tokens

const App = () => {
  return (
    <div style={{ width: '600px', margin: '0 auto' }}>
      <StreamApp apiKey="<YOUR_API_KEY>" appId="<YOUR_APP_ID>" token="<TOKEN_FOR_THE_CURRENT_USER>">
        <StatusUpdateForm />
        <FlatFeed feedGroup="user" notify />
      </StreamApp>
    </div>
  );
};
```

## Internationalisation (i18n)

Please refer to [i18n docs](https://getstream.github.io/react-activity-feed/#internationalisation-i18n)

## License

BSD-3-Clause © [Stream.io Inc.](https://getstream.io)

## We are hiring

We've recently closed a [$38 million Series B funding round](https://techcrunch.com/2021/03/04/stream-raises-38m-as-its-chat-and-activity-feed-apis-power-communications-for-1b-users/) and we keep actively growing.
Our APIs are used by more than a billion end-users, and you'll have a chance to make a huge impact on the product within a team of the strongest engineers all over the world.

Check out our current openings and apply via [Stream's website](https://getstream.io/team/#jobs).

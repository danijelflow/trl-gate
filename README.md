# trl-gate

A small, dependency-free script that gates a set of tool apps embedded in a Webflow + Memberstack member site.

The tools run as separate apps on their own subdomains, built and deployed by the client. Instead of adding auth to each app, every tool loads this one versioned script, and the member site tells it who is looking.

## What it does

1. **Member-only access.** If a tool is opened directly instead of inside its member-only page on the main site, the visitor is redirected to that page, where Memberstack asks them to log in.
2. **Elite-only contacts.** On selected tools, contact details are visible only to members on the Elite plan. Everyone else sees an "Upgrade your plan" button in their place.
3. **Fails closed.** Contacts are hidden before the table renders and stay hidden until the parent page confirms Elite status. If no answer arrives within 4 seconds, they stay locked.

## How it works

- The tool, running in an iframe, sends `{ type: 'trl:ready' }` to the parent page with `postMessage`.
- The parent page (on the member site) reads the member's Memberstack plan and replies with `{ type: 'trl:status', loggedIn, elite }`.
- Messages are accepted only from the allowed parent origins and only from the embedding window.
- A `MutationObserver` keeps new contacts locked when the table is redrawn (for example, when the user switches city).

## Usage

Add once to the `<head>` of every page of each tool app:

```html
<script src="https://cdn.jsdelivr.net/gh/danijelflow/trl-gate@1/trl-gate.js"></script>
```

Mark the elements that hold contact details with the class `contact-person` or the attribute `data-trl-contact`:

```html
<td data-trl-contact>jane@example.com</td>
```

Hostnames, the parent pages, Elite-only tools and the upgrade URL are set in the `CONFIG` object at the top of the script. Unknown hostnames (localhost, preview deployments) are left untouched.

## Note

This is a front-end gate. It keeps contacts off the screen in normal use, but it does not remove data that is already embedded in the page source. Data that must stay private should be filtered on the server.

## Why a separate script

The client builds and deploys the tool apps himself, and I have no access to their code. A single script served through jsDelivr means the access rules live in one place: updating them is a new release here, with no changes to the apps.

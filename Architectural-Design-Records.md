ADRs are used to capture important architectural decisions made along with the context it was made and consequences of the decision (see GitHub's ADR Documentation for more information).

# ADR 2: Saved Data

### Status

accepted


### Context

These hunts are designed to be 1-3 hour long or longer. Some players may not 
have that time to block out. There should be a way to save the progress of a
hunt inside the game.


### Decision

We do not want to administer a database and everything that comes along with
that (users, access, groups, etc). Store progress on a hunt in a local file
or "database" thing. Allow for resets of the hunt when loading. 


### Consequences

- Removes need to admin a database
- Removes network complexity
- Keeps costs low

# ADR 1: Game Hosting

### Status

accepted


### Context

The current version of the game is not user friendly. It requires knowledge
and acces to a Linux command line.


### Decision

Create a web interface to host the hunts. To keep costs low, lets host it
on GitHub Pages.


### Consequences

- Easier User Experience
- Wider player base
- GUIs are complex to build


# ADR 0: Template

## ${Title}

### Status

What is the status? [proposed, accepted, rejected, deprecated, superseded]


### Context

What is the issue that we're seeing that is motivating this decision or change?


### Decision

What is the change that we're proposing and/or doing?


### Consequences

What becomes easier or more difficult to do because of this change?

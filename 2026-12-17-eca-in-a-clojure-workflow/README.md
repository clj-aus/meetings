# clj-aus #3: ECA in a Clojure workflow, and the Jolt year in review

**Thursday 17 December 2026, 7:00–8:30pm AEDT · Online**
[Meetup event](https://www.meetup.com/clojure-australia/events/317696230/)

![clj-aus #3 on Jitsi: five people on the call while Crispin Wellington shares his screen](./session.jpg)

## Talk

**ECA in a Clojure workflow, by Crispin Wellington.** Crispin joined from Perth
to show how he works with [ECA](https://github.com/editor-code-assistant/eca),
the open source Editor Code Assistant. He runs it from Emacs inside a Docker
sandbox with gVisor, so the agent only sees the folders he mounts, and he
connects it to models through OpenRouter to keep costs under control.

He worked on Rubber Chicken, his point-and-click adventure builder, with a live
Clojure REPL and hot reloading. Along the way he reviewed the agent's diffs
before committing, fed editor diagnostics back to it, and had it generate some
pictures, including this one:

![A generated picture of a giant chicken in a Santa hat with a Clojure badge, next to a new Pirate Cove project](./generated-chicken.jpg)

**The Jolt year in review** was planned for the second half, but Crispin's talk
and the questions ran well past an hour, so we've held it over for a later
session. Until then, [awesome-jolt](https://github.com/jlt-commons/awesome-jolt)
lists projects built with [Jolt](https://github.com/jolt-lang/jolt), Clojure on
Chez Scheme.

## Recording

[Crispin's talk is on YouTube](https://youtu.be/iCezQcZykE4). Some places to
start:

- [Why sandbox the agent](https://youtu.be/iCezQcZykE4?t=248)
- [A fixed port for the REPL](https://youtu.be/iCezQcZykE4?t=587)
- [Reviewing the agent's diffs](https://youtu.be/iCezQcZykE4?t=1936)
- [Editor diagnostics](https://youtu.be/iCezQcZykE4?t=2266)
- [The Pirate Cove demo](https://youtu.be/iCezQcZykE4?t=3553)
- [Using a skills.md file](https://youtu.be/iCezQcZykE4?t=3901)

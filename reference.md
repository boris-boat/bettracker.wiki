# Workflows 2.0 Reference

This Wiki section is a reference to Workflows 2.0 (v2) API and functionality in Dragonglass.

## About Workflows 2.0

Workflows 2.0 is an upgrade over Transcendence workflows (v1) that allowed AL code to invoke JavaScript inside a POS session through a series of steps. Most important difference between Workflows v2 nd Workflows v1 is that v2 workflows are asynchronous, have no explicit steps, and allow a single piece of JavaScript code to process multiple calls to the back end.

While there is base support for Workflows 2.0 in Transcendence as well, when Dragonglass project was started, the entire Workflows 2.0 feature was "forked" and has had a life of its own. While still technically v2, Workflows 2.0 implementation in Dragonglass is far more comprehensive, and some of the features explained in this Wiki section work only in Dragonglass. The documentation will try to make this clear when possible by marking such topic with 🐲🍸 (unicode letters for "dragon" and "glass" that have been used during the development process at early stages).

Read about:
* [Base Concepts](/Workflows-2.0-Reference/Base-Concepts)
* [Back End (AL)](/Workflows-2.0-Reference/Back-End-\(AL\))
* [Front End (JavaScript)](/Workflows-2.0-Reference/Front-End-\(JavaScript\))
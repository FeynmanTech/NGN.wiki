# Getting Started
## Setup
In order to run NGN, all that is needed is an environment capable of running Lua code. The main engine is written in standard Lua, with no external libraries necessary, but it can be run in any standard or non-standard Lua environment, provided the core functionality is unchanged.
## Code structure
NGN programs are, by default, structured similarly to Lua programs. This can be changed via modification or extension, but the standard setup is fairly simple. 
## Internals
NGN is not actually a full programming language - rather, it is an engine that can be used as the core for a programming language, with a sample set of rules, or framework, built around it. The stock framework is easy to learn and fairly multipurpose, but NGN's true strength is malleability; odds are, at some point, you will want to modify its behavior to suit your needs. 
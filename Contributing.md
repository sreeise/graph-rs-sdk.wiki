This project welcomes all who would like to contribute. There are multiple ways to get involved. For the most part the current contributors are also users of the crate so most contributions are code related. But there are plenty of tasks that can be taken up for anyone wanting to contribute and help out regardless.

# Needed: Expertise and experience (for those with industry experience)

For those with technical expertise in areas such as OAuth and Microsoft Identity Platform, Microsoft libraries including MSAL/Azure/MsGraph, Windows integration, deep knowledge of Rust and experience, and any related areas please reach out to the maintainer through a ticket or discussions tab if you would like to talk with or provide knowledge on these topics. This would be greatly appreciated. The work done in this crate, and that is looking to be done, requires deep knowledge and research that is often delayed due to time constraints and/or requires much research in one area that others may have experience in but is not documented well. This is an invitation to those who only have a serious background and experience in the categories listed above (or related). Please do not abuse this request.

# New Contributors

Because this crate is maintained by only a few people there will not generally be specific bug/tickets that have a first time contributor label. However, there are a few things first time contributors can do that are easier to start with:

- Contribute documentation and suggest ways to further enhance documentation.
- Ask and anwser discussions in the Discussions tab.

For those new to this project and have a technical background whether or not you use the crate:

- Contribute to the wiki. The wiki is the place where the technical aspects of the crate and its inner workings are documented.
- Write Rust code examples using this crate.
- Write detailed issues and provide knowledge on how to implement features or fix bugs.

# Contributing to Code:

While this library does not follow completely and has not always followed Microsoft's guidelines for authentication and sdk libraries this goal is to follow these guidelines and adhere to any requirements. Ecspecially security requirements. With that said it is often difficult to find documentation on what those stated guidelines are. If you have knowledge on this then please reach out. 

The crate is mainly divided up into a few categories which are also crates:
- graph-http: Implementation of and execution of requests and http related extensions or abstractions such as paging.
- graph-oauth: OAuth implementation. This should always follow the OAuth 2.0 reference and the Microsoft guidelines where possible. Security issues should be reported using the private vulnerability reporting.
- src (main crate): Houses all api client methods generated and the client itself.
- Codegen - Parsing of OpenApi configs and the macro writing of api clients
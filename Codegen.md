WORK IN PROGRESS

If you just want to play around and try something fast go straight to [Run The Code Generation](#run-the-code-generation) and try running that. Any client that is already generated should generate about the same thing posibly minus or plus a few methods depending on how Microsoft updated the OpenApi configs. There also might be some rearranging of the methods in their order but that really doesnt matter. 

This is going to change the actual code in the repositiory so don't try to open this file programmatically or get a lock on it. That would be kinda dumb to do. I won't admit to doing that before but I can say its happened with codegen in this repo and I wrote the codegen so take that how you want. 

**Codegen:**

This wiki describes how to generate APIs for the graph-rs-sdk client using the OpenApi
configs from the Microsoft Graph ms-metadata repository.

First, create a file called test.rs in the examples directory.

    mkdir examples/test.rs

The examples/test.rs file is already in the .gitignore so you can run codegen
from this file.

For a walkthrough we will generate the Teams API from scratch.

The first thing we want to do is look at the paths for the teams api. You can
use methods on the codegen OpenApi object to find any paths containing `teams`. 
We want to search for `teams` because the teams API starts every URL path
with `teams` such as `/teams/$count`.

The OpenApi object has convenience debug methods and generating clients such as
`debug_path_contains` and `debug_path_contains_all`.

`/examples/test.rs`:
```rust
use graph_codegen::openapi::OpenApi;

fn main() {
    let open_api = OpenApi::default();

    open_api.debug_path_contains("teams");
}
```

When we print the `teams` APIs you can see we roped in anything that has
the word `teams`. There is many paths printed but we can break it down
into categories. First we get paths that start with `/teams` and of those
we can break those down by looking at what is called in codegen as a 
**first second level resource**. Think of a resource as the names of the
individual APIs themselves such as users, me, groups, sites, teams, etc. 

## First and Second Level Resources

A first level resource is one only those resources who have their name/path such as `/teams`
at the very start of the path or is first in the path. These resources
are referred to in codegen as `first level resources` and that is how they
will be referenced from here on out.

A second level resource is:

- Any part of the path that comes immediately after the first level resource in the path AND
  - is not an id specific part of the path such as `teams-id` in the path `/teams/{team-id}`
  - is typically covering 5 or more request paths. You won't want to waste time generating methods
  for a second level resource if all it has is two methods generated. Those methods can just go in the
  top level resource which in this case is teams. Meaning the methods should just be generated as part
  of the teams api client. 

Here is some examples:

The schedules paths of teams has many paths and requests but here are just a few:

```yaml
"/teams/{team-id}/schedule/swapShiftsChangeRequests"
"/teams/{team-id}/schedule/swapShiftsChangeRequests/$count"
"/teams/{team-id}/schedule/swapShiftsChangeRequests/{swapShiftsChangeRequest-id}"
"/teams/{team-id}/schedule/timeOffReasons"
```
As well as the primaryChannel paths that we find when printing out paths containing teams:

```yaml
"/teams/{team-id}/primaryChannel/sharedWithTeams/{sharedWithChannelTeamInfo-id}"
"/teams/{team-id}/primaryChannel/sharedWithTeams/{sharedWithChannelTeamInfo-id}/allowedMembers"
"/teams/{team-id}/primaryChannel/sharedWithTeams/{sharedWithChannelTeamInfo-id}/allowedMembers/$count"
"/teams/{team-id}/primaryChannel/sharedWithTeams/{sharedWithChannelTeamInfo-id}/allowedMembers/{conversationMember-id}"
"/teams/{team-id}/primaryChannel/tabs"
"/teams/{team-id}/primaryChannel/tabs/$count"
"/teams/{team-id}/primaryChannel/tabs/{teamsTab-id}"
```

This tells us that both `schedule` and `primaryChannel` will be second level resources. 

So what does this mean exactly? In codegen we will want to separate these second level resources
into their own api client impl and store them in the team's directory. Why don't we just store all methods in one single api client? For a detailed explanation on that see [Why seperate clients by path](https://github.com/sreeise/graph-rs/wiki/why-seperate-api-clients-by-path)


***

## Built In Methods For Finding Second Level Resources

The OpenApi object has a method that can return the second level resources of a given path as well and it is 
generally pretty accurate but its still necessary to make sure that the second level resources are ones
that actually need to be generated and also that there are not more second level resources that are missing:

```rust

use graph_codegen::openapi::OpenApi;

fn main() {
    let open_api = OpenApi::default();

    // Returns BTreeSet<String>
    let resources = open_api.first_second_level_resources("teams");
    println!("{:#?}", resources);
}

```

This prints out:

```json

{
    "channels",
    "installedApps",
    "primaryChannel",
    "schedule",
    "tags",
}
```

The only one not currently implemented as a separate client is `installedApps`. Those methods are part of the `TeamsIdApiClient`.
`installedApps` could easily be implemented as a seperate client as well. I chose not to change `installedApps` because those
methods were not in conflict with other methods, such as same method names, and there wasn't a large number of requests but the number
is around 9.

***

## Resource Identity Enum (graph-core)

So for teams we want to find out what second level resources we should use as their own api clients
under the teams directory and also tell the codegen to ignore those paths when generating the teams
API client.

For this example lets assume `schedule` and `primaryChannel` are the only two second level resources
we found.

First we need to add a `ResourceIdentity` for these clients. The ResourceIdentity enum is used to get the
path of a client. The name of the enum variant must be exactly matching the path or you must add a 
line in the ToString method of `ResourceIdentity` that returns the exact path. For instance, `ResourceIdentity::Teams`
will convert to `teams` on its own because `Teams` is the exact path. But things like access review definitions
which is a large API on its own and also a third/fourth level resource is named in a way to show that the `Definitions`
api client is a child of `AccessReviews` for convenience and therefore has the following line in the `ToString` method:

```rust
ResourceIdentity::AccessReviewsDefinitions => "definitions".to_string()
```

Once the layers start adding up you can generally just do what makes sense or ask in the discussion/issue on GitHub
about it. There really is not a hard or fast rule here.

So we now have three new variants for `ResourceIdentity`:

```rust
ResourceIdentity::Teams,
ResourceIdentity::PrimaryChannel,
ResourceIdentity::Schedule
```

Make sure you place the variants in alphabetical order. The `remain` crate is used to enforce this rule in order to make
things cleaner with such a large enum. Just go down the variants in alphabetical order and find the spot for it,
and pay less attention to what `remain` says about where to put it until you are close to alphabetical order
because its recommendations may end up telling you to move it 50 places and compile each time to check before
you get to the actual place its suppose to be.


***

## Second Level Resource Write Configuration

In order to generate these there separate clients: `teams`, `schedule`, and `primaryChannel` we need to have
a `WriteConfiguration` object. For simplicity the `WriteConfiguration` has builder methods for first level
resources (also called top level resources), and second level resources.

Lets use the builder for [primaryChannel](https://github.com/sreeise/graph-rs/blob/59269f3a5864015bbdf37b337bf16835b1d7d8cc/graph-codegen/src/settings/resource_settings.rs#L1896-L1901):

```rust
// In a match here so resource_identity is ResourceIdentity::PrimaryChannel
ResourceIdentity::PrimaryChannel => WriteConfiguration::second_level_builder(ResourceIdentity::Teams, resource_identity)
        .trim_path_start("/teams/{team-id}".to_string())
        .filter_path(vec!["sharedWithTeams", "messages", "members"])
        .build()
        .unwrap(),

```

- `.trim_path_start("/teams/{team-id}".to_string())` tells the OpenApi writer to trim paths starting with `/teams/{team-id}`
  - `primaryChannel` is all paths that are `/teams/{team-id}/primaryChannel`.
- `.filter_path(vec!["sharedWithTeams", "messages", "members"])`: This is what the actual `primaryChannel` write configuration
has and I left it in here as an example. These are paths, third/fourth+ level resources, that come after `primaryChannel` that
  - are either too large to not be their own api client
  - are used by multiple different API clients and therefore its easier to implement them once and then link to them
  - are from outer space and for some reason have the exact same method names, like 5 and 6 + method names, as the current api client method names but with completely different paths. However, some api clients have the exact same API request such as I mentioned with $count.
- IMPORTANT: Last is the `.path(&str)` method that is abstracted in the `second_level_builder` call. This sets the path to look for using the `ResourceIdentity`. So after the trim `/teams/{team-id}` happens codegen will look for `primaryChannel` in the path.

Another thing that is abstracted is the filters. The `ResourceIdentity` enums here are used to filter down the OpenApi config
from the 100s of resources available to just the `Teams` resource and then to just the `PrimaryChannel` resource.

The [Schedule WriteConfiguration](https://github.com/sreeise/graph-rs/blob/59269f3a5864015bbdf37b337bf16835b1d7d8cc/graph-codegen/src/settings/resource_settings.rs#L1887-L1890)
is one line simpler because it didnt have any second or third level resources:

```rust
ResourceIdentity::Schedule => WriteConfiguration::second_level_builder(ResourceIdentity::Teams, resource_identity)
    .trim_path_start("/teams/{team-id}".to_string())
    .build()
    .unwrap(),
```
## First Level Resource Write Configuration

The [Teams configuration](https://github.com/sreeise/graph-rs/blob/59269f3a5864015bbdf37b337bf16835b1d7d8cc/graph-codegen/src/settings/resource_settings.rs#L1875-L1886):

```rust
ResourceIdentity::Teams =>
    WriteConfiguration::builder(resource_identity)
        .children(vec![
            get_write_configuration(ResourceIdentity::PrimaryChannel),
            get_write_configuration(ResourceIdentity::SharedWithTeams),
            get_write_configuration(ResourceIdentity::TeamsTags),
            get_write_configuration(ResourceIdentity::Schedule),
            get_write_configuration(ResourceIdentity::TeamsMembers),
        ]
        )
        .build()
        .unwrap(),
```

- Top level resources are special because they can be used to generate multiple other api clients when those api clients
are their children. You can see the `.children` method takes a list of `WriteConfiguration` 


## Run The Code Generation
```rust
use graph_codegen::macros::OpenApiParser;
use graph_codegen::openapi::OpenApi;
use graph_codegen::settings::get_write_configuration;
use graph_core::resource::ResourceIdentity;

fn main() {
    OpenApi::write(get_write_configuration(ResourceIdentity::Teams));
}
```

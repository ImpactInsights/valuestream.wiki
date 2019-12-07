# Traces
In order to get the full value from ValueStream metrics need to be [connected in some way](https://opentracing.io/specification/#the-opentracing-data-model).  "Trace Propagation" is ValueStreams term for connencting these.  The supported relationships are visualized as:

<p align="center">
  <img width="300px" src="docs/static/span_relationships.png">
</p>

The following table shows the currently supported actions, which service they originate from, and how they are identified within traces. The chart below shows each action and how it's referenced by child actions.  The first is a github issue.  It can be referenced by a Pull Request or a build using the `TRACE_ID` of the form `vstrace-github-{{ REPO_NAME }}-{{ ISSUE_NUMBER }}`.  

| Integration Name | Type |  Referenced By | TRACE_ID | Internal Prefix |
|:-----:|--------|--------| ----------| ----|
|   Github    | Issue     | ISSUE_NUMBER | `vstrace-github-{{ REPO_NAME }}-{{ ISSUE_NUMBER }}` | `Traces.ISSUE-vstrace-github-{{ REPO_NAME }}-{{ ISSUE_NUMBER }}` |
|   Github    | Pull Request      | BRANCH |  `git checkout -b  {{ BRANCH }}` | `Spans.{{ PULL_REQUEST_ID }}` |
|   Jenkins    | Pull Request      | N/A | N/A  | `Spans.{{ PULL_REQUEST_ID }}` |


The next chart shows how children nodes are able to reference their parent nodes.  The children node relationships are (PullRequest -> Issue), (Build -> PullRequest), and (Deploy -> Issue).  Listed below shows each pair is able to reference the other in order to form full traces:

## Referencing Nodes

### PullRequest -> Issue
This can be used to track all code associated with a given ticket/issue.

Produces:

<p align="center">
  <img width="700" src="https://user-images.githubusercontent.com/321963/61335859-02f9ca80-a7fd-11e9-9b58-bed7266a2f14.png">
</p>

The pull request branch needs to include the Issue `TRACE_ID` somewhere:

```
$ git checkout -b feature/vstrace-github-{{ REPO_NAME }}-{{ ISSUE_NUMBER }}/my-issue
```
<p align="center">
  <img width="700" alt="Screen Shot 2019-07-11 at 4 50 36 PM" src="https://user-images.githubusercontent.com/321963/61084593-4b2f7c00-a3fc-11e9-8570-a5e9e2ee6ef2.png">
</p>

To reference the issue above from a pull request the branch name must include:

```
vstrace-github-valuestream-27
```

## Build -> PullRequest
This relationship helps to capture all CI builds associated with a given pull request. The 

<p align="center">
  <img width="700px" src="docs/static/lightstep_pr_build_1.png">
</p>


## Deploy -> Issue

This tracks deploys related to a specific issue.

<p align="center">
  <img width="700px" src="https://user-images.githubusercontent.com/53025024/61565413-f7014900-aa46-11e9-99d6-d42907c8fd54.png">
</p>
This relationship is established through jenkins build parameters.  The `TRACE_ID`of the issue needs to be present in the jenkins build params:

<img width="700" alt="Screen Shot 2019-07-11 at 7 09 39 PM" src="https://user-images.githubusercontent.com/321963/61091311-b0d93380-a40f-11e9-82b8-bc1123165d71.png">


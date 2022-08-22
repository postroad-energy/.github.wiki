# Public Access

All repositories in TESS shall be public, with the exception of repositories which contain private data. 

## Authorized Roles and Team Names


| Team Name   | Role     | Authorized activities
| ----------- | -------- | ---------------------
| members     | Read     | Non-code contributors who need to view and discuss TESS
| managers    | Triage   | Contributors who need to manage issues and pull requests without write access
| coders      | Write    | Contributors who actively push to projects
| maintainers | Maintain | Contributors who manage repositories without access to sensitive of destructive actions
| owners      | Owners   | Managers with full access including security operations

## Team membership

All repository access shall be assigned using teams. No individual access rights may be assigned.

# Private Data

Private data repositories shall use the following text header in `README.md`:
~~~
# **PRIVATE DATA WARNING**

This repository contains *private data* owned by <ORGANIZATION>. Read access is restricted to authorized 
users who are members of the `<REPOSITORY>-reader` team.  By joining this team you are agreeing to the terms
and conditions of the [<AGREEMENT>](URL).  Please contact <NAME> (<EMAIL>) for more information.

---
~~~

## Private data teams

Each private repository shall manage its own access teams independently of the public access teams. No public access teams shall be granted access to private repositories.

| Team name | Role | Authorized activities
| --------- | ---- | ---------------------
| REPOSITORY-reader | Read | Read access to data in repository
| REPOSITORY-editor | Maintain | Maintainer access to data in repository
| REPOSITORY-owner | Owner | Owner access to repository
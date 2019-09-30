# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `SideBar`
    * `SearchBar`
    * (main component goes here)
    * `ProfileSetting`
    * `WorkspaceSetting`


The following routes, defined in `App`, will render components between `SideBar` and `WorkspaceSetting`.

* `/`
  * `Splash`
* `/login`
  * `/SessionFrom`
* `/signup`
  * `/SessionFrom
* `/workspaces/new`
  * `WorkspaceForm`
* `/workspaces/:workspace_id`
  * `WorkspaceIndex`
    * `WorkspaceIndexItem`
* `/workspaces/:workspace_id/edit`
  * `WorkspaceForm`
* `/workspaces/:workspace_id/projects/new`
  * `ProjectForm`
* `/workspaces/:workspace_id/projects/:project_id`
  * `ProjectShow`
    * `SectionIndex`
      * `SectionIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/workspaces/:workspace_id/projects/:project_id/edit`
  * `ProjectForm`
* `/workspaces/:workspace_id/projects/:project_id/tasks/:tasks_id`
  * `TaskShow`
* `/workspaces/:workspace_id/projects/:project_id/tasks/:tasks_id/edit`
  * `TaskForm`
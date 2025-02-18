# Backend

## Models and migrations

* ProjectInvitation.php and ProjectRequest.php
* 2025_02_13_090911_create_project_invitations_table.php and 2025_02_15_140845_create_project_requests_table.php

## Notifications

ProjectInvitationNotification.php and ProjectJoinRequestNotification.php

Inviting a user or requesting to join a project sends the notifications to the relevant user's email, stores it in the database, as well as 'broadcasts' (web sockets) is pushed to the user so it immediately displays it in their webpage.

## Roles and Permissions (ProjectPolicy.php)

* Users can invite other users if their role has the permission to do so (MEMBER_INVITE) - Creators and Admins. 
* Users can request to join projects if they have onboarded, if they are not already part of the project, and if they have not already requested to join that project previously. 

# Frontend

* Uses custom dialog-stack (separate from kibo-ui/dialog-stack) to display Invite steps

## Invite steps :-

1. Search for users (and click on them)
2. Select role for user
3. Confirm invite

It then sends an axios request (because of JSON response) to the controller, which returns success bool value, and displays a toast.

## Request steps :-

1. Press ProjectRequestDialog button
2. Confirm the request

This uses a inertia form helper request as it refreshes the page after making the request.

## Notes :-

1. The controller function does not directly tell the Project/Show page whether it should display the invite member button or the edit button or the request button. Rather, this is handled in the HandleInertiaRequests.php middleware, which sends the project permissions to each user, which means that it automatically detects if users allowed to invite or request due to ProjectPolicy.php

## Code Snippets :-

ProjectPolicy.php -

```php
    public function invite(User $user, Project $project): Response
    {
        return $user->hasPermission($project, ProjectPermission::MEMBER_INVITE)
            ? Response::allow()
            : Response::deny('You do not have permission to invite users to this project.');
    }
```

```php
    public function edit(User $user, Project $project): Response
    {
        return $user->hasPermission($project, ProjectPermission::PROJECT_EDIT)
            ? Response::allow()
            : Response::deny('You do not have permission to edit this project.');
    }
```

```php
    public function request(User $user, Project $project): Response
    {
        if ($user->onboarded === false) {
            return Response::deny('You must complete your onboarding to request to join a project.');
        }

        if ($user->projects()->where('project_id', $project->id)->exists()) {
            return Response::deny('You are already a member of this project.');
        }

        if ($user->projectRequests()->where('project_id', $project->id)->exists()) {
            return Response::deny('You have already requested to join this project.');
        }

        return Response::allow();
    }
```
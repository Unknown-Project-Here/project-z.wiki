# Roles & Permissions System

## Usage

1. Ensure existence of permission in App\Enums\ProjectPermission and that it is mapped to the role (App\Enums\ProjectRole).
2. Create the relevant policy and [ensure it is registered](https://laravel.com/docs/11.x/authorization#creating-policies)
2. Use [User-model based authorization of actions](https://laravel.com/docs/11.x/authorization#via-the-user-model)

## Core Components

### 1. Permission Declaration (ProjectPermission.php)
```php
enum ProjectPermission: string {
    case PROJECT_RENAME = 'project.rename';
    case PROJECT_DELETE = 'project.delete';
    // ... other permissions ...
}
```
- Permissions are defined as PHP Backed Enums with string values
- Grouped logically (Project Management, Member Management, Task Management)
- Each permission has a descriptive name and dot-notation value

### 2. Role & Permission Mapping (ProjectRole.php)
```php
enum ProjectRole: string {
    case CREATOR = 'creator';
    case ADMIN = 'admin';
    case CONTRIBUTOR = 'contributor';

    public function hasPermission(ProjectPermission $permission): bool {
        return match ($this) {
            self::CREATOR => true,  // Creator has all permissions
            self::ADMIN => in_array($permission, [
                ProjectPermission::PROJECT_EDIT_DETAILS,
                // ... specific admin permissions ...
            ]),
            self::CONTRIBUTOR => in_array($permission, [
                // ... limited contributor permissions ...
            ]),
        };
    }
}
```
- Defines three role levels: CREATOR, ADMIN, CONTRIBUTOR
- Maps each role to its allowed permissions using the `hasPermission()` method
- Uses PHP 8's `match` expression for clean permission mapping

### 3. Authorization Logic

#### Controller Layer (ProjectController.php)

```php
if ($request->user()->cannot('rename', $project)) {
            abort(403, 'You do not have permission to rename this project.');
}
```

#### Policy Layer (ProjectPolicy.php)
```php
public function rename(User $user, Project $project): Response {
    return $user->hasPermission($project, ProjectPermission::PROJECT_RENAME)
        ? Response::allow()
        : Response::deny('You do not have permission to rename this project.');
}
```
- Centralizes authorization logic in policy classes
- Uses models to check permissions
- Returns explicit allow/deny responses with messages

## Model Relationships and Checks

### User Model (User.php)
```php
public function hasPermission(Project $project, ProjectPermission $permission): bool {
    $projectUser = $this->projects()
        ->wherePivot('project_id', $project->id)
        ->first();
    
    return $projectUser?->pivot->hasPermission($permission) ?? false;
}
```

### Project User Pivot (ProjectUser.php)
```php
class ProjectUser extends Pivot {
    protected $casts = [
        'role' => ProjectRole::class,
    ];

    public function hasPermission(ProjectPermission $permission): bool {
        return $this->role->hasPermission($permission);
    }
}
```

- Checks if user has specific permission for a project
- Uses pivot relationship to access role information

## Flow of Authorization
1. Route receives request
2. Controller starts permission check using request->user()->can/cannot
3. Permission check flows through:
   - User → Project relationship
   - `ProjectUser` pivot with role
   - Role's permission mapping
4. Request is allowed or denied based on the result
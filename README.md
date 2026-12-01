# Laravel Approval Workflow

Configurable, multi-step approval workflows for **Laravel 12**. You can attach an approval process to any Eloquent model (leave requests, expenses, purchase orders, content) and track every decision in an audit trail.

> **Status:** Early development. The API design and roadmap are defined, and the package is being built in the open. See [ROADMAP.md](ROADMAP.md).

## Why this exists

Almost every internal business system (HR, CRM, finance, procurement) needs approvals. Most teams rebuild the same logic each time: who approves, in what order, what happens on rejection, and who stands in when the approver is away.

This package handles that in a reusable, well-tested way, so your application code only describes *what* needs approving.

## Planned API

```php
use Uxmanhussain\ApprovalWorkflow\Concerns\RequiresApproval;

class LeaveRequest extends Model
{
    use RequiresApproval;
}
```

```php
// Define a workflow (config or database)
Workflow::define('leave-request')
    ->step('line-manager', approver: fn ($request) => $request->employee->manager)
    ->step('hr', role: 'hr-admin')
    ->when(fn ($request) => $request->days > 10, fn ($w) => $w->step('director', role: 'director'));

// Start and act on it
$leave->submitForApproval();
$leave->approve(by: $manager, comment: 'Approved, enjoy the break');
$leave->reject(by: $hr, reason: 'Overlaps with project deadline');

$leave->approvalStatus();   // pending | approved | rejected
$leave->currentStep();      // 'hr'
$leave->approvalHistory();  // full audit trail
```

## Planned features

- **Trait-based**: add approvals to any model with one trait
- **Sequential and conditional steps**: add or skip steps based on model data
- **Approvers by user, role or closure**, compatible with `spatie/laravel-permission`
- **Delegation**: approvers can hand over to a stand-in for a date range
- **Audit trail**: every action recorded with actor, timestamp and comment
- **Events**: `ApprovalRequested`, `StepApproved`, `ApprovalCompleted`, `ApprovalRejected`
- **Notifications**: mail and database channels out of the box
- **Fully tested** with Pest, and CI across supported PHP and Laravel versions

## Requirements

- PHP 8.2+
- Laravel 12

## Installation

Installation via Composer will be available with the first release.

## Contributing

Issues, ideas and use cases are welcome. Contribution guidelines will be added once the core API is stable.

## Licence

[MIT](LICENSE) © Mohammed Hussain Uzman Ali

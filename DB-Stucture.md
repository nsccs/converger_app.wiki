# Proposed:

## User table
### Relationships:
-belongs to: role

### Attributes:
-name
-phone number
-email

## Interview Table
### Relationships:
-has many users
-belongs_to active_shift
-belongs_to facilitator
-belongs_to interviewee
-belongs_to interviewer

### Attributes:
-start: datetime
-end: datetime

## ActiveShift table
### Relationships:
Belongs to facilitatorShift
Belongs to interviewerShift

### Attributes:
-start: datetime
-end: datetime

## Interviewee table
### Relationships:
-belongs to user
- has many interviews

### Attributes:
-Resume: string? Link to pdf?
-LinkedIn url:

## Facilitator table
### Relationships:
-belongs_to user
-has_many facilitator_shifts

## FacilitatorShift table
### Relationships:
-Belongs to facilitator
-Has many active_shifts
	
### Attributes:
-start: datetime
-End: datetime

## Interviewer table
### Relationships:
-belongs_to user
-has_many interviewer_shifts

### Attributes:
Start: datetime
End: datetime 	back_to_back: bool, default false
Max_per_day: num

## InterviewerShift table
### Relationships:
Belongs to interviewer
has many active_shifts

### Attributes:
Start: datetime
End: datetime
	
## Role table
### Relationships:
-has many users
-has many permission_roles

### Attributes:
-name

### Seeded:
1.) facilitator
2.) interviewer
3.) interviewee

## Permission table
### Relationships:
has many permission_roles

### Attributes: 
-name

## PermissionRole table
### Relationships:
belongs to: permission
belongs to: role

### Attributes:
-name: string

### Seeds:
need to seed once the the permissions feature is implemented
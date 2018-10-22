```JS

{
    entities {
        Users: {
            3: {
                id: 3,
                name: 'Steve',
                email: 'steve@steve.com'
            }
        }
        Projects: {
            1: {
                id: 3,
                title: 'JS Project',
                description: 'aA project using Javascript',
                managerId: 4,
                idealProjectLength: 7,
                TaskIds: [3,7,12,66]
            }
        }
        Tasks: {
            66: {
                id: 66,
                title: 'rails new',
                completed: false,
                teamMemberId: 3,
                projectId: 3
            }
        }
    }
    Session: {
        user_id: 3
    }
    Errors {
        Session: [],
        Project: [],
        Task: []
    }
}

```
  
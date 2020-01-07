{
    entities:{
        notes:{
            1:{
                id: 1,
                notebookId: 1,
                title: 'React1',
                body: 'study redux cycle',
                tags: [1]
            },
              2:{
                id: 2,
                notebookId: 1,
                title: 'assessment3',
                body: 'Finish SQLZOO',
                tags: [1,2]
            },
              3:{
                id: 3,
                notebook_id: 2
                title: 'buy groceries',
                body: 'milk, eggs, cheese, bread'
                tags: [1]
            }
             4:{
                id: 4,
                notebook_id: 2
                title: 'prepare dinner',
                body: 'find recipe',
                tags: -
            }
            

        },
        notebooks:{
            1:{
                id: 1,
                title: 'assessment prep',
                author_id: 1
            },
            2:{
                id:2,
                title: 'chores',
                author_id: 1

            }
            
        },
        tags:{
            1:{
                title: 'important'
                noteIds: [1,2,3]
            },
            2:{
                title: 'before monday'
                noteIds: [2]
            }

        },
        users:{
            1{
                username: 'Jon',
                email: 'jon@gmail.com'
                notebookIds: [1,2]
            }
        }

    },
    ui:{
        loading: true/false
    }
    errors:{
        login: ['incorrect username or password'],
        notebookItem: ['title must have atleast one character', 'title already taken']
    },
    session:{ currentUserId: 1}

}````
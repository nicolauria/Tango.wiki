# Backend Routes
router = express.Router();

router.route('x')


## Project
* `api/project`
    * `/create` -create a Project
    * `/update` -update a Project
    * `/delete` -delete a Project
    * `/index` -show all of Users project
    * `show` -Show one project

## Task
* `api/task` 
    * `/create` -create a task
    * `/update` -change a task
    * `/delete` -delete a task
    * `/index` -show all tasks 
    * `/show` -show a task

## User
* `api/users`
    * `/register` -sign up route
    * `/login` -log in route
    * `/current` -currentUser 
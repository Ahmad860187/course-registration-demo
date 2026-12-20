# AUB Registrar: client-server course registration over TCP

A multi-threaded TCP server and two terminal clients (admin and student) for registering in AUB ECE courses.
Requests and responses are JSON messages over sockets, and the server keeps courses and students in SQLite.
Built for EECE 350 (Computer Networks) at AUB, spring 2025, by a team of two.

## How it works

```mermaid
flowchart LR
    A[clientAdmin.py] -- JSON over TCP --> S[Server.py<br>one thread per client]
    B[clientStudent.py] -- JSON over TCP --> S
    S --> D[(database.py<br>SQLite: aub_registrar.db)]
```

- `Server.py` accepts connections and starts a thread per client. Each request has a `command` field
  (`login`, `list_courses`, `get_registered_courses`, `register_course`, `withdraw_course`, `create_course`,
  `update_course`, `add_student`) that `process_request` dispatches, returning a JSON response with a
  `status` and either data or an error message.
- `database.py` (`AUBRegistrarDatabase`) creates the `courses`, `students` and `admin` tables and enforces
  the registration rules: the course must exist and have seats left, a student can hold at most 5 courses,
  and a course whose schedule string matches one already taken is rejected as a conflict (which also blocks
  registering twice for the same course).
- `clientAdmin.py` lists courses with capacity, remaining seats, schedule and enrolled students, creates
  courses, raises capacity and adds student accounts.
- `clientStudent.py` logs in, shows the student's courses, lists available courses, and registers or
  withdraws.

## Running it

Python 3 standard library only.

```bash
python Server.py 5000
python clientAdmin.py localhost 5000      # in a second terminal
python clientStudent.py localhost 5000    # in a third terminal
```

The database is created on first start with a default `admin` account; its password is set in
`database.py`. Create students from the admin client before logging in as one.

## Limitations

- Passwords are stored and compared in plain text, and the default admin password is hard-coded.
- The server does not keep a session: login is checked by the clients, so a hand-written client could send
  admin commands without logging in.
- The schedule check compares schedule strings exactly, so overlapping but differently written time slots
  are not caught.
- Each response is read with a single `recv(4096)`, so very large course lists could be cut off.

## Team

Forked from [MohamadNasrallah/course-registration-demo](https://github.com/MohamadNasrallah/course-registration-demo).

- Ahmad860187 (me): the server, database layer and both clients, per the commit history.
- MohamadNasrallah: project setup, the project brief and report, and the original README.

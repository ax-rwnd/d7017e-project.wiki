* The tester will run arbitrary unit tests.
* Each tester node will run docker containers for each language.
* Testing requests are served to docker through a REST api and run using Ansible.

Request to test code (JSON), version 0
```
{
    'lang':'python3',
    'code':'print("hello world")',
    'tests': [
        {'stdin':'', 'stdout':'hello world\n', 'id': 0},
        {'stdin':'hi', 'args': [], 'stdout':'hello world\n', 'id': 1}
    ],
    'optional_tests': [...]
}
```
Gives a response
```
{
    'results': [
        {'id':0, 'time': 45, 'ok': true},
        ...
    ]
}
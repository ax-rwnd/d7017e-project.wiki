# Tester Design
* The tester will run arbitrary unit tests.
* Each tester node will run docker containers for each language.
* Testing requests are served to docker through a REST api and run using Ansible.
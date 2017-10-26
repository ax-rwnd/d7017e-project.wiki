In hindsight, we would have designed Tester differently. The manager would take on more responsibilities so that there's no need to run Node in the containers. Then managing the containers would be easier (no need to wait poll until the container responds to ping). Node is also slow to start, so it would be better to use dockerode and run e.g. `$ python code_file` directly in the container. 

We would like to improve the (language-specific) unit test support. We stopped working on it because of time constraints.

When the manager crashes, we can end up with dangling containers. Containers should kill themselves if they don't receive heartbeats for a while. They should also die after serving one request.
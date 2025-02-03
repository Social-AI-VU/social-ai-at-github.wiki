The SIC framework is now split into two repos, essentially a backend and frontend

The first, [social-interaction-cloud](https://github.com/Social-AI-VU/social-interaction-cloud), is where the core of the framework is located. It serves as a Python package that is hosted on [PyPi](https://pypi.org/project/social-interaction-cloud/). The hosted package is updated once a new tag is pushed and it is manually approved (currently, Karen is the one who does this).

The second, [sic-applications](https://github.com/Social-AI-VU/sic_applications), holds all the demo files and examples for how to use the SIC package. It also includes a ‘conf’ folder where the Redis configuration is, as well as folders to place Dialogflow and OpenAI keys.

## Usage

### Install
If you're someone who just wants to use SIC and not change the framework, you install the package by running:
`pip install social-interaction-cloud`

### Running Services
Now, there are shortcuts to run services that are built-in the python package. So to start the face-detection service, you run: `run-face-detection`.

Some services have dependencies that are not natively installed with the SIC package, since they are not necessary unless the service is being used. To install extra dependencies associated with a service, run `pip install social-interaction-cloud[SERVICE_NAME]`

Some services require additional files (such as model files) that are not hosted in the repo. You must download the files and pass their paths in when you run the service. It is currently up to you where to place these.

All of the shortcuts, dependency install commands, and additional files are outlined here [here](https://socialrobotics.atlassian.net/wiki/spaces/CBSR/pages/2178973697/Available+services).

### Altogether

1. Make sure SIC is installed in the current environment
2. Start redis: `redis-server conf/redis/redis.conf`
3. Start service (if applicable)
4. Run SIC application

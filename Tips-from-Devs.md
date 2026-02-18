### Bypass Robot Install/Init Process
You can bypass the installation check/install process by setting the 'bypass_install' argument equal to True when instantiating a device. This will make the startup process much faster:

`
mini = Alphamini(ip="10.0.0.xxx", mini_id="00xxx", mini_password="alphago", bypass_install=True, redis_ip="10.0.0.yyy")
`

When you do this you need to be sure that SIC is already installed and functional on the robot, because the code will assume so.


### Rollback to a specific SIC version
You can specify what SIC version you want to use by passing in the argument 'sic_version' when you initialize the device. You should also make sure it is the same version you have installed locally. Example:

`
mini = Alphamini(ip="10.0.0.xxx", mini_id="00xxx", mini_password="alphago", sic_version="2.0.24", redis_ip="10.0.0.yyy")
`

### Testing your framework changes on a robot
Please see [this page](https://github.com/Social-AI-VU/social-ai-at-github/wiki/How-to-Implement-Changes-in-SIC#how-to-test-development-code-on-robots) for a more detailed tutorial.
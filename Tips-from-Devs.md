### Bypass Robot Install/Init Process
You can bypass the installation check/install process by setting the 'bypass_install' argument equal to True when instantiating a device. This will make the startup process much faster:

`
mini = Alphamini(ip="10.0.0.xxx", mini_id="00xxx", mini_password="alphago", bypass_install=True, redis_ip="10.0.0.yyy")
`

When you do this you need to be sure that SIC is already installed and functional on the robot, because the code will assume so.
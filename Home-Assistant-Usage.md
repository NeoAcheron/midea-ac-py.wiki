# Home Assistant Usage
For now the installation is done manually in your configuration directory. This guide expects a basic understanding of Home Assistant and its configuration. 
You'll need to follow these steps in order to use this platform (All paths are relative to Home Assistant's configuration directory):

* Copy the entire `midea` directory from the repository to `./deps/`
* Create a directory `./custom_components/climate` if it doesn't exist
* Copy `midea.py` from the repository into `./custom_components/climate`
* Add the following configuration to your Home Assistant's `configuration.yaml` changing the username field:
```yaml
climate:
  - platform: midea
    app_key: 3742e9e5842d4ad59c2db887e12449f9
    username: 'foo@bar.com'
    password: !secret midea_password
```
* Add the following to your Home Assistant's `secrets.yaml` changing the placeholder with your actual password:
```yaml
midea_password: PLACEHOLDER
```
* Restart Home Assistant and enjoy!
## Setup post install hook

Add a hook to your .ddev/config.yaml

```yaml
hooks:                                                                                                                  
  post-start:                                                                                                           
  - exec: bash .ddev/install_magerun.sh    
```

Add **.ddev/install_magerun.sh** file with this content:


```bash
#!/bin/bash

if [ ! -f "/usr/local/bin/n98-magerun2.phar" ]; then
    curl -sS -o n98-magerun2.phar https://files.magerun.net/n98-magerun2.phar
    curl -sS -o n98-magerun2.phar.sha256 https://files.magerun.net/sha256.php?file=n98-magerun2.phar
    shasum -a 256 -c n98-magerun2.phar.sha256
    rm n98-magerun2.phar.sha256
    chmod +x n98-magerun2.phar
    sudo cp -f n98-magerun2.phar /usr/local/bin/n98-magerun2.phar
    rm n98-magerun2.phar

    # remove pre-installed version
    sudo rm /usr/local/bin/magerun2

    sudo ln -s /usr/local/bin/n98-magerun2.phar /usr/local/bin/n98-magerun2
    sudo ln -s /usr/local/bin/n98-magerun2.phar /usr/local/bin/mr2
    sudo ln -s /usr/local/bin/n98-magerun2.phar /usr/local/bin/magerun2    
fi
```

Run `ddev start`.

## Usage

```
ddev exec mr2
```

## Own ddev command (optional)

Add a file **.ddev/commands/web/mr2** with this content:

```bash
#!/bin/bash

## Description: Run n98-magerun2
## Usage: mr2 <command> [options] [args]
## Example: "mr2 cache:flush"
## ProjectTypes: magento2

n98-magerun2.phar --root-dir=/var/www/html $@
```

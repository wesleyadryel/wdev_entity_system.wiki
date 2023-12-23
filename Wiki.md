
## USE MENU
Command:
```/menu```
or change the [Config](https://github.com/wesleyadryel/wdev_entity_system/blob/fivem-v1/config/config.lua#L4)

# Exports
## Client Side:
```
-- =============================================================================
-- toggleMenu:
-- PARAMETERS:  state : BOOLEAN
-- exports[wdev_entity_system]:toggleMenu(state)
-- DESCRIPTION:  Enables/Disables Props System Menu
-- =============================================================================
```

## Server Side:
```
-- =============================================================================
-- toggleMenu:
-- PARAMETERS:  source: NUMBER, state : BOOLEAN
-- exports[wdev_entity_system]:toggleMenu(source, state)
-- DESCRIPTION:  Enables/Disables Props System Menu
-- =============================================================================
```

### Configuration
In the configuration file, you have the option to define an "ace" permission to open the menu or set it to false to disable it. You can customize it according to the permission system of your framework.
Feel free to explore and integrate these exports into your scripts to invoke the menu functionality from elsewhere in your project.
For any issues or suggestions, please refer to the Issues section of this repository.

# RELEASES
Check out the releases at [Releases](https://github.com/wesleyadryel/wdev_entity_system/releases). Download the FIVEM RESOURCE if you only need production files, or grab the source code for development files.

## DEV MODE
Go to the project dev folder
```cd web/dev```

Install dependencies
```yarn install``` or ```npm install```

Launch developer mode
```yarn dev``` or ```npm run dev```

Access developer mode in the browser
```http://localhost:5173```

Build the project with the command
```yarn build``` or ```npm run build```


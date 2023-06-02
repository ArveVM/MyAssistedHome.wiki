This file is about my configuration, the principles I have selected to use.
<br />

<br />

**Quick overview:**

- [Packages; Core structure](#packages-core-structure)
- [Functionality; Integrations/Add-ons etc.](#functionality-integrationsadd-ons-etc)
- [Solutions; Main](#solutions-main)
- [Solutions; Compartmentalized Solutions](#solutions-compartmentalized-solutions)
- [Configureation; Share](#configuration-share)
- ["Advanced YAML-guide"](#advanced-yaml-guide)
---
<br />
<br />


# Packages; Core structure
<br />

- I have moved ALL YAML-configuration into packages,, so it is easier to separate the two config-princpiles/types:
  - Functionality; the technical adding to HA's toolbox. So the setup/enabling HA to do stuff
    - more info under Functionality below
  - Solutions; virtual wrapper around an end-user focused solution. 
    - Collect Instructions, Dashboard/Cards and Config (inputNubers, sensors created, entities, automations etc) in one "wrapper" so that sharing is easier, and also easier future maintenance
    - more info under Functionality below
 - This will enable easy sharing of any Solutions, and easy copying parts of them (particular sensors etc) to your configuration.yaml (or packages/!include-structure) 
 - This means that the only thing configuration.yaml is actually doing, is loading all YAML-files in packages-folder. 
   - The packages-folder is where all YAML-configuration is structured in files which are named after the actual HA-integration that is configured, or solutions
 - PS: The way the !include is set up is not random!
   - It is set up so that any configuration put into any of the files in packages-folder is on same format as if it was written directly in configuration.yaml. 
   - So in principle, all code in all files in packages-folder can be cut and pasted into configuration.yaml 
     - Which makes copying from guides and friends that much easier)
     - Also I've created sub-folders for 'functionality' and 'solutions within packages-folder, but that is just to have my own logical structure. They are loaded at startup/refresh whereever they are located inside the packages-folder

### Why:
 - Read my config principles :) 
   - [My config principles](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/blablabla/config_principles.md)
 
### How:

#### Required Functionality:
   - [HA-intgration; Packages](https://www.home-assistant.io/docs/configuration/packages/)
   - Some way of editing yaml-files (my choice is vs-code, but FileManager addon and many others will do just fine)
     - [VS-code-addon](https://community.home-assistant.io/t/home-assistant-community-add-on-visual-studio-code/107863)  

 
#### My implementation:
   - [packages-folder](https://github.com/ArveVM/HomeAssistantConfig4/tree/master/avm_yaml/packages)
   - [configuration.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/configuration.yaml)
 ---
<br />
<br />

# Functionality; Integrations/Add-ons etc.
<br /> 

I'm defining Functionality as:
- the HA-core ('latest' with 'default config')   (or whatever functionality is included in my [current version](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/.HA_VERSION))
- added Integrations (both GUI and YAML-added)
- HACS-integrations
- HACS-frontend (cards)
- Add-ons inside HA
- Additional Docker containers (current replacement for Add-ons inside HA, but I guess most of them can run as Add-on)
<br /> 
For each Solution documented, there should be referenced which functionality is required, if the functionality is not defined within "default HA"
<br /> 

### How?

#### Required Functionality:
   - my basics: Packages
   - HA-superviced or some docker-host. I'm using :
     - HA-OS which enables add-ons inside HA
     - [unRaid](https://unraid.net/) (virtualization platform) which enables equivalent of add-on-functionality as Docker-containers outside HA

 
#### My implementation:
   - [Integrations-folder](https://github.com/ArveVM/HomeAssistantConfig4/tree/master/avm_yaml/packages/integrations)
   - List of noteworthy functionality is here: 
     - https://github.com/ArveVM/HomeAssistantConfig4/wiki/4-Functionality
     - PS: The ones which is self-explainde or thoroughly documented by bloggers&youtubers you'll have to figure out yourself :)
 ---
<br />


# Solutions: Main
<br />
 
 - Create 'Solutions' where things are of such a standard that it is valuable to share (or I need to share to get input for my improvements,, ).
 It is still work in progress, so I will only publish what is actually transformed into this new "principle".
 Current concept is moving towards a 'Solution' beeing: 
      - 1. ReadMe-file to present concept and show screenshots, with references 
      - 2. YAML-file with config  
      - 3. One or more yaml-files for dashboard/card/chips
<br />

### Why:
 - Read my config principles :) 
   - [My config principles](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/blablabla/config_principles.md) 
 <br /> 

### How:

#### Required Functionality:
   - my basics: Packages
 
#### My implementation:
   - [Solutions-folder](https://github.com/ArveVM/HomeAssistantConfig4/tree/master/avm_yaml/packages/solutions)
   - List of noteworthy solutions are here: 
     - https://github.com/ArveVM/HomeAssistantConfig4/edit/master/README.md#solutions
     - PS: The ones which is self-explainde or thoroughly documented by bloggers&youtubers you'll have to figure out yourself :)
 ---
<br /> 
<br /> 


# Solutions: Compartmentalized Solutions 
<br />
 
 - Create 'Sub-Solutions' where things are of such scale that it is most usefull to split a solution into several parts
   - Example Power-control:
     - One sub-solution for PwrCtrl_use, which have a solution-yaml configuring current total usage and summary into grouping of power-consumptions, and a card-file with visualization of that one
     - one sub-solution for PwrCtrl_limit, which estimates total hourly usage, has settings for max load pr hour and supporting settings/definitions to autmate the shutoff of power-consumers to stay below limit  (and ofcourse a card to support it)
   - Compartmentalized solutions are currently always created with a separate card, so that any config is easy to link back to actual sub-solution-yaml-config
     - preferred visual presentation is tabbed-card, in which one can have status on one tab, settings on one, and history on one (and add more when needed)   (and ofcouse a solution can add the tabbbed card of a sub-solution in it's tabbed card :) )
 ---
<br /> 
<br /> 

# Configuration: SHARE
<br />
 
 - Have deliberately gathered YAML-config in one folder,, so it is easy to share (and not share if private or not completed)
   - Some dockumentation in a blablabla-folder
   - YAML-files for view/dashboards in one folder
   - One folder with files added to configuration as 'pacakges' (integrations+solutions)

### How:

#### Required Functionality:

   - my basics: Packages
   - File-editor My choice is VS-code with the [Home Assistant Configuration Helper extension](https://marketplace.visualstudio.com/items?itemName=keesschollaart.vscode-home-assistant)
   - secrets.yaml
   - GitHub-repo to share to   (it's free, but you have to register an account)
 
#### My implementation:
   - [AVM_yaml-folder](https://github.com/ArveVM/HomeAssistantConfig4/tree/master/avm_yaml)
   - my own secrets.yaml - and config principle to store personally sensitive information there and refer to it, so that rest of config is sharable
   - create public GitHub repo
   - create .gitignore-file to remove private or sensitive stuff (also remove db and other install-like stuff - it is only config that is interresting for others
   - use VS-code to push your seleced config to GitHub and start spreading the word and get feedback 
     - and whenever you change code,, vs-code will suggest to update your gitHub-repo
   - Guidance:
     - BeardedTinker:    https://www.youtube.com/watch?v=RAvdsVg0u3E
     - HA documentaion:  https://community.home-assistant.io/t/sharing-your-configuration-on-github/195144
     - drZs:             https://www.youtube.com/watch?v=Pe40iHjulMM
     - PS: I'm only configuring/initializing from VS-code,, so there is no need for all the "terminal-stuff",,, VS-code will fix it all,, :)
---
<br />
<br /> 


# "Advanced" YAML-guide
<br />

- Not sure if this is valid as a guide, and if it is indeed "advanced",,   
- But I put it in here so I can reference the methods that I use (and keep as mental notes to my self as well :) )
- And I will preserve the right to call this "my documentation" - and all config is based upon theese "tricks" 
- so read them if you don't understant my config. I will call you out on "Read The F%¤#%&/ Mwmo" (RTFM) - if I've bothered to document some tricks here and you have not read them  ;) 
<br /> 

## "Advanced" YAML-guide: General YAML-guides & Node-anchors</summary>
<br />  
YAML-tutorials:

- Beguinner:	http://thomasloven.com/blog/2018/08/YAML-For-Nonprogrammers/
- Normal:	    https://spacelift.io/blog/yaml
- Advanced: 	https://yaml.org/spec/1.2.2/

- HA-templating: https://www.home-assistant.io/docs/configuration/templating/
- HA-dev-yaml-style-guide: https://developers.home-assistant.io/docs/documenting/yaml-style-guide


### Why?

- understand what is a dictionary and what is a list ;)
- node_anchors:
  - to avoid duplicate code on card-mod 
  - to declare entities as variables in solution-yaml-files (so it can be referrred to in several automations/climates/sensors
<br />

### How:

####   Required Functionality:

  - my basics: Packages

####   My implementation:
  - node_anchor to re-use code
--- 
<br />
<br />
 

## "Advanced" YAML-guide: Templating
<br />
 
What is templating:

  https://www.home-assistant.io/docs/configuration/templating/
  - dev-tools-template . to check validity
  - in VScode; mark template , then CTRL+SHIFT+p "Home Assistant: render template" and it will give you a window with the template outcome  ;)
    #thankserlend
  
  my star guides

  - erlend
  - rypeveien
  - thejeffreystones
  
### Why
  
- to combine expressions and logic in YAML. Used in Automations and Template-sensors everywhere in my config

### How:
Required Functionality:

- my basics: Packages

My implementation:

- all over

   --- 
  <br />
  <br />
 

## Markdown: tips
  - [avoid whitespace removed](https://stackoverflow.com/questions/40023013/tab-space-in-markdown) - Alt+2+5+5 works for me :) 
  - a  

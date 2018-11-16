# Scope
<p>An opensource notes-tool that gives user the freedom to create notebooks, chapters, notes, to edit and modify them.</p>
<p>User must be able to easily install the notes -tool on their own server and uses a php backend. Within the tool it must be possible to create new users or to delete or modify them.</p>
<p>Also it must be possible to export/share notes. It must be possible to get the notes out of the system.
When editing notes there must be something like version management, so you can go back to previous versions.</p>


## Architecture

### Client

<p>The client is written in typescript. The communication with the backend is done through a rest-api.</p>

### Server

<p>The backend is written in php. Php is used because most shared-hosting parties support php. Also it is easy to setup. The backend consists of a rest-api.</p>

### Database

<p>The used database is mysql.</p>


## Structure

### Client
<p>The client has the following structure and consists of Models, Modules, Components and Services. Every module can have its own specific components that are in a subdirectory called components.</p>

#### Modules
<p>A module is a specific part of the website that contains generic functionality. For example a Login module that contains the functionality to login users.</p>
<p>The base structure of a module is:</p>

* modulename-module.ts
* components

#### Components
This can be an item like a topmenu or a sidemenu, but can also be a generic button or something that can be reused. 

#### Services
A service always has en input and an output. It can be used for receiving data from a server through a post or a get request. It can also be used for storing or receiving date from the local storage.

#### Models
A model is a specific data object.

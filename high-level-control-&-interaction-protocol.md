A Node.JS server running ExpressJS is listening on port xxxx.

A user visits the application:

The user logs into the application using the credentials provided.

A local database is checked to determine to which projects the user has access: a list is presented.

The user selects and loads a project.

The project file is retrieved and uncompressed. The json file is then loaded into main memory, attached to the user id and session id.

The user can send commands to adjust the project. After every x commands, the project is exported and saved to the project file location (uncompressed).

All intermediate render operations are stored in the current working (project) directory.

When publishing the project, the project is rendered and the output is saved in the deploy directory specified in the project file.

When the user closes the project, the project is exported and written to the project.json file (uncompressed). The project is then removed from main memory. The project.json is compressed and written to the project.json.min file. The project.json file is removed afterwards and the project working directory is cleared.
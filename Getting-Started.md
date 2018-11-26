# Set up
1. **Download** a copy of this repo and move it into your desired workspace.
2. Navigate to the starter theme using the terminal and install the necessary packages by running ```npm install ```.
3. After packages have been installed run slate build ```slate build ```. Your theme will be compiled into a _dist_ folder.
4. Then run ```slate zip ```. This will create a zip file containing your theme.
5. Upload the **slate-starer.zip** file in the shop admin
6. Create a new private app with theme **template & assets** permissions.
7. Create a new config.yml file.
8. Copy & paste contents from *config-example.yml* into *config.yml*
9. Plugin private app credentials and the newly created theme's id.
10. In the terminal run ```slate watch``` to start your development environment.

# Using Git
It is highly recommended that all new themes are built with git. When you download a copy of the starter theme, you will have access to all pre-compiled assets in the _src_ folder on your local machine. However, only the contents of the _dist_ folder gets pushed up to the shop server. In order for other developers to have access and maintain a most up-to-date copy of that theme, you'll have to push a repository up to Github.

Following the theme set up:
1. In Github create a new repository with the following naming convention ```theme-my-shop```.
2. Follow the instructions to initialize and push your local copy into Github.
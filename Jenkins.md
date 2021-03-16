## Set Up Jenkins

## Plugin and configs

#### Download Plugins

1. Go to **Manage Jenkins**
2. Click on **Manage Plugins**
3. Search and install [Docker Pipeline](https://plugins.jenkins.io/docker-workflow/) and [NodeJS](https://plugins.jenkins.io/nodejs/)
4. Restart Jenkins to apply the installed plugins

#### Add global configurations
1. Go to **Manage Jenkins**
2. Click on **Global Configuration Tool**
3. Add **Git** installation
   - Name: Default
   - Path to Git executable: git
4. Add **NodeJS** installations
   - Name: node
   - Leave everything else as default

1. New Item
2. Enter Name and select **Pipeline**
3. From Build
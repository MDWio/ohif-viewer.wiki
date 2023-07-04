### Setup Project
1. Clone the project
   * `git clone https://github.com/MDWio/ohif-viewer.git`
2. Move to the project's directory
   * `cd ohif-viewer/`
3. Switch to dev branch
   * `git checkout dev`
4. The project uses yarn package manager so make sure you have support of yarn, if not then run this command
   * `sudo npm install --global yarn`
5. The project requires node version < 18. v16 is satisfying. You can use nvm to switch to the 16 version in the project (it has .nvmrc file). If you don't have nvm then you need to configure it in your environment. This is nvm [docs](https://github.com/nvm-sh/nvm).
   * `nvm use`
6. Install dependencies
   * `yarn install`
7. Run the project
   * `yarn run dev`
### Build for Prod
1. Run build command
   * `yarn run build`
2. Move to dist directory
   * `cd platform/viewer/dist/`
3. Create zip (it also can be done via GUI)
   * `zip -r viewer-dist-[new_version_number].zip ./`
4. Send created zip to administrator to update Prod
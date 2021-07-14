# Steps for setting up the runner on VM

1. On your VM, create a new user with sudo privileges. Follow the instructions [here](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04).

2. SSH using the new user account and install [docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) as well as [docker compose](https://docs.docker.com/compose/install/).
**Note:** Make sure you add your user account to the docker group once docker is installed.

3. Go to the **Settings tab** in the GitHub project and click on the [Actions menu](https://github.com/gita/bhagavad-gita-api/settings/actions) on the sidebar.

4. There, you'll notice the **Runners** tab under the **Actions** menu. Click on the [Runners](https://github.com/gita/bhagavad-gita-api/settings/actions/runners) tab.

5. On the **Runners** page, click the [Add runner button](https://github.com/gita/bhagavad-gita-api/settings/actions/runners/new) that will take you to the **Add self-hosted runner** page.

6. On the **Add self-hosted runner** page, choose the Operating System as **Linux** and Architecture type as **X64**, and follow the instructions mentioned on the page.

7. After downloading the **runner package**, go to the **configure section** and configure the runner. 

8. After configuring the runner, do not run ``` ./run.sh ```. This will only the **runner** in transient mode. To make the runner a **systemd** service, run the command ``` sudo ./svc.sh install ```
This will create a **systemd service** so the runner will automatically run even after the VM restarts. 

10. After installing the runner, start the runner using the command ```sudo ./svc.sh start```.
You can check the status of the runner using the command ```sudo ./svc.sh status```.

### Permission Error
If you get a permissions error at the `build docker images` step when deploying the code from Github Actions to the VM, follow the instructions in the first answer below to add your user to the docker group.
https://stackoverflow.com/questions/48957195/how-to-fix-docker-got-permission-denied-issue/48957722#48957722
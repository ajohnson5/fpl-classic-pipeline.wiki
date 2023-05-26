## Continuous Integration


To improve and maintain my code quality throughout the project I implemented Continuous Integration using GitHub actions.

Actions
  *    Black - Enforce code to match Black code style - configuration can be found in `pyproject.toml`.
  *    Ruff - Python linter to analyse code - configuration can also be found in `pyproject.toml`

In my development environment I am also utilising pre-commit hooks for Black and Ruff for quicker code feedback.

## Continuous Delivery

When working with the Terraform deployment we can go a step further and automatically deploy the changes made to the main branch to the Google virtual machine. This is automated using GitHub actions again, more specifically the [ssh-action](https://github.com/appleboy/ssh-action) template. This will SSH into a virtual machine and then run a script of your choice. The script I utilised can be seen below with comments.


```shell
#Navigate to repository
cd /user/fpl-classic-pipeline
# Pull recent changes
sudo git pull

#Rebuild docker_user_code container
sudo docker rm $(docker ps -a -f status=exited -q)
docker-compose up -d --no-deps --force-recreate --build docker_user_code
```


Before you can utilise this action you need to configure some GitHub secrets which the action will use to ssh into the virtual machine.
* HOST - external ip address of virtual machine
* KEY - private ssh key
* USERNAME - username chosen when creating ssh key
* PORT - 22

Note that you might not always want to redeploy the changes you have just made to the main branch - either because you have not created the virtual machine yet, defined the GitHub secrets or the change might not warrant a redeploy. Consequently, I have configured the action to only run when the commit message contains "DEPLOY" and otherwise it will be skipped. 
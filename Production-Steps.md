# This will cover the steps to follow for pushing new code from development into production

* Pre-pipeline steps:
    + Inside the root of the service that you are working on do either:
        - `docker build -t gcr.io/<project-id>/<service-name>:<tag> .`
        - `docker-compose build -t gcr.io/<project-name>/<service-group>:<tag> .`
    + Next, push the build up to the container registry:
        - `gcloud docker -- push gcr.io/<project-id>/<service-name(or group)>:<tag>`
    + Then, get the credentials from the appropriate cluster:
        - `gcloud container clusters get-credentials <cluster name>`
    + Then, run the service on the cluster:
        - `kubectl run <service-name> --image=gcr.io/<project-id>/<service-name>:<tag> --port <####>`
    + Optionally, run the `kubectl get pods` command to make sure the service is running

* Updating a current service:
    + Do the same first two steps as demonstrated above
    + Then do the following:
        - `kubectl set image deployment/<service-name> <service-name>=gcr.io/<project-id>/<service-name>:<tag>`
# Introduction
This repository is a sequel of the Predicting Heart Disease saga. <br/>

#### Repo 1
In [this](https://github.com/LesterJones95/Predicting-Heart-Disease) first repository, two TensorFlow Machine Learning models are trained to predict the presence of Heart Disease on [Kaggle's dataset](https://www.kaggle.com/competitions/playground-series-s6e2). The ML-models in this repo are very generic, easy to train and (re-)use, and they allow for all hyperparameters specific to the ML model as input. The ML-models are also evaluated in this repo and the best performing model is saved for later use in Repo 2.

#### Repo 2
In [this](https://github.com/LesterJones95/api_PredictingHeartDisease) second repository, two Docker containers are created; a GUI and a PostGres Database. A simple GUI is deployed as a Flask application which is connected to a prepopulated database containing Patient information. This allows users to search for Patients and retrieve their prediction for the presence on Heart Disease, and more importantly it allows users to upload new patient data which is directly predicted on Heart Disease using the best ML-model from Repo 1. New data is also stored in the db.

#### Repo 3
That is the current repo. <br/>
In this repo we deploy the containers from Repo 2 on [Minikube](https://minikube.sigs.k8s.io/docs/), which is a local Kubernetes cluster running on a single node. <br/>

Multiple approaches can be taken to deploy applications on Minikube, in this repo the initial approach is by creating the necessary Resources in yaml files and pushing them to Minikube using the kubectl CLI. Just to get this application up and running, at this point the database is not prepolutated (yet). <br/><br/>

In this image below we see the setup.
- 2 Applications 
- 1 Only accessible from inside the Minikube cluster (database)
- 1 Also accessible from outside the Minikube cluster (gui)

![minikube_setup svg](./setup_minikube.svg)

## Result
In this gif below the result is visualized. When the namespaces, applications, services and configmap are created, the pods start running. <br/>
Once the gui is ready it can be accessed and users can insert .csv files with the same format as that of the Kaggle challenge and the predictions are made with the TensorFlow Machine Learning algorithm and stored in the database.
![end result](./minikube_heartdisease.gif)

# Installing Minikube
- OS: Microsoft Windows 11 Pro

## Prerequisites
- Git Bash (with: Chocolatey)
- 2 CPUs or more
- 2GB of free memory
- 20GB of free disk space
- Internet connection
- Container or virtual machine manager (this setup uses Docker)

## Install Minikube with Chocolatey
Open git-bash as Administrator
```bash
    choco install minikube -y
```

### Start Minikube
```bash
    minikube start

    ##test by running
    minikube status
    kubectl get po -A
```

## Deploying applications
### Push Docker Images
You will need [this](https://github.com/LesterJones95/api_PredictingHeartDisease) repo 2 for this step.
```bash
    #From repository with Dockerfiles (so you need to clone Repo 2 as well.)
    cd /path/to/repo/

    eval $(minikube docker-env)
    docker ps


    docker build -t heart-disease-gui .
    docker build -t heart-disease-db -f Dockerfile_db .
```

### Deploy Applications
```bash
    #all at once
    kubectl apply -R -f ./templates/

    #one by one
    kubectl apply -f ./templates/*/namespaces.yaml        
    kubectl apply -f ./templates/*/configmaps.yaml
    kubectl apply -f ./templates/*/deployments.yaml
    kubectl apply -f ./templates/*/services.yaml


    # Get IP minikube
    kubectl get nodes -o wide
    kubectl get services -A -o wide


    #Open in the browser
    minikube service gui-service -n heart-disease-gui
```

### Dashboard
```bash
    sudo minikube dashboard
```


### Delete Minikube instance
```bash
    minikube delete --all
```

#### Inspiration
https://minikube.sigs.k8s.io/docs/start/
https://minikube.sigs.k8s.io/docs/handbook/pushing/#Linux

#### Debugging
```bash
    kubectl logs pod/heart-disease-gui-784f8b7d9f-brxj4 -n heart-disease-gui
```
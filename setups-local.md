# Overview

A basic local development setup providing some infrastructure.

# Goals
  * password protected: 
    * services using it need to define credentials
    * not the default passwords so services make sure to define the correct credentials
    * weak passwords so devs can remember them easily since it's a temporary local development setup
    * stupid passwords so it's (hopefully) unlikely they are used in any production system and no one cares if the reach a repository

   * UI:
     * all services have a web based UI
     * devs would not need to install tools/CLIs locally

   * connected services:
     * services and their UIs are connected by default

   * ports:
     * expose all ports offered
     * use the default ports whereever possible


# Services created

## caching data store

### redis & redis-commander
For caching whatever you need plus a simple UI to see what is going in there.

## database

### postgres & pgadmin4
SQL database and a UI to check it.

## file storage

### minio
An easy file storage where you can put your files too if needed. Easy manageable with the built in browser.

## messaging

### rabbitmq & management UI plugin
Enough to cover most of your message queueing needs. Inspect & configure with the management UI plugin.


# Open issues

1. Something is strange with the docker volumes. Somewhat in the system creates unnamed volumes. Suspecting redis or redis commander.
2. pgAdmin4 can not be preconnected to the postgres server
3. pgAdmin4 needs an email as user name

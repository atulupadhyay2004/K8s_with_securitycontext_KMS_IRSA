# Secure EKS with KMS, IRSA and Velero Backup

## Overview

This project demonstrates a secure Amazon EKS deployment implementing Kubernetes security and disaster recovery best practices.

## Technologies

* Amazon EKS
* AWS KMS
* Kubernetes Secrets
* SecurityContext
* IAM Roles for Service Accounts (IRSA)
* Amazon S3
* Velero

## Architecture

EKS Cluster

* Kubernetes Secrets encrypted using AWS KMS
* Secure workload deployment using SecurityContext
* IRSA for AWS access without access keys
* Velero backups stored in Amazon S3

## Features

* KMS-backed secret encryption
* Non-root container execution
* Kubernetes Secret integration
* IAM Roles for Service Accounts
* Velero backup and restore
* Amazon S3 backup storage

## Deployment

Create namespace:

kubectl apply -f k8s/namespace.yaml

Create secret:

kubectl apply -f k8s/secret-example.yaml

Deploy application:

kubectl apply -f k8s/deployment.yaml

Create service:

kubectl apply -f k8s/service.yaml

## Velero Backup

Create backup:

velero backup create secure-backup --include-namespaces secure-app

Verify:

velero backup get

## Restore

Delete namespace:

kubectl delete namespace secure-app

Restore:

velero restore create --from-backup secure-backup

## Key Learnings

* Kubernetes secret management
* AWS KMS integration with EKS
* Secure pod execution using SecurityContext
* IRSA authentication model
* Backup and disaster recovery with Velero
* Amazon S3 integration for backup storage

## Screenshots

Add screenshots of:

* EKS Cluster
* KMS Key
* Running Pods
* Velero Installation
* Backup Success
* Restore Success

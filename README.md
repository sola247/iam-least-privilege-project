# AWS IAM Least Privilege Security Project

## Project Overview

This project demonstrates the implementation of AWS Identity and Access Management (IAM) using the Principle of Least Privilege.

The objective is to design and validate a secure access model using IAM users, groups, policies, and roles while limiting permissions to only those required for specific job functions.

## Security Objectives

* Implement Least Privilege access
* Demonstrate Role-Based Access Control (RBAC)
* Create IAM Users and Groups
* Apply Custom IAM Policies
* Assign IAM Roles
* Validate permissions through testing
* Document security best practices

## Planned Architecture

Users
↓
Groups
↓
Policies
↓
AWS Resources

## IAM Components

### Users

* AdminUser
* DeveloperUser
* AuditorUser

### Groups

* Admins
* Developers
* Auditors

### Policies

* Administrator Access
* EC2 Read-Only Access
* S3 Read-Only Access
* CloudWatch Read-Only Access

### Roles

* EC2 Instance Role
* Monitoring Role

## Validation Plan

The project will validate that users can access only the resources required for their assigned responsibilities.

## Status

Project initialization complete.

IAM design and implementation in progress.

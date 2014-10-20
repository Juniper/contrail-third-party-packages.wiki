# Introduction:
This wiki goes over creating or updating third party packages

## Overview:
The third party packages that are being built fall under 2 categories. packages which had to be modified(eg., ifmap-server) and packages for which rpms were not available (eg., pycassa). When performing updates, decision to update a package or not is made based on the version information mentioned in the spec file.

This is the convention we follow when creating versions:

1. If we dont modify the third party package in any way, then append the string "0contrail" to the tag "Release" in the spec file 
2. If we are modifying the third party packages then , append the string "contrail" to the tag "Release" in the spec file. [eg., if we added new patches to a third party package for the current release 3.0 then append string "3contrail" to the version tag in spec file].

[Try issuing rpm upgrade with the new package to make sure that the new package is recognised as the higher version]

## Packages:

Currently the following packages are maintained in this repo: 
* ifmap-server 
* python-bitarray 
* python-bottle 
* python-geventhttpclient 
* python-lxml 
* python-pycassa 
* python-simplejson 
* python-thrift 
* python-zope-interface 
* redis-py 
* xmltodict


## Repo Information: 

This repo contains patches and specs for all the third party packages we are building. Along with that a Makefile is provided by which can build individual packages.
                  The files have been arranged such that when we choose to upstream a new package eg., ifmap-server, we can go to the upstream/rpm/ and copy the ifmap-folder contents to the cloned git@github.com:Juniper/rpms.git and raise a pull request.
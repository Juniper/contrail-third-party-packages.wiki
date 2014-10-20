# Introduction:

Debian related packages are available in debian/ directory. Making debian packages differ for a first time package creation and modifying an existing package.

## Adding a new package:

Following are the steps to add new packages to the repo:

1. Get the original source tar.gz file 
2. Uncompress it
3. Make sure the **DEBEMAIL** and **DEBFULLNAME** environment variables are set
    in the shell
4. Debianize the package by going inside the source dir and issuing
    dh_make -f ../<pkg-name>.tar.gz
    The above command creates a debian folder inside the source and also 
    a orig.tar.gz file
5. To make the changes install a tool called quilt and follow setup 
    instructions:<br />
     `alias dquilt="quilt --quiltrc=${HOME}/.quiltrc-dpkg"`<br />
     `complete -F _quilt_completion $_quilt_complete_opt dquilt`<br />

    Create ~/.quiltrc-dpkg file with following instructions:<br />
         d=. ; while [ ! -d $d/debian -a `readlink -e $d` != / ]; do d=$d/..; done<br />
         if [ -d $d/debian ] && [ -z $QUILT_PATCHES ]; then<br />
             # if in Debian packaging tree with unset $QUILT_PATCHES<br />
             QUILT_PATCHES="debian/patches"<br />
             QUILT_PATCH_OPTS="--reject-format=unified"<br />
             QUILT_DIFF_ARGS="-p ab --no-timestamps --no-index --color=auto"<br />
             QUILT_REFRESH_ARGS="-p ab --no-timestamps --no-index"<br />
             QUILT_COLORS="diff_hdr=1;32:diff_add=1;34:diff_rem=1;31:diff_hunk=1;33:diff_ctx=35:diff_cctx=33"<br />
             if ! [ -d $d/debian/patches ]; then mkdir $d/debian/patches; fi<br />
         fi <br />   

     
6. Making changes to the package using quilt at a high level involves,
     1. Creating debian/patches folder (if it does not exist)
     2. Create a new patch file using "dquilt new <patch-name>.patch
     3. Add the file names that have to be modified using dquilt,
            "dquilt add debian/rules"
     4. Issue "dquilt refresh" to capture all the changes in the patch
            file
     5. Describe the patch using "dquilt header -e"
7. After making the changes include the revision number 1contrail1
       by issuing "dch -v <version-revision>"
8. Issue "dpkg-buildpackage -us -uc" to make sure the package 
        builds with your changes
   If successful this generates the following:
       <pkg-name>_<version>-<revision>.dsc (called the src pkg)
       <pkg-name>_<version>-<revision>.debian.tar.gz (just the debian folder)
       <pkg-name>_<version>-<revision>_<arch>.deb (binary)
       <pkg-name>_<version>-<revision>_<arch>.changes

9. commit the orig.tar.gz, .dsc and .debian.tar.gz file to github
10. To push the package to ppa please refer to the packaging section

## Modifying an existing package:

1. check out the third party repo, and go the the debian/<package-name>
2. It should contain orig.tar.gz, .dsc and .debian.tar.gz files
3. Issue "dpkg-source -x <pkg-name>_<version>-<revision>.dsc"  
4. Follow step 6 in "Adding a new package section" to make the
       changes to the current package
5. After testing out the package change the revision of the 
       package by modifying the changelog file or by issuing 
       "dch -v <version-revision>"
       where version is the upstream version number
       and revision is the new revision viz., 1contrail2
6. Delete the older .dsc and .debian.tar.gz file
7. Follow step 8 in "Adding a new package section" to create new
       files and git add the new .dsc and .debian.tar.gz file

## Uploading package to PPA:

When the newly created package is tested it has to be uploaded to ppa. Before uploading files to PPA create GPG certificate. Set the shell variable, DEBSIGN_KEYID=Your_GPG_keyID </br>
Here are the steps to upload a package:


1. Checkout the repo 
2. Issue "dpkg-source -x -.dsc" 
3. If this is the first time you are uploading the package to ppa then .orig.tar.gz file also has to be uploaded.    Issue "dpkg-buildpackage -sa" (signs the files) 
4. If this is modification to the existing package in ppa, then Issue "dpkg-buildpackage -sd" (signs the files) 
5. After the package gets built, Issue "dput     ppa:https://launchpad.net/~opencontrail/+archive/ubuntu/ppa/-.changes"
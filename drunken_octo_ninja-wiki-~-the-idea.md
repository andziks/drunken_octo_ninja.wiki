                                                                                                                 ##<[[back|drunken_octo_ninja wiki]]>
so the idea of this all is to develop and pull to play store several android apps.
i have a bunch of ideas and there are some new coming in from time to time. all of them should be documented somewhere, some of them should be here, having separate project folder with a structure.

overall minimum structure for each project should be as follows:
* {project folder}
    + {sandbox} - a place where anyone messes around with the idea, tasks, not knowing what one is doing
        - {res} - resources(pictures, sounds, videos etc) to mess around. should be copied as is to next level(dev, test, prod)
        - {build} - working apk files available for running on a device
    + {dev}
        - {res}
        - {build}
    + {test}
        - {res}
        - {build}
    + {prod}
        - {res}
        - {build}

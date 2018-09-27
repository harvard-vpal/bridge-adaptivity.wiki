# Setting up and using the ALOSI bridge in a Canvas course, as an instructor:

## Course-level setup
For each Canvas course the Bridge will be used in, there is some course-level setup that is done once per course.

Inside a Canvas course, go to course settings ("Settings" in the left navigation menu) then go to the "Apps" tab.

![screen shot 2018-09-27 at 1 18 34 pm](https://user-images.githubusercontent.com/7773522/46163051-1466eb80-c258-11e8-9cfa-ce88966f6502.png)

Create a new app configuration ("+ App" button), and populate the settings:
* Configuration Type = Manual Entry
* Name = {name you wish to use}, e.g. "Bridge for Adaptivity (dev.example.com)"
* Consumer Key = {your key generated from bridge admin}
* Shared Secret = {your secret generated from bridge admin}
* Launch URL = {leave this blank}
* Domain = {dev.example.com} note there is no "https://" here
* Privacy = Anonymous
* Custom Fields = {leave this blank}
* Description = {description you wish to use}

![screen shot 2018-09-27 at 1 24 49 pm](https://user-images.githubusercontent.com/7773522/46163283-c43c5900-c258-11e8-9476-fa19a2de725e.png)

## Assignment-level setup
Setup steps for creating each adaptive assignment in the course.

First, ensure that collections/collection groups are available for use (these can be created in the Bridge instructor interface). Then in Canvas, go to course assignments page. Start the creation of a new assignment ("+ Assignment" button). Use settings:
* Submission Type: External Tool
* External tool URL: URL generated from collection group instance



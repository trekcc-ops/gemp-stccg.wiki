1. Ensure that the docker container has been run with debugging enabled by checking gemp_app.Dockerfile and ensuring the ENV JAVA_TOOL_OPTIONS line is uncommented ([around line 44](https://github.com/trekcc-ops/gemp-stccg/blob/8ec854a57ffdfd7ed9ce69b693b313e5db31f0c6/gemp-module/docker/gemp_app.Dockerfile#L43-L44 ))
If not, uncomment and save the file and then the container will need to be rebuilt and refreshed.

2. Add a new debug configuration by going to Run -> Edit Configurations. (You may need to go through Run -> Profile if you don't already have a profile set up.)
3. Add a new Remote JVM Debug Configuration.
4. Change the port to 8052, and give it a descriptive name (such as "Local Docker"), then click Apply.
5. To start the debugger, go to Run -> Debug (again, you may need to go through Run -> Profile if Debug hasn't been added to your Run menu).
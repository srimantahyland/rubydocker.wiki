Welcome to the rubydocker wiki!

https://medium.com/@tehn00b/developing-ruby-on-rails-in-docker-under-windows-99962999dd02

Developing Ruby on Rails in docker under Windows
Panos Xynos
Panos Xynos
Follow
Jul 22, 2019 · 3 min read

And the first question would be: why would you want to do that?
Some backstory.
I share my computer work across all commonly used operating systems (MacOSX, Windows and Linux). Most of the times I use my Macbook as it is more convenient for many reasons. Then I have invested in a small beast of a machine that runs Windows, mainly to experiment with game development. The truth is I use it more to play games than making any.
I could say that it is an enjoyable machine to work on. Isn’t a shame to use it only for games? Then I had this crazy idea of inventing a way that would not cannibalise this PC into a gaming/development hybrid. My OCD sometimes drives me to weird ideas I know.
So here I am trying to figure out how I could use VSCode and have a console inside a docker container which will mount my code and run it. In that way I do not have to install ruby, nor rails and no local/native to windows packages.
Sounds amazing but there are some drawbacks. One big one for me is that Microsoft file system. When creating the docker you get that wonderful message:
SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All files and directories added to build context will have ‘-rwxr-xr-x’ permissions. It is recommended to double check and reset permissions for sensitive files and directories.
For the time being I could ignore it. I mean I want to just write code if there is a thing that probably needs to be more secure I will revisit (Thanks for the warning though guys!).
How do we start? Well we need docker installed and running. I use VSCode for editing.
I create a directory and inside that directory I open the editor. Then I create the basic Dockerfile:

FROM ruby:2.5
WORKDIR /usr/src/app
RUN apt-get update -yqq
RUN apt-get install -yqq - no-install-recommends nodejs
RUN git config - global user.name "My name" && \
    git config - global user.email user@example.com
# throw errors if Gemfile has been modified since Gemfile.lock
# RUN bundle config - global frozen 1
# COPY Gemfile Gemfile.lock ./
# RUN bundle install

# COPY . .
# CMD ["/your-daemon-or-script.rb"]


Then I create the first image which I will use to generate a basic rails app. I open the VSCode terminal which will show the PowerShell and type:

docker build -t my-rails-app .

Then I want to run and login into that new container. I will use the same command from here on to login to it.

docker run -v ${PWD}:/usr/src/app -it -p 3001:3000 my-rails-app bash
Now running the following will prepare the ground:

git init
bundle init
And then un-comment the gem “rails” line in Gemfile and save. Continuing by running:
bundle install
rails new .
bundle install
git add .
git commit -m "initial commit"
rails server -b 0.0.0.0
Open a browser and login to http://localhost:3001 .
It is alive!

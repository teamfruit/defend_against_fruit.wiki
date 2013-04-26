For those of us behind a particular corporate firewall, the following setup steps should help you get going.

* [Setup SSH over the HTTPs Port](https://help.github.com/articles/using-ssh-over-the-https-port)
* Register the public ssh key you already have with github. See steps 3 and 4 of https://help.github.com/articles/generating-ssh-keys
* Attempt to clone this repo over ssh

    >prompt>git clone git@github.com:teamfruit/defend_against_fruit.git

* Configure your personal account information in the git clone:

    >prompt>cd defend_against_fruit
    
    >prompt>git config user.name "Donald Duck"
    
    >prompt>git config user.email "donald@duckworks.com"

* Tweak README.md, push it and ensure GitHub correctly associates your user with the commit.
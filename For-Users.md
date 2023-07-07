This is the place to learn a general overview of how Rook works.

***

# Basic Overview
Rook utilizes 1secmail's [api](https://www.1secmail.com/api/) to handle your inbox. You can visit the link to their API documentation if you would like to learn more. It's pretty short, so I'll spare you the details.

# Commands
| Command Name | Arguments                  | Description                                                                        | Example                 |
|--------------|----------------------------|------------------------------------------------------------------------------------|-------------------------|
| exit         | exitCode                   | Exits the program.                                                                 | exit 1                  |
| clr          | null                       | Clears everything in the console.                                                  | clr                     |
| get-domains  | null                       | Returns an array of every active 1secmail domain you can use for an email address. | get-domains             |
| mount        | email <string>             | Mounts an email address to be used in web requests to fetch emails.                | mount demo@1secmail.com |
| get-emails   | null                       | Returns a JSON array of every email currently active in the mounted inbox.         | get-emails              |
| read         | id <int>                   | Returns an array with the content of an email.                                     | read 2179694            |
| unmount      | null                       | Disposes of the mounted email.                                                     | unmount                 |
| list         | null                       | Lists every command available.                                                     | list                 |
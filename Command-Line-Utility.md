# Praxyk Client Utilty
 * version - `0.1`
 * Operating Systems - Linux, OSX, Windows
 * Python - 2.7

## Overview
This script is an terminal-based utility for quickly and easily accessing the Praxyk API.

It is run by typing 'praxyk_client' from the command line

Users will be prompted with an interactive prompt with a variety of command combinations detailed below.
typing 'help' within the utility will also display a list of commands the user can use.

####Command line arguments for praxyk_client:
--root: checks for a valid root auth token in the config file, if none exists the
    script terminates with an error message

##Actions

####Login
`login [user=$user pass=$pass]`: log in to the praxyk api and store user auth token in ~/.praxyk_client/config
  -If no username and password are provided, the user will be asked if they would like to use the values or enter their credentials.
  -If the credentials provided (or loaded) are invalid, the user will be prompted 

`register`: Prompts the user with the fields they need to enter to register with Praxyk. This is the same as if they had registered at <http://praxyk.com/> (first name, last name, email, password, accept terms of service).
Upon successful registration and generation of confirmation email through the API the user will be prompted to check their email and confirm their account creation so they will have a valid authorization token.

`exit`: exits the utility

####User Info
If the user has not been authorized by the API, all other actions besides login and exit will produce a message prompting the user to log in.

`display user [id=$user_id]`: Prints out information about the user who is currently logged in. If the optional 'id' argument is passed in, it will display information about that user, if you have root privileges. Otherwise (if the user id is not your own and you do not have root privileges) an error will be displayed.

`change email`: This will prompt the user to enter and confirm their new account email, as well as confirming the account they are changing the email for.

`change password`: This will prompt the user to enter and confirm their new password, as well as confirming the account they are changing the password for.

`switch user`: This will log the current user out and prompt them to log back in with (potentially) new credentials.

####Transaction(s)

`apply coupon $coupon_code`: attempts to apply a Praxyk coupon using the given code to the user's account, output will display information about the coupon applied if it was a valid code.

`begin transaction $service_name [$filename]...`: This command attempts to send a transaction
      request to the API, first checking that all given filenames exist (not that they are a valid
      format, as this is handled by the API) and then prints out the data about the transaction to the
      user who initiated it.

`display transactions [$pagination_options]`: Displays information about the user's transaction history in a similar way to how they are displayed on the webpage, using the same pagination options as the API.

`$pagination_options = [first_page_num=#] [last_page_num=#] [page=#] [page_size=#]`

If no values are specified, the default values used by the API will be used.

After the first 'page' of transactions has been printed out, the user will be prompted to go to the next page with `next`, or previous page with `prev`, or exit with `exit`.

`display transaction $transaction_id`: Displays information about the given transaction to the user.

`cancel transaction $transaction_id`: Attempts to cancel the transaction with the id $transaction id, and prints information about the query to the user. The information display will contain statements such as: if the cancellation was successful or not, and various information similar to if the user had typed `display transaction $transaction_id` for that transaction.

####Results
`display result [$transaction_id]`: displays a printout of the results (detailed by the API) of a transaction given by `$transaction_id`, and produces errors if the transaction isn't complete or something.

`display results [$pagination_options]` displays the paginated results for the user using identical pagination options as `display transactions` above.
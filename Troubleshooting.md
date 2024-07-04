# Common Issues
List of common issues encountered by users and their solutions.  
Includes details on known issues with the first server start and steps to resolve them.

# FAQ
Frequently asked questions about the SctgDesk Server Program, with answers.  
1. Q: How can I change a lost admin password?
   A: Follow these steps to change a lost admin (or other user) password:

   1. Open a terminal and generate a new bcrypt password:
      ```bash
      # Replace 'monMotDePasse' with your desired password
      htpasswd -nbB -C 12 user monMotDePasse | awk -F: '{print $2}'
      ```
      Example output:
      ```
      $2y$12$5KIhlFDtn25Yn1TPymdOSu4t9.4WEhIBtHekQ0KDKTCGZ28phJ/cC
      ```

   2. Use sqlite3 to update the password in the database:
      ```bash
      sqlite3 db_v2.sqlite3
      UPDATE user SET password="$2y$12$5KIhlFDtn25Yn1TPymdOSu4t9.4WEhIBtHekQ0KDKTCGZ28phJ/cC" WHERE name="admin";
      .quit
      ```
      Note: Replace "admin" with the appropriate username if changing a non-admin user's password.



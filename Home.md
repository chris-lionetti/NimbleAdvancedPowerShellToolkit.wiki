Welcome to the NimbleAdvancedPowerShellToolkit wiki!

The goal of this set of commands is to expand on the auto-generated commands that expose the API for Nimble Storage to Power Shell. While the API is valuable, it doesn't integrate with the Windows OS, and the real power is when the two can work together interchangeably.

These commands have the following design criteria;

1. They must work interchangeably with the existing Commands from the Power Shell Toolkit. i.e. If I write a script to run against the existing Power Shell Toolkit command New-NSInitiatorGroup, then I should be able to insert the New-NIMInitiator Group in its place without changing my script. For these commands to be adopted, they must work with existing scripts.

2. The new commands should ALL conform to the following structure; Verb-NIMNoun so that we don't have collision between the existing Power Shell toolkit and any host based commands. This lets us quickly identify if we are using new or old sets of commands in our scripts.

3. The new commands should ALL support a -WhatIf option if they are intended to change anything on the array or the host. This ensures that customers can safely figure out what will happen with a command before it really does.

4. The new commands should all support a -Verbose option so that a user can see the underlying reason effects of a command. This allows customers to have a much better idea of all the checks that are happening in the background.

5. The new commands should all be case-insensitive, even though the API is case sensitive. This means extra logic to override that default API behavior. This is expected in all power shell scripts.

6. The new commands should avoid failing if arguments are missing that can easily be detected from the host, If an argument is supplied, the check should STILL be done to ensure that its correct, and using the -FORCE option we should be able to override the check or override the argument, depending on which does less harm.

7. All commands should have a default format listed in the formatting file, exposing all of the fields of the object on a successful return can be confusing to customers, choose the most common useful fields to display.

8. Commands should use output objects such that they can be the input pipeline for the next command. Any command should accept pipeline input from EITHER nimble commands or embedded Microsoft host commands.

9. Even if a command fails, it may be appropriate to STILL return an object to keep larger workflows from failing. i.e. If I want to create a new Initiator group for the current host, and that initiator group already exists, then I can return an error, but I should ALSO return the object of the existing initiator group. In this way, If I run the command "New-NimInitiatorGroup | New-NimInitiator" then the second command can still successfully operate.

10. All commands should have a inline help that tells you at the minimum what options have been added above and beyond the original commands option. The help should also reference the commands that it is replacing if it is designed as a compatible replacement for an original command. Note that not ALL commands will be replacement commands, some commands will be added for troubleshooting, or to add new functionality that doesnt map to any existing functionality.

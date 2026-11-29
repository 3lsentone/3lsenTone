Level 0

        Task:
                Login into a remote computer using SSH
        Objective:
                What is SSH?
                How to use SSH
        Problem:
                Access a remote machine and loginto it using the appropriate
                synopsis or syntax
        Solution:
                synopsis ->
                -> ssh username@domainNameOrIpaddress -p portNumbreInDigits

                ssh -> invokes ssh tool or application
                userName -> the user name that is used to access the target machine
                domainNameOrIpaddress -> target machine ID
                -p -> port number flag indicates that a port number will follow
                portNumberInDigits -> The target port number to access the remote machine

                ssh bandit0@bandit.labs.overthewire.org -p 2220

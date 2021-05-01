This page will have the general hacks/learnings on various softwares/applications and their use.

1.  The Update Tab is Missing From the Java Control Panel  

Res: This can be fixed by updating the Registry via regedit

    i.  Click on Start > Run  
    ii.  Type the following command and press Enter: "regedit".  
    iii. Go to "HKEY_LOCAL_MACHINE > SOFTWARE > JavaSoft > Java Update > Policy".  
    iv.  Create a DWORD (32-bit) value and named it as "EnableJavaUpdate".
         Set its value (value type - hex) to 1 to display the Update tab.
         Set its value to 0 to hide the Update tab from the Java console.

2. User Variables v/s System Variables

   Environment variables are 'evaluated' (i.e. they are attributed) in the following order:

     System variables
     Variables defined in autoexec.bat
     User variables

   Every process has an environment block that contains a set of environment variables and their values. There are two types of environment variables:    user environment variables (set for each user) and system environment variables (set for everyone). A child process inherits the environment variables of its parent process by default.

   Programs started by the command processor inherit the command processor's environment variables.

   Environment variables specify search paths for files, directories for temporary files, application-specific options, and other similar information.    The system maintains an environment block for each user and one for the computer. The system environment block represents environment variables for all users of the particular computer. A user's environment block represents the environment variables the system maintains for that particular user, including the set of system environment variables.

   User environment variables can be viewed from Control Panel as well. The user may add, delete or modify the environment variables in the User Environment Variables for User field. These variables take precedence over system environment variables. The user path is appended to the system path.

   To be absolutely clear, there is a difference between how the user path environment variable is evaluated, and the other user environment variables are evaluated. A regular user environment variable overrides completely a system one with the same name if both exist, but only for the specific user it is specified for. However, the user path variables is treated differently. It is appended to the system path variable when evaluating, rather than completely replacing it.

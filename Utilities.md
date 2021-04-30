This page will have the general hacks/learnings on various softwares/applications and their use.

1.  The Update Tab is Missing From the Java Control Panel  

Res: This can be fixed by updating the Registry via regedit

    i.  Click on Start > Run  

    ii.  Type the following command and press Enter: "regedit".  

    iii. Go to "HKEY_LOCAL_MACHINE > SOFTWARE > JavaSoft > Java Update > Policy".  

    iv.  Create a DWORD (32-bit) value and named it as "EnableJavaUpdate".
         Set its value (value type - hex) to 1 to display the Update tab.
         Set its value to 0 to hide the Update tab from the Java console.
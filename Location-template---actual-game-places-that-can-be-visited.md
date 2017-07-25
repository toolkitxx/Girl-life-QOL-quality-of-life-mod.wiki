Below you can see the location template as it can be found in the current qsp. Most of it has been commented to enable you to create your own new locations but here is some extra info to make it even easier.

    *P 'This is an empty template to be used for a new location. Please follow the given structure to enable everyone to easily add/change content. make sure to delete this part in your newly created location'
    !Make sure to empty the 'Description' area before saving

    !Preamble - this section is reserved for general variables that need to be set here and cant be set otherwsie in a module
    CLOSE ALL
    !Preamble end

    !Name - please dont change the formatting only replace the actual name
    !This name should also be the parameter for any function calls with this location as a destination
    !add a section for this location to module 'navigation' when creating new locations
    '<center><b><font color="maroon">LOCATIONNAMEHERE</font></b></center>'
    !Name end

    !Picture - this should be a jpg. Please dont change the formatting just replace path and name with the actual full   path to the picture
    '<center><img src="PATH/PICTURENAMEHERE"></center>'
    !Picture end

    !Desciption self
    !This contains the description of the location and only the location
    !Keep the blockquote and use html formatting to structure and format your text after it
    !Use $_str += and build a description by adding elements including conditional parts. This ensures real dynamic text
    '<blockquote>'
    !Description self end

    !Description other
    !everything else visible in the location goes here. Objects and other persons as well as descriptions of possible exits
    !Use $_str += and build a description by adding elements including conditional parts. This ensures real dynamic text
    !The provided 2 lines produce the actual output and reset the string to blank afterwards - dont delete pls
    '<<$_str>>'
    $_str=''
    !Description other end

    !Actions
    !The first action should always be the exit or leave action. If there is more than one exit make a proper menu like this:
    !gs'Menu.Create','MENUNAME'
    !	gs'Menu.Add','MENUNAME','actual name in the menu','icon graphic (fullpath)','navigation','PARAMETER FOR CHOSING THE CORRECT DESTINATION'
    !every proper made location should keep the call to the wait module to allow the player to control the flow

    act 'Leave': gs'Menu.Call','MENUNAME'
    gs 'MOD_default_activities','wait'
    !Actions end

 
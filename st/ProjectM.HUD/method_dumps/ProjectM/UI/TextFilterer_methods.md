Type: TextFilterer


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TextFilterer
	static ProjectM.UI.TextFilterer Create(Unity.Entities.SystemBase systemBase)
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Auth.SteamPlatformSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		if (existingSystem != 0)

		    System.Boolean boolean = existingSystem.TryGetInitResult(local1) //(PlatformInitState& initState)

		    if (boolean != False)

		        if ( != 1)
		        endif
                
		    endif
            
		    systemBase. = existingSystem
		    return systemBase
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TextFilterer
	static ProjectM.UI.TextFilterer Create()
		ulong local0 = 0
		ulong local1 = 0

		ProjectM.Auth.SteamPlatformSystem system = ProjectM.Auth.SteamPlatformSystem.GetSystem()

		if (system != 0)

		    System.Boolean boolean = system.TryGetInitResult(local0) //(PlatformInitState& initState)

		    if (boolean != False)

		        if ( != 1)
		        endif
                
		    endif
            
		    il2cppMethodInfo. = system
		    return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TextFilterer
	System.String FilterText(System.String input, Steamworks.CSteamID fromUser, System.UInt32 textSize, Steamworks.ETextFilteringContext context)
		ulong local5 = 0

		if (this._UseSteamFilter != local5)

		    System.Int32 int32 = Steamworks.SteamUtils.FilterText()
		    return local5
		endif
        
		return input



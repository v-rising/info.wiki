Type: LogPlayerUseWeaponOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal
	System.Void set_UseWeaponData(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions other)

		if (other != 0)
		    Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData UseWeaponData = other.<UseWeaponData>k__BackingField

		    this.UseWeaponData = UseWeaponData
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_UseWeaponData()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



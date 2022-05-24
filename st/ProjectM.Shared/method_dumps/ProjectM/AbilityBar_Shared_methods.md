Type: AbilityBar_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Single get_TotalCastTime()
		System.Single postCastTime = this.PostCastTime
		return postCastTime



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Boolean IsCastFinished(System.Double serverTime)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Single GetCurrentCastTime(System.Double serverTime)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Single GetCurrentPostCastTime(System.Double serverTime)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Single GetCurrentTotalCastTime(System.Double serverTime)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Boolean IsCasting()

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)
		    ulong local4 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local4, local1) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData == 0)
		        System.Int64 local7 = 1
		        return local7
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Boolean IsPreCasting(System.Double serverTime)

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)
		    ulong local5 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local5, local2) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData == 0)
		        ulong local8 = 0
		        ulong local9 = 0

		        if (local9 <= local8)

		            if (local8 <= this.CastTime)
		                System.Int64 local10 = 1
		                return local10
		            endif
                    
		            ulong local11 = 0
		            return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Boolean IsPostCasting(System.Double serverTime)

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)
		    ulong local5 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local5, local2) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData == 0)
		        System.Single postCastTime = this.PostCastTime
		        ulong local10 = 0

		        System.Boolean boolean2 = ProjectM.FloatExtensions.ApproxEquals(postCastTime, local10) //(Single a, Single b)

		        if (boolean2 == False)
		            System.Single castTime = this.CastTime

		            if (castTime <= serverTime)

		                if (serverTime <= castTime)
		                    System.Int64 local13 = 1
		                    return local13
		                endif
                        
		                ulong local14 = 0
		                return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBar_Shared
	System.Boolean HasPostCast()
		System.Single postCastTime = this.PostCastTime
		ulong local3 = 0

		System.Boolean boolean = ProjectM.FloatExtensions.ApproxEquals(postCastTime, local3) //(Single a, Single b)
		System.Boolean local5 = boolean == False
		return local5



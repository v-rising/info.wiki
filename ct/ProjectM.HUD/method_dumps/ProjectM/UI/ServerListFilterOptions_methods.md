Type: ServerListFilterOptions


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListFilterOptions
	System.Boolean Equals(ProjectM.UI.ServerListFilterOptions other)

		if (constant2 == constant1)

		    if (this.FullServer == constant3)

		        if (this.Dedicated == constant3)

		            if (this.StandardSettings == constant3)
		                ProjectM.UI.FilterSetting passwordProtected = other.PasswordProtected

		                if (this.PasswordProtected == passwordProtected)
		                    ProjectM.UI.FilterSetting passwordProtected2 = other.PasswordProtected

		                    if (this.PreviousPlayed == passwordProtected2)

		                        if (this.FriendsPlaying == passwordProtected2)

		                            if (this.MaxLatency == passwordProtected2)
		                                ProjectM.GameModeTypeFilter gameMode = other.GameMode

		                                if (this.GameMode == gameMode)
		                                    System.String name = other.Name
		                                    System.String name2 = this.Name

		                                    System.Boolean boolean = System.String.Equals(name2, name) //(String a, String b)

		                                    if (boolean != False)

		                                        if (this.HardCoreSetting == boolean)

		                                            if (this.AlwaysIncludePreviouslyPlayedEvenThoughTheyHavePassword == boolean)
		                                                System.Boolean local14 = this.ClanSize == boolean
		                                                return local14
		                                            endif
                                                    
		                                            ulong local15 = 0
		                                            return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListFilterOptions
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		        local5 = obj
		        local6 = obj
		        local7 = obj

		        System.Boolean boolean = this.Equals()
		        return boolean
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListFilterOptions
	System.Int32 GetHashCode()
		System.String name = this.Name
		ulong local3 = 0
		System.Int64 local4 =  * 397
		System.Int64 local5 = local4 * 397
		System.Int64 local6 = local5 * 397
		System.Int64 local7 = local6 * 397
		System.Int64 local8 = local7 * 397
		System.Int64 local9 = local8 * 397
		System.Int64 local10 = local9 * 397
		System.Int64 local11 = local10 * 397

		if (name != 0)

		    System.Int32 hashCode = name.GetHashCode()
		else
		endif
        
		System.Int64 local13 = local11 * 397
		System.Int64 local14 = local13 * 397
		System.Int64 local15 = local14 * 397
		System.Boolean local16 = this.AlwaysIncludePreviouslyPlayedEvenThoughTheyHavePassword != local3
		System.Int64 local17 = local15 * 397
		return local17



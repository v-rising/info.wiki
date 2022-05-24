Type: CharacterHUDSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDSettings
	ProjectM.UI.CharacterHUDSettings/TeamHUDSetting GetTeamHUDSetting(ProjectM.UI.CharacterHUDSettings/TeamType teamType, System.Int32 reservedEnemyColorId)

		if (reservedEnemyColorId == 2)

		    if (il2cppMethodInfo != 0xFFFFFFFFFFFFFFFF)
		          = teamType.
		        ulong local3 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Int64 local4 = il2cppMethodInfo * 68
		        this. = 
		        this.m_CachedPtr = 
		        this.EnemyTeamHudSettings = 
		        this. = 
		        this.LevelDifferenceColorsData.LevelDiff_Even.b = 
		        return this
		    endif
            
		      = teamType.
		    ulong local5 = 0

		    while (local5 < )
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        local6 += local5
		          = local6.
		          = local6.
		          = local6.
		          = local6.

		        if ( != reservedEnemyColorId)
		              = teamType.
		            local5 += 1
		            local5 += 68
		        endwhile
                
		        goto INSN_180FC08BE
                
		          = local5.
		          = local5.
		        this. = 
		          = local5.
		        this.m_CachedPtr = 
		          = local5.
		        this.EnemyTeamHudSettings = 

		        INSN_180FC08BE:
		        ulong local7 = 0
		        this. = local7
		        this.m_CachedPtr = local7
		        this.EnemyTeamHudSettings = local7
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDSettings
	System.Void .ctor()

		base..ctor()
		return



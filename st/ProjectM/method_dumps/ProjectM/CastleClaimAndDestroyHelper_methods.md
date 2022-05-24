Type: CastleClaimAndDestroyHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleClaimAndDestroyHelper
	static System.Void GetClaimAndDestroyInfo(System.Boolean inDecay, ProjectM.ServerGameBalanceSettings& balanceSettings, ProjectM.ClaimAndDestroyUIInfo& result)
		ulong local3 = 0
		result.ShowDestroyPanel = local3
		result.ShowServerSettingsText = local3
		ProjectM.CastleDamageMode castleDamageMode = balanceSettings.CastleDamageMode

		if (castleDamageMode == constant1)
		else
		    ProjectM.CastleHeartDamageMode castleHeartDamageMode = balanceSettings.CastleHeartDamageMode
		    System.Boolean local9 = castleHeartDamageMode == constant2
		    System.Boolean local10 = castleHeartDamageMode != constant3
		endif
        
		ProjectM.GameModeType gameModeType = balanceSettings.GameModeType
		System.Boolean local12 = castleDamageMode != constant4

		if (castleDamageMode != constant5)
            goto INSN_1849A7783
        endif

		System.Boolean isVSCastleActive = .IsVSCastleActive()

		INSN_1849A7783:

		if (inDecay != False)
            goto INSN_1849A77EA
        endif

		if (gameModeType != constant9)
            goto INSN_1849A77AB
        endif

		if (isVSCastleActive != False)
            goto INSN_1849A77AB
        endif
		result.ShowTimePanel = local10
		result.ShowOnlyInDecayText = True

		INSN_1849A77AB:

		if (isVSCastleActive != False)
            goto INSN_1849A77D1
        endif

		if (gameModeType == constant13)
            goto INSN_1849A77FB
        endif
		result.ShowOnlyInDecayText = True
		result.ShowTimePanel = isVSCastleActive

		INSN_1849A77D1:
		result.ShowDestroyPanel = local10
		result.ShowOnlyInDecayText = local9
		result.ShowServerSettingsText = local10
		result.ShowTimePanel = False

		INSN_1849A77EA:
		result.ShowTimePanel = False
		result.ShowServerSettingsText = False
		result.ShowClaimPanel = local9

		INSN_1849A77FB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleClaimAndDestroyHelper
	System.Void .ctor()

		base..ctor()
		return



Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Scholar_MovementSpeedOnCast/Server
	static System.Void AbilityCastFinished(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data)
		ulong local3 = 0

		ProjectM.BloodBuffScript_Scholar_MovementSpeedOnCast component = game.GetComponent<ProjectM.Blood>()

		if (component != 0)
		    System.Int32 slotIndex = data.SlotIndex

		    if (slotIndex <= 1)

		        ProjectM.BloodBuffScript_Scholar_MovementSpeedOnCast component2 = .GetComponent<ProjectM.BloodBuffScript_Scholar_MovementSpeedOnCast>()
		        System.Single chanceToGainMovementOnCast_Min = component2.ChanceToGainMovementOnCast_Min

		        Unity.Entities.Entity owner = game.GetOwner()

		        ProjectM.Blood component3 = game.GetComponent<ProjectM.Blood>()
		        ulong local11 = 0
		        System.Single quality = component3.Quality

		        System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue(quality, chanceToGainMovementOnCast_Min, chanceToGainMovementOnCast_Min, chanceToGainMovementOnCast_Min) //(Single bloodQuality, Single requiredBloodQuality, Single minValue, Single maxValue)

		        if (slotIndex == 1)
		        endif
                

		        System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		        Unity.Mathematics.Random random = game.Random
		        chanceToGainMovementOnCast_Min = bloodMoonBuffBonus
		        System.UInt32 local17 = random.state
		        game.Random = local17

		        if (bloodMoonBuffBonus > chanceToGainMovementOnCast_Min)
                    goto INSN_1836DA10A
                endif

		        Unity.Entities.Entity owner2 = game.GetOwner()

		        Unity.Entities.Entity owner3 = game.GetOwner()

		        System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		        if (boolean == False)
                    goto INSN_1836DA10A
                endif

		        System.Boolean boolean2 = game.TryGetComponent<Unity.Transforms.Translation>()

		        if (boolean2 == False)
                    goto INSN_1836DA10A
                endif
		        ulong local24 = 0
		        ulong local25 = 0

		        game.CreateScrollingCombatText()

		        INSN_1836DA10A:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Scholar_MovementSpeedOnCast/Server
	System.Void .ctor()

		base..ctor()
		return



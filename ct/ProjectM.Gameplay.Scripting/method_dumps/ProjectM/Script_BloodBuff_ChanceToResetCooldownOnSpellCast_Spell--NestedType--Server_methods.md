Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell/Server
	static System.Void AbilityCastFinished(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data)
		ulong local3 = 0

		ProjectM.BloodBuffScript_ChanceToResetCooldown component = game.GetComponent<ProjectM.VBloodAbilityData>()

		if (component != 0)

		    ProjectM.BloodBuffScript_ChanceToResetCooldown component2 = .GetComponent<ProjectM.BloodBuffScript_ChanceToResetCooldown>()
		    Unity.Entities.Entity abilityGroup = data.AbilityGroup

		    ProjectM.VBloodAbilityData component3 = game.GetComponent<ProjectM.BloodBuffScript_ChanceToResetCooldown>(abilityGroup) //(Entity entity)

		    if (component3 != 0)
		        Unity.Entities.Entity abilityGroup2 = data.AbilityGroup

		        ProjectM.VBloodAbilityData component4 = game.GetComponent<ProjectM.VBloodAbilityData>(abilityGroup2) //(Entity entity)

		        if (component4 != 6)

		            if (component4 == 5)
		            endif
                    

		            Unity.Entities.Entity owner = game.GetOwner()

		            ProjectM.Blood component5 = game.GetComponent<ProjectM.Blood>()

		            if (component4 == 5)
		            endif
                    

		            System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		            Unity.Mathematics.Random random = game.Random
		            local13 = bloodMoonBuffBonus
		            System.UInt32 local17 = random.state
		            game.Random = local17

		            if ( > bloodMoonBuffBonus)
                        goto INSN_1836D9E4C
                    endif
		            Unity.Entities.Entity ability = data.Ability

		            ProjectM.PrefabGUID component6 = game.GetComponent<ProjectM.PrefabGUID>(ability) //(Entity entity)
		            System.Int32 local20 = component6.GuidHash

		            System.Boolean boolean = game.TryGetComponent<Unity.Transforms.Translation>()
		            ulong local22 = 0

		            if (boolean == False)
                        goto INSN_1836D9DAB
                    endif
		            ulong local23 = 0
		            ulong local24 = 0

		            game.CreateScrollingCombatText()

		            INSN_1836D9DAB:

		            game.PlaySequenceOnTarget(owner, local23, 1, local22) //(Entity target, SequenceGUID sequenceGuid, Single scale, Entity secondaryTarget)
		            Unity.Entities.Entity abilityGroup3 = data.AbilityGroup

		            ProjectM.AbilityChargesState component7 = game.GetComponent<ProjectM.PrefabGUID>(abilityGroup3) //(Entity entity)

		            if (component7 != 0)
                        goto INSN_1836D9E1D
                    endif

		            game.SetAbilityCooldown()

		            game.SetAbilityGroupCooldown()

		            INSN_1836D9E1D:
		            Unity.Entities.Entity abilityGroup4 = data.AbilityGroup

		            ProjectM.AbilityChargesState component8 = game.GetComponent<ProjectM.AbilityChargesState>(abilityGroup4) //(Entity entity)

		            game.SetAbilityCharges()

		            INSN_1836D9E4C:
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell/Server
	System.Void .ctor()

		base..ctor()
		return



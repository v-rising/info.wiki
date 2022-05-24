Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_DamageReduction/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		if (constant1 != 0)
            goto INSN_181C1829B
        endif

		INSN_181C1829B:
		System.Int64 local11 = 3
		System.Single quality = component2.Quality
		game. = constant17
		  = component2.
		game. = quality
		  = component2.
		game. = constant17
		  = component2.
		game. = quality
		  = component2.
		game. = constant17
		  = component2.
		game. = quality
		  = component2.
		game. = constant17
		game. = quality

		if (constant1 != 0)
            goto INSN_181C182D0
        endif
		System.Single quality2 = component2.Quality
		game.DependenciesInitialized = constant18
		System.Single _Value = component2.LossPerSecond._Value
		game. = quality2
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity
		game. = _Value
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid
		game. = debuffEntity
		ProjectM.PrefabGUID shareVBloodAbility = component2.ShareVBloodAbility
		  = component2.
		game. = lowBloodSequenceGuid
		game. = shareVBloodAbility
		game. = component2
		System.Single quality3 = component2.Quality
		game. = constant19
		  = component2.
		game. = quality3
		  = component2.
		game. = constant19
		  = component2.
		game. = quality3
		  = component2.
		game. = constant19
		  = component2.
		game. = quality3
		  = component2.
		game. = constant19
		game. = quality3

		if (constant1 != 0)
            goto INSN_181C18370
        endif
		  = component2.
		System.Single quality4 = component2.Quality
		game.DependenciesInitialized = constant20
		System.Single _Value2 = component2.LossPerSecond._Value
		game. = quality4
		Unity.Entities.Entity debuffEntity2 = component2.DebuffEntity
		game. = _Value2
		ProjectM.SequenceGUID lowBloodSequenceGuid2 = component2.LowBloodSequenceGuid
		game. = debuffEntity2
		ProjectM.PrefabGUID shareVBloodAbility2 = component2.ShareVBloodAbility
		game. = lowBloodSequenceGuid2
		game. = shareVBloodAbility2
		game. = local11

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single2 = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local6
		game. = shareVBloodAbility2
		game. = local6
		game. = shareVBloodAbility2
		game. = local6
		game. = shareVBloodAbility2
		game. = local6
		game. = shareVBloodAbility2

		if (constant1 != 0)
            goto INSN_181C18520
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local6
		//UNKNOWN CLASS OFFSET READ HERE
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local6
		game. = shareVBloodAbility2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local6
		game. = shareVBloodAbility2
		game. = constant26
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_DamageReduction/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		System.Int64 local9 = 3
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_DamageReduction/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared>()
		System.Single requiredBloodPercentage = component.RequiredBloodPercentage

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_DamageReduction_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_DamageReduction/Server
	System.Void .ctor()

		base..ctor()
		return



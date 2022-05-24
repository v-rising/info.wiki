Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponCooldown/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		ProjectM.AbilityBar_Shared component3 = game.GetComponent<ProjectM.AbilityBar_Shared>()
		System.Single globalCooldown = component3.GlobalCooldown
		game.DependenciesInitialized = constant17
		System.Single castTime = component3.CastTime
		game. = globalCooldown
		System.Int32 serverInterruptCounter = component3.ServerInterruptCounter
		game. = castTime
		ProjectM.PrefabGUID forceCastGroup = component3.ForceCastGroup
		game. = serverInterruptCounter
		ProjectM.NetworkedEntity castAbility = component3.CastAbility
		game. = forceCastGroup
		Unity.Entities.Entity _Entity = component3.PreviousCastGroup._Entity
		game. = castAbility
		ProjectM.ModifiableFloat travelCooldownModifier = component3.TravelCooldownModifier
		game. = _Entity
		System.Int32 version = component3.PreviousCastAbility._Entity.Version
		game. = version
		System.Single _Value = component3.WeaponCooldownModifier._Value
		System.UInt16 _Identifier = component3.SpellCooldownModifier._Identifier
		game. = travelCooldownModifier
		game. = _Value
		game. = _Identifier
		_Value = local8

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = constant20
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = constant20
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = constant20
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = constant20
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = constant20
		game. = constant18

		game.SetComponentImmediate<ProjectM.AbilityBar_Shared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponCooldown/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.AbilityBar_Shared component3 = .GetComponent<ProjectM.AbilityBar_Shared>()
		local18 = local7

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		if (constant1 != 0)
            goto INSN_181C23907
        endif

		INSN_181C23907:

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.AbilityBar_Shared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponCooldown/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.AbilityBar_Shared component2 = .GetComponent<ProjectM.AbilityBar_Shared>()

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponCooldown_DataShared>()

		game.SetComponentImmediate<ProjectM.AbilityBar_Shared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponCooldown/Server
	System.Void .ctor()

		base..ctor()
		return



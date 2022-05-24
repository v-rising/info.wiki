Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Sorcerrer/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared>()
		ProjectM.ModificationId spellModificationId = component.SpellModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		System.Int64 local6 = 3
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		  = owner.
		game. = 
		  = owner.
		game. = constant14
		game. = 
		  = owner.
		game.DependenciesInitialized = constant15
		  = owner.
		game. = 
		  = owner.
		game. = constant15
		  = owner.
		game. = 
		  = owner.
		  = owner.
		game. = constant15
		game. = 
		game. = owner

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single local10 = local8 / 100
		  = local10 * .

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		System.Single _Value = component2.MaxBlood._Value

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared>()
		  = _Value.
		game. = constant24
		  = _Value.
		game. = 
		  = _Value.
		game. = constant24
		  = _Value.
		game. = 
		  = _Value.
		game. = constant24
		  = _Value.
		game. = 
		  = _Value.
		game. = constant24
		game. = 
		  = _Value.
		game.DependenciesInitialized = constant25
		  = _Value.
		game. = 
		  = _Value.
		game. = constant25
		  = _Value.
		game. = 
		  = _Value.
		  = _Value.
		game. = constant25
		game. = 
		game. = _Value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Sorcerrer/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared>()
		ProjectM.ModificationId spellModificationId = component.SpellModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		System.Int32 local9 = spellModificationId.Id
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Sorcerrer_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Sorcerrer/Server
	System.Void .ctor()

		base..ctor()
		return



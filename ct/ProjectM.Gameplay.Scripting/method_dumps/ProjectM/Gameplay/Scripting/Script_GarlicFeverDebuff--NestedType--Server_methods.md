Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = game.GetComponent<ProjectM.Equipment>()
		ProjectM.NetworkedEntity armorChestSlotEntity = component2.ArmorChestSlotEntity
		game. = constant13
		ProjectM.NetworkedEntity weaponSlotEntity = component2.WeaponSlotEntity
		game. = armorChestSlotEntity
		ProjectM.NetworkedEntity grimoireSlotEntity = component2.GrimoireSlotEntity
		game. = weaponSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity = component2.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity
		ProjectM.NetworkedEntity armorLegsSlotEntity = component2.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity = component2.ClothChestSlotEntity
		game. = armorLegsSlotEntity
		game. = clothChestSlotEntity
		ProjectM.NetworkedEntity clothLegsSlotEntity = component2.ClothLegsSlotEntity
		game. = clothLegsSlotEntity
		ProjectM.NetworkedEntity armorChestSlotEntity2 = component2.ArmorChestSlotEntity
		game.DependenciesInitialized = constant14
		ProjectM.NetworkedEntity weaponSlotEntity2 = component2.WeaponSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component2.GrimoireSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component2.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component2.ArmorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component2.ClothChestSlotEntity
		game. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity armorChestSlotEntity3 = component2.ArmorChestSlotEntity
		game. = armorLegsSlotEntity2
		game. = clothChestSlotEntity2
		game. = constant15
		ProjectM.NetworkedEntity weaponSlotEntity3 = component2.WeaponSlotEntity
		game. = armorChestSlotEntity3
		ProjectM.NetworkedEntity grimoireSlotEntity3 = component2.GrimoireSlotEntity
		game. = weaponSlotEntity3
		ProjectM.NetworkedEntity armorFootgearSlotEntity3 = component2.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity3
		ProjectM.NetworkedEntity armorLegsSlotEntity3 = component2.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity3
		ProjectM.NetworkedEntity clothChestSlotEntity3 = component2.ClothChestSlotEntity
		game. = armorLegsSlotEntity3
		ProjectM.NetworkedEntity clothLegsSlotEntity2 = component2.ClothLegsSlotEntity
		game. = clothChestSlotEntity3
		game. = clothLegsSlotEntity2
		ProjectM.NetworkedEntity armorChestSlotEntity4 = component2.ArmorChestSlotEntity
		game.DependenciesInitialized = constant16
		ProjectM.NetworkedEntity weaponSlotEntity4 = component2.WeaponSlotEntity
		game. = armorChestSlotEntity4
		game. = weaponSlotEntity4
		ProjectM.NetworkedEntity grimoireSlotEntity4 = component2.GrimoireSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity4 = component2.ClothChestSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity4 = component2.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity4
		ProjectM.NetworkedEntity armorLegsSlotEntity4 = component2.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity4
		game. = armorLegsSlotEntity4
		game. = clothChestSlotEntity4

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single2 = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single single3 = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local5
		game. = armorLegsSlotEntity4
		game. = local5
		game. = armorLegsSlotEntity4
		game. = local5
		game. = armorLegsSlotEntity4
		game. = local5
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local5
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local5
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local5
		game. = armorLegsSlotEntity4
		game. = constant26
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = .GetComponent<ProjectM.Equipment>()

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicFeverDebuff/Server
	System.Void .ctor()

		base..ctor()
		return



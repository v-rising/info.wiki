Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponLevelBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		ProjectM.Equipment component3 = game.GetComponent<ProjectM.Equipment>()
		ProjectM.NetworkedEntity armorChestSlotEntity = component3.ArmorChestSlotEntity
		game. = constant18
		ProjectM.NetworkedEntity weaponSlotEntity = component3.WeaponSlotEntity
		game. = armorChestSlotEntity
		ProjectM.NetworkedEntity grimoireSlotEntity = component3.GrimoireSlotEntity
		game. = weaponSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity
		ProjectM.NetworkedEntity armorLegsSlotEntity = component3.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity = component3.ClothChestSlotEntity
		game. = armorLegsSlotEntity
		game. = clothChestSlotEntity
		ProjectM.NetworkedEntity clothLegsSlotEntity = component3.ClothLegsSlotEntity
		game. = clothLegsSlotEntity
		ProjectM.NetworkedEntity armorChestSlotEntity2 = component3.ArmorChestSlotEntity
		game.DependenciesInitialized = constant19
		ProjectM.NetworkedEntity weaponSlotEntity2 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component3.GrimoireSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component3.ArmorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component3.ClothChestSlotEntity
		game. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity armorChestSlotEntity3 = component3.ArmorChestSlotEntity
		game. = armorLegsSlotEntity2
		game. = clothChestSlotEntity2
		game. = constant20
		ProjectM.NetworkedEntity weaponSlotEntity3 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity3
		ProjectM.NetworkedEntity grimoireSlotEntity3 = component3.GrimoireSlotEntity
		game. = weaponSlotEntity3
		ProjectM.NetworkedEntity armorFootgearSlotEntity3 = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity3
		ProjectM.NetworkedEntity armorLegsSlotEntity3 = component3.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity3
		ProjectM.NetworkedEntity clothChestSlotEntity3 = component3.ClothChestSlotEntity
		game. = armorLegsSlotEntity3
		ProjectM.NetworkedEntity clothLegsSlotEntity2 = component3.ClothLegsSlotEntity
		game. = clothChestSlotEntity3
		game. = clothLegsSlotEntity2
		ProjectM.NetworkedEntity clothChestSlotEntity4 = component3.ClothChestSlotEntity
		ProjectM.NetworkedEntity armorChestSlotEntity4 = component3.ArmorChestSlotEntity
		game.DependenciesInitialized = constant21
		ProjectM.NetworkedEntity weaponSlotEntity4 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity4
		ProjectM.NetworkedEntity grimoireSlotEntity4 = component3.GrimoireSlotEntity
		game. = weaponSlotEntity4
		ProjectM.NetworkedEntity armorFootgearSlotEntity4 = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity4
		ProjectM.NetworkedEntity armorLegsSlotEntity4 = component3.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity4
		game. = armorLegsSlotEntity4
		game. = clothChestSlotEntity4

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local4
		game. = armorLegsSlotEntity4
		game. = local4
		game. = armorLegsSlotEntity4
		game. = local4
		game. = armorLegsSlotEntity4
		game. = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = local4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local4
		game. = armorLegsSlotEntity4
		game. = constant23
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponLevelBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.Equipment component3 = .GetComponent<ProjectM.Equipment>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponLevelBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = .GetComponent<ProjectM.Equipment>()

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_WeaponLevelBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_WeaponLevelBonus/Server
	System.Void .ctor()

		base..ctor()
		return



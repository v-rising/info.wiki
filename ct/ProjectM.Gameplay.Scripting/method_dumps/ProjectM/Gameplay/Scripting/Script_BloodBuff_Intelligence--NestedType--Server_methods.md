Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Intelligence/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared>()
		ProjectM.ModificationId spellModificationId = component.SpellModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = game.GetComponent<ProjectM.Equipment>()
		ProjectM.NetworkedEntity armorChestSlotEntity = component2.ArmorChestSlotEntity
		game. = constant15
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
		game.DependenciesInitialized = constant16
		ProjectM.NetworkedEntity weaponSlotEntity2 = component2.WeaponSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component2.GrimoireSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component2.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component2.ArmorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component2.ClothChestSlotEntity
		game. = armorFootgearSlotEntity2
		game. = armorLegsSlotEntity2
		game. = clothChestSlotEntity2

		ProjectM.Blood component3 = game.GetComponent<ProjectM.Blood>()
		System.Single local23 = local21 / 100

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		System.Single _Value = component3.MaxBlood._Value

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared>()
		  = _Value.
		game.DependenciesInitialized = constant25
		  = _Value.
		game. = armorFootgearSlotEntity2
		  = _Value.
		game. = constant25
		  = _Value.
		game. = armorFootgearSlotEntity2
		  = _Value.
		game. = constant25
		  = _Value.
		game. = armorFootgearSlotEntity2
		  = _Value.
		game. = constant25
		game. = armorFootgearSlotEntity2
		  = _Value.
		game.DependenciesInitialized = constant26
		  = _Value.
		game. = armorFootgearSlotEntity2
		  = _Value.
		game. = constant26
		  = _Value.
		game. = armorFootgearSlotEntity2
		  = _Value.
		  = _Value.
		game. = constant26
		game. = armorFootgearSlotEntity2
		game. = _Value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Intelligence/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared>()
		ProjectM.ModificationId spellModificationId = component.SpellModificationId

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = .GetComponent<ProjectM.Equipment>()
		System.Int32 local9 = spellModificationId.Id

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Intelligence_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Intelligence/Server
	System.Void .ctor()

		base..ctor()
		return



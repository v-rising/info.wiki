Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_ArmorLevelBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		ProjectM.Equipment component3 = game.GetComponent<ProjectM.Equipment>()
		ProjectM.NetworkedEntity armorChestSlotEntity = component3.ArmorChestSlotEntity
		ProjectM.NetworkedEntity weaponSlotEntity = component3.WeaponSlotEntity
		game.DependenciesInitialized = constant21
		ProjectM.NetworkedEntity grimoireSlotEntity = component3.GrimoireSlotEntity
		game. = armorChestSlotEntity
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
		game.DependenciesInitialized = constant22
		ProjectM.NetworkedEntity weaponSlotEntity2 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component3.GrimoireSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component3.ArmorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component3.ClothChestSlotEntity
		game. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity3 = component3.GrimoireSlotEntity
		game. = armorLegsSlotEntity2
		game. = clothChestSlotEntity2
		game.DependenciesInitialized = constant23
		ProjectM.NetworkedEntity weaponSlotEntity3 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity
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
		ProjectM.NetworkedEntity armorChestSlotEntity3 = component3.ArmorChestSlotEntity
		game.DependenciesInitialized = constant24
		ProjectM.NetworkedEntity weaponSlotEntity4 = component3.WeaponSlotEntity
		game. = armorChestSlotEntity3
		ProjectM.NetworkedEntity grimoireSlotEntity4 = component3.GrimoireSlotEntity
		game. = weaponSlotEntity4
		ProjectM.NetworkedEntity armorFootgearSlotEntity4 = component3.ArmorFootgearSlotEntity
		game. = grimoireSlotEntity4
		ProjectM.NetworkedEntity armorLegsSlotEntity4 = component3.ArmorLegsSlotEntity
		game. = armorFootgearSlotEntity4
		game. = armorLegsSlotEntity4
		game. = clothChestSlotEntity4
		System.Int64 local40 = 3

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = single
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		game. = constant26
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		game. = single
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game.DependenciesInitialized = single
		//UNKNOWN CLASS OFFSET READ HERE
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
		game. = single
		game. = armorLegsSlotEntity4
		game. = local40

		System.Single single2 = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared>()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		game. = local5
		game. = armorLegsSlotEntity4
		game. = local5
		game. = armorLegsSlotEntity4
		game. = local5
		game. = armorLegsSlotEntity4
		game. = local5
		game. = armorLegsSlotEntity4
		//UNKNOWN CLASS OFFSET READ HERE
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
		game. = constant31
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
		game. = constant31
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_ArmorLevelBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		  = component2.
		game. = quality
		  = component2.
		game. = constant16
		  = component2.
		game. = quality
		game.DependenciesInitialized = constant17
		System.Single quality2 = component2.Quality
		game. = quality2
		System.Single _Value = component2.LossPerSecond._Value
		game. = _Value
		Unity.Entities.Entity debuffEntity = component2.DebuffEntity
		game. = debuffEntity
		ProjectM.SequenceGUID lowBloodSequenceGuid = component2.LowBloodSequenceGuid
		game. = lowBloodSequenceGuid
		ProjectM.PrefabGUID shareVBloodAbility = component2.ShareVBloodAbility
		game. = shareVBloodAbility
		  = component2.
		game. = component2

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		  = boolean.
		game. = constant25
		  = boolean.
		game. = 0
		  = boolean.
		game. = constant25
		  = boolean.
		game. = 0
		  = boolean.
		game. = constant25
		  = boolean.
		game. = 0
		  = boolean.
		game. = constant25
		game. = 0
		  = boolean.
		game.DependenciesInitialized = constant26
		  = boolean.
		game. = 0
		  = boolean.
		game. = constant26
		  = boolean.
		game. = 0
		  = boolean.
		  = boolean.
		game. = constant26
		game. = 0
		game. = boolean

		ProjectM.Equipment component3 = game.GetComponent<ProjectM.Equipment>()
		game. = constant30
		ProjectM.NetworkedEntity armorChestSlotEntity = component3.ArmorChestSlotEntity
		game. = armorChestSlotEntity
		ProjectM.NetworkedEntity weaponSlotEntity = component3.WeaponSlotEntity
		game. = weaponSlotEntity
		ProjectM.NetworkedEntity grimoireSlotEntity = component3.GrimoireSlotEntity
		game. = grimoireSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity = component3.ArmorFootgearSlotEntity
		game. = armorFootgearSlotEntity
		ProjectM.NetworkedEntity armorLegsSlotEntity = component3.ArmorLegsSlotEntity
		game. = armorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity = component3.ClothChestSlotEntity
		game. = clothChestSlotEntity
		ProjectM.NetworkedEntity clothLegsSlotEntity = component3.ClothLegsSlotEntity
		game. = clothLegsSlotEntity
		game.DependenciesInitialized = constant31
		ProjectM.NetworkedEntity armorChestSlotEntity2 = component3.ArmorChestSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity weaponSlotEntity2 = component3.WeaponSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component3.GrimoireSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component3.ArmorFootgearSlotEntity
		game. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component3.ArmorLegsSlotEntity
		game. = armorLegsSlotEntity2
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component3.ClothChestSlotEntity
		game. = clothChestSlotEntity2

		System.Boolean boolean2 = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		  = boolean2.
		game.DependenciesInitialized = constant33
		  = boolean2.
		game. = armorLegsSlotEntity2
		  = boolean2.
		game. = constant33
		  = boolean2.
		game. = armorLegsSlotEntity2
		  = boolean2.
		game. = constant33
		game. = armorLegsSlotEntity2
		  = boolean2.
		  = boolean2.
		game. = constant33
		game. = armorLegsSlotEntity2
		  = boolean2.
		game.DependenciesInitialized = constant35
		  = boolean2.
		game. = armorLegsSlotEntity2
		  = boolean2.
		game. = constant35
		  = boolean2.
		game. = armorLegsSlotEntity2
		  = boolean2.
		  = boolean2.
		game. = constant35
		game. = armorLegsSlotEntity2
		game. = boolean2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_ArmorLevelBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = .GetComponent<ProjectM.Equipment>()
		ProjectM.NetworkedEntity clothChestSlotEntity = component2.ClothChestSlotEntity
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.
		  = clothChestSlotEntity.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Brute_ArmorLevelBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_ArmorLevelBonus/Server
	System.Void .ctor()

		base..ctor()
		return



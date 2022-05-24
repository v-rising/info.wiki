Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountBuff_Sequence/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.MountBuff_Sequence_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.MountBuff_Sequence_DataServer>()
		System.Int32 version = component.PreviousWeaponEntity.Version

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Equipment component2 = game.GetComponent<ProjectM.Equipment>()
		game. = constant16
		ProjectM.NetworkedEntity armorChestSlotEntity = component2.ArmorChestSlotEntity
		game. = armorChestSlotEntity
		ProjectM.NetworkedEntity weaponSlotEntity = component2.WeaponSlotEntity
		game. = weaponSlotEntity
		ProjectM.NetworkedEntity grimoireSlotEntity = component2.GrimoireSlotEntity
		game. = grimoireSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity = component2.ArmorFootgearSlotEntity
		game. = armorFootgearSlotEntity
		ProjectM.NetworkedEntity armorLegsSlotEntity = component2.ArmorLegsSlotEntity
		game. = armorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity = component2.ClothChestSlotEntity
		game. = clothChestSlotEntity
		ProjectM.NetworkedEntity clothLegsSlotEntity = component2.ClothLegsSlotEntity
		game. = clothLegsSlotEntity
		game.DependenciesInitialized = constant17
		ProjectM.NetworkedEntity armorChestSlotEntity2 = component2.ArmorChestSlotEntity
		game. = armorChestSlotEntity2
		ProjectM.NetworkedEntity weaponSlotEntity2 = component2.WeaponSlotEntity
		game. = weaponSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component2.GrimoireSlotEntity
		game. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component2.ArmorFootgearSlotEntity
		game. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component2.ArmorLegsSlotEntity
		game. = armorLegsSlotEntity2
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component2.ClothChestSlotEntity
		game. = clothChestSlotEntity2

		Unity.Entities.Entity syncedEntityOrNull = game.GetSyncedEntityOrNull()

		[instruction error - managed method being called is null]
		ulong local28 = 0

		if (syncedEntityOrNull == 0)
		    ulong local29 = 0

		    game.PlaySequence()

		    System.Boolean boolean = game.Exists(syncedEntityOrNull) //(Entity entity)

		    if (boolean != False)

		        ProjectM.EquippableData component3 = game.GetComponent<ProjectM.EquippableData>()
		        ProjectM.AssetGuid sCTBrokenText = component3.SCTBrokenText
		        ProjectM.Item_DurabilitySettings durabilitySettings = component3.DurabilitySettings
		    endif
            

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Int32>()
		else

		    game.PlaySequence()
		endif
        

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.MountBuff_Sequence_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountBuff_Sequence/Client
	System.Void .ctor()

		base..ctor()
		return



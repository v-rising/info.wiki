Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountedAbilityCastSequence/Client
	static System.Void AbilityCastEnded(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self, ProjectM.AbilityCastEndedData& data)
		ulong local6 = 0

		ProjectM.Gameplay.Scripting.MountedAbilityCastSequence_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.MountedAbilityCastSequence_DataServer>()
		ProjectM.SequenceGUID local8 = component.SequenceGuid

		ProjectM.Equipment component2 = game.GetComponent<ProjectM.Equipment>()
		game. = constant14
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
		game.DependenciesInitialized = constant15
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

		Unity.Transforms.Translation component3 = game.GetComponent<Unity.Transforms.Translation>()
		ulong local26 = 0
		System.Int32 local27 = local8.GuidHash
		  = component3.

		ProjectM.SequenceState sequenceState = game.PlaySequenceOneShot()
		ulong local29 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (sequenceState == 0)

		    ProjectM.EquippableData component4 = syncedEntityOrNull.GetComponent<ProjectM.EquippableData>()
		endif
        

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Int32>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MountedAbilityCastSequence/Client
	System.Void .ctor()

		base..ctor()
		return



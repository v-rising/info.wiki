Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mount_Travel/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local5 = 0

		ProjectM.Gameplay.Scripting.Mount_Travel_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Mount_Travel_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.SpellTarget component2 = .GetComponent<ProjectM.SpellTarget>()
		System.Boolean isInteractableSpell = component2.IsInteractableSpell

		Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()
		ulong local13 = 0

		Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		  = component4.

		Unity.Transforms.Translation component5 = .GetComponent<Unity.Transforms.Translation>()
		  = component5.

		[instruction error - managed method being called is null]
		  = component5.

		[instruction error - managed method being called is null]
		  = component5.

		System.Single single = UnityEngine.Vector3.Angle()

		[instruction error - managed method being called is null]
		  = component5.

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single2 = up.z

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		System.Single single3 = vector3.z

		[instruction error - managed method being called is null]
		  = single3.
		System.Int64 local30 = 0xFFFFFFFF
		  = single3 * .

		ProjectM.Equipment component6 = local30.GetComponent<ProjectM.Equipment>()
		local30.m_value = constant47
		ProjectM.NetworkedEntity armorChestSlotEntity = component6.ArmorChestSlotEntity
		local30. = armorChestSlotEntity
		ProjectM.NetworkedEntity weaponSlotEntity = component6.WeaponSlotEntity
		local30. = weaponSlotEntity
		ProjectM.NetworkedEntity grimoireSlotEntity = component6.GrimoireSlotEntity
		local30. = grimoireSlotEntity
		ProjectM.NetworkedEntity armorFootgearSlotEntity = component6.ArmorFootgearSlotEntity
		local30. = armorFootgearSlotEntity
		ProjectM.NetworkedEntity armorLegsSlotEntity = component6.ArmorLegsSlotEntity
		local30. = armorLegsSlotEntity
		ProjectM.NetworkedEntity clothChestSlotEntity = component6.ClothChestSlotEntity
		local30. = clothChestSlotEntity
		ProjectM.NetworkedEntity clothLegsSlotEntity = component6.ClothLegsSlotEntity
		local30. = clothLegsSlotEntity
		local30.m_value = constant48
		ProjectM.NetworkedEntity armorChestSlotEntity2 = component6.ArmorChestSlotEntity
		local30. = armorChestSlotEntity2
		ProjectM.NetworkedEntity weaponSlotEntity2 = component6.WeaponSlotEntity
		local30. = weaponSlotEntity2
		ProjectM.NetworkedEntity grimoireSlotEntity2 = component6.GrimoireSlotEntity
		local30. = grimoireSlotEntity2
		ProjectM.NetworkedEntity armorFootgearSlotEntity2 = component6.ArmorFootgearSlotEntity
		local30. = armorFootgearSlotEntity2
		ProjectM.NetworkedEntity armorLegsSlotEntity2 = component6.ArmorLegsSlotEntity
		local30. = armorLegsSlotEntity2
		ProjectM.NetworkedEntity clothChestSlotEntity2 = component6.ClothChestSlotEntity
		local30. = clothChestSlotEntity2

		Unity.Entities.Entity syncedEntityOrNull = local30.GetSyncedEntityOrNull()

		System.Boolean boolean = game.Exists(syncedEntityOrNull) //(Entity entity)
		ulong local49 = 0

		if (boolean != False)

		    ProjectM.EquippableData component7 = game.GetComponent<ProjectM.EquippableData>()
		else
		endif
        

		game.PlaySequence()

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString642.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Int32>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Mount_Travel_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mount_Travel/Client
	System.Void .ctor()

		base.OnCreateForCompiler()
		return



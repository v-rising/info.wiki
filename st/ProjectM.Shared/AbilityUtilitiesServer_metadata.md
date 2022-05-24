Type: ProjectM.AbilityUtilitiesServer:
	Base Class: 
		System.Object

	Interfaces:

	Method: SpawnInitialAbilityGroupSlots:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FACEF0
		Ram Offset 0x180fadaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 2:
			Name: initState
			Type: ProjectM.AbilityBarInitializationState
			Default Value: 
		Parameter 3:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 4:
			Name: abilityGroupSlotPrefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAD1B0
		Ram Offset 0x180faddb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 2:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAD360
		Ram Offset 0x180fadf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: abilityGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ValidateAbilityExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAD4F0
		Ram Offset 0x180fae0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateAbilityGroupWithHiddenSlot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FAC800
		Ram Offset 0x180fad400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateAbilityGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FACAB0
		Ram Offset 0x180fad6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: abilityBarEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: slotIndex
			Type: System.Int32
			Default Value: 0
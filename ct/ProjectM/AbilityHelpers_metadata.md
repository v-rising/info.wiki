Type: ProjectM.AbilityHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentAbilityEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x022E14F0
		Ram Offset 0x1822e26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilities
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 2:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetCurrentAbilityEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x022E1410
		Ram Offset 0x1822e2610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilities
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 1:
			Name: getComboState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
			Default Value: 
		Parameter 2:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetNextAbilityEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x022E15C0
		Ram Offset 0x1822e27c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilities
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 1:
			Name: getComboState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
			Default Value: 
		Parameter 2:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetPreviousAbilityEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x022E16A0
		Ram Offset 0x1822e28a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilities
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 1:
			Name: getComboState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
			Default Value: 
		Parameter 2:
			Name: abilityGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Mod:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x022E1790
		Ram Offset 0x1822e2990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: m
			Type: System.Int32
			Default Value: 
	Method: TryGetAbilityEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E17B0
		Ram Offset 0x1822e29b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilities
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 1:
			Name: getAbilityState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState>
			Default Value: 
		Parameter 2:
			Name: abilityGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: abilityEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupStateEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E1E90
		Ram Offset 0x1822e3090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGetters
			Type: ProjectM.AbilityGetters
			Default Value: 
		Parameter 2:
			Name: abilityGroupId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupStateEntityWithEntityManager:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E1AC0
		Ram Offset 0x1822e2cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: abilityGroupId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupStateEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E1CB0
		Ram Offset 0x1822e2eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: abilityGetters
			Type: ProjectM.AbilityGetters
			Default Value: 
		Parameter 2:
			Name: abilityGroupId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityGroupStateEntityWithEntityManager:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E1900
		Ram Offset 0x1822e2b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: abilityGroupId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAbilityCastResult:
		Accessibility: Public
		Return Type: ProjectM.TryCastResultData
		File Offset 0x022E0250
		Ram Offset 0x1822e1450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tryCastGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGetters
			Type: ProjectM.AbilityGetters
			Default Value: 
		Parameter 4:
			Name: abilityGroups
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 6:
			Name: prefabLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 7:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
	Method: GetAbilityCastResult:
		Accessibility: Public
		Return Type: ProjectM.TryCastResultData
		File Offset 0x022DFBE0
		Ram Offset 0x1822e0de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tryCastGroupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: abilityGetters
			Type: ProjectM.AbilityGetters
			Default Value: 
		Parameter 5:
			Name: abilityGroups
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 6:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 7:
			Name: prefabLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
	Method: TryGetGroupSlotIndexFromInputFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E2090
		Ram Offset 0x1822e3290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 1:
			Name: groupSlotIndex
			Type: System.Int32
			Default Value: 
	Method: TryGetInputFlagFromGroupSlotIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E2160
		Ram Offset 0x1822e3360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
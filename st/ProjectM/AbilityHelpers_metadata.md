Type: ProjectM.AbilityHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentAbilityEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x049465E0
		Ram Offset 0x1849471e0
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
		File Offset 0x04946500
		Ram Offset 0x184947100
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
		File Offset 0x049466B0
		Ram Offset 0x1849472b0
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
		File Offset 0x04946790
		Ram Offset 0x184947390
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
		File Offset 0x00FDB2D0
		Ram Offset 0x180fdbed0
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
		File Offset 0x04946880
		Ram Offset 0x184947480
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
		File Offset 0x04946F60
		Ram Offset 0x184947b60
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
		File Offset 0x04946B90
		Ram Offset 0x184947790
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
		File Offset 0x04946D80
		Ram Offset 0x184947980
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
		File Offset 0x049469D0
		Ram Offset 0x1849475d0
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
		File Offset 0x04945340
		Ram Offset 0x184945f40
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
		File Offset 0x04944CD0
		Ram Offset 0x1849458d0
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
		File Offset 0x04947160
		Ram Offset 0x184947d60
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
		File Offset 0x04947230
		Ram Offset 0x184947e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
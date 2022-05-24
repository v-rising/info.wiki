Type: ProjectM.Scripting.GameManager_Shared:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: CurrentlyExecutingEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: CurrentlyExecutingPefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Method: GetList:
		Accessibility: Public
		Return Type: ProjectM.Scripting.DataList`1<T>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028A4AC0
		Ram Offset 0x1828a5cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 
	Method: GetBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x02990580
		Ram Offset 0x182991780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponent:
		Accessibility: Public
		Return Type: T
		File Offset 0x0393C230
		Ram Offset 0x18393d430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`2<T1, T2>
		File Offset 0x03509F30
		Ram Offset 0x18350b130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`3<T1, T2, T3>
		File Offset 0x03509D70
		Ram Offset 0x18350af70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`4<T1, T2, T3, T4>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0350B8E0
		Ram Offset 0x18350cae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetComponentImmediate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0350BE70
		Ram Offset 0x18350d070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 
	Method: SetComponentDeferred:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0350BD00
		Ram Offset 0x18350cf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x016088A0
		Ram Offset 0x181609aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028A7480
		Ram Offset 0x1828a8680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: component2
			Type: T2
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: component2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: component3
			Type: T3
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: component2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: component3
			Type: T3
			Default Value: 
		Parameter 5:
			Name: component4
			Type: T4
			Default Value: 
	Method: HasSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0350B900
		Ram Offset 0x18350cb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetSingleton:
		Accessibility: Public
		Return Type: T
		File Offset 0x0350AFF0
		Ram Offset 0x18350c1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TryGetSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: GetSingletonEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0350A7F0
		Ram Offset 0x18350b9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TryGetSingletonEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028A7630
		Ram Offset 0x1828a8830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013E0920
		Ram Offset 0x1813e1b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E0390
		Ram Offset 0x1829e1590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buffPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E0F90
		Ram Offset 0x1829e2190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029DFE80
		Ram Offset 0x1829e1080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x029DFE90
		Ram Offset 0x1829e1090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0A10
		Ram Offset 0x1829e1c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabGuidMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0D30
		Ram Offset 0x1829e1f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityDeferred:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0420
		Ram Offset 0x1829e1620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: prefabGuidMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: InstantiateEntityDeferred:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0880
		Ram Offset 0x1829e1a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetPrefabEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0090
		Ram Offset 0x1829e1290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuidMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetOwnerOrSelf:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029DFF80
		Ram Offset 0x1829e1180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetOwner:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x029E0040
		Ram Offset 0x1829e1240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E03A0
		Ram Offset 0x1829e15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029E0FA0
		Ram Offset 0x1829e21a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetInput:
		Accessibility: Public
		Return Type: ProjectM.EntityInput
		File Offset 0x029DFEA0
		Ram Offset 0x1829e10a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
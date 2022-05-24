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
		File Offset 0x00E95860
		Ram Offset 0x180e96460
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
		File Offset 0x01A4B3B0
		Ram Offset 0x181a4bfb0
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
		File Offset 0x01A538D0
		Ram Offset 0x181a544d0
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
		File Offset 0x01AAF100
		Ram Offset 0x181aafd00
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
		File Offset 0x01AAEF40
		Ram Offset 0x181aafb40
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
		File Offset 0x01AB0AB0
		Ram Offset 0x181ab16b0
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
		File Offset 0x01AB1040
		Ram Offset 0x181ab1c40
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
		File Offset 0x01AB0ED0
		Ram Offset 0x181ab1ad0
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
		File Offset 0x001F1410
		Ram Offset 0x1801f2010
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
		File Offset 0x00E98E80
		Ram Offset 0x180e99a80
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
		File Offset 0x01AB0AD0
		Ram Offset 0x181ab16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetSingleton:
		Accessibility: Public
		Return Type: T
		File Offset 0x01AB01C0
		Ram Offset 0x181ab0dc0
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
		File Offset 0x01AAF9C0
		Ram Offset 0x181ab05c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: TryGetSingletonEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E99030
		Ram Offset 0x180e99c30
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
		File Offset 0x00000410
		Ram Offset 0x180001010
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
		File Offset 0x04B22EF0
		Ram Offset 0x184b23af0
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
		File Offset 0x04B23AF0
		Ram Offset 0x184b246f0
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
		File Offset 0x04B229E0
		Ram Offset 0x184b235e0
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
		File Offset 0x04B229F0
		Ram Offset 0x184b235f0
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
		File Offset 0x04B23570
		Ram Offset 0x184b24170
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
		File Offset 0x04B23890
		Ram Offset 0x184b24490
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
		File Offset 0x04B22F80
		Ram Offset 0x184b23b80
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
		File Offset 0x04B233E0
		Ram Offset 0x184b23fe0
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
		File Offset 0x04B22BF0
		Ram Offset 0x184b237f0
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
		File Offset 0x04B22AE0
		Ram Offset 0x184b236e0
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
		File Offset 0x04B22BA0
		Ram Offset 0x184b237a0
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
		File Offset 0x04B22F00
		Ram Offset 0x184b23b00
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
		File Offset 0x04B23B00
		Ram Offset 0x184b24700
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
		File Offset 0x04B22A00
		Ram Offset 0x184b23600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
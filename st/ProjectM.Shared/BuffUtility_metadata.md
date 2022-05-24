Type: ProjectM.BuffUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.BuffUtility/GetBuffComponentsFuncs
		ProjectM.BuffUtility/TrySpawnBuffArgs
		ProjectM.BuffUtility/TrySpawnBuffArgs2

	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB6B00
		Ram Offset 0x180fb7700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: buffGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: getAttachedBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer>
			Default Value: 
		Parameter 3:
			Name: getPrefabGuid
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB6CB0
		Ram Offset 0x180fb78b0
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
		Parameter 3:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x046BEC00
		Ram Offset 0x1846bf800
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
		File Offset 0x00FB6840
		Ram Offset 0x180fb7440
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
	Method: SetBuffStacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB6A30
		Ram Offset 0x180fb7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: buff
			Type: ProjectM.Buff
			Default Value: 
		Parameter 2:
			Name: previousStacks
			Type: System.Byte
			Default Value: 
		Parameter 3:
			Name: newStacks
			Type: System.Byte
			Default Value: 
		Parameter 4:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: TryRemoveBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB6E60
		Ram Offset 0x180fb7a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getBuffComponents
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: buffPrefab
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: attachedEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySpawnBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB8320
		Ram Offset 0x180fb8f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getBuffComponents
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 1:
			Name: args
			Type: ProjectM.BuffUtility/TrySpawnBuffArgs
			Default Value: 
		Parameter 2:
			Name: allocatorToUse
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 3:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Byte
			Default Value: 1
		Parameter 5:
			Name: recursiveOwner
			Type: System.Boolean
			Default Value: False
	Method: TrySpawnBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB7090
		Ram Offset 0x180fb7c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: args
			Type: ProjectM.BuffUtility/TrySpawnBuffArgs2
			Default Value: 
		Parameter 1:
			Name: allocatorToUse
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Byte
			Default Value: 1
		Parameter 4:
			Name: recursiveOwner
			Type: System.Boolean
			Default Value: False
	Method: CreateStacksIncreaseEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB6790
		Ram Offset 0x180fb7390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: newStacks
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: initCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: CreateStacksIncreaseEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB6480
		Ram Offset 0x180fb7080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: oldStacks
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: newStacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: initCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: CreateStacksIncreaseEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB6530
		Ram Offset 0x180fb7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: newStacks
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: CreateStacksIncreaseEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB6660
		Ram Offset 0x180fb7260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: oldStacks
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: newStacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
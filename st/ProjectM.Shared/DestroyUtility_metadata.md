Type: ProjectM.Shared.DestroyUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA8A0
		Ram Offset 0x181ffb4a0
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
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: DestroyWithReason:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA540
		Ram Offset 0x181ffb140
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
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 
		Parameter 3:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA930
		Ram Offset 0x181ffb530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 0
		Parameter 3:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA810
		Ram Offset 0x181ffb410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: DestroyWithReason:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA3E0
		Ram Offset 0x181ffafe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 0
		Parameter 3:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA760
		Ram Offset 0x181ffb360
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
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: DestroyWithReason:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA480
		Ram Offset 0x181ffb080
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
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 
		Parameter 3:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA6B0
		Ram Offset 0x181ffb2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer/ParallelWriter
			Default Value: 
		Parameter 1:
			Name: threadIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 0
		Parameter 4:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFA5E0
		Ram Offset 0x181ffb1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe/ParallelWriter
			Default Value: 
		Parameter 1:
			Name: threadIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: reason
			Type: ProjectM.DestroyReason
			Default Value: 0
		Parameter 4:
			Name: debugReason
			Type: ProjectM.DestroyDebugReason
			Default Value: 0
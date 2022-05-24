Type: ProjectM.Shared.DestroyUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B5EA50
		Ram Offset 0x183b5fc50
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
		File Offset 0x03B5E6F0
		Ram Offset 0x183b5f8f0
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
		File Offset 0x03B5EAE0
		Ram Offset 0x183b5fce0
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
		File Offset 0x03B5E9C0
		Ram Offset 0x183b5fbc0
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
		File Offset 0x03B5E590
		Ram Offset 0x183b5f790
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
		File Offset 0x03B5E910
		Ram Offset 0x183b5fb10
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
		File Offset 0x03B5E630
		Ram Offset 0x183b5f830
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
		File Offset 0x03B5E860
		Ram Offset 0x183b5fa60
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
		File Offset 0x03B5E790
		Ram Offset 0x183b5f990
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
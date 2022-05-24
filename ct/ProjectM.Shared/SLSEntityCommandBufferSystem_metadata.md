Type: ProjectM.SLSEntityCommandBufferSystem:
	Base Class: 
		Unity.Entities.EntityCommandBufferSystem

	Interfaces:

	Nested Types:
		ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer

	Field: _QueuedCommandBuffers
		Type: System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _FirstRestrictedECB_HardSyncPoint
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _FirstRestrictedECB_FrameSyncPoint
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SyncPointManager
		Type: ProjectM.ECBSyncPointManager
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02ED9C00
		Ram Offset 0x182edae00
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02ED9F80
		Ram Offset 0x182edb180
		Virtual Method Slot: 13

	Method: AssertCommandBuffersCreatedWithinSyncPoints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ED9270
		Ram Offset 0x182eda470
		Virtual Method Slot: 65535

	Method: CreatedBeforeRestrictingSyncPoint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ED9A20
		Ram Offset 0x182edac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: restrictedValue
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: currentSyncPoint
			Type: System.Int32
			Default Value: 
	Method: CreateCommandBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.EntityCommandBuffer
		File Offset 0x02ED99D0
		Ram Offset 0x182edabd0
		Virtual Method Slot: 65535

	Method: CreateCommandBufferForNextFrame:
		Accessibility: Public
		Return Type: Unity.Entities.EntityCommandBuffer
		File Offset 0x02ED9770
		Ram Offset 0x182eda970
		Virtual Method Slot: 65535

	Method: CreateCommandBufferSafe:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe
		File Offset 0x02ED99D0
		Ram Offset 0x182edabd0
		Virtual Method Slot: 65535

	Method: CreateCommandBufferSafeForNextFrame:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe
		File Offset 0x02ED98A0
		Ram Offset 0x182edaaa0
		Virtual Method Slot: 65535

	Method: NewCommandBuffer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ED9A80
		Ram Offset 0x182edac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: restrictForCurrentSyncPoint_Hard
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: restrictForCurrentSyncPoint_Frame
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4

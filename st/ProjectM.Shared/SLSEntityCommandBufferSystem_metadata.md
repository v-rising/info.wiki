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
		File Offset 0x01530BE0
		Ram Offset 0x1815317e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01530F60
		Ram Offset 0x181531b60
		Virtual Method Slot: 13

	Method: AssertCommandBuffersCreatedWithinSyncPoints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01530250
		Ram Offset 0x181530e50
		Virtual Method Slot: 65535

	Method: CreatedBeforeRestrictingSyncPoint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01530A00
		Ram Offset 0x181531600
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
		File Offset 0x015309B0
		Ram Offset 0x1815315b0
		Virtual Method Slot: 65535

	Method: CreateCommandBufferForNextFrame:
		Accessibility: Public
		Return Type: Unity.Entities.EntityCommandBuffer
		File Offset 0x01530750
		Ram Offset 0x181531350
		Virtual Method Slot: 65535

	Method: CreateCommandBufferSafe:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe
		File Offset 0x015309B0
		Ram Offset 0x1815315b0
		Virtual Method Slot: 65535

	Method: CreateCommandBufferSafeForNextFrame:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe
		File Offset 0x01530880
		Ram Offset 0x181531480
		Virtual Method Slot: 65535

	Method: NewCommandBuffer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01530A60
		Ram Offset 0x181531660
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4

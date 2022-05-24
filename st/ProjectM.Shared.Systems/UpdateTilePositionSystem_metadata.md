Type: ProjectM.UpdateTilePositionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateTilePositionSystem/DelayedWriteTilePositionTask
		ProjectM.UpdateTilePositionSystem/CalculateManualChangesJob
		ProjectM.UpdateTilePositionSystem/CalculateChangesJob
		ProjectM.UpdateTilePositionSystem/ProcessDelayedWriteTilePositionTasks

	Field: _Tasks
		Type: Unity.Collections.NativeQueue`1<ProjectM.UpdateTilePositionSystem/DelayedWriteTilePositionTask>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CalculateChangeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ReaderHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _WriterHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ManualDirtyEvents
		Type: Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _DirtyTileBoundsManager
		Type: ProjectM.DirtyTileBoundsManager
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <RegisteredSharedComponentIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <UnregisteredSharedComponentIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Method: get_RegisteredSharedComponentIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0010D6A0
		Ram Offset 0x18010e2a0
		Virtual Method Slot: 65535

	Method: set_RegisteredSharedComponentIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B1A3D0
		Ram Offset 0x180b1afd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_UnregisteredSharedComponentIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAA3C0
		Ram Offset 0x180faafc0
		Virtual Method Slot: 65535

	Method: set_UnregisteredSharedComponentIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FAA3D0
		Ram Offset 0x180faafd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetManualDirtyEventsQueueAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate>
		File Offset 0x00FA9570
		Ram Offset 0x180faa170
		Virtual Method Slot: 65535

	Method: GetManualDirtyEventsQueue:
		Accessibility: Public
		Return Type: Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate>
		File Offset 0x00FA95B0
		Ram Offset 0x180faa1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queueDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddWriterDeps:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA94F0
		Ram Offset 0x180faa0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddReaderDeps:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA94B0
		Ram Offset 0x180faa0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FA95D0
		Ram Offset 0x180faa1d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FA9D10
		Ram Offset 0x180faa910
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FA9D70
		Ram Offset 0x180faa970
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

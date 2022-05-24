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
		File Offset 0x00C878A0
		Ram Offset 0x180c88aa0
		Virtual Method Slot: 65535

	Method: set_RegisteredSharedComponentIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C825F0
		Ram Offset 0x180c837f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_UnregisteredSharedComponentIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C87960
		Ram Offset 0x180c88b60
		Virtual Method Slot: 65535

	Method: set_UnregisteredSharedComponentIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C87A50
		Ram Offset 0x180c88c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetManualDirtyEventsQueueAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate>
		File Offset 0x027A5E20
		Ram Offset 0x1827a7020
		Virtual Method Slot: 65535

	Method: GetManualDirtyEventsQueue:
		Accessibility: Public
		Return Type: Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate>
		File Offset 0x027A5E60
		Ram Offset 0x1827a7060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queueDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddWriterDeps:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027A5DA0
		Ram Offset 0x1827a6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddReaderDeps:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027A5D60
		Ram Offset 0x1827a6f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027A5E80
		Ram Offset 0x1827a7080
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027A65C0
		Ram Offset 0x1827a77c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027A6620
		Ram Offset 0x1827a7820
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4

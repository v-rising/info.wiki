Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1

	Static Field: FRAMES_SAVED
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 300

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03657240
		Ram Offset 0x183658440
		Virtual Method Slot: 5

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03657280
		Ram Offset 0x183658480
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03657670
		Ram Offset 0x183658870
		Virtual Method Slot: 13

	Method: AddStatesRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03656CA0
		Ram Offset 0x183657ea0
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
			Name: stateMetadatas
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateMetadata>
			Default Value: 
		Parameter 3:
			Name: sequenceBlob
			Type: Stunlock.Sequencer.SequenceBlob
			Default Value: 
		Parameter 4:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: indentation
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03657890
		Ram Offset 0x183658a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceAsset
			Type: Stunlock.Sequencer.SequenceAsset
			Default Value: 
		Parameter 2:
			Name: sequenceInput
			Type: Stunlock.Sequencer.SequenceInput
			Default Value: 
	Method: <OnUpdate>b__3_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03657E60
		Ram Offset 0x183659060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceInstance
			Type: Stunlock.Sequencer.SequenceInstance
			Default Value: 
		Parameter 2:
			Name: sequenceAsset
			Type: Stunlock.Sequencer.SequenceAsset
			Default Value: 
		Parameter 3:
			Name: eventStates
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>
			Default Value: 
		Parameter 4:
			Name: historyBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateHistory>
			Default Value: 
		Parameter 5:
			Name: blackboardHistoryBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>
			Default Value: 
		Parameter 6:
			Name: historyInfo
			Type: ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x03657120
		Ram Offset 0x183658320
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03658190
		Ram Offset 0x183659390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03658390
		Ram Offset 0x183659590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
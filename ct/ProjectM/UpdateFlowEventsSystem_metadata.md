Type: ProjectM.Sequencer.UpdateFlowEventsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult
		ProjectM.Sequencer.UpdateFlowEventsSystem/<>c__DisplayClass3_0
		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>UpdateFlowEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>UpdateFlowEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_39
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCCD20
		Ram Offset 0x181dcdf20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCCD40
		Ram Offset 0x181dcdf40
		Virtual Method Slot: 13

	Method: ValidatePlaybackSpeed:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01DCDCC0
		Ram Offset 0x181dceec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 1:
			Name: eventCount
			Type: System.Int32
			Default Value: 
	Method: SetPlaybackSpeedRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DCD060
		Ram Offset 0x181dce260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: playbackSpeed
			Type: System.Single
			Default Value: 
	Method: StartNodeRecursive:
		Accessibility: Private
		Return Type: ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult
		File Offset 0x01DCD2D0
		Ram Offset 0x181dce4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventState
			Type: Stunlock.Sequencer.EventStruct
			Default Value: 
		Parameter 1:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: startOffset
			Type: System.Single
			Default Value: 
	Method: SetStateRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DCD1C0
		Ram Offset 0x181dce3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: state
			Type: Stunlock.Sequencer.EventStateEnum
			Default Value: 
	Method: UpdateNodeRecursive:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01DCD890
		Ram Offset 0x181dcea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventState
			Type: Stunlock.Sequencer.EventStruct
			Default Value: 
		Parameter 1:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: deltaTime
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DCCB90
		Ram Offset 0x181dcdd90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateFlowEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DCD690
		Ram Offset 0x181dce890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateFlowEvents_RunWithoutJobSystem_000022B4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCCB40
		Ram Offset 0x181dcdd40
		Virtual Method Slot: 65535

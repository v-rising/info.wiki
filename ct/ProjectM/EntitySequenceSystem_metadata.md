Type: ProjectM.Sequencer.EntitySequenceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.EntitySequenceSystem/<>c__DisplayClass6_0
		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _InputEntity
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputOwner
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _InputPosition
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _InputRotation
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _InputBuffTarget
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x168
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025017E0
		Ram Offset 0x1825029e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02501A40
		Ram Offset 0x182502c40
		Virtual Method Slot: 13

	Method: TryGetIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x025023D0
		Ram Offset 0x1825035d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardInput
			Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.SequenceInputElement>
			Default Value: 
		Parameter 1:
			Name: inputName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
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
		File Offset 0x025015A0
		Ram Offset 0x1825027a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02502490
		Ram Offset 0x182503690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001C94$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02501550
		Ram Offset 0x182502750
		Virtual Method Slot: 65535

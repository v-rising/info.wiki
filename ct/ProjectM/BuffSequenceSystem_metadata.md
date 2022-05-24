Type: ProjectM.Sequencer.BuffSequenceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.BuffSequenceSystem/<>c__DisplayClass16_0
		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0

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

	Field: _InputStacks
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _InputLifeTime
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _InputBuffTarget
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _InputEndPosition
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x218
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x220
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x238
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x258
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x268
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x278
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF9730
		Ram Offset 0x181dfa930
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF9C90
		Ram Offset 0x181dfae90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF9D10
		Ram Offset 0x181dfaf10
		Virtual Method Slot: 13

	Method: TryGetIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01DFB090
		Ram Offset 0x181dfc290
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
		File Offset 0x01DF9620
		Ram Offset 0x181dfa820
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DFB150
		Ram Offset 0x181dfc350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001C62$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF95D0
		Ram Offset 0x181dfa7d0
		Virtual Method Slot: 65535

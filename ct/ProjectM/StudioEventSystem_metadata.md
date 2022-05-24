Type: ProjectM.Audio.StudioEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0
		ProjectM.Audio.StudioEventSystem/<>c
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnDestroy_LambdaJob0
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob0
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1

	Static Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _NewAudioEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyedAudioEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DisabledAudioEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ProgrammerSoundCallback
		Type: FMOD.Studio.EVENT_CALLBACK
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LogSounds
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnDestroy_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnDestroy_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>AddRemoveEvents_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>AddRemoveEvents_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>AddRemoveEvents_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>AddRemoveEvents_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1B780
		Ram Offset 0x182c1c980
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1B9A0
		Ram Offset 0x182c1cba0
		Virtual Method Slot: 9

	Method: GetPerformanceStatsUsage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1A8A0
		Ram Offset 0x182c1baa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cpuInMs
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: memoryInMb
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1BAD0
		Ram Offset 0x182c1ccd0
		Virtual Method Slot: 13

	Method: AddRemoveEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C19A20
		Ram Offset 0x182c1ac20
		Virtual Method Slot: 65535

	Method: RemoveEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1CD60
		Ram Offset 0x182c1df60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
		Parameter 1:
			Name: logOnInvalidInstance
			Type: System.Boolean
			Default Value: True
	Method: ProgrammerSoundCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02C1C910
		Ram Offset 0x182c1db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 
		Parameter 1:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: System.IntPtr
			Default Value: 
	Method: ErrorCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C1A430
		Ram Offset 0x182c1b630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: FMOD.RESULT
			Default Value: 
		Parameter 1:
			Name: sender
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: attachedLogData
			Type: System.Object
			Default Value: 
	Method: PrintSoundState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1C0F0
		Ram Offset 0x182c1d2f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnDestroy>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1CF00
		Ram Offset 0x182c1e100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: <AddRemoveEvents>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1CEF0
		Ram Offset 0x182c1e0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: <AddRemoveEvents>b__11_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1CEF0
		Ram Offset 0x182c1e0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02C1AA10
		Ram Offset 0x182c1bc10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnDestroy_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D260
		Ram Offset 0x182c1e460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D3C0
		Ram Offset 0x182c1e5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D520
		Ram Offset 0x182c1e720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D6B0
		Ram Offset 0x182c1e8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D840
		Ram Offset 0x182c1ea40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddRemoveEvents_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1CF10
		Ram Offset 0x182c1e110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddRemoveEvents_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C1D0A0
		Ram Offset 0x182c1e2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002845$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1A970
		Ram Offset 0x182c1bb70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00002855$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1A9C0
		Ram Offset 0x182c1bbc0
		Virtual Method Slot: 65535

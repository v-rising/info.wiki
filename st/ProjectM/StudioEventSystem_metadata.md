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
		File Offset 0x04BAE720
		Ram Offset 0x184baf320
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BAE940
		Ram Offset 0x184baf540
		Virtual Method Slot: 9

	Method: GetPerformanceStatsUsage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BAD840
		Ram Offset 0x184bae440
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
		File Offset 0x04BAEA70
		Ram Offset 0x184baf670
		Virtual Method Slot: 13

	Method: AddRemoveEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BAC9C0
		Ram Offset 0x184bad5c0
		Virtual Method Slot: 65535

	Method: RemoveEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BAFD00
		Ram Offset 0x184bb0900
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
		File Offset 0x04BAF8B0
		Ram Offset 0x184bb04b0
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
		File Offset 0x04BAD3D0
		Ram Offset 0x184badfd0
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
		File Offset 0x04BAF090
		Ram Offset 0x184bafc90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnDestroy>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BAFEA0
		Ram Offset 0x184bb0aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: <AddRemoveEvents>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BAFE90
		Ram Offset 0x184bb0a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: <AddRemoveEvents>b__11_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BAFE90
		Ram Offset 0x184bb0a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: audioEventInstance
			Type: ProjectM.Audio.StudioEventInstance
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BAD9B0
		Ram Offset 0x184bae5b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnDestroy_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB0200
		Ram Offset 0x184bb0e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB0360
		Ram Offset 0x184bb0f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB04C0
		Ram Offset 0x184bb10c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB0650
		Ram Offset 0x184bb1250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB07E0
		Ram Offset 0x184bb13e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddRemoveEvents_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BAFEB0
		Ram Offset 0x184bb0ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddRemoveEvents_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BB0040
		Ram Offset 0x184bb0c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002845$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BAD910
		Ram Offset 0x184bae510
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00002855$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BAD960
		Ram Offset 0x184bae560
		Virtual Method Slot: 65535

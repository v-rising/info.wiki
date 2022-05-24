Type: ProjectM.UpdateUnlockedProgressionOnDeserialize:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateUnlockedProgressionOnDeserialize/<>c__DisplayClass4_0
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged
		ProjectM.UpdateUnlockedProgressionOnDeserialize/ProjectM.<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LocalUserAccessor
		Type: SingletonAccessor`1<ProjectM.Network.LocalUser>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>UpdateUnlockedProgressionOnDeserialize_UserChanged_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>UpdateUnlockedProgressionOnDeserialize_UserChanged_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026D4040
		Ram Offset 0x1826d5240
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026D4110
		Ram Offset 0x1826d5310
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
		File Offset 0x026D3E60
		Ram Offset 0x1826d5060
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_UserChanged_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026D4750
		Ram Offset 0x1826d5950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_ProgressionChanged_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026D4570
		Ram Offset 0x1826d5770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged_RunWithoutJobSystem_00000F5B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D3E10
		Ram Offset 0x1826d5010
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_RunWithoutJobSystem_00000F64$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D3DC0
		Ram Offset 0x1826d4fc0
		Virtual Method Slot: 65535

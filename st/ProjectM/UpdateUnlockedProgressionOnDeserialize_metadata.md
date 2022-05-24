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
		File Offset 0x04A83090
		Ram Offset 0x184a83c90
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A83160
		Ram Offset 0x184a83d60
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
		File Offset 0x04A82EB0
		Ram Offset 0x184a83ab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_UserChanged_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A837A0
		Ram Offset 0x184a843a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedProgressionOnDeserialize_ProgressionChanged_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A835C0
		Ram Offset 0x184a841c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_UserChanged_RunWithoutJobSystem_00000F5B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A82E60
		Ram Offset 0x184a83a60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedProgressionOnDeserialize_ProgressionChanged_RunWithoutJobSystem_00000F64$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A82E10
		Ram Offset 0x184a83a10
		Virtual Method Slot: 65535

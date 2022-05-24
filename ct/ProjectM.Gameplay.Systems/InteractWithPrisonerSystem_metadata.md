Type: ProjectM.InteractWithPrisonerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.InteractWithPrisonerSystem/<>c__DisplayClass5_0
		ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>InteractWithPrisonerJon_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>InteractWithPrisonerJon_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DE470
		Ram Offset 0x1828df670
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DE540
		Ram Offset 0x1828df740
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
		File Offset 0x028DE2A0
		Ram Offset 0x1828df4a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInteractWithPrisonerJon_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DE800
		Ram Offset 0x1828dfa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
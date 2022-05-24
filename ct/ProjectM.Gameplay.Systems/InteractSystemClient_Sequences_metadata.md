Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass6_0
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyBarrierSystem
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GetActiveInteractableQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>SetupActiveInteractableSequences_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>SetupActiveInteractableSequences_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>RemoveActiveInteractableSequences_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>RemoveActiveInteractableSequences_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>TagActiveInteractables_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>TagActiveInteractables_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DA320
		Ram Offset 0x1828db520
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DA4C0
		Ram Offset 0x1828db6c0
		Virtual Method Slot: 13

	Method: TagActiveInteractables:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028DAA40
		Ram Offset 0x1828dbc40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x028D9E00
		Ram Offset 0x1828db000
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetupActiveInteractableSequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DAE40
		Ram Offset 0x1828dc040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveActiveInteractableSequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DACB0
		Ram Offset 0x1828dbeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTagActiveInteractables_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DAFD0
		Ram Offset 0x1828dc1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TagActiveInteractables_RunWithoutJobSystem_000014C8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028D9DB0
		Ram Offset 0x1828dafb0
		Virtual Method Slot: 65535

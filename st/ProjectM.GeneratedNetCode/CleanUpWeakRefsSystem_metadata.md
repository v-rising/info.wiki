Type: ProjectM.Network.CleanUpWeakRefsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.CleanUpWeakRefsSystem/<>c__DisplayClass2_0
		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs

	Field: _ReceivePacketSystem
		Type: ProjectM.Network.ReceivePacketSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CleanUpWeakRefs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CleanUpWeakRefs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012EF550
		Ram Offset 0x1812f0150
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012EF5B0
		Ram Offset 0x1812f01b0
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
		File Offset 0x012EF440
		Ram Offset 0x1812f0040
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanUpWeakRefs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012EF780
		Ram Offset 0x1812f0380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanUpWeakRefs_RunWithoutJobSystem_0000017D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012EF3F0
		Ram Offset 0x1812efff0
		Virtual Method Slot: 65535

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
		File Offset 0x03322C20
		Ram Offset 0x183323e20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03322C80
		Ram Offset 0x183323e80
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
		File Offset 0x03322B10
		Ram Offset 0x183323d10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanUpWeakRefs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03322E50
		Ram Offset 0x183324050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanUpWeakRefs_RunWithoutJobSystem_0000017C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03322AC0
		Ram Offset 0x183323cc0
		Virtual Method Slot: 65535

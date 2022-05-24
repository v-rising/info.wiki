Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SetupNetworkIdSystem
		Type: ProjectM.Network.SetupNetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02133A40
		Ram Offset 0x182134c40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02133AE0
		Ram Offset 0x182134ce0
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
		File Offset 0x021335C0
		Ram Offset 0x1821347c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021342A0
		Ram Offset 0x1821354a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02134440
		Ram Offset 0x182135640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002BAB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02133520
		Ram Offset 0x182134720
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00002BB4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02133570
		Ram Offset 0x182134770
		Virtual Method Slot: 65535

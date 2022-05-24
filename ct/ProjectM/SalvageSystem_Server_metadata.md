Type: ProjectM.SalvageSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SalvageSystem_Server/<>c__DisplayClass5_0
		ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
		ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SalvageEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SalvageStringHash
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>SalvageJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>SalvageJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E58360
		Ram Offset 0x182e59560
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E58480
		Ram Offset 0x182e59680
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
		File Offset 0x02E57F30
		Ram Offset 0x182e59130
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSalvageJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E58A80
		Ram Offset 0x182e59c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E58920
		Ram Offset 0x182e59b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SalvageJob_RunWithoutJobSystem_00001036$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E57EE0
		Ram Offset 0x182e590e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000103F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E57E90
		Ram Offset 0x182e59090
		Virtual Method Slot: 65535

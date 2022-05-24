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
		File Offset 0x04BF1280
		Ram Offset 0x184bf1e80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BF13A0
		Ram Offset 0x184bf1fa0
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
		File Offset 0x04BF0E50
		Ram Offset 0x184bf1a50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSalvageJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BF19A0
		Ram Offset 0x184bf25a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BF1840
		Ram Offset 0x184bf2440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SalvageJob_RunWithoutJobSystem_00001036$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF0E00
		Ram Offset 0x184bf1a00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000103F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF0DB0
		Ram Offset 0x184bf19b0
		Virtual Method Slot: 65535

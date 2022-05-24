Type: ProjectM.ConsumeRevealedMapEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ConsumeRevealedMapEventSystem/<>c__DisplayClass4_0
		ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _WorldZoneCollectionQueries
		Type: ProjectM.WorldZoneCollectionQueries
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RevealedMapEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0247EC20
		Ram Offset 0x18247fe20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0247ED50
		Ram Offset 0x18247ff50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0247ED60
		Ram Offset 0x18247ff60
		Virtual Method Slot: 13

	Method: IsBitSet:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0247EA00
		Ram Offset 0x18247fc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0247EA20
		Ram Offset 0x18247fc20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0247EF90
		Ram Offset 0x182480190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
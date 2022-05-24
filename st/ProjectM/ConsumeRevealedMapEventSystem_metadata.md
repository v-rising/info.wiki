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
		File Offset 0x04A1CEC0
		Ram Offset 0x184a1dac0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A1CFF0
		Ram Offset 0x184a1dbf0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A1D000
		Ram Offset 0x184a1dc00
		Virtual Method Slot: 13

	Method: IsBitSet:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A1CCA0
		Ram Offset 0x184a1d8a0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A1CCC0
		Ram Offset 0x184a1d8c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A1D230
		Ram Offset 0x184a1de30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
Type: ProjectM.TravelToTargetSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TravelToTargetSystem/<>c__DisplayClass3_0
		ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob

	Field: _BarrierSystem
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>TravelToTargetJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8F200
		Ram Offset 0x180b8fe00
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8F2A0
		Ram Offset 0x180b8fea0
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
		File Offset 0x00B8F1D0
		Ram Offset 0x180b8fdd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTravelToTargetJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8F4C0
		Ram Offset 0x180b900c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
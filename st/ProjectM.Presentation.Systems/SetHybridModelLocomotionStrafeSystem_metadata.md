Type: ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/<>c
		ProjectM.Hybrid.SetHybridModelLocomotionStrafeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: FloatSmoothInputX
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FloatSmoothInputY
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: FloatSlowSmoothInputX
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: FloatSlowSmoothInputY
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: FloatNoZeroInstantInputX
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: FloatNoZeroInstantInputY
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Static Field: BoolMovementKeyPressed
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: Bool180Turn
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AC17E0
		Ram Offset 0x180ac23e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AC1AB0
		Ram Offset 0x180ac26b0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00AC1580
		Ram Offset 0x180ac2180
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AC1920
		Ram Offset 0x180ac2520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
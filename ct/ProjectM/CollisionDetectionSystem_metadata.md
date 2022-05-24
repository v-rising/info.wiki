Type: ProjectM.CollisionDetectionSystem:
	Base Class: 
		ProjectM.CollisionDetectionSystem_Base

	Interfaces:

	Nested Types:
		ProjectM.CollisionDetectionSystem/AddEntity

	Field: _EntityMap
		Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.DetectedEntity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _WriterHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x48
		Has Default: False

	Method: GetCollisionDetectionAsync:
		Accessibility: Public
		Return Type: ProjectM.CollisionDetection
		File Offset 0x02475C90
		Ram Offset 0x182476e90
		Virtual Method Slot: 14

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetCollisionDetectionAndComplete:
		Accessibility: Public
		Return Type: ProjectM.CollisionDetection
		File Offset 0x02475C60
		Ram Offset 0x182476e60
		Virtual Method Slot: 15

	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02475C20
		Ram Offset 0x182476e20
		Virtual Method Slot: 16

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02475CB0
		Ram Offset 0x182476eb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02475F60
		Ram Offset 0x182477160
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02475FA0
		Ram Offset 0x1824771a0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00E878D0
		Ram Offset 0x180e88ad0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 4

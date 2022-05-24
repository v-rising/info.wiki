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
		File Offset 0x04A13F30
		Ram Offset 0x184a14b30
		Virtual Method Slot: 14

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetCollisionDetectionAndComplete:
		Accessibility: Public
		Return Type: ProjectM.CollisionDetection
		File Offset 0x04A13F00
		Ram Offset 0x184a14b00
		Virtual Method Slot: 15

	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018064C0
		Ram Offset 0x1818070c0
		Virtual Method Slot: 16

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A13F50
		Ram Offset 0x184a14b50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A14200
		Ram Offset 0x184a14e00
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A14240
		Ram Offset 0x184a14e40
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025256D0
		Ram Offset 0x1825262d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 4

Type: ProjectM.MoveWithCurveSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MoveWithCurveSystem/CurveState
		ProjectM.MoveWithCurveSystem/<>c__DisplayClass10_0
		ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob

	Field: _ThisFrameState
		Type: Unity.Collections.NativeList`1<ProjectM.MoveWithCurveSystem/CurveState>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastFrameState
		Type: Unity.Collections.NativeList`1<ProjectM.MoveWithCurveSystem/CurveState>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MovementCurves
		Type: Unity.Collections.NativeList`1<ProjectM.MovementCurveEntry>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Id
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D6910
		Ram Offset 0x1835d7b10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D6AA0
		Ram Offset 0x1835d7ca0
		Virtual Method Slot: 9

	Method: GetAddMovementCurveEntry:
		Accessibility: Public
		Return Type: ProjectM.AddMovementCurveEntry
		File Offset 0x035D68F0
		Ram Offset 0x1835d7af0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D6B30
		Ram Offset 0x1835d7d30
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4

Type: Unity.Physics.Extensions.MousePickSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		Unity.Physics.Extensions.MousePickSystem/SpringData
		Unity.Physics.Extensions.MousePickSystem/Pick

	Static Field: k_MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Field: m_MouseGroup
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_BuildPhysicsWorldSystem
		Type: Unity.Physics.Systems.BuildPhysicsWorld
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpringDatas
		Type: Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PickJobHandle
		Type: System.Nullable`1<Unity.Jobs.JobHandle>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D2D70
		Ram Offset 0x1835d3f70
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D2480
		Ram Offset 0x1835d3680
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D2660
		Ram Offset 0x1835d3860
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D26A0
		Ram Offset 0x1835d38a0
		Virtual Method Slot: 13

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4

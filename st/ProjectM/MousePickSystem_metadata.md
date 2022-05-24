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
		File Offset 0x04CF5070
		Ram Offset 0x184cf5c70
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF4780
		Ram Offset 0x184cf5380
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF4960
		Ram Offset 0x184cf5560
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF49A0
		Ram Offset 0x184cf55a0
		Virtual Method Slot: 13

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

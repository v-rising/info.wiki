Type: Unity.Physics.Extensions.RayTracerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		Unity.Physics.Extensions.RayTracerSystem/RayRequest
		Unity.Physics.Extensions.RayTracerSystem/RayResult
		Unity.Physics.Extensions.RayTracerSystem/RaycastJob

	Field: m_BuildPhysicsWorldSystem
		Type: Unity.Physics.Systems.BuildPhysicsWorld
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Requests
		Type: System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Results
		Type: System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: AddRequest:
		Accessibility: Public
		Return Type: Unity.Physics.Extensions.RayTracerSystem/RayResult
		File Offset 0x049F7890
		Ram Offset 0x1849f8490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: req
			Type: Unity.Physics.Extensions.RayTracerSystem/RayRequest
			Default Value: 
	Method: get_IsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0268B950
		Ram Offset 0x18268c550
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049F79B0
		Ram Offset 0x1849f85b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049F7AB0
		Ram Offset 0x1849f86b0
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

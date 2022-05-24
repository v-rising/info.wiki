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
		File Offset 0x025B3DE0
		Ram Offset 0x1825b4fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: req
			Type: Unity.Physics.Extensions.RayTracerSystem/RayRequest
			Default Value: 
	Method: get_IsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F16490
		Ram Offset 0x180f17690
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025B3F00
		Ram Offset 0x1825b5100
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025B4000
		Ram Offset 0x1825b5200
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

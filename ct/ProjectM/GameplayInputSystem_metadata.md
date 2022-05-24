Type: ProjectM.GameplayInputSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.GameplayInputSystem/<>c__DisplayClass11_0
		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastValidAimDirection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LastInputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _IsAutoMoving
		Type: System.Boolean
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>UpdatePlayerInputs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>UpdatePlayerInputs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_25
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x178
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0226D3D0
		Ram Offset 0x18226e5d0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0226D450
		Ram Offset 0x18226e650
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0D380
		Ram Offset 0x181e0e580
		Virtual Method Slot: 7

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0226D070
		Ram Offset 0x18226e270
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0226D4A0
		Ram Offset 0x18226e6a0
		Virtual Method Slot: 13

	Method: GetProjectileAimPosition:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x0226D040
		Ram Offset 0x18226e240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: cameraPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0226DA90
		Ram Offset 0x18226ec90
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0226D240
		Ram Offset 0x18226e440
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdatePlayerInputs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0226D890
		Ram Offset 0x18226ea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdatePlayerInputs_RunWithoutJobSystem_00001299$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0226D1F0
		Ram Offset 0x18226e3f0
		Virtual Method Slot: 65535

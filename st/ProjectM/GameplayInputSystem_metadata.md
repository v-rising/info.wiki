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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x049042B0
		Ram Offset 0x184904eb0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E4C2B0
		Ram Offset 0x181e4ceb0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00830F50
		Ram Offset 0x180831b50
		Virtual Method Slot: 7

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04903F50
		Ram Offset 0x184904b50
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04904330
		Ram Offset 0x184904f30
		Virtual Method Slot: 13

	Method: GetProjectileAimPosition:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x04903F20
		Ram Offset 0x184904b20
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
		File Offset 0x04904920
		Ram Offset 0x184905520
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04904120
		Ram Offset 0x184904d20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdatePlayerInputs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04904720
		Ram Offset 0x184905320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdatePlayerInputs_RunWithoutJobSystem_00001299$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049040D0
		Ram Offset 0x184904cd0
		Virtual Method Slot: 65535

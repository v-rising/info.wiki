Type: ProjectM.Network.NetworkInterpolationSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.NetworkInterpolationSystem_Client/<>c__DisplayClass0_0
		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04D554F0
		Ram Offset 0x184d560f0
		Virtual Method Slot: 13

	Method: DoInterpolation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04D54FF0
		Ram Offset 0x184d55bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 4:
			Name: velocity
			Type: ProjectM.Velocity
			Default Value: 
		Parameter 5:
			Name: moveVelocity
			Type: ProjectM.MoveVelocity
			Default Value: 
		Parameter 6:
			Name: client
			Type: ProjectM.Network.NetworkInterpolated_Client
			Default Value: 
	Method: GotNewRemoteClientCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04D552B0
		Ram Offset 0x184d55eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTime
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: remoteCommandDelta
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: lastTranslation
			Type: ProjectM.LastTranslation
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: velocity
			Type: ProjectM.Velocity
			Default Value: 
		Parameter 6:
			Name: moveVelocity
			Type: ProjectM.MoveVelocity
			Default Value: 
		Parameter 7:
			Name: client
			Type: ProjectM.Network.NetworkInterpolated_Client
			Default Value: 
		Parameter 8:
			Name: shared
			Type: ProjectM.Network.NetworkInterpolated_Shared
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04D553E0
		Ram Offset 0x184d55fe0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04D556A0
		Ram Offset 0x184d562a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002A34$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D55390
		Ram Offset 0x184d55f90
		Virtual Method Slot: 65535

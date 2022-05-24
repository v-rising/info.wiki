Type: ProjectM.KickBanSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _BannedResponseQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <LastResponse>k__BackingField
		Type: ProjectM.Network.BannedEvent_Reponse
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1028
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1038
		Has Default: False

	Method: get_LastResponse:
		Accessibility: Public
		Return Type: ProjectM.Network.BannedEvent_Reponse
		File Offset 0x0243D670
		Ram Offset 0x18243e870
		Virtual Method Slot: 65535

	Method: set_LastResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024389D0
		Ram Offset 0x182439bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.BannedEvent_Reponse
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0243D130
		Ram Offset 0x18243e330
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__5_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0243D290
		Ram Offset 0x18243e490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: response
			Type: ProjectM.Network.BannedEvent_Reponse
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0243CF20
		Ram Offset 0x18243e120
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0243D510
		Ram Offset 0x18243e710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
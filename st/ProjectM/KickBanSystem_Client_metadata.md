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
		File Offset 0x049DD7F0
		Ram Offset 0x1849de3f0
		Virtual Method Slot: 65535

	Method: set_LastResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049D8B50
		Ram Offset 0x1849d9750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.BannedEvent_Reponse
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049DD2B0
		Ram Offset 0x1849ddeb0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__5_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049DD410
		Ram Offset 0x1849de010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: response
			Type: ProjectM.Network.BannedEvent_Reponse
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049DD0A0
		Ram Offset 0x1849ddca0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049DD690
		Ram Offset 0x1849de290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
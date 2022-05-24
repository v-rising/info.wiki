Type: ProjectM.ServerGameSettingsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ServerGameSettingsSystem/<>c__DisplayClass8_0
		ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0

	Field: _Settings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _WasCastlePvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _WasVampirePvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: <>SendEventToAllUsers_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>SendEventToAllUsers_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_6
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_Settings:
		Accessibility: Public
		Return Type: ProjectM.ServerGameSettings
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048C6F60
		Ram Offset 0x1848c7b60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048C7800
		Ram Offset 0x1848c8400
		Virtual Method Slot: 13

	Method: SendEventToAllUsers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C7930
		Ram Offset 0x1848c8530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.Network.PvPToggleEvent/ToggleType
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
		File Offset 0x048C6D50
		Ram Offset 0x1848c7950
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSendEventToAllUsers_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048C7A60
		Ram Offset 0x1848c8660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
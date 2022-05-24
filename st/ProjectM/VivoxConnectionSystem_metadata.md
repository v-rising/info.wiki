Type: ProjectM.VivoxConnectionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VivoxConnectionSystem/Claims
		ProjectM.VivoxConnectionSystem/JoinClaims
		ProjectM.VivoxConnectionSystem/<>c__DisplayClass18_0
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_RejectClientLoginMessages_LambdaJob0

	Static Field: UnixEpoch
		Type: System.DateTime
		Offset in Defining Type: 0x0
		Has Default: False

	Field: vxi
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RequestUri
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerToken
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Issuer
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Secret
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AppUserId
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AppUserPwd
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VivoxDomain
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: APIEndpoint
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ChannelGuid
		Type: System.Guid
		Offset in Defining Type: 0x60
		Has Default: False

	Field: IsLoggingEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: VOIPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x71
		Has Default: False

	Field: _State
		Type: ProjectM.VivoxConnectionState
		Offset in Defining Type: 0x74
		Has Default: False

	Field: _WebRequest
		Type: UnityEngine.Networking.UnityWebRequest
		Offset in Defining Type: 0x78
		Has Default: False

	Field: VoiceProperties
		Type: VivoxUnity.Channel3DProperties
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _XmlResponse
		Type: ProjectM.VivoxXmlResponse
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>HandleClientLoginMessages_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>HandleClientLoginMessages_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>RejectClientLoginMessages_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>RejectClientLoginMessages_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x118
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A67640
		Ram Offset 0x184a68240
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A677F0
		Ram Offset 0x184a683f0
		Virtual Method Slot: 13

	Method: SecondsSinceUnixEpochPlusDuration:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04A68C70
		Ram Offset 0x184a69870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: duration
			Type: System.Nullable`1<System.TimeSpan>
			Default Value: 
	Method: HandleClientLoginMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A66CC0
		Ram Offset 0x184a678c0
		Virtual Method Slot: 65535

	Method: RejectClientLoginMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A68900
		Ram Offset 0x184a69500
		Virtual Method Slot: 65535

	Method: vxGenerateLoginToken:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04A6AAD0
		Ram Offset 0x184a6b6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: issuer
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: exp
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: vxa
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: vxi
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: f
			Type: System.String
			Default Value: 
	Method: vxGenerateJoinToken:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04A6A8E0
		Ram Offset 0x184a6b4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: issuer
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: exp
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: vxa
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: vxi
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: f
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: t
			Type: System.String
			Default Value: 
	Method: ParseXmlResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A68290
		Ram Offset 0x184a68e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: xmlData
			Type: System.String
			Default Value: 
	Method: Base64URLEncode:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04A66320
		Ram Offset 0x184a66f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: plainText
			Type: System.String
			Default Value: 
	Method: SHA256Hash:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04A68A00
		Ram Offset 0x184a69600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: secret
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetChannelSIP:
		Accessibility: Family
		Return Type: System.String
		File Offset 0x04A66BA0
		Ram Offset 0x184a677a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelType
			Type: VivoxUnity.ChannelType
			Default Value: 
		Parameter 1:
			Name: channelName
			Type: System.String
			Default Value: 
	Method: GetChannelSIP:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A66470
		Ram Offset 0x184a67070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelType
			Type: VivoxUnity.ChannelType
			Default Value: 
		Parameter 1:
			Name: issuer
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: channelName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: domain
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: channel3DProperties
			Type: VivoxUnity.Channel3DProperties
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6A7F0
		Ram Offset 0x184a6b3f0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A6A770
		Ram Offset 0x184a6b370
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__18_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A69CA0
		Ram Offset 0x184a6a8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.VivoxClientStateEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: <OnUpdate>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A640B0
		Ram Offset 0x184a64cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.VivoxClientStateEvent
			Default Value: 
	Method: <HandleClientLoginMessages>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A68D70
		Ram Offset 0x184a69970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.VivoxClientEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: <RejectClientLoginMessages>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A69E60
		Ram Offset 0x184a6aa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: clientEvent
			Type: ProjectM.Network.VivoxClientEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A66E10
		Ram Offset 0x184a67a10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A6A190
		Ram Offset 0x184a6ad90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A6A2F0
		Ram Offset 0x184a6aef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A6A480
		Ram Offset 0x184a6b080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHandleClientLoginMessages_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A6A000
		Ram Offset 0x184a6ac00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRejectClientLoginMessages_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A6A5E0
		Ram Offset 0x184a6b1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001AE5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A66DC0
		Ram Offset 0x184a679c0
		Virtual Method Slot: 65535

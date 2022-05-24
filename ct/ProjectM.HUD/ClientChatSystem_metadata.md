Type: ProjectM.UI.ClientChatSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ClientChatSystem/ChatFocusedInputContext
		ProjectM.UI.ClientChatSystem/ChatHoveredInputContext
		ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0
		ProjectM.UI.ClientChatSystem/<>c__DisplayClass31_0
		ProjectM.UI.ClientChatSystem/<>c__DisplayClass33_0
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_UpdateFilteredNames
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_ParseCommand_LambdaJob0
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ChatWindow
		Type: ProjectM.UI.HUDChatWindow
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ChatMessages
		Type: System.Collections.Generic.List`1<ProjectM.UI.ChatEntry>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _DefaultMode
		Type: ProjectM.Network.ChatMessageType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ChatMode
		Type: ProjectM.UI.ChatMode
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: _WhisperUser
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _NewMessages
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CurrentState
		Type: ProjectM.UI.ChatWindowState
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _MessageTime
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: FocusedInputContext
		Type: ProjectM.UI.ClientChatSystem/ChatFocusedInputContext
		Offset in Defining Type: 0x68
		Has Default: False

	Field: HoveredInputContext
		Type: ProjectM.UI.ClientChatSystem/ChatHoveredInputContext
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Hovered
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: InitialKillCommandTime
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _MessageTypeContexts
		Type: System.Collections.Generic.List`1<ProjectM.Network.ChatMessageType>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ServerGameBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _CachedUserNames
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.String>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>UpdateFilteredNames_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>UpdateFilteredNames_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>ParseCommand_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>ParseCommand_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _SingletonEntityQuery_ChatInputFocused_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_6
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A2590
		Ram Offset 0x1829a3790
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A2800
		Ram Offset 0x1829a3a00
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A2950
		Ram Offset 0x1829a3b50
		Virtual Method Slot: 7

	Method: IsInTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A19F0
		Ram Offset 0x1829a2bf0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029A2960
		Ram Offset 0x1829a3b60
		Virtual Method Slot: 13

	Method: UpdateNewState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A6270
		Ram Offset 0x1829a7470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.ChatWindowState
			Default Value: 
	Method: CreateSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A18B0
		Ram Offset 0x1829a2ab0
		Virtual Method Slot: 65535

	Method: RemoveSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A5060
		Ram Offset 0x1829a6260
		Virtual Method Slot: 65535

	Method: MessageTypeChatModeMatch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A1B40
		Ram Offset 0x1829a2d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
		Parameter 1:
			Name: chatMode
			Type: ProjectM.UI.ChatMode
			Default Value: 
	Method: _OnInputSubmit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A6A00
		Ram Offset 0x1829a7c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: _OnInputChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A6410
		Ram Offset 0x1829a7610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: ParseCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A3F70
		Ram Offset 0x1829a5170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: LimitString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x029A1B10
		Ram Offset 0x1829a2d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: TryGetUserNetworkIdByCharacterName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A5740
		Ram Offset 0x1829a6940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: TryGetCharacter:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A5250
		Ram Offset 0x1829a6450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetUserCharacterName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A54C0
		Ram Offset 0x1829a66c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: userName
			Type: System.String
			Default Value: 
	Method: TryGetClientUser:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A53A0
		Ram Offset 0x1829a65a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.UserClient
			Default Value: 
	Method: TryGetUser:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A59B0
		Ram Offset 0x1829a6bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: TryGetUserEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029A5690
		Ram Offset 0x1829a6890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SendChatMessageOfType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A50F0
		Ram Offset 0x1829a62f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: chatMessageType
			Type: ProjectM.Network.ChatMessageType
			Default Value: 
		Parameter 3:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: _OnInputSelect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A6910
		Ram Offset 0x1829a7b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: _OnInputDeselect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A2950
		Ram Offset 0x1829a3b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: _OnInputEndEdit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: OnInputFocusLoss:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029A2840
		Ram Offset 0x1829a3a40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A6AA0
		Ram Offset 0x1829a7ca0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x029A1B80
		Ram Offset 0x1829a2d80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateFilteredNames_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029A60E0
		Ram Offset 0x1829a72e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029A5AD0
		Ram Offset 0x1829a6cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029A5C30
		Ram Offset 0x1829a6e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForParseCommand_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029A5DC0
		Ram Offset 0x1829a6fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029A5F50
		Ram Offset 0x1829a7150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ParseCommand_LambdaJob0_RunWithoutJobSystem_0000045F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A1950
		Ram Offset 0x1829a2b50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0_RunWithoutJobSystem_00000468$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A19A0
		Ram Offset 0x1829a2ba0
		Virtual Method Slot: 65535

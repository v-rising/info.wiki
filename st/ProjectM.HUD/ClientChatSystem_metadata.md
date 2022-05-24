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
		File Offset 0x010FB730
		Ram Offset 0x1810fc330
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FB9A0
		Ram Offset 0x1810fc5a0
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FBAF0
		Ram Offset 0x1810fc6f0
		Virtual Method Slot: 7

	Method: IsInTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x010FAB90
		Ram Offset 0x1810fb790
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010FBB00
		Ram Offset 0x1810fc700
		Virtual Method Slot: 13

	Method: UpdateNewState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FF410
		Ram Offset 0x181100010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.ChatWindowState
			Default Value: 
	Method: CreateSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FAA50
		Ram Offset 0x1810fb650
		Virtual Method Slot: 65535

	Method: RemoveSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FE200
		Ram Offset 0x1810fee00
		Virtual Method Slot: 65535

	Method: MessageTypeChatModeMatch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x010FACE0
		Ram Offset 0x1810fb8e0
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
		File Offset 0x010FFBA0
		Ram Offset 0x1811007a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: _OnInputChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FF5B0
		Ram Offset 0x1811001b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: ParseCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FD110
		Ram Offset 0x1810fdd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: LimitString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x010FACB0
		Ram Offset 0x1810fb8b0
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
		File Offset 0x010FE8E0
		Ram Offset 0x1810ff4e0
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
		File Offset 0x010FE3F0
		Ram Offset 0x1810feff0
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
		File Offset 0x010FE660
		Ram Offset 0x1810ff260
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
		File Offset 0x010FE540
		Ram Offset 0x1810ff140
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
		File Offset 0x010FEB50
		Ram Offset 0x1810ff750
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
		File Offset 0x010FE830
		Ram Offset 0x1810ff430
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
		File Offset 0x010FE290
		Ram Offset 0x1810fee90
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
		File Offset 0x010FFAB0
		Ram Offset 0x1811006b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: _OnInputDeselect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FBAF0
		Ram Offset 0x1810fc6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: _OnInputEndEdit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arg0
			Type: System.String
			Default Value: 
	Method: OnInputFocusLoss:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FB9E0
		Ram Offset 0x1810fc5e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010FFC40
		Ram Offset 0x181100840
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x010FAD20
		Ram Offset 0x1810fb920
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateFilteredNames_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010FF280
		Ram Offset 0x1810ffe80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010FEC70
		Ram Offset 0x1810ff870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010FEDD0
		Ram Offset 0x1810ff9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForParseCommand_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010FEF60
		Ram Offset 0x1810ffb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010FF0F0
		Ram Offset 0x1810ffcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ParseCommand_LambdaJob0_RunWithoutJobSystem_0000045F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010FAAF0
		Ram Offset 0x1810fb6f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0_RunWithoutJobSystem_00000468$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010FAB40
		Ram Offset 0x1810fb740
		Virtual Method Slot: 65535

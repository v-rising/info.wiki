Type: Epic.OnlineServices.Bindings:
	Base Class: 
		System.Object

	Interfaces:

	Method: EOS_Achievements_AddNotifyAchievementsUnlocked:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x0479FD40
		Ram Offset 0x1847a0940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInternal
			Default Value: 
	Method: EOS_Achievements_AddNotifyAchievementsUnlockedV2:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x0479FC90
		Ram Offset 0x1847a0890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Internal
			Default Value: 
	Method: EOS_Achievements_CopyAchievementDefinitionByAchievementId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0479FDF0
		Ram Offset 0x1847a09f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyAchievementDefinitionByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0479FE90
		Ram Offset 0x1847a0a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0479FF30
		Ram Offset 0x1847a0b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyAchievementDefinitionV2ByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0479FFD0
		Ram Offset 0x1847a0bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyPlayerAchievementByAchievementId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0070
		Ram Offset 0x1847a0c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAchievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyPlayerAchievementByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0110
		Ram Offset 0x1847a0d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAchievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyUnlockedAchievementByAchievementId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A01B0
		Ram Offset 0x1847a0db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAchievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_CopyUnlockedAchievementByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0250
		Ram Offset 0x1847a0e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAchievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_DefinitionV2_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A02F0
		Ram Offset 0x1847a0ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_Definition_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0370
		Ram Offset 0x1847a0f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_GetAchievementDefinitionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A03F0
		Ram Offset 0x1847a0ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_GetPlayerAchievementCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A0480
		Ram Offset 0x1847a1080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_GetUnlockedAchievementCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A0510
		Ram Offset 0x1847a1110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_PlayerAchievement_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A05A0
		Ram Offset 0x1847a11a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_QueryDefinitions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0620
		Ram Offset 0x1847a1220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInternal
			Default Value: 
	Method: EOS_Achievements_QueryPlayerAchievements:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A06D0
		Ram Offset 0x1847a12d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInternal
			Default Value: 
	Method: EOS_Achievements_RemoveNotifyAchievementsUnlocked:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0780
		Ram Offset 0x1847a1380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Achievements_UnlockAchievements:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0810
		Ram Offset 0x1847a1410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInternal
			Default Value: 
	Method: EOS_Achievements_UnlockedAchievement_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A08C0
		Ram Offset 0x1847a14c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_CopyInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0940
		Ram Offset 0x1847a1540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outActiveSessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_GetRegisteredPlayerByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A09E0
		Ram Offset 0x1847a15e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_GetRegisteredPlayerCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A0A70
		Ram Offset 0x1847a1670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_Info_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0B00
		Ram Offset 0x1847a1700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: activeSessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A0B80
		Ram Offset 0x1847a1780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: activeSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_AddExternalIntegrityCatalog:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0C00
		Ram Offset 0x1847a1800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_AddNotifyMessageToPeer:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A0C90
		Ram Offset 0x1847a1890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatClient_AddNotifyMessageToServer:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A0D40
		Ram Offset 0x1847a1940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatClient_AddNotifyPeerActionRequired:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A0DF0
		Ram Offset 0x1847a19f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatClient_AddNotifyPeerAuthStatusChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A0EA0
		Ram Offset 0x1847a1aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatClient_BeginSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0F50
		Ram Offset 0x1847a1b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_EndSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A0FE0
		Ram Offset 0x1847a1be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_GetProtectMessageOutputLength:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1070
		Ram Offset 0x1847a1c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBufferSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatClient_PollStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1110
		Ram Offset 0x1847a1d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outViolationType
			Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType
			Default Value: 
		Parameter 3:
			Name: outMessage
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_ProtectMessage:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A11C0
		Ram Offset 0x1847a1dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outBytesWritten
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatClient_ReceiveMessageFromPeer:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1270
		Ram Offset 0x1847a1e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_ReceiveMessageFromServer:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1300
		Ram Offset 0x1847a1f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_RegisterPeer:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1390
		Ram Offset 0x1847a1f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_RemoveNotifyMessageToPeer:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A1420
		Ram Offset 0x1847a2020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatClient_RemoveNotifyMessageToServer:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A14B0
		Ram Offset 0x1847a20b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatClient_RemoveNotifyPeerActionRequired:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A1540
		Ram Offset 0x1847a2140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatClient_RemoveNotifyPeerAuthStatusChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A15D0
		Ram Offset 0x1847a21d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatClient_UnprotectMessage:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1660
		Ram Offset 0x1847a2260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outBytesWritten
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatClient_UnregisterPeer:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1710
		Ram Offset 0x1847a2310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_AddNotifyClientActionRequired:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A17A0
		Ram Offset 0x1847a23a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatServer_AddNotifyClientAuthStatusChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A1850
		Ram Offset 0x1847a2450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatServer_AddNotifyMessageToClient:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A1900
		Ram Offset 0x1847a2500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallbackInternal
			Default Value: 
	Method: EOS_AntiCheatServer_BeginSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A19B0
		Ram Offset 0x1847a25b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_EndSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1A40
		Ram Offset 0x1847a2640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_GetProtectMessageOutputLength:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1AD0
		Ram Offset 0x1847a26d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBufferSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatServer_LogEvent:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1B70
		Ram Offset 0x1847a2770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogGameRoundEnd:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1C00
		Ram Offset 0x1847a2800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogGameRoundStart:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1C90
		Ram Offset 0x1847a2890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerDespawn:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1D20
		Ram Offset 0x1847a2920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerRevive:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1DB0
		Ram Offset 0x1847a29b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerSpawn:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1E40
		Ram Offset 0x1847a2a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerTakeDamage:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1ED0
		Ram Offset 0x1847a2ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerTick:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1F60
		Ram Offset 0x1847a2b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerUseAbility:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A1FF0
		Ram Offset 0x1847a2bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_LogPlayerUseWeapon:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2080
		Ram Offset 0x1847a2c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_ProtectMessage:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2110
		Ram Offset 0x1847a2d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outBytesWritten
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatServer_ReceiveMessageFromClient:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A21C0
		Ram Offset 0x1847a2dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_RegisterClient:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2250
		Ram Offset 0x1847a2e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_RegisterEvent:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A22E0
		Ram Offset 0x1847a2ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_RemoveNotifyClientActionRequired:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2370
		Ram Offset 0x1847a2f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatServer_RemoveNotifyClientAuthStatusChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2400
		Ram Offset 0x1847a3000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatServer_RemoveNotifyMessageToClient:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2490
		Ram Offset 0x1847a3090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_AntiCheatServer_SetClientDetails:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2520
		Ram Offset 0x1847a3120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_SetClientNetworkState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A25B0
		Ram Offset 0x1847a31b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_SetGameSessionId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2640
		Ram Offset 0x1847a3240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatServer_UnprotectMessage:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A26D0
		Ram Offset 0x1847a32d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outBytesWritten
			Type: System.UInt32
			Default Value: 
	Method: EOS_AntiCheatServer_UnregisterClient:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2780
		Ram Offset 0x1847a3380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_AddNotifyLoginStatusChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A2810
		Ram Offset 0x1847a3410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notification
			Type: Epic.OnlineServices.Auth.OnLoginStatusChangedCallbackInternal
			Default Value: 
	Method: EOS_Auth_CopyIdToken:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A28C0
		Ram Offset 0x1847a34c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outIdToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_CopyUserAuthToken:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2960
		Ram Offset 0x1847a3560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outUserAuthToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_DeletePersistentAuth:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2A10
		Ram Offset 0x1847a3610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnDeletePersistentAuthCallbackInternal
			Default Value: 
	Method: EOS_Auth_GetLoggedInAccountByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A2AC0
		Ram Offset 0x1847a36c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: EOS_Auth_GetLoggedInAccountsCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A2B50
		Ram Offset 0x1847a3750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_GetLoginStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x047A2BD0
		Ram Offset 0x1847a37d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_GetMergedAccountByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A2C60
		Ram Offset 0x1847a3860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: EOS_Auth_GetMergedAccountsCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A2D00
		Ram Offset 0x1847a3900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_GetSelectedAccountId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A2D90
		Ram Offset 0x1847a3990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSelectedAccountId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_IdToken_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2E30
		Ram Offset 0x1847a3a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_LinkAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2EB0
		Ram Offset 0x1847a3ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLinkAccountCallbackInternal
			Default Value: 
	Method: EOS_Auth_Login:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A2F60
		Ram Offset 0x1847a3b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLoginCallbackInternal
			Default Value: 
	Method: EOS_Auth_Logout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3010
		Ram Offset 0x1847a3c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnLogoutCallbackInternal
			Default Value: 
	Method: EOS_Auth_QueryIdToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A30C0
		Ram Offset 0x1847a3cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnQueryIdTokenCallbackInternal
			Default Value: 
	Method: EOS_Auth_RemoveNotifyLoginStatusChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3170
		Ram Offset 0x1847a3d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Auth_Token_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3200
		Ram Offset 0x1847a3e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_VerifyIdToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3280
		Ram Offset 0x1847a3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnVerifyIdTokenCallbackInternal
			Default Value: 
	Method: EOS_Auth_VerifyUserAuth:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3330
		Ram Offset 0x1847a3f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Auth.OnVerifyUserAuthCallbackInternal
			Default Value: 
	Method: EOS_ByteArray_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A33E0
		Ram Offset 0x1847a3fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: byteArray
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.UInt32
			Default Value: 
	Method: EOS_Connect_AddNotifyAuthExpiration:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A3480
		Ram Offset 0x1847a4080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notification
			Type: Epic.OnlineServices.Connect.OnAuthExpirationCallbackInternal
			Default Value: 
	Method: EOS_Connect_AddNotifyLoginStatusChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A3530
		Ram Offset 0x1847a4130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notification
			Type: Epic.OnlineServices.Connect.OnLoginStatusChangedCallbackInternal
			Default Value: 
	Method: EOS_Connect_CopyIdToken:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A35E0
		Ram Offset 0x1847a41e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outIdToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_CopyProductUserExternalAccountByAccountId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A3680
		Ram Offset 0x1847a4280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_CopyProductUserExternalAccountByAccountType:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A3720
		Ram Offset 0x1847a4320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_CopyProductUserExternalAccountByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A37C0
		Ram Offset 0x1847a43c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_CopyProductUserInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A3860
		Ram Offset 0x1847a4460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_CreateDeviceId:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3900
		Ram Offset 0x1847a4500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnCreateDeviceIdCallbackInternal
			Default Value: 
	Method: EOS_Connect_CreateUser:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A39B0
		Ram Offset 0x1847a45b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnCreateUserCallbackInternal
			Default Value: 
	Method: EOS_Connect_DeleteDeviceId:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3A60
		Ram Offset 0x1847a4660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnDeleteDeviceIdCallbackInternal
			Default Value: 
	Method: EOS_Connect_ExternalAccountInfo_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3B10
		Ram Offset 0x1847a4710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetExternalAccountMapping:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A3B90
		Ram Offset 0x1847a4790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetLoggedInUserByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A3C20
		Ram Offset 0x1847a4820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: EOS_Connect_GetLoggedInUsersCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A3CB0
		Ram Offset 0x1847a48b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetLoginStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x047A3D30
		Ram Offset 0x1847a4930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetProductUserExternalAccountCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A3DC0
		Ram Offset 0x1847a49c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetProductUserIdMapping:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A3E50
		Ram Offset 0x1847a4a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Connect_IdToken_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3F00
		Ram Offset 0x1847a4b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_LinkAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A3F80
		Ram Offset 0x1847a4b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnLinkAccountCallbackInternal
			Default Value: 
	Method: EOS_Connect_Login:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4030
		Ram Offset 0x1847a4c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnLoginCallbackInternal
			Default Value: 
	Method: EOS_Connect_QueryExternalAccountMappings:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A40E0
		Ram Offset 0x1847a4ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallbackInternal
			Default Value: 
	Method: EOS_Connect_QueryProductUserIdMappings:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4190
		Ram Offset 0x1847a4d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallbackInternal
			Default Value: 
	Method: EOS_Connect_RemoveNotifyAuthExpiration:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4240
		Ram Offset 0x1847a4e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Connect_RemoveNotifyLoginStatusChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A42D0
		Ram Offset 0x1847a4ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Connect_TransferDeviceIdAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4360
		Ram Offset 0x1847a4f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallbackInternal
			Default Value: 
	Method: EOS_Connect_UnlinkAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4410
		Ram Offset 0x1847a5010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnUnlinkAccountCallbackInternal
			Default Value: 
	Method: EOS_Connect_VerifyIdToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A44C0
		Ram Offset 0x1847a50c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Connect.OnVerifyIdTokenCallbackInternal
			Default Value: 
	Method: EOS_ContinuanceToken_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4570
		Ram Offset 0x1847a5170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: continuanceToken
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_CustomInvites_AddNotifyCustomInviteAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A4610
		Ram Offset 0x1847a5210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInternal
			Default Value: 
	Method: EOS_CustomInvites_AddNotifyCustomInviteReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A46C0
		Ram Offset 0x1847a52c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInternal
			Default Value: 
	Method: EOS_CustomInvites_FinalizeInvite:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4770
		Ram Offset 0x1847a5370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_CustomInvites_RemoveNotifyCustomInviteAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4800
		Ram Offset 0x1847a5400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_CustomInvites_RemoveNotifyCustomInviteReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4890
		Ram Offset 0x1847a5490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_CustomInvites_SendCustomInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4920
		Ram Offset 0x1847a5520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallbackInternal
			Default Value: 
	Method: EOS_CustomInvites_SetCustomInvite:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A49D0
		Ram Offset 0x1847a55d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EResult_IsOperationComplete:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A4A60
		Ram Offset 0x1847a5660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: EOS_EResult_ToString:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A4AE0
		Ram Offset 0x1847a56e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: EOS_Ecom_CatalogItem_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4B60
		Ram Offset 0x1847a5760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogItem
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CatalogOffer_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4BE0
		Ram Offset 0x1847a57e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogOffer
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CatalogRelease_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4C60
		Ram Offset 0x1847a5860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogRelease
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_Checkout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A4CE0
		Ram Offset 0x1847a58e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnCheckoutCallbackInternal
			Default Value: 
	Method: EOS_Ecom_CopyEntitlementById:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4D90
		Ram Offset 0x1847a5990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outEntitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyEntitlementByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4E30
		Ram Offset 0x1847a5a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outEntitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyEntitlementByNameAndIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4ED0
		Ram Offset 0x1847a5ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outEntitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyItemById:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A4F70
		Ram Offset 0x1847a5b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outItem
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyItemImageInfoByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5010
		Ram Offset 0x1847a5c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outImageInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyItemReleaseByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A50B0
		Ram Offset 0x1847a5cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outRelease
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyOfferById:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5150
		Ram Offset 0x1847a5d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outOffer
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyOfferByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A51F0
		Ram Offset 0x1847a5df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outOffer
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyOfferImageInfoByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5290
		Ram Offset 0x1847a5e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outImageInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyOfferItemByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5330
		Ram Offset 0x1847a5f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outItem
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyTransactionById:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A53D0
		Ram Offset 0x1847a5fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outTransaction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CopyTransactionByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5470
		Ram Offset 0x1847a6070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outTransaction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_Entitlement_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5510
		Ram Offset 0x1847a6110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetEntitlementsByNameCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5590
		Ram Offset 0x1847a6190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetEntitlementsCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5620
		Ram Offset 0x1847a6220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetItemImageInfoCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A56B0
		Ram Offset 0x1847a62b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetItemReleaseCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5740
		Ram Offset 0x1847a6340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetOfferCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A57D0
		Ram Offset 0x1847a63d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetOfferImageInfoCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5860
		Ram Offset 0x1847a6460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetOfferItemCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A58F0
		Ram Offset 0x1847a64f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetTransactionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5980
		Ram Offset 0x1847a6580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_KeyImageInfo_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5A10
		Ram Offset 0x1847a6610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyImageInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_QueryEntitlements:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5A90
		Ram Offset 0x1847a6690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnQueryEntitlementsCallbackInternal
			Default Value: 
	Method: EOS_Ecom_QueryOffers:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5B40
		Ram Offset 0x1847a6740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnQueryOffersCallbackInternal
			Default Value: 
	Method: EOS_Ecom_QueryOwnership:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5CA0
		Ram Offset 0x1847a68a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnQueryOwnershipCallbackInternal
			Default Value: 
	Method: EOS_Ecom_QueryOwnershipToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5BF0
		Ram Offset 0x1847a67f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallbackInternal
			Default Value: 
	Method: EOS_Ecom_RedeemEntitlements:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5D50
		Ram Offset 0x1847a6950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallbackInternal
			Default Value: 
	Method: EOS_Ecom_Transaction_CopyEntitlementByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5E00
		Ram Offset 0x1847a6a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outEntitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_Transaction_GetEntitlementsCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A5EA0
		Ram Offset 0x1847a6aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_Transaction_GetTransactionId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A5F30
		Ram Offset 0x1847a6b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Ecom_Transaction_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A5FD0
		Ram Offset 0x1847a6bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transaction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_FromString:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A6050
		Ram Offset 0x1847a6c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountIdString
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_IsValid:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A60D0
		Ram Offset 0x1847a6cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A6150
		Ram Offset 0x1847a6d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Friends_AcceptInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A61F0
		Ram Offset 0x1847a6df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnAcceptInviteCallbackInternal
			Default Value: 
	Method: EOS_Friends_AddNotifyFriendsUpdate:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A62A0
		Ram Offset 0x1847a6ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: friendsUpdateHandler
			Type: Epic.OnlineServices.Friends.OnFriendsUpdateCallbackInternal
			Default Value: 
	Method: EOS_Friends_GetFriendAtIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A6350
		Ram Offset 0x1847a6f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Friends_GetFriendsCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A63E0
		Ram Offset 0x1847a6fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Friends_GetStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Friends.FriendsStatus
		File Offset 0x047A6470
		Ram Offset 0x1847a7070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Friends_QueryFriends:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6500
		Ram Offset 0x1847a7100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnQueryFriendsCallbackInternal
			Default Value: 
	Method: EOS_Friends_RejectInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A65B0
		Ram Offset 0x1847a71b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnRejectInviteCallbackInternal
			Default Value: 
	Method: EOS_Friends_RemoveNotifyFriendsUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6660
		Ram Offset 0x1847a7260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Friends_SendInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A66F0
		Ram Offset 0x1847a72f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Friends.OnSendInviteCallbackInternal
			Default Value: 
	Method: EOS_Initialize:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A67A0
		Ram Offset 0x1847a73a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_AddNotifyPermissionsUpdateReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A6820
		Ram Offset 0x1847a7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallbackInternal
			Default Value: 
	Method: EOS_KWS_CopyPermissionByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A68D0
		Ram Offset 0x1847a74d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPermission
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_CreateUser:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6970
		Ram Offset 0x1847a7570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnCreateUserCallbackInternal
			Default Value: 
	Method: EOS_KWS_GetPermissionByKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A6A20
		Ram Offset 0x1847a7620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPermission
			Type: Epic.OnlineServices.KWS.KWSPermissionStatus
			Default Value: 
	Method: EOS_KWS_GetPermissionsCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047A6AC0
		Ram Offset 0x1847a76c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_PermissionStatus_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6B50
		Ram Offset 0x1847a7750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: permissionStatus
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_QueryAgeGate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6BD0
		Ram Offset 0x1847a77d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnQueryAgeGateCallbackInternal
			Default Value: 
	Method: EOS_KWS_QueryPermissions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6C80
		Ram Offset 0x1847a7880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnQueryPermissionsCallbackInternal
			Default Value: 
	Method: EOS_KWS_RemoveNotifyPermissionsUpdateReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6D30
		Ram Offset 0x1847a7930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_KWS_RequestPermissions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6DC0
		Ram Offset 0x1847a79c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnRequestPermissionsCallbackInternal
			Default Value: 
	Method: EOS_KWS_UpdateParentEmail:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A6E70
		Ram Offset 0x1847a7a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnUpdateParentEmailCallbackInternal
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardDefinitionByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A6F20
		Ram Offset 0x1847a7b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A6FC0
		Ram Offset 0x1847a7bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardRecordByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7060
		Ram Offset 0x1847a7c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardRecord
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardRecordByUserId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7100
		Ram Offset 0x1847a7d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardRecord
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardUserScoreByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A71A0
		Ram Offset 0x1847a7da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardUserScore
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_CopyLeaderboardUserScoreByUserId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7240
		Ram Offset 0x1847a7e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLeaderboardUserScore
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_Definition_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A72E0
		Ram Offset 0x1847a7ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_GetLeaderboardDefinitionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A7360
		Ram Offset 0x1847a7f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_GetLeaderboardRecordCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A73F0
		Ram Offset 0x1847a7ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_GetLeaderboardUserScoreCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A7480
		Ram Offset 0x1847a8080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_LeaderboardDefinition_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7510
		Ram Offset 0x1847a8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_LeaderboardRecord_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7590
		Ram Offset 0x1847a8190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardRecord
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_LeaderboardUserScore_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7610
		Ram Offset 0x1847a8210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardUserScore
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_QueryLeaderboardDefinitions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7690
		Ram Offset 0x1847a8290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal
			Default Value: 
	Method: EOS_Leaderboards_QueryLeaderboardRanks:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7740
		Ram Offset 0x1847a8340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInternal
			Default Value: 
	Method: EOS_Leaderboards_QueryLeaderboardUserScores:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A77F0
		Ram Offset 0x1847a83f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInternal
			Default Value: 
	Method: EOS_LobbyDetails_CopyAttributeByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A78A0
		Ram Offset 0x1847a84a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_CopyAttributeByKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7940
		Ram Offset 0x1847a8540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_CopyInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A79E0
		Ram Offset 0x1847a85e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyDetailsInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_CopyMemberAttributeByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7A80
		Ram Offset 0x1847a8680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_CopyMemberAttributeByKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7B20
		Ram Offset 0x1847a8720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_GetAttributeCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A7BC0
		Ram Offset 0x1847a87c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_GetLobbyOwner:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A7C50
		Ram Offset 0x1847a8850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_GetMemberAttributeCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A7CE0
		Ram Offset 0x1847a88e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_GetMemberByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047A7D70
		Ram Offset 0x1847a8970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_GetMemberCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A7E00
		Ram Offset 0x1847a8a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_Info_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7E90
		Ram Offset 0x1847a8a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyDetailsInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A7F10
		Ram Offset 0x1847a8b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_AddAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A7F90
		Ram Offset 0x1847a8b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_AddMemberAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8020
		Ram Offset 0x1847a8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A80B0
		Ram Offset 0x1847a8cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_RemoveAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8130
		Ram Offset 0x1847a8d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_RemoveMemberAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A81C0
		Ram Offset 0x1847a8dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_SetBucketId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8250
		Ram Offset 0x1847a8e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_SetInvitesAllowed:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A82E0
		Ram Offset 0x1847a8ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_SetMaxMembers:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8370
		Ram Offset 0x1847a8f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_SetPermissionLevel:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8400
		Ram Offset 0x1847a9000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_CopySearchResultByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8490
		Ram Offset 0x1847a9090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyDetailsHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_Find:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A8530
		Ram Offset 0x1847a9130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.LobbySearchOnFindCallbackInternal
			Default Value: 
	Method: EOS_LobbySearch_GetSearchResultCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A85E0
		Ram Offset 0x1847a91e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A8670
		Ram Offset 0x1847a9270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbySearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_RemoveParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A86F0
		Ram Offset 0x1847a92f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_SetLobbyId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8780
		Ram Offset 0x1847a9380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_SetMaxResults:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8810
		Ram Offset 0x1847a9410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_SetParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A88A0
		Ram Offset 0x1847a94a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_SetTargetUserId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8930
		Ram Offset 0x1847a9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_AddNotifyJoinLobbyAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A89C0
		Ram Offset 0x1847a95c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyLobbyInviteAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8A70
		Ram Offset 0x1847a9670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyLobbyInviteReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8B20
		Ram Offset 0x1847a9720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyLobbyMemberStatusReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8BD0
		Ram Offset 0x1847a97d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyLobbyMemberUpdateReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8C80
		Ram Offset 0x1847a9880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyLobbyUpdateReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8D30
		Ram Offset 0x1847a9930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_AddNotifyRTCRoomConnectionChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047A8DE0
		Ram Offset 0x1847a99e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallbackInternal
			Default Value: 
	Method: EOS_Lobby_Attribute_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A8E90
		Ram Offset 0x1847a9a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_CopyLobbyDetailsHandle:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A9050
		Ram Offset 0x1847a9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyDetailsHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_CopyLobbyDetailsHandleByInviteId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8F10
		Ram Offset 0x1847a9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyDetailsHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_CopyLobbyDetailsHandleByUiEventId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A8FB0
		Ram Offset 0x1847a9bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyDetailsHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_CreateLobby:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9190
		Ram Offset 0x1847a9d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnCreateLobbyCallbackInternal
			Default Value: 
	Method: EOS_Lobby_CreateLobbySearch:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A90F0
		Ram Offset 0x1847a9cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbySearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_DestroyLobby:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9240
		Ram Offset 0x1847a9e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnDestroyLobbyCallbackInternal
			Default Value: 
	Method: EOS_Lobby_GetInviteCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047A92F0
		Ram Offset 0x1847a9ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_GetInviteIdByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A9380
		Ram Offset 0x1847a9f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Lobby_GetRTCRoomName:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A9430
		Ram Offset 0x1847aa030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.UInt32
			Default Value: 
	Method: EOS_Lobby_IsRTCRoomConnected:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A94E0
		Ram Offset 0x1847aa0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: bOutIsConnected
			Type: System.Int32
			Default Value: 
	Method: EOS_Lobby_JoinLobby:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9580
		Ram Offset 0x1847aa180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnJoinLobbyCallbackInternal
			Default Value: 
	Method: EOS_Lobby_KickMember:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9630
		Ram Offset 0x1847aa230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnKickMemberCallbackInternal
			Default Value: 
	Method: EOS_Lobby_LeaveLobby:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A96E0
		Ram Offset 0x1847aa2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnLeaveLobbyCallbackInternal
			Default Value: 
	Method: EOS_Lobby_PromoteMember:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9790
		Ram Offset 0x1847aa390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnPromoteMemberCallbackInternal
			Default Value: 
	Method: EOS_Lobby_QueryInvites:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9840
		Ram Offset 0x1847aa440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnQueryInvitesCallbackInternal
			Default Value: 
	Method: EOS_Lobby_RejectInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A98F0
		Ram Offset 0x1847aa4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnRejectInviteCallbackInternal
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyJoinLobbyAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A99A0
		Ram Offset 0x1847aa5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyLobbyInviteAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9A30
		Ram Offset 0x1847aa630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyLobbyInviteReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9AC0
		Ram Offset 0x1847aa6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyLobbyMemberStatusReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9B50
		Ram Offset 0x1847aa750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyLobbyMemberUpdateReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9BE0
		Ram Offset 0x1847aa7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyLobbyUpdateReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9C70
		Ram Offset 0x1847aa870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_RemoveNotifyRTCRoomConnectionChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9D00
		Ram Offset 0x1847aa900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Lobby_SendInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9D90
		Ram Offset 0x1847aa990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnSendInviteCallbackInternal
			Default Value: 
	Method: EOS_Lobby_UpdateLobby:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047A9EE0
		Ram Offset 0x1847aaae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Lobby.OnUpdateLobbyCallbackInternal
			Default Value: 
	Method: EOS_Lobby_UpdateLobbyModification:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A9E40
		Ram Offset 0x1847aaa40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outLobbyModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Logging_SetCallback:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047A9F90
		Ram Offset 0x1847aab90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: Epic.OnlineServices.Logging.LogMessageFuncInternal
			Default Value: 
	Method: EOS_Logging_SetLogLevel:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA020
		Ram Offset 0x1847aac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logCategory
			Type: Epic.OnlineServices.Logging.LogCategory
			Default Value: 
		Parameter 1:
			Name: logLevel
			Type: Epic.OnlineServices.Logging.LogLevel
			Default Value: 
	Method: EOS_Metrics_BeginPlayerSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA0B0
		Ram Offset 0x1847aacb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Metrics_EndPlayerSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA140
		Ram Offset 0x1847aad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Mods_CopyModInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA1D0
		Ram Offset 0x1847aadd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outEnumeratedMods
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Mods_EnumerateMods:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AA270
		Ram Offset 0x1847aae70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnEnumerateModsCallbackInternal
			Default Value: 
	Method: EOS_Mods_InstallMod:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AA320
		Ram Offset 0x1847aaf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnInstallModCallbackInternal
			Default Value: 
	Method: EOS_Mods_ModInfo_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AA3D0
		Ram Offset 0x1847aafd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Mods_UninstallMod:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AA450
		Ram Offset 0x1847ab050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnUninstallModCallbackInternal
			Default Value: 
	Method: EOS_Mods_UpdateMod:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AA500
		Ram Offset 0x1847ab100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnUpdateModCallbackInternal
			Default Value: 
	Method: EOS_P2P_AcceptConnection:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA5B0
		Ram Offset 0x1847ab1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_AddNotifyIncomingPacketQueueFull:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AA640
		Ram Offset 0x1847ab240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: incomingPacketQueueFullHandler
			Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallbackInternal
			Default Value: 
	Method: EOS_P2P_AddNotifyPeerConnectionClosed:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AA6F0
		Ram Offset 0x1847ab2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: connectionClosedHandler
			Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallbackInternal
			Default Value: 
	Method: EOS_P2P_AddNotifyPeerConnectionEstablished:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AA7A0
		Ram Offset 0x1847ab3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: connectionEstablishedHandler
			Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallbackInternal
			Default Value: 
	Method: EOS_P2P_AddNotifyPeerConnectionRequest:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AA850
		Ram Offset 0x1847ab450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: connectionRequestHandler
			Type: Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallbackInternal
			Default Value: 
	Method: EOS_P2P_ClearPacketQueue:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA900
		Ram Offset 0x1847ab500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_CloseConnection:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AA990
		Ram Offset 0x1847ab590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_CloseConnections:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAA20
		Ram Offset 0x1847ab620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_GetNATType:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAAB0
		Ram Offset 0x1847ab6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outNATType
			Type: Epic.OnlineServices.P2P.NATType
			Default Value: 
	Method: EOS_P2P_GetNextReceivedPacketSize:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAB50
		Ram Offset 0x1847ab750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPacketSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: EOS_P2P_GetPacketQueueInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AABF0
		Ram Offset 0x1847ab7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPacketQueueInfo
			Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal
			Default Value: 
	Method: EOS_P2P_GetPortRange:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAC90
		Ram Offset 0x1847ab890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPort
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: outNumAdditionalPortsToTry
			Type: System.UInt16
			Default Value: 
	Method: EOS_P2P_GetRelayControl:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAD40
		Ram Offset 0x1847ab940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outRelayControl
			Type: Epic.OnlineServices.P2P.RelayControl
			Default Value: 
	Method: EOS_P2P_QueryNATType:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AADE0
		Ram Offset 0x1847ab9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallbackInternal
			Default Value: 
	Method: EOS_P2P_ReceivePacket:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AAE90
		Ram Offset 0x1847aba90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPeerId
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outSocketId
			Type: Epic.OnlineServices.P2P.SocketIdInternal
			Default Value: 
		Parameter 4:
			Name: outChannel
			Type: System.Byte
			Default Value: 
		Parameter 5:
			Name: outData
			Type: System.IntPtr
			Default Value: 
		Parameter 6:
			Name: outBytesWritten
			Type: System.UInt32
			Default Value: 
	Method: EOS_P2P_RemoveNotifyIncomingPacketQueueFull:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AAFD0
		Ram Offset 0x1847abbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_P2P_RemoveNotifyPeerConnectionClosed:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AB060
		Ram Offset 0x1847abc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_P2P_RemoveNotifyPeerConnectionEstablished:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AB0F0
		Ram Offset 0x1847abcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_P2P_RemoveNotifyPeerConnectionRequest:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AB180
		Ram Offset 0x1847abd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_P2P_SendPacket:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB210
		Ram Offset 0x1847abe10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_SetPacketQueueSize:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB2A0
		Ram Offset 0x1847abea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_SetPortRange:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB330
		Ram Offset 0x1847abf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_P2P_SetRelayControl:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB3C0
		Ram Offset 0x1847abfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_CheckForLauncherAndRestart:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB450
		Ram Offset 0x1847ac050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_Create:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB4D0
		Ram Offset 0x1847ac0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAchievementsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB550
		Ram Offset 0x1847ac150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetActiveCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB5D0
		Ram Offset 0x1847ac1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Platform_GetActiveLocaleCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AB680
		Ram Offset 0x1847ac280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localUserId
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Platform_GetAntiCheatClientInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB730
		Ram Offset 0x1847ac330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAntiCheatServerInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB7B0
		Ram Offset 0x1847ac3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAuthInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB830
		Ram Offset 0x1847ac430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetConnectInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB8B0
		Ram Offset 0x1847ac4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetCustomInvitesInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB930
		Ram Offset 0x1847ac530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetEcomInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AB9B0
		Ram Offset 0x1847ac5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetFriendsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABA30
		Ram Offset 0x1847ac630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetKWSInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABAB0
		Ram Offset 0x1847ac6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetLeaderboardsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABB30
		Ram Offset 0x1847ac730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetLobbyInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABBB0
		Ram Offset 0x1847ac7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetMetricsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABC30
		Ram Offset 0x1847ac830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetModsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABCB0
		Ram Offset 0x1847ac8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetOverrideCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ABD30
		Ram Offset 0x1847ac930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Platform_GetOverrideLocaleCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ABDD0
		Ram Offset 0x1847ac9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Platform_GetP2PInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABE70
		Ram Offset 0x1847aca70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetPlayerDataStorageInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABEF0
		Ram Offset 0x1847acaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetPresenceInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABF70
		Ram Offset 0x1847acb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetProgressionSnapshotInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ABFF0
		Ram Offset 0x1847acbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetRTCAdminInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC070
		Ram Offset 0x1847acc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetRTCInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC0F0
		Ram Offset 0x1847accf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetReportsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC170
		Ram Offset 0x1847acd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetSanctionsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC1F0
		Ram Offset 0x1847acdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetSessionsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC270
		Ram Offset 0x1847ace70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetStatsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC2F0
		Ram Offset 0x1847acef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetTitleStorageInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC370
		Ram Offset 0x1847acf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetUIInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC3F0
		Ram Offset 0x1847acff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetUserInfoInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AC470
		Ram Offset 0x1847ad070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AC4F0
		Ram Offset 0x1847ad0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_SetOverrideCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC570
		Ram Offset 0x1847ad170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: newCountryCode
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_SetOverrideLocaleCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC600
		Ram Offset 0x1847ad200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: newLocaleCode
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_Tick:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AC690
		Ram Offset 0x1847ad290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_CancelRequest:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC710
		Ram Offset 0x1847ad310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_GetFileRequestState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC790
		Ram Offset 0x1847ad390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_GetFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC810
		Ram Offset 0x1847ad410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: filenameStringBufferSizeBytes
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: outStringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outStringLength
			Type: System.Int32
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AC8B0
		Ram Offset 0x1847ad4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerDataStorageFileTransferHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_CopyFileMetadataAtIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC930
		Ram Offset 0x1847ad530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: copyFileMetadataOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_CopyFileMetadataByFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AC9D0
		Ram Offset 0x1847ad5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: copyFileMetadataOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_DeleteCache:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ACA70
		Ram Offset 0x1847ad670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_DeleteFile:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ACB20
		Ram Offset 0x1847ad720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: deleteOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_DuplicateFile:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ACBD0
		Ram Offset 0x1847ad7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: duplicateOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_FileMetadata_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ACC80
		Ram Offset 0x1847ad880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_GetFileMetadataCount:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ACD00
		Ram Offset 0x1847ad900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: getFileMetadataCountOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outFileMetadataCount
			Type: System.Int32
			Default Value: 
	Method: EOS_PlayerDataStorage_QueryFile:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ACE50
		Ram Offset 0x1847ada50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: queryFileOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_QueryFileList:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ACDA0
		Ram Offset 0x1847ad9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: queryFileListOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_ReadFile:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ACF00
		Ram Offset 0x1847adb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: readOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_PlayerDataStorage_WriteFile:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ACFB0
		Ram Offset 0x1847adbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: writeOptions
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_PresenceModification_DeleteData:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD060
		Ram Offset 0x1847adc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD0F0
		Ram Offset 0x1847adcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: presenceModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_SetData:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD170
		Ram Offset 0x1847add70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_SetJoinInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD200
		Ram Offset 0x1847ade00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_SetRawRichText:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD290
		Ram Offset 0x1847ade90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_SetStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD320
		Ram Offset 0x1847adf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_AddNotifyJoinGameAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AD3B0
		Ram Offset 0x1847adfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Presence.OnJoinGameAcceptedCallbackInternal
			Default Value: 
	Method: EOS_Presence_AddNotifyOnPresenceChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AD460
		Ram Offset 0x1847ae060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationHandler
			Type: Epic.OnlineServices.Presence.OnPresenceChangedCallbackInternal
			Default Value: 
	Method: EOS_Presence_CopyPresence:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD510
		Ram Offset 0x1847ae110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPresence
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_CreatePresenceModification:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD5B0
		Ram Offset 0x1847ae1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outPresenceModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_GetJoinInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AD650
		Ram Offset 0x1847ae250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Presence_HasPresence:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047AD700
		Ram Offset 0x1847ae300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_Info_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD790
		Ram Offset 0x1847ae390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: presenceInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_QueryPresence:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD810
		Ram Offset 0x1847ae410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallbackInternal
			Default Value: 
	Method: EOS_Presence_RemoveNotifyJoinGameAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD8C0
		Ram Offset 0x1847ae4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Presence_RemoveNotifyOnPresenceChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD950
		Ram Offset 0x1847ae550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Presence_SetPresence:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AD9E0
		Ram Offset 0x1847ae5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Presence.SetPresenceCompleteCallbackInternal
			Default Value: 
	Method: EOS_ProductUserId_FromString:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047ADA90
		Ram Offset 0x1847ae690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: productUserIdString
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProductUserId_IsValid:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047ADB10
		Ram Offset 0x1847ae710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProductUserId_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADB90
		Ram Offset 0x1847ae790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_ProgressionSnapshot_AddProgression:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADC30
		Ram Offset 0x1847ae830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProgressionSnapshot_BeginSnapshot:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADCC0
		Ram Offset 0x1847ae8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSnapshotId
			Type: System.UInt32
			Default Value: 
	Method: EOS_ProgressionSnapshot_DeleteSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ADD60
		Ram Offset 0x1847ae960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallbackInternal
			Default Value: 
	Method: EOS_ProgressionSnapshot_EndSnapshot:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADE10
		Ram Offset 0x1847aea10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProgressionSnapshot_SubmitSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047ADEA0
		Ram Offset 0x1847aeaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallbackInternal
			Default Value: 
	Method: EOS_RTCAdmin_CopyUserTokenByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADF50
		Ram Offset 0x1847aeb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outUserToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAdmin_CopyUserTokenByUserId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047ADFF0
		Ram Offset 0x1847aebf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outUserToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAdmin_Kick:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AE090
		Ram Offset 0x1847aec90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnKickCompleteCallbackInternal
			Default Value: 
	Method: EOS_RTCAdmin_QueryJoinRoomToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AE140
		Ram Offset 0x1847aed40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallbackInternal
			Default Value: 
	Method: EOS_RTCAdmin_SetParticipantHardMute:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AE1F0
		Ram Offset 0x1847aedf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallbackInternal
			Default Value: 
	Method: EOS_RTCAdmin_UserToken_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AE2A0
		Ram Offset 0x1847aeea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioBeforeRender:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE320
		Ram Offset 0x1847aef20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioBeforeSend:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE3D0
		Ram Offset 0x1847aefd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioDevicesChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE480
		Ram Offset 0x1847af080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioInputState:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE530
		Ram Offset 0x1847af130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioInputStateCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioOutputState:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE5E0
		Ram Offset 0x1847af1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyParticipantUpdated:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AE690
		Ram Offset 0x1847af290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_GetAudioInputDeviceByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AE740
		Ram Offset 0x1847af340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_GetAudioInputDevicesCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047AE7D0
		Ram Offset 0x1847af3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_GetAudioOutputDeviceByIndex:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AE860
		Ram Offset 0x1847af460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_GetAudioOutputDevicesCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047AE8F0
		Ram Offset 0x1847af4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_RegisterPlatformAudioUser:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AE980
		Ram Offset 0x1847af580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyAudioBeforeRender:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEA10
		Ram Offset 0x1847af610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyAudioBeforeSend:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEAA0
		Ram Offset 0x1847af6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyAudioDevicesChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEB30
		Ram Offset 0x1847af730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyAudioInputState:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEBC0
		Ram Offset 0x1847af7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyAudioOutputState:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEC50
		Ram Offset 0x1847af850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_RemoveNotifyParticipantUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AECE0
		Ram Offset 0x1847af8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTCAudio_SendAudio:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AED70
		Ram Offset 0x1847af970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_SetAudioInputSettings:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AEE00
		Ram Offset 0x1847afa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_SetAudioOutputSettings:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AEE90
		Ram Offset 0x1847afa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_UnregisterPlatformAudioUser:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AEF20
		Ram Offset 0x1847afb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_UpdateReceiving:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AEFB0
		Ram Offset 0x1847afbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallbackInternal
			Default Value: 
	Method: EOS_RTCAudio_UpdateSending:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF060
		Ram Offset 0x1847afc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAudio.OnUpdateSendingCallbackInternal
			Default Value: 
	Method: EOS_RTC_AddNotifyDisconnected:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AF110
		Ram Offset 0x1847afd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnDisconnectedCallbackInternal
			Default Value: 
	Method: EOS_RTC_AddNotifyParticipantStatusChanged:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047AF1C0
		Ram Offset 0x1847afdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnParticipantStatusChangedCallbackInternal
			Default Value: 
	Method: EOS_RTC_BlockParticipant:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF270
		Ram Offset 0x1847afe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnBlockParticipantCallbackInternal
			Default Value: 
	Method: EOS_RTC_GetAudioInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047AF320
		Ram Offset 0x1847aff20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTC_JoinRoom:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF3A0
		Ram Offset 0x1847affa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnJoinRoomCallbackInternal
			Default Value: 
	Method: EOS_RTC_LeaveRoom:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF450
		Ram Offset 0x1847b0050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTC.OnLeaveRoomCallbackInternal
			Default Value: 
	Method: EOS_RTC_RemoveNotifyDisconnected:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF500
		Ram Offset 0x1847b0100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTC_RemoveNotifyParticipantStatusChanged:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF590
		Ram Offset 0x1847b0190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: EOS_RTC_SetRoomSetting:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AF620
		Ram Offset 0x1847b0220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTC_SetSetting:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AF6B0
		Ram Offset 0x1847b02b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Reports_SendPlayerBehaviorReport:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF740
		Ram Offset 0x1847b0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallbackInternal
			Default Value: 
	Method: EOS_Sanctions_CopyPlayerSanctionByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AF7F0
		Ram Offset 0x1847b03f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSanction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sanctions_GetPlayerSanctionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047AF890
		Ram Offset 0x1847b0490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sanctions_PlayerSanction_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF920
		Ram Offset 0x1847b0520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sanction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sanctions_QueryActivePlayerSanctions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AF9A0
		Ram Offset 0x1847b05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallbackInternal
			Default Value: 
	Method: EOS_SessionDetails_Attribute_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AFA50
		Ram Offset 0x1847b0650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_CopyInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFAD0
		Ram Offset 0x1847b06d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_CopySessionAttributeByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFB70
		Ram Offset 0x1847b0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_CopySessionAttributeByKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFC10
		Ram Offset 0x1847b0810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_GetSessionAttributeCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047AFCB0
		Ram Offset 0x1847b08b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_Info_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AFD40
		Ram Offset 0x1847b0940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AFDC0
		Ram Offset 0x1847b09c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_AddAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFE40
		Ram Offset 0x1847b0a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047AFED0
		Ram Offset 0x1847b0ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_RemoveAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFF50
		Ram Offset 0x1847b0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetBucketId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047AFFE0
		Ram Offset 0x1847b0be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetHostAddress:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0070
		Ram Offset 0x1847b0c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetInvitesAllowed:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0100
		Ram Offset 0x1847b0d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetJoinInProgressAllowed:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0190
		Ram Offset 0x1847b0d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetMaxPlayers:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0220
		Ram Offset 0x1847b0e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_SetPermissionLevel:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B02B0
		Ram Offset 0x1847b0eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_CopySearchResultByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0340
		Ram Offset 0x1847b0f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_Find:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B03E0
		Ram Offset 0x1847b0fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.SessionSearchOnFindCallbackInternal
			Default Value: 
	Method: EOS_SessionSearch_GetSearchResultCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047B0490
		Ram Offset 0x1847b1090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B0520
		Ram Offset 0x1847b1120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionSearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_RemoveParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B05A0
		Ram Offset 0x1847b11a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_SetMaxResults:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0630
		Ram Offset 0x1847b1230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_SetParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B06C0
		Ram Offset 0x1847b12c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_SetSessionId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0750
		Ram Offset 0x1847b1350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_SetTargetUserId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B07E0
		Ram Offset 0x1847b13e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_AddNotifyJoinSessionAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047B0870
		Ram Offset 0x1847b1470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallbackInternal
			Default Value: 
	Method: EOS_Sessions_AddNotifySessionInviteAccepted:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047B0920
		Ram Offset 0x1847b1520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallbackInternal
			Default Value: 
	Method: EOS_Sessions_AddNotifySessionInviteReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047B09D0
		Ram Offset 0x1847b15d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallbackInternal
			Default Value: 
	Method: EOS_Sessions_CopyActiveSessionHandle:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0A80
		Ram Offset 0x1847b1680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_CopySessionHandleByInviteId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0B20
		Ram Offset 0x1847b1720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_CopySessionHandleByUiEventId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0BC0
		Ram Offset 0x1847b17c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_CopySessionHandleForPresence:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0C60
		Ram Offset 0x1847b1860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_CreateSessionModification:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0D00
		Ram Offset 0x1847b1900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_CreateSessionSearch:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0DA0
		Ram Offset 0x1847b19a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionSearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_DestroySession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B0E40
		Ram Offset 0x1847b1a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnDestroySessionCallbackInternal
			Default Value: 
	Method: EOS_Sessions_DumpSessionState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B0EF0
		Ram Offset 0x1847b1af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_EndSession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B0F80
		Ram Offset 0x1847b1b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnEndSessionCallbackInternal
			Default Value: 
	Method: EOS_Sessions_GetInviteCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047B1030
		Ram Offset 0x1847b1c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_GetInviteIdByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B10C0
		Ram Offset 0x1847b1cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inOutBufferLength
			Type: System.Int32
			Default Value: 
	Method: EOS_Sessions_IsUserInSession:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1170
		Ram Offset 0x1847b1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sessions_JoinSession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1200
		Ram Offset 0x1847b1e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnJoinSessionCallbackInternal
			Default Value: 
	Method: EOS_Sessions_QueryInvites:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B12B0
		Ram Offset 0x1847b1eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnQueryInvitesCallbackInternal
			Default Value: 
	Method: EOS_Sessions_RegisterPlayers:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1360
		Ram Offset 0x1847b1f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnRegisterPlayersCallbackInternal
			Default Value: 
	Method: EOS_Sessions_RejectInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1410
		Ram Offset 0x1847b2010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnRejectInviteCallbackInternal
			Default Value: 
	Method: EOS_Sessions_RemoveNotifyJoinSessionAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B14C0
		Ram Offset 0x1847b20c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Sessions_RemoveNotifySessionInviteAccepted:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1550
		Ram Offset 0x1847b2150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Sessions_RemoveNotifySessionInviteReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B15E0
		Ram Offset 0x1847b21e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: EOS_Sessions_SendInvite:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1670
		Ram Offset 0x1847b2270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnSendInviteCallbackInternal
			Default Value: 
	Method: EOS_Sessions_StartSession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1720
		Ram Offset 0x1847b2320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnStartSessionCallbackInternal
			Default Value: 
	Method: EOS_Sessions_UnregisterPlayers:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B17D0
		Ram Offset 0x1847b23d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnUnregisterPlayersCallbackInternal
			Default Value: 
	Method: EOS_Sessions_UpdateSession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1920
		Ram Offset 0x1847b2520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sessions.OnUpdateSessionCallbackInternal
			Default Value: 
	Method: EOS_Sessions_UpdateSessionModification:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1880
		Ram Offset 0x1847b2480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outSessionModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Shutdown:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B19D0
		Ram Offset 0x1847b25d0
		Virtual Method Slot: 65535

	Method: EOS_Stats_CopyStatByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1A40
		Ram Offset 0x1847b2640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outStat
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Stats_CopyStatByName:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1AE0
		Ram Offset 0x1847b26e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outStat
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Stats_GetStatsCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047B1B80
		Ram Offset 0x1847b2780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Stats_IngestStat:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1C10
		Ram Offset 0x1847b2810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Stats.OnIngestStatCompleteCallbackInternal
			Default Value: 
	Method: EOS_Stats_QueryStats:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1CC0
		Ram Offset 0x1847b28c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInternal
			Default Value: 
	Method: EOS_Stats_Stat_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1D70
		Ram Offset 0x1847b2970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stat
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_CancelRequest:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1DF0
		Ram Offset 0x1847b29f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_GetFileRequestState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1E70
		Ram Offset 0x1847b2a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_GetFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B1EF0
		Ram Offset 0x1847b2af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: filenameStringBufferSizeBytes
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: outStringBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outStringLength
			Type: System.Int32
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B1F90
		Ram Offset 0x1847b2b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: titleStorageFileTransferHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_CopyFileMetadataAtIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2010
		Ram Offset 0x1847b2c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_CopyFileMetadataByFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B20B0
		Ram Offset 0x1847b2cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_DeleteCache:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2150
		Ram Offset 0x1847b2d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallbackInternal
			Default Value: 
	Method: EOS_TitleStorage_FileMetadata_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2200
		Ram Offset 0x1847b2e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_GetFileMetadataCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047B2280
		Ram Offset 0x1847b2e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_QueryFile:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B23C0
		Ram Offset 0x1847b2fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_TitleStorage_QueryFileList:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2310
		Ram Offset 0x1847b2f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallbackInternal
			Default Value: 
	Method: EOS_TitleStorage_ReadFile:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x047B2470
		Ram Offset 0x1847b3070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallbackInternal
			Default Value: 
	Method: EOS_UI_AcknowledgeEventId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2520
		Ram Offset 0x1847b3120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_AddNotifyDisplaySettingsUpdated:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x047B25B0
		Ram Offset 0x1847b31b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: notificationFn
			Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInternal
			Default Value: 
	Method: EOS_UI_GetFriendsVisible:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047B2660
		Ram Offset 0x1847b3260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_GetNotificationLocationPreference:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.UI.NotificationLocation
		File Offset 0x047B26F0
		Ram Offset 0x1847b32f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_GetToggleFriendsKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.UI.KeyCombination
		File Offset 0x047B2770
		Ram Offset 0x1847b3370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_HideFriends:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2800
		Ram Offset 0x1847b3400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.UI.OnHideFriendsCallbackInternal
			Default Value: 
	Method: EOS_UI_IsValidKeyCombination:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x047B28B0
		Ram Offset 0x1847b34b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: keyCombination
			Type: Epic.OnlineServices.UI.KeyCombination
			Default Value: 
	Method: EOS_UI_RemoveNotifyDisplaySettingsUpdated:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2940
		Ram Offset 0x1847b3540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.UInt64
			Default Value: 
	Method: EOS_UI_SetDisplayPreference:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B29D0
		Ram Offset 0x1847b35d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_SetToggleFriendsKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2A60
		Ram Offset 0x1847b3660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_ShowFriends:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2AF0
		Ram Offset 0x1847b36f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.UI.OnShowFriendsCallbackInternal
			Default Value: 
	Method: EOS_UserInfo_CopyExternalUserInfoByAccountId:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2BA0
		Ram Offset 0x1847b37a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_CopyExternalUserInfoByAccountType:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2C40
		Ram Offset 0x1847b3840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_CopyExternalUserInfoByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2CE0
		Ram Offset 0x1847b38e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outExternalUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_CopyUserInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x047B2D80
		Ram Offset 0x1847b3980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_ExternalUserInfo_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2E20
		Ram Offset 0x1847b3a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_GetExternalUserInfoCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x047B2EA0
		Ram Offset 0x1847b3aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_QueryUserInfo:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B3090
		Ram Offset 0x1847b3c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoCallbackInternal
			Default Value: 
	Method: EOS_UserInfo_QueryUserInfoByDisplayName:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2F30
		Ram Offset 0x1847b3b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallbackInternal
			Default Value: 
	Method: EOS_UserInfo_QueryUserInfoByExternalAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B2FE0
		Ram Offset 0x1847b3be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: options
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: completionDelegate
			Type: Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallbackInternal
			Default Value: 
	Method: EOS_UserInfo_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047B3140
		Ram Offset 0x1847b3d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userInfo
			Type: System.IntPtr
			Default Value: 
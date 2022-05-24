Type: Epic.OnlineServices.Bindings:
	Base Class: 
		System.Object

	Interfaces:

	Method: EOS_Achievements_AddNotifyAchievementsUnlocked:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x01DDC480
		Ram Offset 0x181ddd680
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
		File Offset 0x01DDC3D0
		Ram Offset 0x181ddd5d0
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
		File Offset 0x01DDC530
		Ram Offset 0x181ddd730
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
		File Offset 0x01DDC5D0
		Ram Offset 0x181ddd7d0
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
		File Offset 0x01DDC670
		Ram Offset 0x181ddd870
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
		File Offset 0x01DDC710
		Ram Offset 0x181ddd910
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
		File Offset 0x01DDC7B0
		Ram Offset 0x181ddd9b0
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
		File Offset 0x01DDC850
		Ram Offset 0x181ddda50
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
		File Offset 0x01DDC8F0
		Ram Offset 0x181dddaf0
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
		File Offset 0x01DDC990
		Ram Offset 0x181dddb90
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
		File Offset 0x01DDCA30
		Ram Offset 0x181dddc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_Definition_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DDCAB0
		Ram Offset 0x181dddcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_GetAchievementDefinitionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x01DDCB30
		Ram Offset 0x181dddd30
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
		File Offset 0x01DDCBC0
		Ram Offset 0x181ddddc0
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
		File Offset 0x01DDCC50
		Ram Offset 0x181ddde50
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
		File Offset 0x01DDCCE0
		Ram Offset 0x181dddee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Achievements_QueryDefinitions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DDCD60
		Ram Offset 0x181dddf60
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
		File Offset 0x01DDCE10
		Ram Offset 0x181dde010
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
		File Offset 0x01DDCEC0
		Ram Offset 0x181dde0c0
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
		File Offset 0x01DDCF50
		Ram Offset 0x181dde150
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
		File Offset 0x01DDD000
		Ram Offset 0x181dde200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_CopyInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DDD080
		Ram Offset 0x181dde280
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
		File Offset 0x01DDD120
		Ram Offset 0x181dde320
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
		File Offset 0x01DDD1B0
		Ram Offset 0x181dde3b0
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
		File Offset 0x01DDD240
		Ram Offset 0x181dde440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: activeSessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ActiveSession_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DDD2C0
		Ram Offset 0x181dde4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: activeSessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_AntiCheatClient_AddExternalIntegrityCatalog:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DDD340
		Ram Offset 0x181dde540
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
		File Offset 0x01DDD3D0
		Ram Offset 0x181dde5d0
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
		File Offset 0x01DDD480
		Ram Offset 0x181dde680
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
		File Offset 0x01DDD530
		Ram Offset 0x181dde730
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
		File Offset 0x01DDD5E0
		Ram Offset 0x181dde7e0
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
		File Offset 0x01DDD690
		Ram Offset 0x181dde890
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
		File Offset 0x01DDD720
		Ram Offset 0x181dde920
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
		File Offset 0x01DDD7B0
		Ram Offset 0x181dde9b0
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
		File Offset 0x01DDD850
		Ram Offset 0x181ddea50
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
		File Offset 0x01DDD900
		Ram Offset 0x181ddeb00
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
		File Offset 0x01DDD9B0
		Ram Offset 0x181ddebb0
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
		File Offset 0x01DDDA40
		Ram Offset 0x181ddec40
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
		File Offset 0x01DDDAD0
		Ram Offset 0x181ddecd0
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
		File Offset 0x01DDDB60
		Ram Offset 0x181dded60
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
		File Offset 0x01DDDBF0
		Ram Offset 0x181ddedf0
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
		File Offset 0x01DDDC80
		Ram Offset 0x181ddee80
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
		File Offset 0x01DDDD10
		Ram Offset 0x181ddef10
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
		File Offset 0x01DDDDA0
		Ram Offset 0x181ddefa0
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
		File Offset 0x01DDDE50
		Ram Offset 0x181ddf050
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
		File Offset 0x01DDDEE0
		Ram Offset 0x181ddf0e0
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
		File Offset 0x01DDDF90
		Ram Offset 0x181ddf190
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
		File Offset 0x01DDE040
		Ram Offset 0x181ddf240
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
		File Offset 0x01DDE0F0
		Ram Offset 0x181ddf2f0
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
		File Offset 0x01DDE180
		Ram Offset 0x181ddf380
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
		File Offset 0x01DDE210
		Ram Offset 0x181ddf410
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
		File Offset 0x01DDE2B0
		Ram Offset 0x181ddf4b0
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
		File Offset 0x01DDE340
		Ram Offset 0x181ddf540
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
		File Offset 0x01DDE3D0
		Ram Offset 0x181ddf5d0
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
		File Offset 0x01DDE460
		Ram Offset 0x181ddf660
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
		File Offset 0x01DDE4F0
		Ram Offset 0x181ddf6f0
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
		File Offset 0x01DDE580
		Ram Offset 0x181ddf780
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
		File Offset 0x01DDE610
		Ram Offset 0x181ddf810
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
		File Offset 0x01DDE6A0
		Ram Offset 0x181ddf8a0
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
		File Offset 0x01DDE730
		Ram Offset 0x181ddf930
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
		File Offset 0x01DDE7C0
		Ram Offset 0x181ddf9c0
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
		File Offset 0x01DDE850
		Ram Offset 0x181ddfa50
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
		File Offset 0x01DDE900
		Ram Offset 0x181ddfb00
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
		File Offset 0x01DDE990
		Ram Offset 0x181ddfb90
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
		File Offset 0x01DDEA20
		Ram Offset 0x181ddfc20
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
		File Offset 0x01DDEAB0
		Ram Offset 0x181ddfcb0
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
		File Offset 0x01DDEB40
		Ram Offset 0x181ddfd40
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
		File Offset 0x01DDEBD0
		Ram Offset 0x181ddfdd0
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
		File Offset 0x01DDEC60
		Ram Offset 0x181ddfe60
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
		File Offset 0x01DDECF0
		Ram Offset 0x181ddfef0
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
		File Offset 0x01DDED80
		Ram Offset 0x181ddff80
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
		File Offset 0x01DDEE10
		Ram Offset 0x181de0010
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
		File Offset 0x01DDEEC0
		Ram Offset 0x181de00c0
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
		File Offset 0x01DDEF50
		Ram Offset 0x181de0150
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
		File Offset 0x01DDF000
		Ram Offset 0x181de0200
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
		File Offset 0x01DDF0A0
		Ram Offset 0x181de02a0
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
		File Offset 0x01DDF150
		Ram Offset 0x181de0350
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
		File Offset 0x01DDF200
		Ram Offset 0x181de0400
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
		File Offset 0x01DDF290
		Ram Offset 0x181de0490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_GetLoginStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x01DDF310
		Ram Offset 0x181de0510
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
		File Offset 0x01DDF3A0
		Ram Offset 0x181de05a0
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
		File Offset 0x01DDF440
		Ram Offset 0x181de0640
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
		File Offset 0x01DDF4D0
		Ram Offset 0x181de06d0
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
		File Offset 0x01DDF570
		Ram Offset 0x181de0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_LinkAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DDF5F0
		Ram Offset 0x181de07f0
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
		File Offset 0x01DDF6A0
		Ram Offset 0x181de08a0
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
		File Offset 0x01DDF750
		Ram Offset 0x181de0950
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
		File Offset 0x01DDF800
		Ram Offset 0x181de0a00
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
		File Offset 0x01DDF8B0
		Ram Offset 0x181de0ab0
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
		File Offset 0x01DDF940
		Ram Offset 0x181de0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Auth_VerifyIdToken:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DDF9C0
		Ram Offset 0x181de0bc0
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
		File Offset 0x01DDFA70
		Ram Offset 0x181de0c70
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
		File Offset 0x01DDFB20
		Ram Offset 0x181de0d20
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
		File Offset 0x01DDFBC0
		Ram Offset 0x181de0dc0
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
		File Offset 0x01DDFC70
		Ram Offset 0x181de0e70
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
		File Offset 0x01DDFD20
		Ram Offset 0x181de0f20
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
		File Offset 0x01DDFDC0
		Ram Offset 0x181de0fc0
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
		File Offset 0x01DDFE60
		Ram Offset 0x181de1060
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
		File Offset 0x01DDFF00
		Ram Offset 0x181de1100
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
		File Offset 0x01DDFFA0
		Ram Offset 0x181de11a0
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
		File Offset 0x01DE0040
		Ram Offset 0x181de1240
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
		File Offset 0x01DE00F0
		Ram Offset 0x181de12f0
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
		File Offset 0x01DE01A0
		Ram Offset 0x181de13a0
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
		File Offset 0x01DE0250
		Ram Offset 0x181de1450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalAccountInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetExternalAccountMapping:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE02D0
		Ram Offset 0x181de14d0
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
		File Offset 0x01DE0360
		Ram Offset 0x181de1560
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
		File Offset 0x01DE03F0
		Ram Offset 0x181de15f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_GetLoginStatus:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x01DE0470
		Ram Offset 0x181de1670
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
		File Offset 0x01DE0500
		Ram Offset 0x181de1700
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
		File Offset 0x01DE0590
		Ram Offset 0x181de1790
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
		File Offset 0x01DE0640
		Ram Offset 0x181de1840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Connect_LinkAccount:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE06C0
		Ram Offset 0x181de18c0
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
		File Offset 0x01DE0770
		Ram Offset 0x181de1970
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
		File Offset 0x01DE0820
		Ram Offset 0x181de1a20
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
		File Offset 0x01DE08D0
		Ram Offset 0x181de1ad0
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
		File Offset 0x01DE0980
		Ram Offset 0x181de1b80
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
		File Offset 0x01DE0A10
		Ram Offset 0x181de1c10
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
		File Offset 0x01DE0AA0
		Ram Offset 0x181de1ca0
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
		File Offset 0x01DE0B50
		Ram Offset 0x181de1d50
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
		File Offset 0x01DE0C00
		Ram Offset 0x181de1e00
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
		File Offset 0x01DE0CB0
		Ram Offset 0x181de1eb0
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
		File Offset 0x01DE0D50
		Ram Offset 0x181de1f50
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
		File Offset 0x01DE0E00
		Ram Offset 0x181de2000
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
		File Offset 0x01DE0EB0
		Ram Offset 0x181de20b0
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
		File Offset 0x01DE0F40
		Ram Offset 0x181de2140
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
		File Offset 0x01DE0FD0
		Ram Offset 0x181de21d0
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
		File Offset 0x01DE1060
		Ram Offset 0x181de2260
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
		File Offset 0x01DE1110
		Ram Offset 0x181de2310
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
		File Offset 0x01DE11A0
		Ram Offset 0x181de23a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: EOS_EResult_ToString:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE1220
		Ram Offset 0x181de2420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: EOS_Ecom_CatalogItem_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE12A0
		Ram Offset 0x181de24a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogItem
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CatalogOffer_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE1320
		Ram Offset 0x181de2520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogOffer
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_CatalogRelease_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE13A0
		Ram Offset 0x181de25a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: catalogRelease
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_Checkout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE1420
		Ram Offset 0x181de2620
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
		File Offset 0x01DE14D0
		Ram Offset 0x181de26d0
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
		File Offset 0x01DE1570
		Ram Offset 0x181de2770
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
		File Offset 0x01DE1610
		Ram Offset 0x181de2810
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
		File Offset 0x01DE16B0
		Ram Offset 0x181de28b0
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
		File Offset 0x01DE1750
		Ram Offset 0x181de2950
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
		File Offset 0x01DE17F0
		Ram Offset 0x181de29f0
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
		File Offset 0x01DE1890
		Ram Offset 0x181de2a90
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
		File Offset 0x01DE1930
		Ram Offset 0x181de2b30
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
		File Offset 0x01DE19D0
		Ram Offset 0x181de2bd0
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
		File Offset 0x01DE1A70
		Ram Offset 0x181de2c70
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
		File Offset 0x01DE1B10
		Ram Offset 0x181de2d10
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
		File Offset 0x01DE1BB0
		Ram Offset 0x181de2db0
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
		File Offset 0x01DE1C50
		Ram Offset 0x181de2e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entitlement
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_GetEntitlementsByNameCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x01DE1CD0
		Ram Offset 0x181de2ed0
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
		File Offset 0x01DE1D60
		Ram Offset 0x181de2f60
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
		File Offset 0x01DE1DF0
		Ram Offset 0x181de2ff0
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
		File Offset 0x01DE1E80
		Ram Offset 0x181de3080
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
		File Offset 0x01DE1F10
		Ram Offset 0x181de3110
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
		File Offset 0x01DE1FA0
		Ram Offset 0x181de31a0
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
		File Offset 0x01DE2030
		Ram Offset 0x181de3230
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
		File Offset 0x01DE20C0
		Ram Offset 0x181de32c0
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
		File Offset 0x01DE2150
		Ram Offset 0x181de3350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyImageInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Ecom_QueryEntitlements:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE21D0
		Ram Offset 0x181de33d0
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
		File Offset 0x01DE2280
		Ram Offset 0x181de3480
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
		File Offset 0x01DE23E0
		Ram Offset 0x181de35e0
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
		File Offset 0x01DE2330
		Ram Offset 0x181de3530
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
		File Offset 0x01DE2490
		Ram Offset 0x181de3690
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
		File Offset 0x01DE2540
		Ram Offset 0x181de3740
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
		File Offset 0x01DE25E0
		Ram Offset 0x181de37e0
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
		File Offset 0x01DE2670
		Ram Offset 0x181de3870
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
		File Offset 0x01DE2710
		Ram Offset 0x181de3910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transaction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_FromString:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE2790
		Ram Offset 0x181de3990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountIdString
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_IsValid:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x01DE2810
		Ram Offset 0x181de3a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_EpicAccountId_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE2890
		Ram Offset 0x181de3a90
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
		File Offset 0x01DE2930
		Ram Offset 0x181de3b30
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
		File Offset 0x01DE29E0
		Ram Offset 0x181de3be0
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
		File Offset 0x01DE2A90
		Ram Offset 0x181de3c90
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
		File Offset 0x01DE2B20
		Ram Offset 0x181de3d20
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
		File Offset 0x01DE2BB0
		Ram Offset 0x181de3db0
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
		File Offset 0x01DE2C40
		Ram Offset 0x181de3e40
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
		File Offset 0x01DE2CF0
		Ram Offset 0x181de3ef0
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
		File Offset 0x01DE2DA0
		Ram Offset 0x181de3fa0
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
		File Offset 0x01DE2E30
		Ram Offset 0x181de4030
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
		File Offset 0x01DE2EE0
		Ram Offset 0x181de40e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_AddNotifyPermissionsUpdateReceived:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x01DE2F60
		Ram Offset 0x181de4160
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
		File Offset 0x01DE3010
		Ram Offset 0x181de4210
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
		File Offset 0x01DE30B0
		Ram Offset 0x181de42b0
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
		File Offset 0x01DE3160
		Ram Offset 0x181de4360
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
		File Offset 0x01DE3200
		Ram Offset 0x181de4400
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
		File Offset 0x01DE3290
		Ram Offset 0x181de4490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: permissionStatus
			Type: System.IntPtr
			Default Value: 
	Method: EOS_KWS_QueryAgeGate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE3310
		Ram Offset 0x181de4510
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
		File Offset 0x01DE33C0
		Ram Offset 0x181de45c0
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
		File Offset 0x01DE3470
		Ram Offset 0x181de4670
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
		File Offset 0x01DE3500
		Ram Offset 0x181de4700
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
		File Offset 0x01DE35B0
		Ram Offset 0x181de47b0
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
		File Offset 0x01DE3660
		Ram Offset 0x181de4860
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
		File Offset 0x01DE3700
		Ram Offset 0x181de4900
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
		File Offset 0x01DE37A0
		Ram Offset 0x181de49a0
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
		File Offset 0x01DE3840
		Ram Offset 0x181de4a40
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
		File Offset 0x01DE38E0
		Ram Offset 0x181de4ae0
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
		File Offset 0x01DE3980
		Ram Offset 0x181de4b80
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
		File Offset 0x01DE3A20
		Ram Offset 0x181de4c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_GetLeaderboardDefinitionCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x01DE3AA0
		Ram Offset 0x181de4ca0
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
		File Offset 0x01DE3B30
		Ram Offset 0x181de4d30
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
		File Offset 0x01DE3BC0
		Ram Offset 0x181de4dc0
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
		File Offset 0x01DE3C50
		Ram Offset 0x181de4e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardDefinition
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_LeaderboardRecord_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE3CD0
		Ram Offset 0x181de4ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardRecord
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_LeaderboardUserScore_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE3D50
		Ram Offset 0x181de4f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leaderboardUserScore
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Leaderboards_QueryLeaderboardDefinitions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE3DD0
		Ram Offset 0x181de4fd0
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
		File Offset 0x01DE3E80
		Ram Offset 0x181de5080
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
		File Offset 0x01DE3F30
		Ram Offset 0x181de5130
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
		File Offset 0x01DE3FE0
		Ram Offset 0x181de51e0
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
		File Offset 0x01DE4080
		Ram Offset 0x181de5280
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
		File Offset 0x01DE4120
		Ram Offset 0x181de5320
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
		File Offset 0x01DE41C0
		Ram Offset 0x181de53c0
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
		File Offset 0x01DE4260
		Ram Offset 0x181de5460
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
		File Offset 0x01DE4300
		Ram Offset 0x181de5500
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
		File Offset 0x01DE4390
		Ram Offset 0x181de5590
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
		File Offset 0x01DE4420
		Ram Offset 0x181de5620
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
		File Offset 0x01DE44B0
		Ram Offset 0x181de56b0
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
		File Offset 0x01DE4540
		Ram Offset 0x181de5740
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
		File Offset 0x01DE45D0
		Ram Offset 0x181de57d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyDetailsInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyDetails_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE4650
		Ram Offset 0x181de5850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_AddAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE46D0
		Ram Offset 0x181de58d0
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
		File Offset 0x01DE4760
		Ram Offset 0x181de5960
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
		File Offset 0x01DE47F0
		Ram Offset 0x181de59f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbyModification_RemoveAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE4870
		Ram Offset 0x181de5a70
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
		File Offset 0x01DE4900
		Ram Offset 0x181de5b00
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
		File Offset 0x01DE4990
		Ram Offset 0x181de5b90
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
		File Offset 0x01DE4A20
		Ram Offset 0x181de5c20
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
		File Offset 0x01DE4AB0
		Ram Offset 0x181de5cb0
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
		File Offset 0x01DE4B40
		Ram Offset 0x181de5d40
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
		File Offset 0x01DE4BD0
		Ram Offset 0x181de5dd0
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
		File Offset 0x01DE4C70
		Ram Offset 0x181de5e70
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
		File Offset 0x01DE4D20
		Ram Offset 0x181de5f20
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
		File Offset 0x01DE4DB0
		Ram Offset 0x181de5fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbySearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_LobbySearch_RemoveParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE4E30
		Ram Offset 0x181de6030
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
		File Offset 0x01DE4EC0
		Ram Offset 0x181de60c0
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
		File Offset 0x01DE4F50
		Ram Offset 0x181de6150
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
		File Offset 0x01DE4FE0
		Ram Offset 0x181de61e0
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
		File Offset 0x01DE5070
		Ram Offset 0x181de6270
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
		File Offset 0x01DE5100
		Ram Offset 0x181de6300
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
		File Offset 0x01DE51B0
		Ram Offset 0x181de63b0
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
		File Offset 0x01DE5260
		Ram Offset 0x181de6460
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
		File Offset 0x01DE5310
		Ram Offset 0x181de6510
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
		File Offset 0x01DE53C0
		Ram Offset 0x181de65c0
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
		File Offset 0x01DE5470
		Ram Offset 0x181de6670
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
		File Offset 0x01DE5520
		Ram Offset 0x181de6720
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
		File Offset 0x01DE55D0
		Ram Offset 0x181de67d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lobbyAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Lobby_CopyLobbyDetailsHandle:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE5790
		Ram Offset 0x181de6990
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
		File Offset 0x01DE5650
		Ram Offset 0x181de6850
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
		File Offset 0x01DE56F0
		Ram Offset 0x181de68f0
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
		File Offset 0x01DE58D0
		Ram Offset 0x181de6ad0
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
		File Offset 0x01DE5830
		Ram Offset 0x181de6a30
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
		File Offset 0x01DE5980
		Ram Offset 0x181de6b80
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
		File Offset 0x01DE5A30
		Ram Offset 0x181de6c30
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
		File Offset 0x01DE5AC0
		Ram Offset 0x181de6cc0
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
		File Offset 0x01DE5B70
		Ram Offset 0x181de6d70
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
		File Offset 0x01DE5C20
		Ram Offset 0x181de6e20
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
		File Offset 0x01DE5CC0
		Ram Offset 0x181de6ec0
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
		File Offset 0x01DE5D70
		Ram Offset 0x181de6f70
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
		File Offset 0x01DE5E20
		Ram Offset 0x181de7020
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
		File Offset 0x01DE5ED0
		Ram Offset 0x181de70d0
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
		File Offset 0x01DE5F80
		Ram Offset 0x181de7180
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
		File Offset 0x01DE6030
		Ram Offset 0x181de7230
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
		File Offset 0x01DE60E0
		Ram Offset 0x181de72e0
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
		File Offset 0x01DE6170
		Ram Offset 0x181de7370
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
		File Offset 0x01DE6200
		Ram Offset 0x181de7400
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
		File Offset 0x01DE6290
		Ram Offset 0x181de7490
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
		File Offset 0x01DE6320
		Ram Offset 0x181de7520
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
		File Offset 0x01DE63B0
		Ram Offset 0x181de75b0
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
		File Offset 0x01DE6440
		Ram Offset 0x181de7640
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
		File Offset 0x01DE64D0
		Ram Offset 0x181de76d0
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
		File Offset 0x01DE6620
		Ram Offset 0x181de7820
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
		File Offset 0x01DE6580
		Ram Offset 0x181de7780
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
		File Offset 0x01DE66D0
		Ram Offset 0x181de78d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: Epic.OnlineServices.Logging.LogMessageFuncInternal
			Default Value: 
	Method: EOS_Logging_SetLogLevel:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE6760
		Ram Offset 0x181de7960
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
		File Offset 0x01DE67F0
		Ram Offset 0x181de79f0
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
		File Offset 0x01DE6880
		Ram Offset 0x181de7a80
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
		File Offset 0x01DE6910
		Ram Offset 0x181de7b10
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
		File Offset 0x01DE69B0
		Ram Offset 0x181de7bb0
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
		File Offset 0x01DE6A60
		Ram Offset 0x181de7c60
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
		File Offset 0x01DE6B10
		Ram Offset 0x181de7d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Mods_UninstallMod:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE6B90
		Ram Offset 0x181de7d90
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
		File Offset 0x01DE6C40
		Ram Offset 0x181de7e40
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
		File Offset 0x01DE6CF0
		Ram Offset 0x181de7ef0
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
		File Offset 0x01DE6D80
		Ram Offset 0x181de7f80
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
		File Offset 0x01DE6E30
		Ram Offset 0x181de8030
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
		File Offset 0x01DE6EE0
		Ram Offset 0x181de80e0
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
		File Offset 0x01DE6F90
		Ram Offset 0x181de8190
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
		File Offset 0x01DE7040
		Ram Offset 0x181de8240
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
		File Offset 0x01DE70D0
		Ram Offset 0x181de82d0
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
		File Offset 0x01DE7160
		Ram Offset 0x181de8360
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
		File Offset 0x01DE71F0
		Ram Offset 0x181de83f0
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
		File Offset 0x01DE7290
		Ram Offset 0x181de8490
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
		File Offset 0x01DE7330
		Ram Offset 0x181de8530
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
		File Offset 0x01DE73D0
		Ram Offset 0x181de85d0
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
		File Offset 0x01DE7480
		Ram Offset 0x181de8680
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
		File Offset 0x01DE7520
		Ram Offset 0x181de8720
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
		File Offset 0x01DE75D0
		Ram Offset 0x181de87d0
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
		File Offset 0x01DE7710
		Ram Offset 0x181de8910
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
		File Offset 0x01DE77A0
		Ram Offset 0x181de89a0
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
		File Offset 0x01DE7830
		Ram Offset 0x181de8a30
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
		File Offset 0x01DE78C0
		Ram Offset 0x181de8ac0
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
		File Offset 0x01DE7950
		Ram Offset 0x181de8b50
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
		File Offset 0x01DE79E0
		Ram Offset 0x181de8be0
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
		File Offset 0x01DE7A70
		Ram Offset 0x181de8c70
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
		File Offset 0x01DE7B00
		Ram Offset 0x181de8d00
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
		File Offset 0x01DE7B90
		Ram Offset 0x181de8d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_Create:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE7C10
		Ram Offset 0x181de8e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAchievementsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE7C90
		Ram Offset 0x181de8e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetActiveCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE7D10
		Ram Offset 0x181de8f10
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
		File Offset 0x01DE7DC0
		Ram Offset 0x181de8fc0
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
		File Offset 0x01DE7E70
		Ram Offset 0x181de9070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAntiCheatServerInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE7EF0
		Ram Offset 0x181de90f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetAuthInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE7F70
		Ram Offset 0x181de9170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetConnectInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE7FF0
		Ram Offset 0x181de91f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetCustomInvitesInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8070
		Ram Offset 0x181de9270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetEcomInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE80F0
		Ram Offset 0x181de92f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetFriendsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8170
		Ram Offset 0x181de9370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetKWSInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE81F0
		Ram Offset 0x181de93f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetLeaderboardsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8270
		Ram Offset 0x181de9470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetLobbyInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE82F0
		Ram Offset 0x181de94f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetMetricsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8370
		Ram Offset 0x181de9570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetModsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE83F0
		Ram Offset 0x181de95f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetOverrideCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE8470
		Ram Offset 0x181de9670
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
		File Offset 0x01DE8510
		Ram Offset 0x181de9710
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
		File Offset 0x01DE85B0
		Ram Offset 0x181de97b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetPlayerDataStorageInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8630
		Ram Offset 0x181de9830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetPresenceInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE86B0
		Ram Offset 0x181de98b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetProgressionSnapshotInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8730
		Ram Offset 0x181de9930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetRTCAdminInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE87B0
		Ram Offset 0x181de99b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetRTCInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8830
		Ram Offset 0x181de9a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetReportsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE88B0
		Ram Offset 0x181de9ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetSanctionsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8930
		Ram Offset 0x181de9b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetSessionsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE89B0
		Ram Offset 0x181de9bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetStatsInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8A30
		Ram Offset 0x181de9c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetTitleStorageInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8AB0
		Ram Offset 0x181de9cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetUIInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8B30
		Ram Offset 0x181de9d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_GetUserInfoInterface:
		Accessibility: Assembly
		Return Type: System.IntPtr
		File Offset 0x01DE8BB0
		Ram Offset 0x181de9db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE8C30
		Ram Offset 0x181de9e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Platform_SetOverrideCountryCode:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE8CB0
		Ram Offset 0x181de9eb0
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
		File Offset 0x01DE8D40
		Ram Offset 0x181de9f40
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
		File Offset 0x01DE8DD0
		Ram Offset 0x181de9fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_CancelRequest:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE8E50
		Ram Offset 0x181dea050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_GetFileRequestState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE8ED0
		Ram Offset 0x181dea0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorageFileTransferRequest_GetFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE8F50
		Ram Offset 0x181dea150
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
		File Offset 0x01DE8FF0
		Ram Offset 0x181dea1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerDataStorageFileTransferHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_CopyFileMetadataAtIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE9070
		Ram Offset 0x181dea270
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
		File Offset 0x01DE9110
		Ram Offset 0x181dea310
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
		File Offset 0x01DE91B0
		Ram Offset 0x181dea3b0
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
		File Offset 0x01DE9260
		Ram Offset 0x181dea460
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
		File Offset 0x01DE9310
		Ram Offset 0x181dea510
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
		File Offset 0x01DE93C0
		Ram Offset 0x181dea5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PlayerDataStorage_GetFileMetadataCount:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE9440
		Ram Offset 0x181dea640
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
		File Offset 0x01DE9590
		Ram Offset 0x181dea790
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
		File Offset 0x01DE94E0
		Ram Offset 0x181dea6e0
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
		File Offset 0x01DE9640
		Ram Offset 0x181dea840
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
		File Offset 0x01DE96F0
		Ram Offset 0x181dea8f0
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
		File Offset 0x01DE97A0
		Ram Offset 0x181dea9a0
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
		File Offset 0x01DE9830
		Ram Offset 0x181deaa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: presenceModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_PresenceModification_SetData:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DE98B0
		Ram Offset 0x181deaab0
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
		File Offset 0x01DE9940
		Ram Offset 0x181deab40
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
		File Offset 0x01DE99D0
		Ram Offset 0x181deabd0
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
		File Offset 0x01DE9A60
		Ram Offset 0x181deac60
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
		File Offset 0x01DE9AF0
		Ram Offset 0x181deacf0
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
		File Offset 0x01DE9BA0
		Ram Offset 0x181deada0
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
		File Offset 0x01DE9C50
		Ram Offset 0x181deae50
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
		File Offset 0x01DE9CF0
		Ram Offset 0x181deaef0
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
		File Offset 0x01DE9D90
		Ram Offset 0x181deaf90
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
		File Offset 0x01DE9E40
		Ram Offset 0x181deb040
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
		File Offset 0x01DE9ED0
		Ram Offset 0x181deb0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: presenceInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Presence_QueryPresence:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DE9F50
		Ram Offset 0x181deb150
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
		File Offset 0x01DEA000
		Ram Offset 0x181deb200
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
		File Offset 0x01DEA090
		Ram Offset 0x181deb290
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
		File Offset 0x01DEA120
		Ram Offset 0x181deb320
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
		File Offset 0x01DEA1D0
		Ram Offset 0x181deb3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: productUserIdString
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProductUserId_IsValid:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x01DEA250
		Ram Offset 0x181deb450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: System.IntPtr
			Default Value: 
	Method: EOS_ProductUserId_ToString:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEA2D0
		Ram Offset 0x181deb4d0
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
		File Offset 0x01DEA370
		Ram Offset 0x181deb570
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
		File Offset 0x01DEA400
		Ram Offset 0x181deb600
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
		File Offset 0x01DEA4A0
		Ram Offset 0x181deb6a0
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
		File Offset 0x01DEA550
		Ram Offset 0x181deb750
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
		File Offset 0x01DEA5E0
		Ram Offset 0x181deb7e0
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
		File Offset 0x01DEA690
		Ram Offset 0x181deb890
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
		File Offset 0x01DEA730
		Ram Offset 0x181deb930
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
		File Offset 0x01DEA7D0
		Ram Offset 0x181deb9d0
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
		File Offset 0x01DEA880
		Ram Offset 0x181deba80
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
		File Offset 0x01DEA930
		Ram Offset 0x181debb30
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
		File Offset 0x01DEA9E0
		Ram Offset 0x181debbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userToken
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTCAudio_AddNotifyAudioBeforeRender:
		Accessibility: Assembly
		Return Type: System.UInt64
		File Offset 0x01DEAA60
		Ram Offset 0x181debc60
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
		File Offset 0x01DEAB10
		Ram Offset 0x181debd10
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
		File Offset 0x01DEABC0
		Ram Offset 0x181debdc0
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
		File Offset 0x01DEAC70
		Ram Offset 0x181debe70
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
		File Offset 0x01DEAD20
		Ram Offset 0x181debf20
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
		File Offset 0x01DEADD0
		Ram Offset 0x181debfd0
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
		File Offset 0x01DEAE80
		Ram Offset 0x181dec080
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
		File Offset 0x01DEAF10
		Ram Offset 0x181dec110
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
		File Offset 0x01DEAFA0
		Ram Offset 0x181dec1a0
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
		File Offset 0x01DEB030
		Ram Offset 0x181dec230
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
		File Offset 0x01DEB0C0
		Ram Offset 0x181dec2c0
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
		File Offset 0x01DEB150
		Ram Offset 0x181dec350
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
		File Offset 0x01DEB1E0
		Ram Offset 0x181dec3e0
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
		File Offset 0x01DEB270
		Ram Offset 0x181dec470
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
		File Offset 0x01DEB300
		Ram Offset 0x181dec500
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
		File Offset 0x01DEB390
		Ram Offset 0x181dec590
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
		File Offset 0x01DEB420
		Ram Offset 0x181dec620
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
		File Offset 0x01DEB4B0
		Ram Offset 0x181dec6b0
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
		File Offset 0x01DEB540
		Ram Offset 0x181dec740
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
		File Offset 0x01DEB5D0
		Ram Offset 0x181dec7d0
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
		File Offset 0x01DEB660
		Ram Offset 0x181dec860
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
		File Offset 0x01DEB6F0
		Ram Offset 0x181dec8f0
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
		File Offset 0x01DEB7A0
		Ram Offset 0x181dec9a0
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
		File Offset 0x01DEB850
		Ram Offset 0x181deca50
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
		File Offset 0x01DEB900
		Ram Offset 0x181decb00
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
		File Offset 0x01DEB9B0
		Ram Offset 0x181decbb0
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
		File Offset 0x01DEBA60
		Ram Offset 0x181decc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_RTC_JoinRoom:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DEBAE0
		Ram Offset 0x181decce0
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
		File Offset 0x01DEBB90
		Ram Offset 0x181decd90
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
		File Offset 0x01DEBC40
		Ram Offset 0x181dece40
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
		File Offset 0x01DEBCD0
		Ram Offset 0x181deced0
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
		File Offset 0x01DEBD60
		Ram Offset 0x181decf60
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
		File Offset 0x01DEBDF0
		Ram Offset 0x181decff0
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
		File Offset 0x01DEBE80
		Ram Offset 0x181ded080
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
		File Offset 0x01DEBF30
		Ram Offset 0x181ded130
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
		File Offset 0x01DEBFD0
		Ram Offset 0x181ded1d0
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
		File Offset 0x01DEC060
		Ram Offset 0x181ded260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sanction
			Type: System.IntPtr
			Default Value: 
	Method: EOS_Sanctions_QueryActivePlayerSanctions:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DEC0E0
		Ram Offset 0x181ded2e0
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
		File Offset 0x01DEC190
		Ram Offset 0x181ded390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionAttribute
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_CopyInfo:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEC210
		Ram Offset 0x181ded410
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
		File Offset 0x01DEC2B0
		Ram Offset 0x181ded4b0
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
		File Offset 0x01DEC350
		Ram Offset 0x181ded550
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
		File Offset 0x01DEC3F0
		Ram Offset 0x181ded5f0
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
		File Offset 0x01DEC480
		Ram Offset 0x181ded680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionDetails_Release:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01DEC500
		Ram Offset 0x181ded700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_AddAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEC580
		Ram Offset 0x181ded780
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
		File Offset 0x01DEC610
		Ram Offset 0x181ded810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionModificationHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionModification_RemoveAttribute:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEC690
		Ram Offset 0x181ded890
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
		File Offset 0x01DEC720
		Ram Offset 0x181ded920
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
		File Offset 0x01DEC7B0
		Ram Offset 0x181ded9b0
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
		File Offset 0x01DEC840
		Ram Offset 0x181deda40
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
		File Offset 0x01DEC8D0
		Ram Offset 0x181dedad0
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
		File Offset 0x01DEC960
		Ram Offset 0x181dedb60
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
		File Offset 0x01DEC9F0
		Ram Offset 0x181dedbf0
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
		File Offset 0x01DECA80
		Ram Offset 0x181dedc80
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
		File Offset 0x01DECB20
		Ram Offset 0x181dedd20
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
		File Offset 0x01DECBD0
		Ram Offset 0x181deddd0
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
		File Offset 0x01DECC60
		Ram Offset 0x181dede60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionSearchHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_SessionSearch_RemoveParameter:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DECCE0
		Ram Offset 0x181dedee0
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
		File Offset 0x01DECD70
		Ram Offset 0x181dedf70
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
		File Offset 0x01DECE00
		Ram Offset 0x181dee000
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
		File Offset 0x01DECE90
		Ram Offset 0x181dee090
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
		File Offset 0x01DECF20
		Ram Offset 0x181dee120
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
		File Offset 0x01DECFB0
		Ram Offset 0x181dee1b0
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
		File Offset 0x01DED060
		Ram Offset 0x181dee260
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
		File Offset 0x01DED110
		Ram Offset 0x181dee310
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
		File Offset 0x01DED1C0
		Ram Offset 0x181dee3c0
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
		File Offset 0x01DED260
		Ram Offset 0x181dee460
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
		File Offset 0x01DED300
		Ram Offset 0x181dee500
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
		File Offset 0x01DED3A0
		Ram Offset 0x181dee5a0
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
		File Offset 0x01DED440
		Ram Offset 0x181dee640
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
		File Offset 0x01DED4E0
		Ram Offset 0x181dee6e0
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
		File Offset 0x01DED580
		Ram Offset 0x181dee780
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
		File Offset 0x01DED630
		Ram Offset 0x181dee830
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
		File Offset 0x01DED6C0
		Ram Offset 0x181dee8c0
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
		File Offset 0x01DED770
		Ram Offset 0x181dee970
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
		File Offset 0x01DED800
		Ram Offset 0x181deea00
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
		File Offset 0x01DED8B0
		Ram Offset 0x181deeab0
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
		File Offset 0x01DED940
		Ram Offset 0x181deeb40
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
		File Offset 0x01DED9F0
		Ram Offset 0x181deebf0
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
		File Offset 0x01DEDAA0
		Ram Offset 0x181deeca0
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
		File Offset 0x01DEDB50
		Ram Offset 0x181deed50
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
		File Offset 0x01DEDC00
		Ram Offset 0x181deee00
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
		File Offset 0x01DEDC90
		Ram Offset 0x181deee90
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
		File Offset 0x01DEDD20
		Ram Offset 0x181deef20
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
		File Offset 0x01DEDDB0
		Ram Offset 0x181deefb0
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
		File Offset 0x01DEDE60
		Ram Offset 0x181def060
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
		File Offset 0x01DEDF10
		Ram Offset 0x181def110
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
		File Offset 0x01DEE060
		Ram Offset 0x181def260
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
		File Offset 0x01DEDFC0
		Ram Offset 0x181def1c0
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
		File Offset 0x01DEE110
		Ram Offset 0x181def310
		Virtual Method Slot: 65535

	Method: EOS_Stats_CopyStatByIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEE180
		Ram Offset 0x181def380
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
		File Offset 0x01DEE220
		Ram Offset 0x181def420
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
		File Offset 0x01DEE2C0
		Ram Offset 0x181def4c0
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
		File Offset 0x01DEE350
		Ram Offset 0x181def550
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
		File Offset 0x01DEE400
		Ram Offset 0x181def600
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
		File Offset 0x01DEE4B0
		Ram Offset 0x181def6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stat
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_CancelRequest:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEE530
		Ram Offset 0x181def730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_GetFileRequestState:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEE5B0
		Ram Offset 0x181def7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorageFileTransferRequest_GetFilename:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEE630
		Ram Offset 0x181def830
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
		File Offset 0x01DEE6D0
		Ram Offset 0x181def8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: titleStorageFileTransferHandle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_CopyFileMetadataAtIndex:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DEE750
		Ram Offset 0x181def950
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
		File Offset 0x01DEE7F0
		Ram Offset 0x181def9f0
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
		File Offset 0x01DEE890
		Ram Offset 0x181defa90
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
		File Offset 0x01DEE940
		Ram Offset 0x181defb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileMetadata
			Type: System.IntPtr
			Default Value: 
	Method: EOS_TitleStorage_GetFileMetadataCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x01DEE9C0
		Ram Offset 0x181defbc0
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
		File Offset 0x01DEEB00
		Ram Offset 0x181defd00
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
		File Offset 0x01DEEA50
		Ram Offset 0x181defc50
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
		File Offset 0x01DEEBB0
		Ram Offset 0x181defdb0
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
		File Offset 0x01DEEC60
		Ram Offset 0x181defe60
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
		File Offset 0x01DEECF0
		Ram Offset 0x181defef0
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
		File Offset 0x01DEEDA0
		Ram Offset 0x181deffa0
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
		File Offset 0x01DEEE30
		Ram Offset 0x181df0030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UI_GetToggleFriendsKey:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.UI.KeyCombination
		File Offset 0x01DEEEB0
		Ram Offset 0x181df00b0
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
		File Offset 0x01DEEF40
		Ram Offset 0x181df0140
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
		File Offset 0x01DEEFF0
		Ram Offset 0x181df01f0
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
		File Offset 0x01DEF080
		Ram Offset 0x181df0280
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
		File Offset 0x01DEF110
		Ram Offset 0x181df0310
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
		File Offset 0x01DEF1A0
		Ram Offset 0x181df03a0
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
		File Offset 0x01DEF230
		Ram Offset 0x181df0430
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
		File Offset 0x01DEF2E0
		Ram Offset 0x181df04e0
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
		File Offset 0x01DEF380
		Ram Offset 0x181df0580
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
		File Offset 0x01DEF420
		Ram Offset 0x181df0620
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
		File Offset 0x01DEF4C0
		Ram Offset 0x181df06c0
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
		File Offset 0x01DEF560
		Ram Offset 0x181df0760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalUserInfo
			Type: System.IntPtr
			Default Value: 
	Method: EOS_UserInfo_GetExternalUserInfoCount:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x01DEF5E0
		Ram Offset 0x181df07e0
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
		File Offset 0x01DEF7D0
		Ram Offset 0x181df09d0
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
		File Offset 0x01DEF670
		Ram Offset 0x181df0870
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
		File Offset 0x01DEF720
		Ram Offset 0x181df0920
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
		File Offset 0x01DEF880
		Ram Offset 0x181df0a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userInfo
			Type: System.IntPtr
			Default Value: 
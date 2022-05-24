Type: Bindings


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Achievements_AddNotifyAchievementsUnlocked(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInternal notificationFn)
		. = 21
		. = 46

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Achievements_AddNotifyAchievementsUnlockedV2(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Internal notificationFn)
		. = 21
		. = 48

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyAchievementDefinitionByAchievementId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outDefinition)
		. = 21
		. = 57
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyAchievementDefinitionByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outDefinition)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outDefinition)
		. = 21
		. = 59
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyAchievementDefinitionV2ByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outDefinition)
		. = 21
		. = 51
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyPlayerAchievementByAchievementId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAchievement)
		. = 21
		. = 53
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyPlayerAchievementByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAchievement)
		. = 21
		. = 45
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyUnlockedAchievementByAchievementId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAchievement)
		. = 21
		. = 55
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Achievements_CopyUnlockedAchievementByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAchievement)
		. = 21
		. = 47
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_DefinitionV2_Release(System.IntPtr achievementDefinition)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_Definition_Release(System.IntPtr achievementDefinition)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Achievements_GetAchievementDefinitionCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Achievements_GetPlayerAchievementCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Achievements_GetUnlockedAchievementCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_PlayerAchievement_Release(System.IntPtr achievement)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_QueryDefinitions(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInternal completionDelegate)
		. = 21
		. = 33

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_QueryPlayerAchievements(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInternal completionDelegate)
		. = 21
		. = 40

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_RemoveNotifyAchievementsUnlocked(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_UnlockAchievements(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInternal completionDelegate)
		. = 21
		. = 35

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Achievements_UnlockedAchievement_Release(System.IntPtr achievement)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ActiveSession_CopyInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outActiveSessionInfo)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_ActiveSession_GetRegisteredPlayerByIndex(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_ActiveSession_GetRegisteredPlayerCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_ActiveSession_Info_Release(System.IntPtr activeSessionInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_ActiveSession_Release(System.IntPtr activeSessionHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_AddExternalIntegrityCatalog(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatClient_AddNotifyMessageToPeer(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallbackInternal notificationFn)
		. = 21
		. = 42

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatClient_AddNotifyMessageToServer(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInternal notificationFn)
		. = 21
		. = 44

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatClient_AddNotifyPeerActionRequired(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallbackInternal notificationFn)
		. = 21
		. = 47

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatClient_AddNotifyPeerAuthStatusChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallbackInternal notificationFn)
		. = 21
		. = 50

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_BeginSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_EndSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_GetProtectMessageOutputLength(System.IntPtr handle, System.IntPtr options, System.UInt32& outBufferSizeBytes)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_PollStatus(System.IntPtr handle, System.IntPtr options, Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType& outViolationType, System.IntPtr outMessage)
		. = 21
		. = 30
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_ProtectMessage(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.UInt32& outBytesWritten)
		. = 21
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_ReceiveMessageFromPeer(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_ReceiveMessageFromServer(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_RegisterPeer(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatClient_RemoveNotifyMessageToPeer(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatClient_RemoveNotifyMessageToServer(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatClient_RemoveNotifyPeerActionRequired(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatClient_RemoveNotifyPeerAuthStatusChanged(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_UnprotectMessage(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.UInt32& outBytesWritten)
		. = 21
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatClient_UnregisterPeer(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatServer_AddNotifyClientActionRequired(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallbackInternal notificationFn)
		. = 21
		. = 49

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatServer_AddNotifyClientAuthStatusChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallbackInternal notificationFn)
		. = 21
		. = 52

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_AntiCheatServer_AddNotifyMessageToClient(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallbackInternal notificationFn)
		. = 21
		. = 44

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_BeginSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_EndSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_GetProtectMessageOutputLength(System.IntPtr handle, System.IntPtr options, System.UInt32& outBufferSizeBytes)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogEvent(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogGameRoundEnd(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogGameRoundStart(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerDespawn(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerRevive(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerSpawn(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerTakeDamage(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerTick(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerUseAbility(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_LogPlayerUseWeapon(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_ProtectMessage(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.UInt32& outBytesWritten)
		. = 21
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_ReceiveMessageFromClient(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_RegisterClient(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_RegisterEvent(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatServer_RemoveNotifyClientActionRequired(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatServer_RemoveNotifyClientAuthStatusChanged(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_AntiCheatServer_RemoveNotifyMessageToClient(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_SetClientDetails(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_SetClientNetworkState(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_SetGameSessionId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_UnprotectMessage(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.UInt32& outBytesWritten)
		. = 21
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_AntiCheatServer_UnregisterClient(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Auth_AddNotifyLoginStatusChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnLoginStatusChangedCallbackInternal notification)
		. = 21
		. = 36

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Auth_CopyIdToken(System.IntPtr handle, System.IntPtr options, System.IntPtr& outIdToken)
		. = 21
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Auth_CopyUserAuthToken(System.IntPtr handle, System.IntPtr options, System.IntPtr localUserId, System.IntPtr& outUserAuthToken)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_DeletePersistentAuth(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnDeletePersistentAuthCallbackInternal completionDelegate)
		. = 21
		. = 29

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Auth_GetLoggedInAccountByIndex(System.IntPtr handle, System.Int32 index)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_Auth_GetLoggedInAccountsCount(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.LoginStatus EOS_Auth_GetLoginStatus(System.IntPtr handle, System.IntPtr localUserId)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Auth_GetMergedAccountByIndex(System.IntPtr handle, System.IntPtr localUserId, System.UInt32 index)
		. = 21
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Auth_GetMergedAccountsCount(System.IntPtr handle, System.IntPtr localUserId)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Auth_GetSelectedAccountId(System.IntPtr handle, System.IntPtr localUserId, System.IntPtr& outSelectedAccountId)
		. = 21
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_IdToken_Release(System.IntPtr idToken)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_LinkAccount(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnLinkAccountCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_Login(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnLoginCallbackInternal completionDelegate)
		. = 21
		. = 14

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_Logout(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnLogoutCallbackInternal completionDelegate)
		. = 21
		. = 15

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_QueryIdToken(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnQueryIdTokenCallbackInternal completionDelegate)
		. = 21
		. = 21

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_RemoveNotifyLoginStatusChanged(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_Token_Release(System.IntPtr authToken)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_VerifyIdToken(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnVerifyIdTokenCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Auth_VerifyUserAuth(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Auth.OnVerifyUserAuthCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ByteArray_ToString(System.IntPtr byteArray, System.UInt32 length, System.IntPtr outBuffer, System.UInt32& inOutBufferLength)
		. = 21
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Connect_AddNotifyAuthExpiration(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnAuthExpirationCallbackInternal notification)
		. = 21
		. = 35

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Connect_AddNotifyLoginStatusChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnLoginStatusChangedCallbackInternal notification)
		. = 21
		. = 39

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_CopyIdToken(System.IntPtr handle, System.IntPtr options, System.IntPtr& outIdToken)
		. = 21
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_CopyProductUserExternalAccountByAccountId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalAccountInfo)
		. = 21
		. = 53
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_CopyProductUserExternalAccountByAccountType(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalAccountInfo)
		. = 21
		. = 55
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_CopyProductUserExternalAccountByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalAccountInfo)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_CopyProductUserInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalAccountInfo)
		. = 21
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_CreateDeviceId(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnCreateDeviceIdCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_CreateUser(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnCreateUserCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_DeleteDeviceId(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnDeleteDeviceIdCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_ExternalAccountInfo_Release(System.IntPtr externalAccountInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Connect_GetExternalAccountMapping(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Connect_GetLoggedInUserByIndex(System.IntPtr handle, System.Int32 index)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_Connect_GetLoggedInUsersCount(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.LoginStatus EOS_Connect_GetLoginStatus(System.IntPtr handle, System.IntPtr localUserId)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Connect_GetProductUserExternalAccountCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Connect_GetProductUserIdMapping(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_IdToken_Release(System.IntPtr idToken)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_LinkAccount(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnLinkAccountCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_Login(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnLoginCallbackInternal completionDelegate)
		. = 21
		. = 17

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_QueryExternalAccountMappings(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallbackInternal completionDelegate)
		. = 21
		. = 40

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_QueryProductUserIdMappings(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallbackInternal completionDelegate)
		. = 21
		. = 38

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_RemoveNotifyAuthExpiration(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_RemoveNotifyLoginStatusChanged(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_TransferDeviceIdAccount(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallbackInternal completionDelegate)
		. = 21
		. = 35

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_UnlinkAccount(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnUnlinkAccountCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Connect_VerifyIdToken(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Connect.OnVerifyIdTokenCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ContinuanceToken_ToString(System.IntPtr continuanceToken, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_CustomInvites_AddNotifyCustomInviteAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInternal notificationFn)
		. = 21
		. = 47

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_CustomInvites_AddNotifyCustomInviteReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInternal notificationFn)
		. = 21
		. = 47

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_CustomInvites_FinalizeInvite(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_CustomInvites_RemoveNotifyCustomInviteAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_CustomInvites_RemoveNotifyCustomInviteReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_CustomInvites_SendCustomInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallbackInternal completionDelegate)
		. = 21
		. = 34

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_CustomInvites_SetCustomInvite(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_EResult_IsOperationComplete(Epic.OnlineServices.Result result)
		System.Int32 local1 = result.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_EResult_ToString(Epic.OnlineServices.Result result)
		System.Int32 local1 = result.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_CatalogItem_Release(System.IntPtr catalogItem)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_CatalogOffer_Release(System.IntPtr catalogOffer)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_CatalogRelease_Release(System.IntPtr catalogRelease)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_Checkout(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnCheckoutCallbackInternal completionDelegate)
		. = 21
		. = 17

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyEntitlementById(System.IntPtr handle, System.IntPtr options, System.IntPtr& outEntitlement)
		. = 21
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyEntitlementByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outEntitlement)
		. = 21
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyEntitlementByNameAndIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outEntitlement)
		. = 21
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyItemById(System.IntPtr handle, System.IntPtr options, System.IntPtr& outItem)
		. = 21
		. = 21
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyItemImageInfoByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outImageInfo)
		. = 21
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyItemReleaseByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outRelease)
		. = 21
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyOfferById(System.IntPtr handle, System.IntPtr options, System.IntPtr& outOffer)
		. = 21
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyOfferByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outOffer)
		. = 21
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyOfferImageInfoByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outImageInfo)
		. = 21
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyOfferItemByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outItem)
		. = 21
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyTransactionById(System.IntPtr handle, System.IntPtr options, System.IntPtr& outTransaction)
		. = 21
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_CopyTransactionByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outTransaction)
		. = 21
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_Entitlement_Release(System.IntPtr entitlement)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetEntitlementsByNameCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetEntitlementsCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetItemImageInfoCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetItemReleaseCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetOfferCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetOfferImageInfoCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetOfferItemCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_GetTransactionCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_KeyImageInfo_Release(System.IntPtr keyImageInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_QueryEntitlements(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnQueryEntitlementsCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_QueryOffers(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnQueryOffersCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_QueryOwnership(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnQueryOwnershipCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_QueryOwnershipToken(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallbackInternal completionDelegate)
		. = 21
		. = 28

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_RedeemEntitlements(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallbackInternal completionDelegate)
		. = 21
		. = 27

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_Transaction_CopyEntitlementByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outEntitlement)
		. = 21
		. = 43
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Ecom_Transaction_GetEntitlementsCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Ecom_Transaction_GetTransactionId(System.IntPtr handle, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Ecom_Transaction_Release(System.IntPtr transaction)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_EpicAccountId_FromString(System.IntPtr accountIdString)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_EpicAccountId_IsValid(System.IntPtr accountId)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_EpicAccountId_ToString(System.IntPtr accountId, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Friends_AcceptInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Friends.OnAcceptInviteCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Friends_AddNotifyFriendsUpdate(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Friends.OnFriendsUpdateCallbackInternal friendsUpdateHandler)
		. = 21
		. = 34

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Friends_GetFriendAtIndex(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_Friends_GetFriendsCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Friends.FriendsStatus EOS_Friends_GetStatus(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Friends_QueryFriends(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Friends.OnQueryFriendsCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Friends_RejectInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Friends.OnRejectInviteCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Friends_RemoveNotifyFriendsUpdate(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Friends_SendInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Friends.OnSendInviteCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Initialize(System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_KWS_AddNotifyPermissionsUpdateReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallbackInternal notificationFn)
		. = 21
		. = 42

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_KWS_CopyPermissionByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outPermission)
		. = 21
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_CreateUser(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnCreateUserCallbackInternal completionDelegate)
		. = 21
		. = 18

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_KWS_GetPermissionByKey(System.IntPtr handle, System.IntPtr options, Epic.OnlineServices.KWS.KWSPermissionStatus& outPermission)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_KWS_GetPermissionsCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_PermissionStatus_Release(System.IntPtr permissionStatus)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_QueryAgeGate(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnQueryAgeGateCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_QueryPermissions(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnQueryPermissionsCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_RemoveNotifyPermissionsUpdateReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_RequestPermissions(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnRequestPermissionsCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_KWS_UpdateParentEmail(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.KWS.OnUpdateParentEmailCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardDefinitionByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardDefinition)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardDefinition)
		. = 21
		. = 57
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardRecordByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardRecord)
		. = 21
		. = 45
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardRecordByUserId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardRecord)
		. = 21
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardUserScoreByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardUserScore)
		. = 21
		. = 48
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Leaderboards_CopyLeaderboardUserScoreByUserId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLeaderboardUserScore)
		. = 21
		. = 49
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_Definition_Release(System.IntPtr leaderboardDefinition)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Leaderboards_GetLeaderboardDefinitionCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Leaderboards_GetLeaderboardRecordCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Leaderboards_GetLeaderboardUserScoreCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_LeaderboardDefinition_Release(System.IntPtr leaderboardDefinition)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_LeaderboardRecord_Release(System.IntPtr leaderboardRecord)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_LeaderboardUserScore_Release(System.IntPtr leaderboardUserScore)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_QueryLeaderboardDefinitions(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal completionDelegate)
		. = 21
		. = 44

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_QueryLeaderboardRanks(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInternal completionDelegate)
		. = 21
		. = 38

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Leaderboards_QueryLeaderboardUserScores(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInternal completionDelegate)
		. = 21
		. = 43

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyDetails_CopyAttributeByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAttribute)
		. = 21
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyDetails_CopyAttributeByKey(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAttribute)
		. = 21
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyDetails_CopyInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyDetailsInfo)
		. = 21
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyDetails_CopyMemberAttributeByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAttribute)
		. = 21
		. = 43
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyDetails_CopyMemberAttributeByKey(System.IntPtr handle, System.IntPtr options, System.IntPtr& outAttribute)
		. = 21
		. = 41
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_LobbyDetails_GetAttributeCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_LobbyDetails_GetLobbyOwner(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_LobbyDetails_GetMemberAttributeCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_LobbyDetails_GetMemberByIndex(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_LobbyDetails_GetMemberCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_LobbyDetails_Info_Release(System.IntPtr lobbyDetailsInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_LobbyDetails_Release(System.IntPtr lobbyHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_AddAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_AddMemberAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_LobbyModification_Release(System.IntPtr lobbyModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_RemoveAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_RemoveMemberAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_SetBucketId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_SetInvitesAllowed(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_SetMaxMembers(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbyModification_SetPermissionLevel(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_CopySearchResultByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyDetailsHandle)
		. = 21
		. = 39
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_LobbySearch_Find(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.LobbySearchOnFindCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_LobbySearch_GetSearchResultCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_LobbySearch_Release(System.IntPtr lobbySearchHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_RemoveParameter(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_SetLobbyId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_SetMaxResults(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_SetParameter(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_LobbySearch_SetTargetUserId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyJoinLobbyAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallbackInternal notificationFn)
		. = 21
		. = 36

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyLobbyInviteAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallbackInternal notificationFn)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyLobbyInviteReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallbackInternal notificationFn)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyLobbyMemberStatusReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallbackInternal notificationFn)
		. = 21
		. = 44

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyLobbyMemberUpdateReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallbackInternal notificationFn)
		. = 21
		. = 44

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyLobbyUpdateReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallbackInternal notificationFn)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Lobby_AddNotifyRTCRoomConnectionChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallbackInternal notificationFn)
		. = 21
		. = 43

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_Attribute_Release(System.IntPtr lobbyAttribute)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_CopyLobbyDetailsHandle(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyDetailsHandle)
		. = 21
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_CopyLobbyDetailsHandleByInviteId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyDetailsHandle)
		. = 21
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_CopyLobbyDetailsHandleByUiEventId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyDetailsHandle)
		. = 21
		. = 43
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_CreateLobby(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnCreateLobbyCallbackInternal completionDelegate)
		. = 21
		. = 21

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_CreateLobbySearch(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbySearchHandle)
		. = 21
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_DestroyLobby(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnDestroyLobbyCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Lobby_GetInviteCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_GetInviteIdByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_GetRTCRoomName(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.UInt32& inOutBufferLength)
		. = 21
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_IsRTCRoomConnected(System.IntPtr handle, System.IntPtr options, System.Int32& bOutIsConnected)
		. = 21
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_JoinLobby(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnJoinLobbyCallbackInternal completionDelegate)
		. = 21
		. = 19

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_KickMember(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnKickMemberCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_LeaveLobby(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnLeaveLobbyCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_PromoteMember(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnPromoteMemberCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_QueryInvites(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnQueryInvitesCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RejectInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnRejectInviteCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyJoinLobbyAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyLobbyInviteAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyLobbyInviteReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyLobbyMemberStatusReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyLobbyMemberUpdateReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyLobbyUpdateReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_RemoveNotifyRTCRoomConnectionChanged(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_SendInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnSendInviteCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Lobby_UpdateLobby(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Lobby.OnUpdateLobbyCallbackInternal completionDelegate)
		. = 21
		. = 21

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Lobby_UpdateLobbyModification(System.IntPtr handle, System.IntPtr options, System.IntPtr& outLobbyModificationHandle)
		. = 21
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Logging_SetCallback(Epic.OnlineServices.Logging.LogMessageFuncInternal callback)

		[instruction error - managed method being called is null]
		return -784334848



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Logging_SetLogLevel(Epic.OnlineServices.Logging.LogCategory logCategory, Epic.OnlineServices.Logging.LogLevel logLevel)
		System.Int32 local2 = logLevel.value__
		System.Int32 local3 = logCategory.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Metrics_BeginPlayerSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Metrics_EndPlayerSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Mods_CopyModInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outEnumeratedMods)
		. = 21
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Mods_EnumerateMods(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Mods.OnEnumerateModsCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Mods_InstallMod(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Mods.OnInstallModCallbackInternal completionDelegate)
		. = 21
		. = 19

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Mods_ModInfo_Release(System.IntPtr modInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Mods_UninstallMod(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Mods.OnUninstallModCallbackInternal completionDelegate)
		. = 21
		. = 21

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Mods_UpdateMod(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Mods.OnUpdateModCallbackInternal completionDelegate)
		. = 21
		. = 18

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_AcceptConnection(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_P2P_AddNotifyIncomingPacketQueueFull(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallbackInternal incomingPacketQueueFullHandler)
		. = 21
		. = 40

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_P2P_AddNotifyPeerConnectionClosed(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallbackInternal connectionClosedHandler)
		. = 21
		. = 37

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_P2P_AddNotifyPeerConnectionEstablished(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallbackInternal connectionEstablishedHandler)
		. = 21
		. = 42

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_P2P_AddNotifyPeerConnectionRequest(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallbackInternal connectionRequestHandler)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_ClearPacketQueue(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_CloseConnection(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_CloseConnections(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_GetNATType(System.IntPtr handle, System.IntPtr options, Epic.OnlineServices.P2P.NATType& outNATType)
		. = 21
		. = 18
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_GetNextReceivedPacketSize(System.IntPtr handle, System.IntPtr options, System.UInt32& outPacketSizeBytes)
		. = 21
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_GetPacketQueueInfo(System.IntPtr handle, System.IntPtr options, Epic.OnlineServices.P2P.PacketQueueInfoInternal& outPacketQueueInfo)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_GetPortRange(System.IntPtr handle, System.IntPtr options, System.UInt16& outPort, System.UInt16& outNumAdditionalPortsToTry)
		. = 21
		. = 20
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_GetRelayControl(System.IntPtr handle, System.IntPtr options, Epic.OnlineServices.P2P.RelayControl& outRelayControl)
		. = 21
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_P2P_QueryNATType(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_ReceivePacket(System.IntPtr handle, System.IntPtr options, System.IntPtr& outPeerId, Epic.OnlineServices.P2P.SocketIdInternal& outSocketId, System.Byte& outChannel, System.IntPtr outData, System.UInt32& outBytesWritten)
		. = 21
		. = 21
		. = 0
		. = 2
		. = 56
		. = 0
		ulong local7 = 0
		ulong local11 = 0
		outSocketId.m_ApiVersion = local11
		return constant9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_P2P_RemoveNotifyIncomingPacketQueueFull(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_P2P_RemoveNotifyPeerConnectionClosed(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_P2P_RemoveNotifyPeerConnectionEstablished(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_P2P_RemoveNotifyPeerConnectionRequest(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_SendPacket(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_SetPacketQueueSize(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_SetPortRange(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_P2P_SetRelayControl(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_CheckForLauncherAndRestart(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_Create(System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetAchievementsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_GetActiveCountryCode(System.IntPtr handle, System.IntPtr localUserId, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_GetActiveLocaleCode(System.IntPtr handle, System.IntPtr localUserId, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetAntiCheatClientInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetAntiCheatServerInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetAuthInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetConnectInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetCustomInvitesInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetEcomInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetFriendsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetKWSInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetLeaderboardsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetLobbyInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetMetricsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetModsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_GetOverrideCountryCode(System.IntPtr handle, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 35
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_GetOverrideLocaleCode(System.IntPtr handle, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetP2PInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetPlayerDataStorageInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetPresenceInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetProgressionSnapshotInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetRTCAdminInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetRTCInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetReportsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetSanctionsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetSessionsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetStatsInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetTitleStorageInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetUIInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_Platform_GetUserInfoInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Platform_Release(System.IntPtr handle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_SetOverrideCountryCode(System.IntPtr handle, System.IntPtr newCountryCode)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Platform_SetOverrideLocaleCode(System.IntPtr handle, System.IntPtr newLocaleCode)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Platform_Tick(System.IntPtr handle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorageFileTransferRequest_CancelRequest(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorageFileTransferRequest_GetFileRequestState(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorageFileTransferRequest_GetFilename(System.IntPtr handle, System.UInt32 filenameStringBufferSizeBytes, System.IntPtr outStringBuffer, System.Int32& outStringLength)
		. = 21
		. = 52
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorageFileTransferRequest_Release(System.IntPtr playerDataStorageFileTransferHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorage_CopyFileMetadataAtIndex(System.IntPtr handle, System.IntPtr copyFileMetadataOptions, System.IntPtr& outMetadata)
		. = 21
		. = 45
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorage_CopyFileMetadataByFilename(System.IntPtr handle, System.IntPtr copyFileMetadataOptions, System.IntPtr& outMetadata)
		. = 21
		. = 48
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorage_DeleteCache(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallbackInternal completionCallback)
		. = 21
		. = 33

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorage_DeleteFile(System.IntPtr handle, System.IntPtr deleteOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 32

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorage_DuplicateFile(System.IntPtr handle, System.IntPtr duplicateOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 35

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorage_FileMetadata_Release(System.IntPtr fileMetadata)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PlayerDataStorage_GetFileMetadataCount(System.IntPtr handle, System.IntPtr getFileMetadataCountOptions, System.Int32& outFileMetadataCount)
		. = 21
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorage_QueryFile(System.IntPtr handle, System.IntPtr queryFileOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 31

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PlayerDataStorage_QueryFileList(System.IntPtr handle, System.IntPtr queryFileListOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallbackInternal completionCallback)
		. = 21
		. = 35

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_PlayerDataStorage_ReadFile(System.IntPtr handle, System.IntPtr readOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 30

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_PlayerDataStorage_WriteFile(System.IntPtr handle, System.IntPtr writeOptions, System.IntPtr clientData, Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 31

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PresenceModification_DeleteData(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_PresenceModification_Release(System.IntPtr presenceModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PresenceModification_SetData(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PresenceModification_SetJoinInfo(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PresenceModification_SetRawRichText(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_PresenceModification_SetStatus(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Presence_AddNotifyJoinGameAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Presence.OnJoinGameAcceptedCallbackInternal notificationFn)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Presence_AddNotifyOnPresenceChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Presence.OnPresenceChangedCallbackInternal notificationHandler)
		. = 21
		. = 39

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Presence_CopyPresence(System.IntPtr handle, System.IntPtr options, System.IntPtr& outPresence)
		. = 21
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Presence_CreatePresenceModification(System.IntPtr handle, System.IntPtr options, System.IntPtr& outPresenceModificationHandle)
		. = 21
		. = 39
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Presence_GetJoinInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_Presence_HasPresence(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Presence_Info_Release(System.IntPtr presenceInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Presence_QueryPresence(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Presence_RemoveNotifyJoinGameAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Presence_RemoveNotifyOnPresenceChanged(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Presence_SetPresence(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Presence.SetPresenceCompleteCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_ProductUserId_FromString(System.IntPtr productUserIdString)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_ProductUserId_IsValid(System.IntPtr accountId)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ProductUserId_ToString(System.IntPtr accountId, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ProgressionSnapshot_AddProgression(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ProgressionSnapshot_BeginSnapshot(System.IntPtr handle, System.IntPtr options, System.UInt32& outSnapshotId)
		. = 21
		. = 37
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_ProgressionSnapshot_DeleteSnapshot(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallbackInternal completionDelegate)
		. = 21
		. = 38

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_ProgressionSnapshot_EndSnapshot(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_ProgressionSnapshot_SubmitSnapshot(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallbackInternal completionDelegate)
		. = 21
		. = 38

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAdmin_CopyUserTokenByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outUserToken)
		. = 21
		. = 33
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAdmin_CopyUserTokenByUserId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outUserToken)
		. = 21
		. = 34
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAdmin_Kick(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAdmin.OnKickCompleteCallbackInternal completionDelegate)
		. = 21
		. = 17

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAdmin_QueryJoinRoomToken(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallbackInternal completionDelegate)
		. = 21
		. = 31

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAdmin_SetParticipantHardMute(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallbackInternal completionDelegate)
		. = 21
		. = 35

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAdmin_UserToken_Release(System.IntPtr userToken)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyAudioBeforeRender(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallbackInternal completionDelegate)
		. = 21
		. = 39

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyAudioBeforeSend(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallbackInternal completionDelegate)
		. = 21
		. = 37

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyAudioDevicesChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallbackInternal completionDelegate)
		. = 21
		. = 41

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyAudioInputState(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnAudioInputStateCallbackInternal completionDelegate)
		. = 21
		. = 37

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyAudioOutputState(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallbackInternal completionDelegate)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTCAudio_AddNotifyParticipantUpdated(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallbackInternal completionDelegate)
		. = 21
		. = 40

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_RTCAudio_GetAudioInputDeviceByIndex(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_RTCAudio_GetAudioInputDevicesCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_RTCAudio_GetAudioOutputDeviceByIndex(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_RTCAudio_GetAudioOutputDevicesCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAudio_RegisterPlatformAudioUser(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyAudioBeforeRender(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyAudioBeforeSend(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyAudioDevicesChanged(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyAudioInputState(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyAudioOutputState(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_RemoveNotifyParticipantUpdated(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAudio_SendAudio(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAudio_SetAudioInputSettings(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAudio_SetAudioOutputSettings(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTCAudio_UnregisterPlatformAudioUser(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_UpdateReceiving(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallbackInternal completionDelegate)
		. = 21
		. = 28

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTCAudio_UpdateSending(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTCAudio.OnUpdateSendingCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTC_AddNotifyDisconnected(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTC.OnDisconnectedCallbackInternal completionDelegate)
		. = 21
		. = 29

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_RTC_AddNotifyParticipantStatusChanged(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTC.OnParticipantStatusChangedCallbackInternal completionDelegate)
		. = 21
		. = 41

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTC_BlockParticipant(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTC.OnBlockParticipantCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_RTC_GetAudioInterface(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTC_JoinRoom(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTC.OnJoinRoomCallbackInternal completionDelegate)
		. = 21
		. = 16

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTC_LeaveRoom(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.RTC.OnLeaveRoomCallbackInternal completionDelegate)
		. = 21
		. = 17

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTC_RemoveNotifyDisconnected(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_RTC_RemoveNotifyParticipantStatusChanged(System.IntPtr handle, System.UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTC_SetRoomSetting(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_RTC_SetSetting(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Reports_SendPlayerBehaviorReport(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallbackInternal completionDelegate)
		. = 21
		. = 36

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sanctions_CopyPlayerSanctionByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSanction)
		. = 21
		. = 39
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Sanctions_GetPlayerSanctionCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sanctions_PlayerSanction_Release(System.IntPtr sanction)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sanctions_QueryActivePlayerSanctions(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallbackInternal completionDelegate)
		. = 21
		. = 40

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionDetails_Attribute_Release(System.IntPtr sessionAttribute)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionDetails_CopyInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionInfo)
		. = 21
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionDetails_CopySessionAttributeByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionAttribute)
		. = 21
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionDetails_CopySessionAttributeByKey(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionAttribute)
		. = 21
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_SessionDetails_GetSessionAttributeCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionDetails_Info_Release(System.IntPtr sessionInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionDetails_Release(System.IntPtr sessionHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_AddAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionModification_Release(System.IntPtr sessionModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_RemoveAttribute(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetBucketId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetHostAddress(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetInvitesAllowed(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetJoinInProgressAllowed(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetMaxPlayers(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionModification_SetPermissionLevel(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_CopySearchResultByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionHandle)
		. = 21
		. = 41
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionSearch_Find(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.SessionSearchOnFindCallbackInternal completionDelegate)
		. = 21
		. = 22

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_SessionSearch_GetSearchResultCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_SessionSearch_Release(System.IntPtr sessionSearchHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_RemoveParameter(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_SetMaxResults(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_SetParameter(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_SetSessionId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_SessionSearch_SetTargetUserId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Sessions_AddNotifyJoinSessionAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallbackInternal notificationFn)
		. = 21
		. = 41

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Sessions_AddNotifySessionInviteAccepted(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallbackInternal notificationFn)
		. = 21
		. = 43

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_Sessions_AddNotifySessionInviteReceived(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallbackInternal notificationFn)
		. = 21
		. = 43

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CopyActiveSessionHandle(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionHandle)
		. = 21
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CopySessionHandleByInviteId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionHandle)
		. = 21
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CopySessionHandleByUiEventId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionHandle)
		. = 21
		. = 41
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CopySessionHandleForPresence(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionHandle)
		. = 21
		. = 41
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CreateSessionModification(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionModificationHandle)
		. = 21
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_CreateSessionSearch(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionSearchHandle)
		. = 21
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_DestroySession(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnDestroySessionCallbackInternal completionDelegate)
		. = 21
		. = 27

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_DumpSessionState(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_EndSession(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnEndSessionCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Sessions_GetInviteCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_GetInviteIdByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr outBuffer, System.Int32& inOutBufferLength)
		. = 21
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_IsUserInSession(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_JoinSession(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnJoinSessionCallbackInternal completionDelegate)
		. = 21
		. = 24

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_QueryInvites(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnQueryInvitesCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_RegisterPlayers(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnRegisterPlayersCallbackInternal completionDelegate)
		. = 21
		. = 28

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_RejectInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnRejectInviteCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_RemoveNotifyJoinSessionAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_RemoveNotifySessionInviteAccepted(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_RemoveNotifySessionInviteReceived(System.IntPtr handle, System.UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_SendInvite(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnSendInviteCallbackInternal completionDelegate)
		. = 21
		. = 23

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_StartSession(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnStartSessionCallbackInternal completionDelegate)
		. = 21
		. = 25

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_UnregisterPlayers(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnUnregisterPlayersCallbackInternal completionDelegate)
		. = 21
		. = 30

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Sessions_UpdateSession(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Sessions.OnUpdateSessionCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Sessions_UpdateSessionModification(System.IntPtr handle, System.IntPtr options, System.IntPtr& outSessionModificationHandle)
		. = 21
		. = 38
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Shutdown()
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Stats_CopyStatByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outStat)
		. = 21
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_Stats_CopyStatByName(System.IntPtr handle, System.IntPtr options, System.IntPtr& outStat)
		. = 21
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_Stats_GetStatsCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Stats_IngestStat(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Stats.OnIngestStatCompleteCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Stats_QueryStats(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInternal completionDelegate)
		. = 21
		. = 20

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_Stats_Stat_Release(System.IntPtr stat)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorageFileTransferRequest_CancelRequest(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorageFileTransferRequest_GetFileRequestState(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorageFileTransferRequest_GetFilename(System.IntPtr handle, System.UInt32 filenameStringBufferSizeBytes, System.IntPtr outStringBuffer, System.Int32& outStringLength)
		. = 21
		. = 47
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_TitleStorageFileTransferRequest_Release(System.IntPtr titleStorageFileTransferHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorage_CopyFileMetadataAtIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outMetadata)
		. = 21
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorage_CopyFileMetadataByFilename(System.IntPtr handle, System.IntPtr options, System.IntPtr& outMetadata)
		. = 21
		. = 43
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_TitleStorage_DeleteCache(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallbackInternal completionCallback)
		. = 21
		. = 28

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_TitleStorage_FileMetadata_Release(System.IntPtr fileMetadata)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_TitleStorage_GetFileMetadataCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_TitleStorage_QueryFile(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_TitleStorage_QueryFileList(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallbackInternal completionCallback)
		. = 21
		. = 30

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.IntPtr EOS_TitleStorage_ReadFile(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallbackInternal completionCallback)
		. = 21
		. = 25

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UI_AcknowledgeEventId(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt64 EOS_UI_AddNotifyDisplaySettingsUpdated(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInternal notificationFn)
		. = 21
		. = 38

		handle.GetObjectData()
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_UI_GetFriendsVisible(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.UI.NotificationLocation EOS_UI_GetNotificationLocationPreference(System.IntPtr handle)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.UI.KeyCombination EOS_UI_GetToggleFriendsKey(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UI_HideFriends(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UI.OnHideFriendsCallbackInternal completionDelegate)
		. = 21
		. = 18

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Int32 EOS_UI_IsValidKeyCombination(System.IntPtr handle, Epic.OnlineServices.UI.KeyCombination keyCombination)
		System.Int32 local2 = keyCombination.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UI_RemoveNotifyDisplaySettingsUpdated(System.IntPtr handle, System.UInt64 id)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UI_SetDisplayPreference(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UI_SetToggleFriendsKey(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UI_ShowFriends(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UI.OnShowFriendsCallbackInternal completionDelegate)
		. = 21
		. = 18

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UserInfo_CopyExternalUserInfoByAccountId(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalUserInfo)
		. = 21
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UserInfo_CopyExternalUserInfoByAccountType(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalUserInfo)
		. = 21
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UserInfo_CopyExternalUserInfoByIndex(System.IntPtr handle, System.IntPtr options, System.IntPtr& outExternalUserInfo)
		. = 21
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static Epic.OnlineServices.Result EOS_UserInfo_CopyUserInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr& outUserInfo)
		. = 21
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UserInfo_ExternalUserInfo_Release(System.IntPtr externalUserInfo)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.UInt32 EOS_UserInfo_GetExternalUserInfoCount(System.IntPtr handle, System.IntPtr options)
		return constant5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UserInfo_QueryUserInfo(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoCallbackInternal completionDelegate)
		. = 21
		. = 26

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UserInfo_QueryUserInfoByDisplayName(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallbackInternal completionDelegate)
		. = 21
		. = 39

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UserInfo_QueryUserInfoByExternalAccount(System.IntPtr handle, System.IntPtr options, System.IntPtr clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallbackInternal completionDelegate)
		. = 21
		. = 43

		handle.GetObjectData()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Bindings
	static System.Void EOS_UserInfo_Release(System.IntPtr userInfo)
		return



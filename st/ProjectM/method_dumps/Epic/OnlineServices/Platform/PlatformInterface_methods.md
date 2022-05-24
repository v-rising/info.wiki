Type: PlatformInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	static Epic.OnlineServices.Result Initialize(Epic.OnlineServices.Platform.AndroidInitializeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.AndroidInitializeOptionsInternal, Epic.OnlineServices.Platform.AndroidInitializeOptions>()

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Initialize(local1) //(IntPtr options)
		System.Int32 local6 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result CheckForLauncherAndRestart()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_CheckForLauncherAndRestart(InnerHandle) //(IntPtr handle)
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	static Epic.OnlineServices.Platform.PlatformInterface Create(Epic.OnlineServices.Platform.Options options)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.OptionsInternal, Epic.OnlineServices.Platform.Options>()

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_Create(local1) //(IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Platform.PlatformInterface>(intPtr, local1) //(IntPtr source, T& target)
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Achievements.AchievementsInterface GetAchievementsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetAchievementsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.AchievementsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result GetActiveCountryCode(Epic.OnlineServices.EpicAccountId localUserId, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet(local3, localUserId) //(IntPtr& target, Handle source)
		System.Int32 5 = 5

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 5) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_GetActiveCountryCode()
		System.Int32 local12 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result GetActiveLocaleCode(Epic.OnlineServices.EpicAccountId localUserId, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet(local3, localUserId) //(IntPtr& target, Handle source)
		System.Int32 10 = 10

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 10) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_GetActiveLocaleCode()
		System.Int32 local12 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface GetAntiCheatClientInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetAntiCheatClientInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface GetAntiCheatServerInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetAntiCheatServerInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Auth.AuthInterface GetAuthInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetAuthInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.AuthInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Connect.ConnectInterface GetConnectInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetConnectInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.ConnectInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.CustomInvites.CustomInvitesInterface GetCustomInvitesInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetCustomInvitesInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.CustomInvites.CustomInvitesInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Ecom.EcomInterface GetEcomInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetEcomInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.EcomInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Friends.FriendsInterface GetFriendsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetFriendsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Friends.FriendsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.KWS.KWSInterface GetKWSInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetKWSInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.KWS.KWSInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Leaderboards.LeaderboardsInterface GetLeaderboardsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetLeaderboardsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.LeaderboardsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Lobby.LobbyInterface GetLobbyInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetLobbyInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Metrics.MetricsInterface GetMetricsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetMetricsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Metrics.MetricsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Mods.ModsInterface GetModsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetModsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result GetOverrideCountryCode(System.String& outBuffer)
		System.Int32 5 = 5

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_GetOverrideCountryCode()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result GetOverrideLocaleCode(System.String& outBuffer)
		System.Int32 10 = 10

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_GetOverrideLocaleCode()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.P2P.P2PInterface GetP2PInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetP2PInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.P2PInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface GetPlayerDataStorageInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetPlayerDataStorageInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Presence.PresenceInterface GetPresenceInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetPresenceInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Presence.PresenceInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface GetProgressionSnapshotInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetProgressionSnapshotInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.RTCAdmin.RTCAdminInterface GetRTCAdminInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetRTCAdminInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAdmin.RTCAdminInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.RTC.RTCInterface GetRTCInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetRTCInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTC.RTCInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Reports.ReportsInterface GetReportsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetReportsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Reports.ReportsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Sanctions.SanctionsInterface GetSanctionsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetSanctionsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sanctions.SanctionsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Sessions.SessionsInterface GetSessionsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetSessionsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Stats.StatsInterface GetStatsInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetStatsInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Stats.StatsInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.TitleStorage.TitleStorageInterface GetTitleStorageInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetTitleStorageInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.TitleStorageInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.UI.UIInterface GetUIInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetUIInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UI.UIInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.UserInfo.UserInfoInterface GetUserInfoInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_GetUserInfoInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UserInfo.UserInfoInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	static Epic.OnlineServices.Result Initialize(Epic.OnlineServices.Platform.InitializeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.InitializeOptionsInternal, Epic.OnlineServices.Platform.InitializeOptions>()

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Initialize(local1) //(IntPtr options)
		System.Int32 local6 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Platform_Release(InnerHandle) //(IntPtr handle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result SetOverrideCountryCode(System.String newCountryCode)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_SetOverrideCountryCode(InnerHandle, local2) //(IntPtr handle, IntPtr newCountryCode)
		System.Int32 local9 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	Epic.OnlineServices.Result SetOverrideLocaleCode(System.String newLocaleCode)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Platform_SetOverrideLocaleCode(InnerHandle, local2) //(IntPtr handle, IntPtr newLocaleCode)
		System.Int32 local9 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	static Epic.OnlineServices.Result Shutdown()
		ulong local0 = 0

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Shutdown()
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	System.Void Tick()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Platform_Tick(InnerHandle) //(IntPtr handle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.PlatformInterface
	static Epic.OnlineServices.Platform.PlatformInterface Create(Epic.OnlineServices.Platform.WindowsOptions options)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Platform.WindowsOptionsInternal, Epic.OnlineServices.Platform.WindowsOptions>()

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Platform_Create(local1) //(IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Platform.PlatformInterface>(intPtr, local1) //(IntPtr source, T& target)
		return local1



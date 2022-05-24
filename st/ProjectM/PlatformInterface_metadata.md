Type: Epic.OnlineServices.Platform.PlatformInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AndroidinitializeoptionssysteminitializeoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CountrycodeMaxBufferLen
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: CountrycodeMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: InitializeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: InitializeThreadaffinityApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LocalecodeMaxBufferLen
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: LocalecodeMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: OptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Static Field: RtcoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PlatformWindowsrtcoptionsplatformspecificoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: Initialize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53970
		Ram Offset 0x184a54570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptions
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CheckForLauncherAndRestart:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A525E0
		Ram Offset 0x184a531e0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.PlatformInterface
		File Offset 0x04A526B0
		Ram Offset 0x184a532b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.Options
			Default Value: 
	Method: GetAchievementsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.AchievementsInterface
		File Offset 0x04A52770
		Ram Offset 0x184a53370
		Virtual Method Slot: 65535

	Method: GetActiveCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A52800
		Ram Offset 0x184a53400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetActiveLocaleCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A528F0
		Ram Offset 0x184a534f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserId
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
		Parameter 1:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetAntiCheatClientInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
		File Offset 0x04A529E0
		Ram Offset 0x184a535e0
		Virtual Method Slot: 65535

	Method: GetAntiCheatServerInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
		File Offset 0x04A52A70
		Ram Offset 0x184a53670
		Virtual Method Slot: 65535

	Method: GetAuthInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthInterface
		File Offset 0x04A52B00
		Ram Offset 0x184a53700
		Virtual Method Slot: 65535

	Method: GetConnectInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Connect.ConnectInterface
		File Offset 0x04A52B90
		Ram Offset 0x184a53790
		Virtual Method Slot: 65535

	Method: GetCustomInvitesInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
		File Offset 0x04A52C20
		Ram Offset 0x184a53820
		Virtual Method Slot: 65535

	Method: GetEcomInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.EcomInterface
		File Offset 0x04A52CB0
		Ram Offset 0x184a538b0
		Virtual Method Slot: 65535

	Method: GetFriendsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsInterface
		File Offset 0x04A52D40
		Ram Offset 0x184a53940
		Virtual Method Slot: 65535

	Method: GetKWSInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.KWS.KWSInterface
		File Offset 0x04A52DD0
		Ram Offset 0x184a539d0
		Virtual Method Slot: 65535

	Method: GetLeaderboardsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
		File Offset 0x04A52E60
		Ram Offset 0x184a53a60
		Virtual Method Slot: 65535

	Method: GetLobbyInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyInterface
		File Offset 0x04A52EF0
		Ram Offset 0x184a53af0
		Virtual Method Slot: 65535

	Method: GetMetricsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.MetricsInterface
		File Offset 0x04A52F80
		Ram Offset 0x184a53b80
		Virtual Method Slot: 65535

	Method: GetModsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModsInterface
		File Offset 0x04A53010
		Ram Offset 0x184a53c10
		Virtual Method Slot: 65535

	Method: GetOverrideCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A530A0
		Ram Offset 0x184a53ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetOverrideLocaleCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53160
		Ram Offset 0x184a53d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetP2PInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.P2PInterface
		File Offset 0x04A53220
		Ram Offset 0x184a53e20
		Virtual Method Slot: 65535

	Method: GetPlayerDataStorageInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
		File Offset 0x04A532B0
		Ram Offset 0x184a53eb0
		Virtual Method Slot: 65535

	Method: GetPresenceInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.PresenceInterface
		File Offset 0x04A53340
		Ram Offset 0x184a53f40
		Virtual Method Slot: 65535

	Method: GetProgressionSnapshotInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
		File Offset 0x04A533D0
		Ram Offset 0x184a53fd0
		Virtual Method Slot: 65535

	Method: GetRTCAdminInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
		File Offset 0x04A53460
		Ram Offset 0x184a54060
		Virtual Method Slot: 65535

	Method: GetRTCInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.RTCInterface
		File Offset 0x04A534F0
		Ram Offset 0x184a540f0
		Virtual Method Slot: 65535

	Method: GetReportsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Reports.ReportsInterface
		File Offset 0x04A53580
		Ram Offset 0x184a54180
		Virtual Method Slot: 65535

	Method: GetSanctionsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sanctions.SanctionsInterface
		File Offset 0x04A53610
		Ram Offset 0x184a54210
		Virtual Method Slot: 65535

	Method: GetSessionsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionsInterface
		File Offset 0x04A536A0
		Ram Offset 0x184a542a0
		Virtual Method Slot: 65535

	Method: GetStatsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Stats.StatsInterface
		File Offset 0x04A53730
		Ram Offset 0x184a54330
		Virtual Method Slot: 65535

	Method: GetTitleStorageInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
		File Offset 0x04A537C0
		Ram Offset 0x184a543c0
		Virtual Method Slot: 65535

	Method: GetUIInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.UIInterface
		File Offset 0x04A53850
		Ram Offset 0x184a54450
		Virtual Method Slot: 65535

	Method: GetUserInfoInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UserInfo.UserInfoInterface
		File Offset 0x04A538E0
		Ram Offset 0x184a544e0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53A10
		Ram Offset 0x184a54610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.InitializeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A53AB0
		Ram Offset 0x184a546b0
		Virtual Method Slot: 65535

	Method: SetOverrideCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53AC0
		Ram Offset 0x184a546c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newCountryCode
			Type: System.String
			Default Value: 
	Method: SetOverrideLocaleCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53B60
		Ram Offset 0x184a54760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLocaleCode
			Type: System.String
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A53C00
		Ram Offset 0x184a54800
		Virtual Method Slot: 65535

	Method: Tick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A53C10
		Ram Offset 0x184a54810
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.PlatformInterface
		File Offset 0x04A525F0
		Ram Offset 0x184a531f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.WindowsOptions
			Default Value: 
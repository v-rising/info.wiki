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
		File Offset 0x025AC550
		Ram Offset 0x1825ad750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.AndroidInitializeOptions
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CheckForLauncherAndRestart:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AB1C0
		Ram Offset 0x1825ac3c0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.PlatformInterface
		File Offset 0x025AB290
		Ram Offset 0x1825ac490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.Options
			Default Value: 
	Method: GetAchievementsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.AchievementsInterface
		File Offset 0x025AB350
		Ram Offset 0x1825ac550
		Virtual Method Slot: 65535

	Method: GetActiveCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AB3E0
		Ram Offset 0x1825ac5e0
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
		File Offset 0x025AB4D0
		Ram Offset 0x1825ac6d0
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
		File Offset 0x025AB5C0
		Ram Offset 0x1825ac7c0
		Virtual Method Slot: 65535

	Method: GetAntiCheatServerInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
		File Offset 0x025AB650
		Ram Offset 0x1825ac850
		Virtual Method Slot: 65535

	Method: GetAuthInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthInterface
		File Offset 0x025AB6E0
		Ram Offset 0x1825ac8e0
		Virtual Method Slot: 65535

	Method: GetConnectInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Connect.ConnectInterface
		File Offset 0x025AB770
		Ram Offset 0x1825ac970
		Virtual Method Slot: 65535

	Method: GetCustomInvitesInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
		File Offset 0x025AB800
		Ram Offset 0x1825aca00
		Virtual Method Slot: 65535

	Method: GetEcomInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.EcomInterface
		File Offset 0x025AB890
		Ram Offset 0x1825aca90
		Virtual Method Slot: 65535

	Method: GetFriendsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsInterface
		File Offset 0x025AB920
		Ram Offset 0x1825acb20
		Virtual Method Slot: 65535

	Method: GetKWSInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.KWS.KWSInterface
		File Offset 0x025AB9B0
		Ram Offset 0x1825acbb0
		Virtual Method Slot: 65535

	Method: GetLeaderboardsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
		File Offset 0x025ABA40
		Ram Offset 0x1825acc40
		Virtual Method Slot: 65535

	Method: GetLobbyInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyInterface
		File Offset 0x025ABAD0
		Ram Offset 0x1825accd0
		Virtual Method Slot: 65535

	Method: GetMetricsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.MetricsInterface
		File Offset 0x025ABB60
		Ram Offset 0x1825acd60
		Virtual Method Slot: 65535

	Method: GetModsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModsInterface
		File Offset 0x025ABBF0
		Ram Offset 0x1825acdf0
		Virtual Method Slot: 65535

	Method: GetOverrideCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025ABC80
		Ram Offset 0x1825ace80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetOverrideLocaleCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025ABD40
		Ram Offset 0x1825acf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: GetP2PInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.P2PInterface
		File Offset 0x025ABE00
		Ram Offset 0x1825ad000
		Virtual Method Slot: 65535

	Method: GetPlayerDataStorageInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
		File Offset 0x025ABE90
		Ram Offset 0x1825ad090
		Virtual Method Slot: 65535

	Method: GetPresenceInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.PresenceInterface
		File Offset 0x025ABF20
		Ram Offset 0x1825ad120
		Virtual Method Slot: 65535

	Method: GetProgressionSnapshotInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
		File Offset 0x025ABFB0
		Ram Offset 0x1825ad1b0
		Virtual Method Slot: 65535

	Method: GetRTCAdminInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
		File Offset 0x025AC040
		Ram Offset 0x1825ad240
		Virtual Method Slot: 65535

	Method: GetRTCInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTC.RTCInterface
		File Offset 0x025AC0D0
		Ram Offset 0x1825ad2d0
		Virtual Method Slot: 65535

	Method: GetReportsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Reports.ReportsInterface
		File Offset 0x025AC160
		Ram Offset 0x1825ad360
		Virtual Method Slot: 65535

	Method: GetSanctionsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sanctions.SanctionsInterface
		File Offset 0x025AC1F0
		Ram Offset 0x1825ad3f0
		Virtual Method Slot: 65535

	Method: GetSessionsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionsInterface
		File Offset 0x025AC280
		Ram Offset 0x1825ad480
		Virtual Method Slot: 65535

	Method: GetStatsInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Stats.StatsInterface
		File Offset 0x025AC310
		Ram Offset 0x1825ad510
		Virtual Method Slot: 65535

	Method: GetTitleStorageInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
		File Offset 0x025AC3A0
		Ram Offset 0x1825ad5a0
		Virtual Method Slot: 65535

	Method: GetUIInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UI.UIInterface
		File Offset 0x025AC430
		Ram Offset 0x1825ad630
		Virtual Method Slot: 65535

	Method: GetUserInfoInterface:
		Accessibility: Public
		Return Type: Epic.OnlineServices.UserInfo.UserInfoInterface
		File Offset 0x025AC4C0
		Ram Offset 0x1825ad6c0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AC5F0
		Ram Offset 0x1825ad7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.InitializeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AC690
		Ram Offset 0x1825ad890
		Virtual Method Slot: 65535

	Method: SetOverrideCountryCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AC6A0
		Ram Offset 0x1825ad8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newCountryCode
			Type: System.String
			Default Value: 
	Method: SetOverrideLocaleCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AC740
		Ram Offset 0x1825ad940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newLocaleCode
			Type: System.String
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025AC7E0
		Ram Offset 0x1825ad9e0
		Virtual Method Slot: 65535

	Method: Tick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AC7F0
		Ram Offset 0x1825ad9f0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.PlatformInterface
		File Offset 0x025AB1D0
		Ram Offset 0x1825ac3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Platform.WindowsOptions
			Default Value: 
Type: ProjectM.UI.ServerListSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ServerListSystem/<>c__DisplayClass13_0
		ProjectM.UI.ServerListSystem/<>c__DisplayClass13_1
		ProjectM.UI.ServerListSystem/<>c

	Static Field: RECOMMENDED_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: TIME_BETWEEN_AUTO_REFRESHES
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 120

	Static Field: HIGH_PING_VALUE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 250

	Static Field: PingRequestDelays
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: ForcedPingRequestDelay
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: _ServerListEntries
		Type: System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SessionsWithFriends
		Type: System.Collections.Generic.List`1<ProjectM.Auth.FriendSession>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NextRefreshTime
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RefreshInProgress
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RequestHandle
		Type: Steamworks.HServerListRequest
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CachedResult
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NextGetInternalResultsTime
		Type: System.Double
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _LastFilterOptions
		Type: System.Nullable`1<ProjectM.UI.ServerListFilterOptions>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LastServerListSorting
		Type: ProjectM.UI.ServerListSorting
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _NextPingRequestTime
		Type: System.Collections.Generic.Dictionary`2<System.String,System.Double>
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetSystem:
		Accessibility: Public
		Return Type: ProjectM.UI.ServerListSystem
		File Offset 0x00C3E430
		Ram Offset 0x180c3f030
		Virtual Method Slot: 65535

	Method: GetFilteredServerListEntries:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3D290
		Ram Offset 0x180c3de90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
			Default Value: 
		Parameter 1:
			Name: normalizedTimeUntilNextRefresh
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: sortType
			Type: ProjectM.UI.ServerListSorting
			Default Value: 
		Parameter 3:
			Name: filterOptions
			Type: System.Nullable`1<ProjectM.UI.ServerListFilterOptions>
			Default Value: 
		Parameter 4:
			Name: prioritySettings
			Type: System.Nullable`1<ProjectM.UI.ServerListPrioritySettings>
			Default Value: 
		Parameter 5:
			Name: timeBetweenInternalFetches
			Type: System.Single
			Default Value: 2
		Parameter 6:
			Name: forceRefresh
			Type: System.Boolean
			Default Value: False
	Method: SetListEntryPriority:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3E970
		Ram Offset 0x180c3f570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.Auth.ServerListEntryData
			Default Value: 
		Parameter 1:
			Name: prioritySettings
			Type: ProjectM.UI.ServerListPrioritySettings
			Default Value: 
	Method: FilterModeCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C3D260
		Ram Offset 0x180c3de60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeType
			Default Value: 
		Parameter 1:
			Name: gameModeFilter
			Type: ProjectM.GameModeTypeFilter
			Default Value: 
	Method: FilterCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C3D240
		Ram Offset 0x180c3de40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boolean
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: filterSetting
			Type: ProjectM.UI.FilterSetting
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: PingServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3E520
		Ram Offset 0x180c3f120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: force
			Type: System.Boolean
			Default Value: False
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C3E730
		Ram Offset 0x180c3f330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: force
			Type: System.Boolean
			Default Value: False
	Method: IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C3E480
		Ram Offset 0x180c3f080
		Virtual Method Slot: 65535

	Method: AddOrRefreshEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3CFE0
		Ram Offset 0x180c3dbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newEntry
			Type: ProjectM.Auth.ServerListEntryData
			Default Value: 
	Method: StopRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3ED40
		Ram Offset 0x180c3f940
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3EEB0
		Ram Offset 0x180c3fab0
		Virtual Method Slot: 65535

	Method: <Refresh>b__22_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3CFE0
		Ram Offset 0x180c3dbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newEntry
			Type: ProjectM.Auth.ServerListEntryData
			Default Value: 
	Method: <Refresh>b__22_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3EDF0
		Ram Offset 0x180c3f9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: response2
			Type: Steamworks.EMatchMakingServerResponse
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

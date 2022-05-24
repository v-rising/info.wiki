Type: ProjectM.UI.ServerListComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.ServerListComponent/ServerListEntry
		ProjectM.UI.ServerListComponent/ServerListFile
		ProjectM.UI.ServerListComponent/<>c

	Static Field: SERVER_LIST_FILE_MAX_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10240

	Field: Servers
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListDataEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ServerEntriesParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ServerListEntryPrefab
		Type: ProjectM.UI.ServerListEntryComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HideFullServersCheckbox
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RefreshListButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: JoinServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Entries
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.ServerListEntryComponent>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SelectedEntry
		Type: ProjectM.UI.ServerListEntryComponent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ClientNetworkVersion
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SelectedIndex
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _DiscoveryClient
		Type: ProjectM.Network.DiscoveryClient
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SendDiscoveryTime
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _LocalServerList
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _DownloadedServerList
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _WebRequest
		Type: UnityEngine.Networking.UnityWebRequest
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _DownloadedServerListTime
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: serverDiscoveryDatas
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerDiscoveryData>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AAC0
		Ram Offset 0x180c3b6c0
		Virtual Method Slot: 65535

	Method: OnValueChange_HideServers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AFD0
		Ram Offset 0x180c3bbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boolValue
			Type: System.Boolean
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B650
		Ram Offset 0x180c3c250
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AC70
		Ram Offset 0x180c3b870
		Virtual Method Slot: 65535

	Method: OnButtonClick_RefreshList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AE70
		Ram Offset 0x180c3ba70
		Virtual Method Slot: 65535

	Method: OnButtonClick_JoinServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3ACC0
		Ram Offset 0x180c3b8c0
		Virtual Method Slot: 65535

	Method: SendDiscoveryStuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B290
		Ram Offset 0x180c3be90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: discoverLocalPeers
			Type: System.Boolean
			Default Value: False
	Method: SendDiscoveryMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B1A0
		Ram Offset 0x180c3bda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverList
			Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
			Default Value: 
		Parameter 1:
			Name: discoverLocalPeers
			Type: System.Boolean
			Default Value: 
	Method: StartFetchServerListURL:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B510
		Ram Offset 0x180c3c110
		Virtual Method Slot: 65535

	Method: ClearWebRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AC70
		Ram Offset 0x180c3b870
		Virtual Method Slot: 65535

	Method: AddFromLocalConfigFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3A620
		Ram Offset 0x180c3b220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverList
			Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
			Default Value: 
	Method: AddServersToList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3A860
		Ram Offset 0x180c3b460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileContent
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: serverList
			Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
			Default Value: 
	Method: AddFromAsset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3A4B0
		Ram Offset 0x180c3b0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverInfos
			Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
			Default Value: 
	Method: RefreshList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B0E0
		Ram Offset 0x180c3bce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: discoverLocalPeers
			Type: System.Boolean
			Default Value: False
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3B800
		Ram Offset 0x180c3c400
		Virtual Method Slot: 65535

	Method: OnEntrySelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3AEB0
		Ram Offset 0x180c3bab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ServerListEntryComponent
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3C280
		Ram Offset 0x180c3ce80
		Virtual Method Slot: 65535
